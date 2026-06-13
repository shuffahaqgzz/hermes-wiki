---
title: Hook System Architecture
created: 2026-04-08
updated: 2026-04-18
type: concept
tags: [architecture, module, extensibility, mcp, plugins]
sources: [gateway/hooks.py, hermes_cli/plugins.py, model_tools.py, run_agent.py]
---

# Hook System Architecture

## Overview

Hermes Agent has two complementary extension systems:

| System            | Location              | Responsibility                                    | Code Size |
| ----------------- | --------------------- | ------------------------------------------------- | --------- |
| **Gateway Hooks** | gateway/hooks.py      | Gateway event-driven hooks (startup/session/agent/command) | 170 lines |
| **Plugin System** | hermes_cli/plugins.py | Plugin lifecycle hooks + tool registration + CLI command extension | 609 lines |

Core principle: **Hooks handle event notifications, Plugins handle feature extensions — they complement each other.**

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

## Core Components

### Gateway Hooks

#### HookRegistry

```python
class HookRegistry:
    def __init__(self):
        self._handlers: Dict[str, List[Callable]] = {}  # event_type → handlers
        self._loaded_hooks: List[dict] = []             # metadata

    def discover_and_load(self):
        """
        1. Register built-in hooks (boot-md)
        2. Scan ~/.hermes/hooks/ directory
        3. Each hook directory requires:
           - HOOK.yaml (name, description, events)
           - handler.py (async def handle(event_type, context))
        4. Dynamically load handler.py module
        5. Register each declared event
        """
```

#### Event Emission

```python
async def emit(self, event_type, context=None):
    """
    Trigger all registered handlers:
    1. Exact match: handlers["agent:start"]
    2. Wildcard match: handlers["command:*"] matches "command:reset"
    3. Support both sync and async handlers
    4. Error capture, doesn't block main flow
    """
```

#### Built-in Hook: boot-md

```python
# gateway/builtin_hooks/boot_md.py
# Runs ~/.hermes/BOOT.md at gateway startup
# Allows users to inject custom initialization instructions at gateway startup
```

#### Hook Directory Structure

```
~/.hermes/hooks/
  notify-on-start/
    HOOK.yaml          # name: notify-on-start
                       # events: [agent:start]
    handler.py         # async def handle(event_type, context):
                       #     ...
```

### Plugin System

#### PluginContext — Plugin API Surface

```python
class PluginContext:
    """Facade provided to plugins, allows registering tools, hooks, CLI commands"""
    
    def register_tool(name, toolset, schema, handler, ...):
        """Register tool to global registry"""
    
    def inject_message(content, role="user"):
        """
        Inject message into active conversation:
        - Agent idle → queue as next input
        - Agent running → interrupt and inject
        """
    
    def register_cli_command(name, help, setup_fn, handler_fn):
        """Register CLI subcommand (e.g., hermes honcho ...)"""
    
    def register_hook(hook_name, callback):
        """Register lifecycle hook callback"""
```

#### PluginManager

```python
class PluginManager:
    def discover_and_load(self):
        """
        1. Scan user plugins (~/.hermes/plugins/)
        2. Scan project plugins (./.hermes/plugins/, optional)
        3. Scan pip entry-points
        4. Load each plugin's register(ctx)
        5. Skip plugins disabled in config
        """
```

#### Plugin Structure

```
~/.hermes/plugins/my-plugin/
  plugin.yaml          # name, version, description
                       # requires_env: [MY_API_KEY]
                       # provides_tools: [my_tool]
                       # provides_hooks: [pre_tool_call]
  __init__.py          # def register(ctx):
                       #     ctx.register_tool(...)
                       #     ctx.register_hook(...)
```

#### Lifecycle Hooks

```python
VALID_HOOKS = {
    "pre_tool_call",      # Before tool call
    "post_tool_call",     # After tool call
    "pre_llm_call",       # Before LLM call
    "post_llm_call",      # After LLM call
    "pre_api_request",    # Before API request
    "post_api_request",   # After API request
    "on_session_start",   # Session start
    "on_session_end",     # Session end
}
```

#### Hook Invocation

```python
def invoke_hook(self, hook_name, **kwargs):
    """
    Invoke all registered callbacks:
    1. Each callback has independent try/except (errors don't propagate)
    2. Collect non-None return values
    3. For pre_llm_call, can return context to inject into user message
    
    Important: context injected into user message, not system prompt
    → Keeps system prompt unchanged → cache hit
    → Injected content is temporary, not persisted to session DB
    """
```

#### Hook Call Sites

`model_tools.py` invokes plugin hooks in `handle_function_call()`:

```python
def handle_function_call(function_name, function_args, ...):
    # pre_tool_call hook
    invoke_hook("pre_tool_call", tool_name=..., args=...)
    
    result = registry.dispatch(function_name, function_args, ...)
    
    # post_tool_call hook
    invoke_hook("post_tool_call", tool_name=..., args=..., result=...)
    
    return result
```

#### pre_tool_call Blocking Tool Execution (2026-04-13)

`pre_tool_call` hooks can now **block tool execution**. Plugins return:

```python
def my_pre_tool_call(tool_name, args):
    if tool_name == "terminal" and "rm -rf" in args.get("command", ""):
        return {"action": "block", "message": "Destructive commands disabled by policy"}
```

