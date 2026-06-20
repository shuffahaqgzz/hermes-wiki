---
title: Configuration Management and Multi-Profile Architecture
created: 2026-04-07
updated: 2026-06-19
type: concept
tags: [architecture, configuration, profile, isolation, managed-scope]
sources: [hermes_cli/profiles.py, hermes_cli/config.py, hermes_cli/main.py, hermes_cli/gateway.py, hermes_constants.py, plugins/memory/honcho/cli.py, agent/prompt_builder.py, hermes_cli/managed_scope.py]
confidence: high

---

# Configuration Management and Multi-Profile Architecture

## Overview
Hermes manages complex multi-dimensional configuration through **layered configuration + Profile isolation + Managed Scope**. Profile is the core design — each Profile is a completely independent `HERMES_HOME` directory, with its own configuration, memory, sessions, skills, gateway, and scheduled tasks. See [[profile-management]] for full details on the multi-profile architecture.

## Configuration Hierarchy
```text
Priority from low to high:
  1. Hardcoded defaults       (hermes_cli/config.py DEFAULT_CONFIG)
  2. User config file         (~/.hermes/config.yaml)
  3. Environment variables    (.env file + shell environment variables)
  4. CLI arguments            (--model, --provider and other CLI args)
  5. Profile override         (HERMES_HOME env var pointing to different directory)

For IT-managed deployments, Managed Scope inserts at the top:
  0. Managed config/env       (/etc/hermes/config.yaml + .env — wins over user config for pinned keys)
  [1-5 same as above for non-pinned keys]
```

See [[managed-scope]] for the full managed scope architecture.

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

## Related Pages

- [[managed-scope]] — IT-pushed, user-immutable config layer for fleet deployments
- [[profile-management]] — Multi-profile architecture, CLI commands, subsystem isolation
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
| `hermes_cli/managed_scope.py` | Managed scope resolver, loaders, config/env override injection |
| `plugins/memory/honcho/cli.py` | Honcho host block isolation per Profile |
| `agent/prompt_builder.py` | SOUL.md loaded per Profile |
