---
title: Skills System Architecture
created: 2026-04-07
updated: 2026-04-29
type: concept
tags: [skill, architecture, module, prompt-builder]
sources: [tools/skills_tool.py, tools/skill_manager_tool.py, tools/skills_hub.py, tools/skills_guard.py, run_agent.py, agent/prompt_builder.py, hermes_cli/plugins.py, agent/skill_utils.py]
---

# Skills System Architecture

## Overview

The Hermes Agent skills system is a **Progressive Disclosure** architecture, inspired by Anthropic's Claude Skills system. The core philosophy is: only load full instructions when needed, keeping only lightweight metadata at other times to conserve token budget.

## Core Components

### 1. Tool Layer (`tools/skills_tool.py`)

Provides two tools:
- **`skills_list`** — Returns skill metadata list (name, description, category), token-efficient
- **`skill_view`** — Loads full skill content (SKILL.md + optional reference files)

### 2. Prompt Building Layer (`agent/prompt_builder.py`)

During each system prompt construction:
- Scans the `~/.hermes/skills/` directory
- Parses each SKILL.md's YAML frontmatter
- Builds a skill index manifest injected into the system prompt
- Uses [[prompt-builder-architecture]] to cache results

### 3. Skill Directory Structure

```
~/.hermes/skills/
├── my-skill/
│   ├── SKILL.md              # Main instruction file (required)
│   ├── references/           # Supporting documents
│   │   ├── api.md
│   │   └── examples.md
│   ├── templates/            # Output templates
│   └── assets/               # Supplementary files (agentskills.io standard)
└── category/                 # Category directory
    └── another-skill/
        └── SKILL.md
```

### 4. SKILL.md Format

```yaml
---
name: skill-name                    # Required, max 64 characters
description: Brief description      # Required, max 1024 characters
version: 1.0.0                      # Optional
license: MIT                        # Optional
platforms: [macos]                  # Optional — restrict OS platforms
prerequisites:                      # Optional — runtime requirements
  env_vars: [API_KEY]               #   Environment variables
  commands: [curl, jq]              #   Command checks
setup:                              # Optional — interactive setup
  help: "Get key at https://..."    #   Help text
  collect_secrets:                  #   Secret collection
    - env_var: API_KEY
      prompt: "Enter your API key"
      secret: true
metadata:                           # Optional
  hermes:
    tags: [fine-tuning, llm]
    related_skills: [peft, lora]
---

# Skill Title

Full instructions and content here...
```

## Skill Discovery Flow

```python
# 1. Get all skill directories
get_all_skills_dirs() → [Path, Path, ...]

# 2. Parse each SKILL.md's frontmatter
parse_frontmatter(raw_content) → (dict, body)

# 3. Check platform compatibility
skill_matches_platform(frontmatter) → bool

# 4. Extract conditional activation rules
extract_skill_conditions(frontmatter) → {
    "requires_tools": [...],
    "requires_toolsets": [...],
    "fallback_for_tools": [...],
    "fallback_for_toolsets": [...]
}

# 5. Build skill index and inject into system prompt
_build_skills_index(available_tools, available_toolsets) → str
```

## Conditional Activation Mechanism

Skills can be conditionally displayed based on currently available tools/toolsets:

- **`requires_tools`** — Only shown when specific tools are available
- **`requires_toolsets`** — Only shown when specific toolsets are available
- **`fallback_for_tools`** — Hidden when the primary tool is available (acts as fallback)
- **`fallback_for_toolsets`** — Hidden when the primary toolset is available

## Platform Filtering

Restrict skills to load only on specific OS via the `platforms` frontmatter field:
- `macos` → `sys.platform == "darwin"`
- `linux` → `sys.platform == "linux"`
- `windows` → `sys.platform == "win32"`

## Plugin Namespaced Skills (2026-04-14)

In addition to the flat directory scan of `~/.hermes/skills/`, plugins can also register **namespaced skills** to avoid name conflicts with built-in skills.

### Registration Method

```python
# Plugin's __init__.py
def register(ctx):
    ctx.register_skill(
        name="deploy",
        path=Path(__file__).parent / "skills" / "deploy" / "SKILL.md",
        description="Deploy a service to production",
    )
```

`PluginContext.register_skill()` internally stores it as a qualified name in `{plugin_name}:{name}` format. For example, the `deploy` skill registered by plugin `myops` has the actual name `myops:deploy`.

