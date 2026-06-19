---
title: Skills System Architecture
created: 2026-04-07
updated: 2026-06-13
type: concept
tags: [skill, architecture, module, prompt-builder]
sources: [tools/skills_tool.py, tools/skill_manager_tool.py, tools/skills_hub.py, tools/skills_guard.py, run_agent.py, agent/prompt_builder.py, hermes_cli/plugins.py, agent/skill_utils.py]
confidence: high

---

# Skills System Architecture

The Hermes Agent skills system is a **Progressive Disclosure** architecture, inspired by Anthropic's Claude Skills system. The core philosophy is: only load full instructions when needed, keeping only lightweight metadata at other times to conserve token budget.

This page provides a high-level overview. Detailed content is split into two sub-pages:

- **[[skills-system-architecture-core]]** — Core components, discovery flow, conditional activation, platform filtering, and plugin namespaced skills.
- **[[skills-system-architecture-lifecycle]]** — Secret management, automatic skill review, curator maintenance, reload commands, and pinned-skill protection.

## Core Components at a Glance

The system is built from four layers:

1. **Tool Layer** (`tools/skills_tool.py`) — Exposes `skills_list` (metadata-only, token-efficient) and `skill_view` (loads full SKILL.md + references).
2. **Prompt Building Layer** (`agent/prompt_builder.py`) — Scans `~/.hermes/skills/`, parses YAML frontmatter, and injects a skill index manifest into the system prompt. Uses [[prompt-builder-architecture]] caching.
3. **Skill Directory Structure** — Each skill lives under `~/.hermes/skills/` with a required `SKILL.md` and optional `references/`, `templates/`, and `assets/` directories.
4. **SKILL.md Format** — YAML frontmatter (name, description, version, platforms, prerequisites, setup) followed by markdown instructions.

See [[skills-system-architecture-core]] for full details on each layer.

## Discovery and Activation

Skills are discovered via a five-step pipeline: directory scan → frontmatter parse → platform check → conditional activation extraction → index build. Skills can conditionally appear based on available tools/toolsets via `requires_tools`, `requires_toolsets`, `fallback_for_tools`, and `fallback_for_toolsets` fields. Platform filtering restricts loading to specific OS via the `platforms` frontmatter field.

See [[skills-system-architecture-core#Skill Discovery Flow]] for the full flow.

## Plugin Namespaced Skills

Plugins register skills via `PluginContext.register_skill()` using `{plugin_name}:{name}` qualified namespacing. Plugin skills are **explicit opt-in** — they do not appear in the system prompt's `<available_skills>` list, avoiding prompt pollution and cache invalidation.

See [[skills-system-architecture-core#Plugin Namespaced Skills (2026-04-14)]] for registration, dispatch, and API details.

## Secret Management

Skills declare required environment variables. The system checks `~/.hermes/.env`, collects interactively in CLI mode, prompts manual configuration in Gateway mode, and persists to `.env`.

## Automatic Skill Review

Hermes can autonomously create and update skills via a background agent that reviews conversations for non-trivial experiences. Triggered every N tool calls (configurable via `skills.creation_nudge_interval`). Runs in an independent thread, non-blocking, with up to 8 iterations.

## Curator — Background Maintenance

A state-machine-based curator (`agent/curator.py`) periodically reviews agent-created skills, tracks usage via `.usage.json` sidecar telemetry, and archives idle skills through `active → stale → archived` transitions. Pinned skills are immune. CLI commands: `hermes curator status/run/pause/resume/pin/unpin/restore`.

## Reload Commands

- **`/reload-skills`** — User-initiated rescan of `~/.hermes/skills/` without restart.
- **`/reload-mcp`** — MCP reload with confirmation prompt to protect prompt cache.

## Pinned Skills Protection

`_pinned_guard()` in `tools/skill_manager_tool.py` blocks all `skill_manage` write operations on pinned skills. Only `hermes curator unpin` can lift the pin.

See [[skills-system-architecture-lifecycle]] for all lifecycle management details.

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
