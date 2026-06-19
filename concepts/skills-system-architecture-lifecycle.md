---
title: Skills System Architecture — Lifecycle
created: 2026-04-07
updated: 2026-06-13
type: concept
tags: [skill, architecture, curator, lifecycle, maintenance]
sources: [tools/skills_tool.py, tools/skill_manager_tool.py, agent/curator.py, hermes_cli/curator.py, tools/skill_usage.py]
confidence: high

---

Part of [[skills-system-architecture]].

# Skills System Architecture — Lifecycle

This page covers secret management, automatic skill review, curator maintenance, reload commands, and pinned-skill protection. For core components and discovery, see [[skills-system-architecture-core]].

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

New **auxiliary model-driven background maintenance mechanism** (`agent/curator.py`, 1835 lines + `hermes_cli/curator.py`, 598 lines + `tools/skill_usage.py`). Periodically reviews **agent-created** skills, tracks usage, and archives idle skills through state machine transitions.

### Invariants (load-bearing invariants)

- **Never touches** bundled or hub-installed skills (`.bundled_manifest` + `.hub/lock.json` dual filter)
- **Never auto-deletes** — only archives, recoverable via `hermes curator restore <skill>`
- **Pinned skills skip all automatic transitions**: `tools/skill_manager_tool.py:_pinned_guard()` intercepts pinned skill modifications on the `skill_manage` write path
- Uses aux client, **never pollutes main session's prompt cache**

### Trigger Logic

Enabled by default, **inactivity-triggered** (no cron daemon): checks at CLI startup + gateway startup, only runs when two conditions are met:
1. Last run > `interval_hours` (default `24 * 7 = 168`, i.e. 7 days, `agent/curator.py:56`)
2. Agent has been idle > `min_idle_hours` (default `2`, `agent/curator.py:57`)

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

`tools/skill_manager_tool.py:137` adds `_pinned_guard(name)`, intercepting pinned skill modifications on the `skill_manage` create/update/archive/delete paths:

```python
if rec.get("pinned"):
    return f"Skill '{name}' is pinned and cannot be modified by skill_manage..."
```

This is an extension of the Curator invariant — pinned status is off-limits to the agent as well, and can only be explicitly unlocked via `hermes curator unpin`.

## See Also

- [[skills-system-architecture]] — Overview and core components
- [[skills-system-architecture-core]] — Core components, discovery flow, plugin skills
- [[skills-and-memory-interaction]] — Interaction design between skills and memory
- [[security-defense-system]] — Skill security scanning and trust level policies