The framework collects all plugin return values in `get_pre_tool_call_block_message()` (`hermes_cli/plugins.py:658`), and the **first** `{"action": "block", "message": ...}` takes effect:
- Tool execution is skipped (doesn't enter `registry.dispatch`)
- `message` is returned to the model as tool result, model adjusts next step accordingly
- All side effects are skipped: counter reset, checkpoints, callbacks, read-loop tracker all don't trigger

**Both execution paths are covered**:
- `handle_function_call()` (`model_tools.py:429`)
- `run_agent.py _invoke_tool` (both sequential and parallel paths)

To avoid double triggering, `handle_function_call()` supports `skip_pre_tool_call_hook=True`: when `run_agent.py` has already checked at outer layer, pass this flag when calling `handle_function_call` to skip double checking.

**Typical use cases**:
- Security policy (block dangerous commands)
- Quota/rate limiting
- Whitelist mode (only allow certain tools)
- Approval flow (require human confirmation)

## Design Excellence

### Gateway Hooks vs Plugin System

| Dimension | Gateway Hooks | Plugin System |
|---|---|---|
| Scope | Gateway mode only | CLI + Gateway |
| Registration | Directory scan (HOOK.yaml) | Directory/entry-point scan (plugin.yaml) |
| Features | Event notification | Tool registration + hooks + CLI commands + message injection |
| Complexity | Lightweight (170 lines) | Complete (609 lines) |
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

## PluginContext New APIs (v0.10.0, 2026-04-16)

### `register_command()` — Plugin Slash Commands

Previously `cli.py` and `gateway/run.py` dispatch code already called `get_plugin_command_handler()`, but the registration side was never implemented. v0.10.0 completes this chain:

```python
def register(ctx):
    ctx.register_command(
        name="deploy",
        description="Deploy the current project",
        handler=my_deploy_handler,
    )
```

- Name normalization + conflict detection with built-in commands
- Registered commands automatically appear in Telegram bot menu and CLI autocomplete
- `/plugins` shows the number of commands registered by each plugin

### `dispatch_tool()` — Plugin Dispatch Tool

Plugin slash command handlers can dispatch tool calls through the registry, automatically injecting parent agent context:

```python
async def my_handler(ctx, args):
    result = ctx.dispatch_tool("delegate_task", {
        "task": "refactor auth module",
        "instructions": "..."
    })
```

- CLI mode: Lazily resolve parent agent from `_cli_ref`
- Gateway mode: No `_cli_ref`, tool gracefully degrades
- Use cases: Plugin commands like `/deliver` and `/fanout` spawn child agents via `delegate_task`

### Shell Hooks (v2026.4.18+)

Implementation located in `agent/shell_hooks.py` (831 lines) + `hermes_cli/hooks.py` (385 lines). Hook callbacks are no longer limited to Python—users can declare shell scripts as hooks in `config.yaml`:

```yaml
hooks:
  pre_tool_call:
    - command: /path/to/my-hook.sh
  subagent_stop:
    - command: /path/to/audit.sh
```

Scripts receive JSON events from stdin (tool_name/args etc.), return JSON decisions from stdout (can block tool calls, inject context).

**Key design**:
- Register closures on `PluginManager._hooks`, zero changes to `invoke_hook()` call sites
- `subprocess.run(shell=False)` + `shlex.split`—no shell injection
- First use asks user consent per `(event, command)` pair, stored in allowlist JSON
- Bypass via `--accept-hooks` / `HERMES_ACCEPT_HOOKS=1` / `hooks_auto_accept`
- `hermes hooks list/test/revoke/doctor` CLI subcommands
- Claude Code compatible response format (can reuse Claude Code ecosystem hook scripts)
- New `subagent_stop` event (triggered when `delegate_task` child agent exits)

### Plugin Slash Commands Cross-Platform Native (v2026.4.18+)

Plugin slash commands registered via `register_command()` now display natively on each gateway platform:

- Discord native slash command selector
- Telegram BotCommand menu
- Slack `/hermes` subcommand mapping

No need to write separate plugin APIs for each platform. `register_command()` adds optional `args_hint` parameter, plugins can declare argument structure, Discord automatically generates argument selectors.

#### Decision-Type Command Hooks

`command:<name>` gateway hooks upgraded to **decision-type**, collecting return values via `HookRegistry.emit_collect()`:

```python
def my_command_hook(event_type, context):
    if context["command"] == "deploy" and not user_has_permission(context["user"]):
        return {"decision": "deny", "message": "Permission denied"}
```

Decision types: `deny` / `handled` / `rewrite` / `allow`, intercepting before core processing. Backward compatible—fire-and-forget telemetry hooks still use `emit()`.

### Dashboard Plugin System

Plugins can add custom tabs to the Web Dashboard:

```
~/.hermes/plugins/<name>/dashboard/
  manifest.json     # name, label, icon, tab config, entry point
  dist/index.js     # Pre-built JS bundle (IIFE, uses SDK globals)
  plugin_api.py     # Optional FastAPI routes, mounted at /api/plugins/<name>/
```

- `GET /api/dashboard/plugins` — Returns list of discovered plugin manifests
- `GET /api/dashboard/plugins/rescan` — Force rescan
- `GET /dashboard-plugins/<name>/<path>` — Serve static assets (with path traversal protection)
- Supports optional backend API route auto-mounting

Also adds **Dashboard theme system**, supporting real-time switching.

## Relationships with Other Systems

- [[tool-registry-architecture]] — Plugins register tools via registry.register()
- [[mcp-and-plugins]] — MCP is another tool discovery mechanism, complementary to plugin system
- [[messaging-gateway-architecture]] — Gateway Hooks trigger in gateway lifecycle
- [[model-tools-dispatch]] — pre/post_tool_call hooks called in handle_function_call