**Validation rules** (`hermes_cli/plugins.py:267`):
- `name` cannot contain `:` (namespace is automatically derived from plugin name)
- `name` must match `[a-zA-Z0-9_-]+`
- `path` must point to an existing SKILL.md

### Dispatch Logic

`skill_view(name)` at `tools/skills_tool.py:822` detects the `:` separator:
- **Name with `:`** → `parse_qualified_name(name)` → routes to `_serve_plugin_skill(namespace, bare)`
- **Bare name** → continues with the original `~/.hermes/skills/` flat tree scan

Plugin skill loading runs full protection:
1. Plugin is disabled → returns error (with `hermes plugins enable` hint)
2. Platform mismatch (`skill_matches_platform`) → returns UNSUPPORTED
3. Injection pattern scan (`_INJECTION_PATTERNS`) → logs but still loads (consistent with local skills)
4. Returns with **bundle context banner**, listing other skills from the same plugin for agent reference

### Not Included in System Prompt Index

**Key distinction**: Plugin skills **do not appear** in the system prompt's `<available_skills>` list. They are **explicit opt-in** — the agent must know the name (via documentation or plugin README) to call `skill_view("myops:deploy")`.

Design rationale:
- Avoid plugins polluting the main prompt (system prompt is already large)
- Avoid prefix cache invalidation due to fluctuating third-party plugin count
- The agent should not automatically be aware of all installed plugins

### Related API

| Symbol | Location | Purpose |
|---|---|---|
| `PluginContext.register_skill()` | `hermes_cli/plugins.py:267` | Plugin registration entry point |
| `PluginManager._plugin_skills` | `hermes_cli/plugins.py` | Registry storage |
| `parse_qualified_name()` | `agent/skill_utils.py:451` | Decompose `ns:bare` |
| `is_valid_namespace()` | `agent/skill_utils.py` | Namespace validity check |
| `_serve_plugin_skill()` | `tools/skills_tool.py:718` | Load + protection + banner |
| `_INJECTION_PATTERNS` | `tools/skills_tool.py` (module level) | Injection detection shared with local skills

## Secret Management

Skills can declare required environment variables, and the system will:
1. Check if `~/.hermes/.env` already has them set
2. If missing and in CLI mode, collect interactively via callback
3. In Gateway mode, prompt the user to configure manually
4. Persist to `.env` file after saving

## Automatic Skill Review (Background Review)

Hermes doesn't just passively use Skills — it can also **autonomously create and update Skills**. This is Hermes' "self-evolution" mechanism.

### Trigger Conditions

Triggered when three conditions are met simultaneously:

```python
if (self._skill_nudge_interval > 0                          # Feature not disabled
        and self._iters_since_skill >= self._skill_nudge_interval  # Tool call count reached threshold
        and "skill_manage" in self.valid_tool_names):        # skill_manage tool available
```

```yaml
# config.yaml
skills:
  creation_nudge_interval: 15   # Trigger one review every 15 accumulated tool calls (0 = disabled)
```

Note: The counter accumulates **tool loop iterations** (not conversation turns), and continues accumulating across turns. The counter resets when the agent proactively calls `skill_manage`.

### Execution Flow

```text
Tool call count reaches 15
    ↓
After turn ends, spawn background agent (independent thread, max_iterations=8)
    ↓
Background agent receives full conversation snapshot, reviews:
  "Is there any non-trivial experience involving trial-and-error, direction changes, or user expectations differing from approach?"
    ↓
Three possible outcomes:
  ├── Existing skill found → call skill_manage to update
  ├── None found but worth creating → call skill_manage to create
  └── Nothing worth saving → "Nothing to save." end
    ↓
Terminal prints: 💾 Skill "docker-network-debug" created
```

### Design Features

- **Non-blocking**: Starts after replying to the user, doesn't add to conversation latency
- **Doesn't modify main conversation**: Background agent runs independently, doesn't affect main agent's message history
- **Shared memory storage**: Background agent shares `_memory_store` with main agent, skill writes are immediately available
- **Can merge with Memory Nudge**: When skill review and memory review trigger simultaneously, uses a combined prompt to process both at once

### Differences from Manual Creation

| | Manual Creation (user instruction) | Automatic Creation (Background Review) |
|---|---|---|
| Trigger method | User says "create a skill for me" | System counter auto-triggers |
| Content source | User-specified | Background agent extracts from conversation |
| Quality | User-controlled | Agent judges autonomously, may create or skip |
| LLM consumption | Part of main conversation | Additional consumption (background agent up to 8 iterations) |

