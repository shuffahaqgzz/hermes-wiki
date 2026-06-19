---
title: Hook System Architecture
created: 2026-04-08
updated: 2026-06-13
type: concept
tags: [architecture, module, extensibility, mcp, plugins]
sources: [gateway/hooks.py, hermes_cli/plugins.py, model_tools.py, run_agent.py]
confidence: high

---

# Hook System Architecture

## Overview

Hermes Agent has two complementary extension systems:

| System            | Location              | Responsibility                                    | Code Size |
| ----------------- | --------------------- | ------------------------------------------------- | --------- |
| **Gateway Hooks** | gateway/hooks.py      | Gateway event-driven hooks (startup/session/agent/command) | 170 lines |
| **Plugin System** | hermes_cli/plugins.py | Plugin lifecycle hooks + tool registration + CLI command extension | 609 lines |

Core principle: **Hooks handle event notifications, Plugins handle feature extensions — they complement each other.**

For implementation details, see:
- [[hook-system-gateway-hooks]] — HookRegistry, event emission, directory structure
- [[hook-system-plugins]] — PluginContext API, PluginManager, lifecycle hooks, shell hooks, dashboard plugins

## Architecture Principles

### Gateway Hooks — Event-Driven

Gateway Hooks is a **lightweight event system** that triggers handlers at key points in the gateway lifecycle:

| Event | Trigger Point |
|---|---|
| `gateway:startup` | Gateway process starts |
| `session:start` | New session created (first message) |
| `session:end` | Session ends (user executes /new or /reset) |
| `session:reset` | Session reset completed |
| `agent:start` | Agent starts processing message |
| `agent:step` | Each round in tool call loop |
| `agent:end` | Agent completes message processing |
| `command:*` | Any slash command execution (wildcard) |

### Plugin System — Feature Extension

Plugin System supports plugins registering **tools, hook callbacks, CLI subcommands**, and injecting messages into conversations.

**Three-tier plugin sources**:
1. **User plugins** — `~/.hermes/plugins/<name>/`
2. **Project plugins** — `./.hermes/plugins/<name>/` (requires `HERMES_ENABLE_PROJECT_PLUGINS`)
3. **Pip plugins** — Installed via `hermes_agent.plugins` entry-point group

## Design Excellence

### Gateway Hooks vs Plugin System

| Dimension | Gateway Hooks | Plugin System |
|---|---|---|
| Scope | Gateway mode only | CLI + Gateway |
| Registration | Directory scan (HOOK.yaml) | Directory/entry-point scan (plugin.yaml) |
| Features | Event notification | Tool registration + hooks + CLI commands + message injection |
| Complexity | Lightweight (227 lines) | Complete (2038 lines) |
| Use cases | Startup notification, audit, monitoring | Extend tools, custom behavior, third-party integration |

### Error Isolation

```python
# Both systems adopt "error doesn't propagate" design
try:
    result = fn(event_type, context)
except Exception as e:
    print(f"[hooks] Error in handler: {e}")  # Only log, don't block
```

**Design philosophy**: Extension system errors should not affect core Agent flow.

### Cache-Friendly Context Injection Design

Plugin hooks return context injected into **user message** rather than system prompt:

```
System prompt (cache hit ✓)
  ├── Identity definition (unchanged)
  ├── Platform prompt (unchanged)
  └── Skill index (unchanged)

User message (different each round)
  ├── User original input
  └── [Injected context]  ← Content returned by hooks
```

This ensures the system prompt's prompt cache doesn't invalidate due to dynamic injected content.

## Configuration and Operations

### Disable Plugins

```yaml
# config.yaml
plugins:
  disabled: ["some-plugin", "another-plugin"]
```

### Project Plugins

```bash
export HERMES_ENABLE_PROJECT_PLUGINS=true
```

### Install Pip Plugins

```bash
# Plugin package declares in pyproject.toml:
# [project.entry-points."hermes_agent.plugins"]
# my-plugin = "my_plugin:register"

pip install hermes-agent-my-plugin
```

## Relationships with Other Systems

- [[tool-registry-architecture]] — Plugins register tools via registry.register()
- [[mcp-and-plugins]] — MCP is another tool discovery mechanism, complementary to plugin system
- [[messaging-gateway-architecture]] — Gateway Hooks trigger in gateway lifecycle
- [[model-tools-dispatch]] — pre/post_tool_call hooks called in handle_function_call

## See Also

- [[hook-system-gateway-hooks]] — Gateway Hooks implementation details
- [[hook-system-plugins]] — Plugin System implementation details
