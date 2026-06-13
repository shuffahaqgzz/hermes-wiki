---
title: Configuration Management and Multi-Profile Architecture
created: 2026-04-07
updated: 2026-04-09
type: concept
tags: [architecture, configuration, profile, isolation]
sources: [hermes_cli/profiles.py, hermes_cli/config.py, hermes_cli/main.py, hermes_cli/gateway.py, hermes_constants.py, plugins/memory/honcho/cli.py, agent/prompt_builder.py]
---

# Configuration Management and Multi-Profile Architecture

## Overview

Hermes manages complex multi-dimensional configuration through **layered configuration + Profile isolation**. Profile is the core design — each Profile is a completely independent `HERMES_HOME` directory, with its own configuration, memory, sessions, skills, gateway, and scheduled tasks.

## Configuration Hierarchy

```text
Priority from low to high:
  1. Hardcoded defaults       (hermes_cli/config.py DEFAULT_CONFIG)
  2. User config file         (~/.hermes/config.yaml)
  3. Environment variables    (.env file + shell environment variables)
  4. CLI arguments            (--model, --provider and other CLI args)
  5. Profile override         (HERMES_HOME env var pointing to different directory)
```

## Configuration File Structure

Hermes has two sets of configuration files with different responsibilities:

| File | What it stores | How it takes effect |
|------|--------|--------|
| `.env` | API Keys, sensitive credentials | Injected as environment variables |
| `config.yaml` | Runtime behavior configuration | Read by `load_config()` |

```yaml
# ~/.hermes/config.yaml core configuration items
model:
  default: "anthropic/claude-opus-4.6"
  provider: "auto"
  base_url: "https://openrouter.ai/api/v1"

terminal:
  backend: "local"
  cwd: "."
  timeout: 180

compression:
  enabled: true
  threshold: 0.50
  summary_model: "google/gemini-3-flash-preview"

memory:
  memory_enabled: true
  user_profile_enabled: true
  memory_char_limit: 2200
  user_char_limit: 1375
  nudge_interval: 10
  flush_min_turns: 6
```

## Multi-Profile Architecture

### Core Principle

All Hermes modules resolve paths through `get_hermes_home()`:

```python
# hermes_constants.py — the single global path source
def get_hermes_home() -> Path:
    return Path(os.getenv("HERMES_HOME", Path.home() / ".hermes"))
```

Switching Profile = changing the `HERMES_HOME` environment variable. 119+ files in the codebase call `get_hermes_home()`, and when Profile switches all paths automatically redirect without any module needing to be aware of the Profile's existence.

### Directory Structure

```text
~/.hermes/                              ← "default" Profile (backward compatible)
  active_profile                        ← Sticky default pointer (stores Profile name)
  config.yaml, .env, SOUL.md            ← default Profile's configuration
  memories/, sessions/, skills/          ← default Profile's data
  state.db                              ← default Profile's database
  profiles/                             ← Named Profiles root directory
    coder/                              ← Named Profile (becomes HERMES_HOME when activated)
      config.yaml                       ← Independent model/terminal/compression config
      .env                              ← Independent API Keys
      SOUL.md                           ← Independent Agent identity definition
      memories/MEMORY.md, USER.md       ← Independent persistent memory
      sessions/                         ← Independent session logs
      skills/                           ← Independent skill set
      state.db                          ← Independent SQLite database
      honcho.json                       ← Independent Honcho configuration
      logs/, cron/, skins/, plans/, workspace/
    ops/                                ← Another Profile
      ...

~/.local/bin/
  coder   → #!/bin/sh\nexec hermes -p coder "$@"
  ops     → #!/bin/sh\nexec hermes -p ops "$@"
```

**Each Profile has an identical internal structure**, containing the following directories: `memories`, `sessions`, `skills`, `skins`, `logs`, `plans`, `workspace`, `cron`.

### Profile Activation Flow

```text
hermes -p coder chat
       │
       ▼
_apply_profile_override()          ← main.py module-level, executes before any import
       │
       ├─ Parse sys.argv to find -p/--profile argument
       ├─ Not found → Read ~/.hermes/active_profile (sticky default)
       │
       ▼
os.environ["HERMES_HOME"] = "~/.hermes/profiles/coder"
       │
       ▼
get_hermes_home() → Returns Profile directory
       │
       ▼
All modules automatically operate on coder Profile
(config, memory, skills, gateway, session all isolated)
```

Key point: `_apply_profile_override()` executes at **module level**, before all `import` statements — because many modules cache `HERMES_HOME` at import time.

### CLI Commands

```bash
# Create
hermes profile create coder              # Empty Profile + seed built-in skills
hermes profile create coder --clone      # Clone config.yaml + .env + SOUL.md + memory
hermes profile create coder --clone-all  # Full copy of all state (excluding runtime files)
hermes profile create coder --no-alias   # Don't generate wrapper shortcut command

# Use
hermes -p coder chat                     # Start with specified Profile
coder chat                               # Start via wrapper shortcut
hermes profile use coder                 # Set as sticky default

# Manage
hermes profile list                      # View all Profile status
hermes profile show coder                # Detailed info (model/gateway/skill count)
hermes profile rename coder developer    # Rename
hermes profile alias coder --name dev    # Custom alias
hermes profile export coder              # Export as tar.gz
hermes profile import archive.tar.gz     # Import
hermes profile delete coder              # Delete (requires confirmation)
```

### Profile Naming Rules

