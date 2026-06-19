---
title: Terminal Backends and Environment Abstraction Layer
created: 2026-04-07
updated: 2026-04-29
type: concept
tags: [architecture, environments, terminal, isolation]
sources: [hermes-agent source code analysis 2026-04-07]
confidence: medium

---

# Terminal Backends and Environment Abstraction Layer

## Design Principles

Hermes supports 7 terminal backends, providing different levels of isolation and persistence. The unified `terminal` tool abstraction allows the Agent to seamlessly switch between different backends.

## Backend Types

| Backend | Isolation Level | Persistence | Use Case |
|---------|----------------|-------------|----------|
| **Local** | None | ✅ Local disk | Development, personal use |
| **Docker** | Container | ✅ Volume mount | Testing, CI/CD |
| **SSH** | Remote host | ✅ Remote disk | Remote servers |
| **Modal** | Serverless | ✅ Snapshot | Cloud execution, on-demand startup |
| **Daytona** | Sandbox | ✅ Persistent sandbox | Secure execution |
| **Singularity** | Container | ✅ Volume mount | HPC, scientific research |
| **Vercel Sandbox** | microVM | ✅ Snapshot (per task_id) | Cloud microVM, FileSyncManager credential/skill sync (v2026.4.23+) |

### Docker Container Runs as Host User (v2026.4.23+)

`feat(docker): run container as host user` makes processes inside the container start with the host's UID/GID, preventing bind-mounted files from being owned by root and requiring sudo to clean up.

## Terminal Tool

```python
# tools/terminal_tool.py

def terminal(
    command: str,
    background: bool = False,
    timeout: int = 180,
    workdir: str = None,
    pty: bool = False,
) -> dict:
    """Execute a terminal command"""
    
    # Resolve backend type
    backend = os.getenv("TERMINAL_ENV", "local")
    
    # Dispatch to corresponding backend
    if backend == "local":
        return _run_local(command, timeout, workdir)
    elif backend == "docker":
        return _run_docker(command, timeout, workdir)
    elif backend == "ssh":
        return _run_ssh(command, timeout, workdir)
    elif backend == "modal":
        return _run_modal(command, timeout, workdir)
    elif backend == "daytona":
        return _run_daytona(command, timeout, workdir)
    elif backend == "singularity":
        return _run_singularity(command, timeout, workdir)
```

## Unified Execution Model: Spawn-per-call

All 6 backends share the same execution model — **each command independently spawns a `bash -c` process**, maintaining environment consistency through session snapshots:

```text
Initialization:
  login shell → capture session snapshot (env vars, functions, aliases)

Each command execution:
  spawn bash -c → source snapshot → execute command → capture CWD → exit
```

**BaseEnvironment** (`tools/environments/base.py`) defines the unified interface:

- `init_session()` — starts a login shell once, captures environment snapshot
- `_wrap_command(cmd)` — injects snapshot source + CWD tracking marker
- `execute(cmd)` — unified entry point: wrap → spawn → wait → return `{output, returncode}`
- `_run_bash(wrapped_cmd)` → abstract method, each backend implements the actual process creation

**CWD persistence across calls** is achieved through output markers:
- Local backend: temporary file
- Remote backends (Docker/SSH/Modal): stdout inline markers

> Note: The legacy `PersistentShellMixin` (`persistent_shell.py`) was removed on 2026-04-09, fully replaced by spawn-per-call + session snapshot.

## Environment Context

```python
# tools/environments/base.py

class BaseEnvironment(ABC):
    """Common interface and unified execution flow for all Hermes backends.
    Subclasses implement _run_bash() and cleanup().
    """
    _stdin_mode: str = "pipe"  # "pipe" or "heredoc"
    _snapshot_timeout: int = 30
    
    async def execute(self, command: str, ...) -> dict:
        """Execute command with session snapshot sourcing, CWD tracking"""
        return await self.environment.run_command(
            command,
            workdir=self.working_directory,
            env=self.env_vars,
            **kwargs
        )
```

## Unified File Sync (file_sync.py, 2026-04-10)

SSH/Modal/Daytona backends use `tools/environments/file_sync.py` to synchronize files (credentials, skills, caches, etc.) between the local machine and remote environments. Docker/Singularity use bind mounts and don't need this.

- **Change detection**: Based on mtime + file size, only uploads changed files
- **Deletion detection**: When local files are deleted, corresponding remote files are also cleaned up
- **Transaction rollback**: If any upload/delete step fails, rolls back to previous state, retries next time
- **Rate limiting**: Syncs once every 5 seconds by default (`HERMES_FORCE_FILE_SYNC=1` forces sync every time)

## Background Process Monitoring (watch_patterns, 2026-04-10)

The `terminal` tool adds a `watch_patterns` parameter that sends real-time notifications to the agent when background process output matches specified strings:

```python
terminal(command="pytest -v", background=True, watch_patterns=["ERROR", "FAIL", "listening on port"])
```

| Parameter | Value |
|-----------|-------|
| Match method | Substring match (not regex) |
| Rate limiting | Max 8 notifications per 10-second window |
| Overload protection | Auto-disables after sustained overload for 45 seconds |
| Output truncation | Max 20 lines, 2000 characters |

Notifications are delivered to the CLI/Gateway main loop via `ProcessRegistry.completion_queue`, triggering automatic agent response.

## Superiority Analysis

### Comparison with Other Agent Frameworks

| Feature | Hermes | Cursor | Claude Code |
|---------|--------|--------|-------------|
| Number of backends | ✅ 6 | ❌ 1 | ❌ 1 |
| Serverless support | ✅ Modal | ❌ | ❌ |
| Sandbox isolation | ✅ Daytona | ❌ | ❌ |
| HPC support | ✅ Singularity | ❌ | ❌ |
| Session Snapshot | ✅ | ❌ | ❌ |
| Environment snapshot | ✅ Modal | ❌ | ❌ |

## Configuration File

```yaml
# ~/.hermes/config.yaml
terminal:
  backend: "local"  # local/docker/ssh/modal/daytona/singularity
  
  docker:
    image: "ubuntu:22.04"
    volumes: ["~/work:/root/work"]
  
  ssh:
    host: "remote-server"
    user: "ubuntu"
    key_path: "~/.ssh/id_rsa"
  
  modal:
    app_name: "hermes-agent"
    image: "python:3.11"
  
  daytona:
    api_key: "${DAYTONA_API_KEY}"
    image: "ubuntu:22.04"
```

## Related Pages

- [[credential-pool-and-isolation]] — Credential pool and environment isolation (terminal backend environments)
- [[multi-agent-architecture]] — Sub-agents use independent terminal backends for execution
- [[tool-registry-architecture]] — Terminal tool registers through the registry

## Related Files

- `tools/terminal_tool.py` — Terminal tool
- `tools/environments/` — 6 backend implementations
- `tools/environments/base.py` — BaseEnvironment ABC, ProcessHandle