## Curator — Background Skill Maintenance (v2026.4.23+)

New **auxiliary model-driven background maintenance mechanism** (`agent/curator.py`, 869 lines + `hermes_cli/curator.py`, 235 lines + `tools/skill_usage.py`). Periodically reviews **agent-created** skills, tracks usage, and archives idle skills through state machine transitions.

### Invariants (load-bearing invariants)

- **Never touches** bundled or hub-installed skills (`.bundled_manifest` + `.hub/lock.json` dual filter)
- **Never auto-deletes** — only archives, recoverable via `hermes curator restore <skill>`
- **Pinned skills skip all automatic transitions**: `tools/skill_manager_tool.py:_pinned_guard()` intercepts pinned skill modifications on the `skill_manage` write path
- Uses aux client, **never pollutes main session's prompt cache**

### Trigger Logic

Enabled by default, **inactivity-triggered** (no cron daemon): checks at CLI startup + gateway startup, only runs when two conditions are met:
1. Last run > `interval_hours` (default `24 * 7 = 168`, i.e. 7 days, `agent/curator.py:39`)
2. Agent has been idle > `min_idle_hours` (default `2`, `agent/curator.py:40`)

In Gateway mode, also hooks into the cron-ticker thread for periodic checks.

### State Machine

```
active ──unused N days──> stale ──continues unused──> archived
   ↑                                         │
   └──────── used again ──────────────────────┘
```

Purely functional (state-machine transitions inside `agent/curator.py`), no LLM calls. Forked AIAgent only intervenes when **merging overlaps + patching drift** is needed.

### Sidecar Telemetry

`tools/skill_usage.py` maintains a `.usage.json` sidecar file for each skill:
- Atomic writes + provenance filter
- Records usage count and last used time, serving as input signals for the state machine

### CLI

```bash
hermes curator status        # Current status, pending skills
hermes curator run           # Run a round immediately
hermes curator pause/resume  # Pause/resume
hermes curator pin <skill>   # Pin a skill (skip automatic transitions)
hermes curator unpin <skill>
hermes curator restore <skill>  # Restore from archive
```

`/curator` slash command exposes the same subcommands.

## /reload-skills and /reload-mcp (v2026.4.23+)

**`/reload-skills`**: Re-scans `~/.hermes/skills/` to discover newly installed/uninstalled skills without restarting the process. **User-initiated rescan** — doesn't reset prompt cache (skills are called on-demand via `/skill-name`, `skills_list`, `skill_view`, they don't need to reside in the system prompt). After rescan, notifies the agent via next-turn note, with a 60-character description for each added/removed skill.

> Note: The original PR included a `skills_reload` agent tool, but it was explicitly removed in a subsequent refactor (`dd2d1ba5e`) — the agent can already see newly installed skills on disk via `skill_view` / `skills_list`, no additional schema surface needed.

**`/reload-mcp` with confirmation prompt**: MCP reload invalidates prompt cache, so gateway now shows a confirmation dialog (including a "don't ask again" opt-out option) to avoid accidentally clearing expensive cache.

## Rejecting Writes to Pinned Skills (v2026.4.23+)

`tools/skill_manager_tool.py:134` adds `_pinned_guard(name)`, intercepting pinned skill modifications on the `skill_manage` create/update/archive/delete paths:

```python
if rec.get("pinned"):
    return f"Skill '{name}' is pinned and cannot be modified by skill_manage..."
```

This is an extension of the Curator invariant — pinned status is off-limits to the agent as well, and can only be explicitly unlocked via `hermes curator unpin`.

## Related Pages

- [[prompt-builder-architecture]] — Skill index building and conditional activation
- [[skills-and-memory-interaction]] — Interaction design between skills and memory
- [[security-defense-system]] — Skill security scanning and trust level policies

## Related Files

- `tools/skills_tool.py` — Skill tool implementation (1378 lines)
- `agent/prompt_builder.py` — Prompt building and skill index
- `agent/skill_utils.py` — Skill parsing utility functions
- `agent/skill_commands.py` — Skill slash commands
- `tools/skills_sync.py` — Skill synchronization mechanism
- `tools/skills_hub.py` — Skills hub (search/install)
- `tools/skill_manager_tool.py` — Skill management tool
