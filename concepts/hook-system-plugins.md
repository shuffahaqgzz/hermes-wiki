---
title: Plugin System
created: 2026-04-08
updated: 2026-06-13
type: concept
tags: [architecture, plugins, extensibility, tools, hooks]
sources: [hermes_cli/plugins.py, model_tools.py, run_agent.py, agent/shell_hooks.py, hermes_cli/hooks.py]
confidence: high

---

Part of [[hook-system-architecture]].

# Plugin System

The Plugin System (2038 lines) supports plugins registering **tools, hook callbacks, CLI subcommands**, and injecting messages into conversations. See [[hook-system-architecture]] for the three-tier plugin source model.

## PluginContext — Plugin API Surface

```python
class PluginContext:
    """Facade provided to plugins, allows registering tools, hooks, CLI commands"""
    def register_tool(name, toolset, schema, handler, ...): ...
    def inject_message(content, role="user"): ...
    def register_cli_command(name, help, setup_fn, handler_fn): ...
    def register_hook(hook_name, callback): ...
```

## PluginManager

```python
class PluginManager:
    def discover_and_load(self):
        # 1. Scan user plugins (~/.hermes/plugins/)
        # 2. Scan project plugins (./.hermes/plugins/, optional)
        # 3. Scan pip entry-points
        # 4. Load each plugin's register(ctx)
        # 5. Skip plugins disabled in config
```

## Plugin Structure

```
~/.hermes/plugins/my-plugin/
  plugin.yaml          # name, version, description, requires_env, provides_tools, provides_hooks
  __init__.py          # def register(ctx): ctx.register_tool(...); ctx.register_hook(...)
```

## Lifecycle Hooks

```python
VALID_HOOKS = {
    "pre_tool_call",              # Before tool call
    "post_tool_call",             # After tool call
    "transform_terminal_output",  # Transform terminal output
    "transform_tool_result",      # Transform tool result
    "transform_llm_output",       # Transform LLM output before user sees it
    "pre_llm_call",               # Before LLM call
    "post_llm_call",              # After LLM call
    "pre_api_request",            # Before API request
    "post_api_request",           # After API request
    "api_request_error",          # On API request error
    "on_session_start",           # Session start
    "on_session_end",             # Session end
    "on_session_finalize",        # Session finalize
    "on_session_reset",           # Session reset
    "subagent_start",             # Subagent starts
    "subagent_stop",              # Subagent stops
    "pre_gateway_dispatch",       # Gateway pre-dispatch (can skip/rewrite)
    "pre_approval_request",       # Before approval request
    "post_approval_response",     # After approval response
}
```

## Hook Invocation

```python
def invoke_hook(self, hook_name, **kwargs):
    # 1. Each callback has independent try/except (errors don't propagate)
    # 2. Collect non-None return values
    # 3. For pre_llm_call, can return context to inject into user message
    # Important: context injected into user message, not system prompt
    # → Keeps system prompt unchanged → cache hit
    # → Injected content is temporary, not persisted to session DB
```

## Hook Call Sites

`model_tools.py` invokes plugin hooks in `handle_function_call()`:

```python
def handle_function_call(function_name, function_args, ...):
    invoke_hook("pre_tool_call", tool_name=..., args=...)
    result = registry.dispatch(function_name, function_args, ...)
    invoke_hook("post_tool_call", tool_name=..., args=..., result=...)
    return result
```

## pre_tool_call Blocking Tool Execution (2026-04-13)

`pre_tool_call` hooks can now **block tool execution**. Plugins return:

```python
def my_pre_tool_call(tool_name, args):
    if tool_name == "terminal" and "rm -rf" in args.get("command", ""):
        return {"action": "block", "message": "Destructive commands disabled by policy"}
```

The framework collects return values in `get_pre_tool_call_block_message()` (`hermes_cli/plugins.py:1852`), and the **first** `{"action": "block", "message": ...}` takes effect:
- Tool execution is skipped (doesn't enter `registry.dispatch`)
- `message` returned to model as tool result; all side effects skipped

**Both execution paths covered**: `handle_function_call()` (`model_tools.py:13`) and `run_agent.py _invoke_tool` (sequential and parallel). To avoid double triggering, pass `skip_pre_tool_call_hook=True` when `run_agent.py` already checked.

**Typical use cases**: Security policy, quota/rate limiting, whitelist mode, approval flow.

## register_command() — Plugin Slash Commands (v0.10.0, 2026-04-16)

```python
def register(ctx):
    ctx.register_command(name="deploy", description="Deploy the current project", handler=my_deploy_handler)
```

- Name normalization + conflict detection with built-in commands
- Registered commands appear in Telegram bot menu and CLI autocomplete
- `/plugins` shows the number of commands registered by each plugin

## dispatch_tool() — Plugin Dispatch Tool

Plugin slash command handlers can dispatch tool calls through the registry, automatically injecting parent agent context:

```python
async def my_handler(ctx, args):
    result = ctx.dispatch_tool("delegate_task", {"task": "refactor auth module", "instructions": "..."})
```

- CLI mode: Lazily resolve parent agent from `_cli_ref`
- Gateway mode: No `_cli_ref`, tool gracefully degrades
- Use cases: Plugin commands like `/deliver` and `/fanout` spawn child agents via `delegate_task`

## Shell Hooks (v2026.4.18+)

Implementation: `agent/shell_hooks.py` (831 lines) + `hermes_cli/hooks.py` (385 lines). Users can declare shell scripts as hooks in `config.yaml`:

```yaml
hooks:
  pre_tool_call:
    - command: /path/to/my-hook.sh
  subagent_stop:
    - command: /path/to/audit.sh
```

Scripts receive JSON events from stdin, return JSON decisions from stdout (can block tool calls, inject context).

**Key design**:
- Register closures on `PluginManager._hooks`, zero changes to `invoke_hook()` call sites
- `subprocess.run(shell=False)` + `shlex.split`—no shell injection
- First use asks user consent per `(event, command)` pair, stored in allowlist JSON
- Bypass via `--accept-hooks` / `HERMES_ACCEPT_HOOKS=1` / `hooks_auto_accept`
- `hermes hooks list/test/revoke/doctor` CLI subcommands
- Claude Code compatible response format (can reuse Claude Code ecosystem hook scripts)
- New `subagent_stop` event (triggered when `delegate_task` child agent exits)

## Plugin Slash Commands Cross-Platform Native (v2026.4.18+)

Plugin slash commands registered via `register_command()` now display natively on each gateway platform (Discord, Telegram, Slack). No need to write separate plugin APIs for each platform.

### Decision-Type Command Hooks

`command:<name>` gateway hooks upgraded to **decision-type**, collecting return values via `HookRegistry.emit_collect()`:

```python
def my_command_hook(event_type, context):
    if context["command"] == "deploy" and not user_has_permission(context["user"]):
        return {"decision": "deny", "message": "Permission denied"}
```

Decision types: `deny` / `handled` / `rewrite` / `allow`, intercepting before core processing. Backward compatible—fire-and-forget telemetry hooks still use `emit()`.

## Dashboard Plugin System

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
- Supports optional backend API route auto-mounting and Dashboard theme system

## See Also

- [[hook-system-architecture]] — Overview and architecture principles
- [[hook-system-gateway-hooks]] — Gateway Hooks event system
- [[tool-registry-architecture]] — Plugins register tools via registry.register()
- [[mcp-and-plugins]] — MCP is another tool discovery mechanism
- [[model-tools-dispatch]] — pre/post_tool_call hooks called in handle_function_call
