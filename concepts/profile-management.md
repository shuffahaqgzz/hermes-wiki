---
title: Profile Management and Multi-Profile Architecture
created: 2026-04-07
updated: 2026-06-13
type: concept
tags: [architecture, configuration, profile, isolation]
sources: [hermes_cli/profiles.py, hermes_cli/config.py, hermes_cli/main.py, hermes_cli/gateway.py, hermes_constants.py, plugins/memory/honcho/cli.py, agent/prompt_builder.py]
confidence: high

---

Part of [[configuration-and-profiles]].

# Profile Management and Multi-Profile Architecture

## Core Principle

All Hermes modules resolve paths through `get_hermes_home()`:

```python
# hermes_constants.py — the single global path source
def get_hermes_home() -> Path:
    return Path(os.getenv("HERMES_HOME", Path.home() / ".hermes"))
```

Switching Profile = changing `HERMES_HOME`. 119+ files call `get_hermes_home()`, so all paths automatically redirect when Profile switches — no module needs to be aware of the change.

## Directory Structure

```text
~/.hermes/                              ← "default" Profile
  active_profile                        ← Sticky default pointer
  config.yaml, .env, SOUL.md            ← Configuration
  memories/, sessions/, skills/          ← Data
  state.db                              ← Database
  profiles/                             ← Named Profiles root
    coder/                              ← Named Profile
      config.yaml, .env, SOUL.md        ← Independent config
      memories/, sessions/, skills/     ← Independent data
      state.db, honcho.json             ← Independent state
      logs/, cron/, skins/, plans/, workspace/
    ops/                                ← Another Profile
      ...

~/.local/bin/
  coder   → #!/bin/sh\nexec hermes -p coder "$@"
  ops     → #!/bin/sh\nexec hermes -p ops "$@"
```

Each Profile has an identical internal structure with directories: `memories`, `sessions`, `skills`, `skins`, `logs`, `plans`, `workspace`, `cron`.

## Profile Activation Flow

```text
hermes -p coder chat
  → _apply_profile_override()       (module-level, before any import)
  → Parse sys.argv for -p/--profile
  → Fallback: read ~/.hermes/active_profile
  → os.environ["HERMES_HOME"] = "~/.hermes/profiles/coder"
  → get_hermes_home() returns Profile directory
  → All modules operate on coder Profile
```

Key: `_apply_profile_override()` runs at **module level** before imports, because many modules cache `HERMES_HOME` at import time.

## CLI Commands

```bash
# Create
hermes profile create coder              # Empty Profile + seed built-in skills
hermes profile create coder --clone      # Clone config.yaml + .env + SOUL.md + memory
hermes profile create coder --clone-all  # Full copytree (excluding runtime files)
hermes profile create coder --no-alias   # Don't generate wrapper shortcut

# Use
hermes -p coder chat                     # Start with specified Profile
coder chat                               # Start via wrapper shortcut
hermes profile use coder                 # Set as sticky default

# Manage
hermes profile list                      # View all Profile status
hermes profile show coder                # Detailed info
hermes profile rename coder developer    # Rename
hermes profile alias coder --name dev    # Custom alias
hermes profile export coder              # Export as tar.gz
hermes profile import archive.tar.gz     # Import
hermes profile delete coder              # Delete (requires confirmation)
```

## Profile Naming Rules

```text
Regex: ^[a-z0-9][a-z0-9_-]{0,63}$
  ✅ coder, ops-team, dev2, my_profile
  ❌ Coder (uppercase), -ops (leading hyphen), hermes (reserved), chat (subcommand conflict)
```

Reserved names: `hermes`, `default`, `test`, `tmp`, `root`, `sudo` + all hermes subcommand names.

## Clone Behavior

| Mode | What gets copied |
|------|--------|
| `--clone` | config.yaml, .env, SOUL.md, MEMORY.md, USER.md |
| `--clone-all` | Full copytree (excluding runtime files like gateway.pid) |
| No arguments | Only creates directory structure + seeds built-in skills |

Memory files (MEMORY.md / USER.md) are copied with `--clone`. Source comment: "Memory files are part of the agent's curated identity — just as important as SOUL.md for continuity."

## Export/Import Security

**Excluded during export:** `.env` (API Keys), `auth.json` (OAuth tokens), `state.db` (sensitive conversations), caches.

**Rejected during import:** path traversal (`../`), absolute paths (`/etc/passwd`), Windows drive letters (`C:\`), symbolic links. Only regular files and directories allowed.

## Profile and Subsystem Interactions

### Gateway Isolation

Each Profile runs its own Gateway with suffixed service names:

```text
default Profile  → hermes-gateway
coder Profile    → hermes-gateway-coder
```

PID files are scoped to HERMES_HOME. systemd/launchd service names include Profile suffix. Duplicate Bot Tokens between Profiles cause an error.

### Honcho Memory Isolation

Each Profile has an independent host block:

```text
default → hermes          (host key)
coder   → hermes.coder    (host key with suffix)
```

AI Peer is isolated per Profile (independent user modeling), but workspace is shared. New Profiles auto-clone Honcho config; `hermes update` syncs all host blocks.

### SOUL.md Identity

Each Profile has its own `SOUL.md` defining agent identity. `prompt_builder.py` loads it via `get_hermes_home() / "SOUL.md"`, auto-pointing after Profile switch.

### Skill Synchronization

`hermes update` syncs built-in skills to **all** Profiles. User-customized skills are not overwritten. Seeding runs via **subprocess** because `sync_skills()` caches HERMES_HOME at module level.

### Banner and Prompt

- Startup Banner shows Profile name (when not default)
- CLI prompt includes Profile prefix: `coder >` instead of `>`
- Gateway supports `/profile` command

## Typical Usage Scenarios

```bash
# Isolate by function/role
hermes profile create coder --clone
hermes profile create ops --clone
hermes profile create research --clone

# Different security boundaries per role
hermes -p coder config set terminal.backend local
hermes -p ops config set terminal.backend docker
hermes -p research config set terminal.backend ssh

# Different models per role
hermes -p coder config set model.default "anthropic/claude-opus-4.6"
hermes -p research config set model.default "google/gemini-2.5-pro"

# Separate Gateways
hermes -p coder telegram &
hermes -p ops telegram &
```

## Relationship with Multi-Agent

Multi-Profile is Hermes' **second multi-agent approach**. In-session multi-agent (delegate_task) suits "parallel division of labor within a task"; multi-Profile suits "long-term isolation of functional roles". They are complementary:

- delegate_task sub-agents **inherit the parent's terminal backend** — cannot switch isolation per task
- Multi-Profile can **independently configure backend** per role (coder=local, ops=docker)
- Tradeoff: no automatic collaboration between Profiles — requires manual switching

See → [[multi-agent-architecture]]

## See Also

- [[configuration-and-profiles]] — Configuration hierarchy and file structure
- [[multi-agent-architecture]] — In-session multi-agent (delegate_task / MoA / Background Review)
- [[terminal-backends]] — Terminal backend selection (Profile can configure different backends per role)
- [[memory-system-architecture]] — Memory system (each Profile has independent MEMORY.md / USER.md)
- [[skills-system-architecture]] — Skills system (each Profile has independent skill set)
- [[credential-pool-and-isolation]] — Credential isolation
- [[hook-system-architecture]] — Hook system (Gateway Hooks isolated per Profile)