```text
Regex: ^[a-z0-9][a-z0-9_-]{0,63}$
  ✅ coder, ops-team, dev2, my_profile
  ❌ Coder (uppercase), -ops (leading hyphen), hermes (reserved name), chat (subcommand conflict)
```

Reserved names: `hermes`, `default`, `test`, `tmp`, `root`, `sudo` + all hermes subcommand names.

### Clone Behavior

| Mode | What gets copied |
|------|--------|
| `--clone` | config.yaml, .env, SOUL.md, MEMORY.md, USER.md |
| `--clone-all` | Full copytree (excluding runtime files like gateway.pid) |
| No arguments | Only creates directory structure + seeds built-in skills |

Memory files (MEMORY.md / USER.md) are copied together with `--clone`. Source code comment: "Memory files are part of the agent's curated identity — just as important as SOUL.md for continuity."

### Export/Import Security

**Files excluded during export:**
- `.env` (API Keys)
- `auth.json` (OAuth tokens)
- `state.db` (may contain sensitive conversations)
- Various caches (image_cache, audio_cache, checkpoints)

**Security checks during import:**
- Reject path traversal attacks (`../`)
- Reject absolute paths (`/etc/passwd`)
- Reject Windows drive letters (`C:\`)
- Reject symbolic links
- Only allow regular files and directories

## Profile and Subsystem Interactions

### Gateway Isolation

Each Profile can independently run its own Gateway (Telegram/Slack etc.):

```text
default Profile  → hermes-gateway          (service name)
coder Profile    → hermes-gateway-coder    (service name with suffix)
```

- PID files are scoped to their respective HERMES_HOME, no conflicts
- systemd/launchd service names automatically include Profile suffix
- If two Profiles use the same Bot Token, the second Gateway will be blocked with an error

### Honcho Memory Isolation

Each Profile has an independent host block in Honcho:

```text
default → hermes          (host key)
coder   → hermes.coder    (host key with suffix)
```

AI Peer is isolated per Profile (independent user modeling), but workspace is shared (all Profiles see the same user's observation data).

When creating a new Profile, Honcho configuration is automatically cloned; during `hermes update`, all Profiles' Honcho host blocks are automatically synced.

### SOUL.md Identity

Each Profile has its own `SOUL.md`, defining the Agent's identity and behavioral norms. `prompt_builder.py` loads it via `get_hermes_home() / "SOUL.md"`, automatically pointing to the corresponding file after Profile switch.

### Skill Synchronization

`hermes update` automatically syncs built-in skills to **all** Profiles:

```text
hermes update
  → Update current Profile skills
  → Scan all other Profiles
  → Execute seed_profile_skills() for each Profile
  → User-customized skills will not be overwritten
```

Skill seeding is executed via **subprocess** (not in-process), because `sync_skills()` caches HERMES_HOME at module level.

### Banner and Prompt

- Startup Banner displays current Profile name (when not default)
- CLI input prompt includes Profile prefix: `coder >` instead of `>`
- Gateway supports `/profile` command to view current Profile

## Typical Usage Scenarios

```bash
# Scenario: Isolate by function/role
hermes profile create coder --clone       # Daily development
hermes profile create ops --clone         # Operations
hermes profile create research --clone    # Research

# Configure different security boundaries for each
hermes -p coder config set terminal.backend local
hermes -p ops config set terminal.backend docker
hermes -p research config set terminal.backend ssh

# Configure different models for each
hermes -p coder config set model.default "anthropic/claude-opus-4.6"
hermes -p research config set model.default "google/gemini-2.5-pro"

# Run separate Gateways for each
hermes -p coder telegram &
hermes -p ops telegram &
```

## Relationship with Multi-Agent

Multi-Profile can be seen as Hermes' **second multi-agent approach**. In-session multi-agent (delegate_task) is suited for "parallel division of labor within a single task", while multi-Profile is suited for "long-term isolation of different functional roles". The two are complementary:

- delegate_task sub-agents **inherit the parent agent's terminal backend**, cannot switch isolation level per task
- Multi-Profile can **independently configure backend** for each role (coder uses local, ops uses docker)
- The tradeoff is that there's no automatic collaboration between Profiles, requiring manual switching by the user

See → [[multi-agent-architecture]]

## Related Pages

- [[multi-agent-architecture]] — In-session multi-agent (delegate_task / MoA / Background Review)
- [[terminal-backends]] — Terminal backend selection (Profile can configure different backends per role)
- [[memory-system-architecture]] — Memory system (each Profile has independent MEMORY.md / USER.md)
- [[skills-system-architecture]] — Skills system (each Profile has independent skill set)
- [[credential-pool-and-isolation]] — Credential isolation
- [[hook-system-architecture]] — Hook system (Gateway Hooks isolated per Profile)

## Key Source Code

| File | Responsibility |
|------|------|
| `hermes_constants.py` | `get_hermes_home()` — Global path source |
| `hermes_cli/profiles.py` | Profile CRUD, export/import, alias management |
| `hermes_cli/main.py` | `_apply_profile_override()` — Profile activation at startup |
| `hermes_cli/config.py` | `load_config()` — Read Profile-scoped config.yaml |
| `hermes_cli/gateway.py` | Gateway service name suffix, PID isolation |
| `plugins/memory/honcho/cli.py` | Honcho host block isolation per Profile |
| `agent/prompt_builder.py` | SOUL.md loaded per Profile |
