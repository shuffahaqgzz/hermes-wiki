---
title: Tool Registry — Deep Dive
created: 2026-04-08
updated: 2026-06-13
type: concept
tags: [tool, toolset, tool-registry, architecture, implementation]
sources: [tools/registry.py, model_tools.py]
confidence: high
---

Part of [[tool-registry-architecture]].

# Tool Registry — Deep Dive

## Built-in Tool Auto-Discovery

Earlier, `model_tools.py` maintained a hardcoded list of tool imports; adding a new tool meant editing two files. Now `tools/registry.py` provides `discover_builtin_tools()`, called by `model_tools.py` at startup:

```python
def discover_builtin_tools(tools_dir=None) -> List[str]:
    """Scan tools/*.py and import all self-registering tool modules"""
    tools_path = Path(tools_dir) or Path(__file__).resolve().parent
    module_names = [
        f"tools.{path.stem}"
        for path in sorted(tools_path.glob("*.py"))
        if path.name not in {"__init__.py", "registry.py", "mcp_tool.py"}
        and _module_registers_tools(path)  # AST check
    ]
    # importlib.import_module() each one, triggering module-level registry.register()
```

**AST-level filtering**: `_module_registers_tools()` uses `ast.parse` to inspect the module and only imports it if a `registry.register(...)` call is detected at the **module top level**. As a result:
- Regular tool files (`tools/terminal_tool.py` etc.) are recognized and loaded
- Helper modules (which do not register tools at the top level) are skipped
- A `registry.register()` call buried inside a helper function is not mistakenly counted

**Simplified flow for adding a new tool**: previously you had to edit 3 places (tool file + `model_tools.py` import + toolsets definition); now only 2 (tool file + toolsets definition), because auto-discovery picks up the new file automatically.

## Core Operations

### 1. Register

Each tool file auto-registers at import time:

```python
# In tools/terminal_tool.py
registry.register(
    name="terminal",
    toolset="terminal",
    schema={"name": "terminal", "description": "...", "parameters": {...}},
    handler=lambda args, **kw: terminal_tool(...),
    check_fn=lambda: True,           # availability check
    requires_env=[],                 # environment variable dependencies
    is_async=False,
)
```

- **Name conflict detection**: if a tool with the same name belongs to a different toolset, a warning is emitted and the tool is overwritten
- **check_fn caching**: only the first check_fn per toolset is recorded, avoiding duplicate checks

### 2. Availability Check (get_definitions)

Returns the OpenAI-format tool schema list, including only tools that pass `check_fn`:

```python
def get_definitions(self, tool_names: Set[str], quiet: bool = False) -> List[dict]:
    # Cache check_fn results — each toolset is checked only once
    check_results: Dict[Callable, bool] = {}
    for name in sorted(tool_names):
        entry = self._tools.get(name)
        if entry.check_fn:
            if entry.check_fn not in check_results:
                check_results[entry.check_fn] = bool(entry.check_fn())
            if not check_results[entry.check_fn]:
                continue  # skip unavailable tools
        result.append({"type": "function", "function": {**entry.schema, "name": entry.name}})
    return result
```

**Strengths**:
- **On-demand filtering**: only tools whose environment dependencies are satisfied are sent to the LLM, preventing the model from calling nonexistent tools
- **Check caching**: a check_fn for the same toolset runs once, not once per tool
- **Quiet mode**: `quiet=True` suppresses debug logs, suitable for bulk queries

### 3. Dispatch Execution

```python
def dispatch(self, name: str, args: dict, **kwargs) -> str:
    entry = self._tools.get(name)
    if not entry:
        return json.dumps({"error": f"Unknown tool: {name}"})
    try:
        if entry.is_async:
            from model_tools import _run_async
            return _run_async(entry.handler(args, **kwargs))
        return entry.handler(args, **kwargs)
    except Exception as e:
        return json.dumps({"error": f"Tool execution failed: {type(e).__name__}: {e}"})
```

**Strengths**:
- **Unified error format**: all exceptions are caught and returned as `{"error": "..."}` JSON, ensuring the LLM can parse them
- **Async bridging**: automatically detects the `is_async` flag and bridges through `_run_async`, hidden from callers
- **Safe failure for unknown tools**: returns JSON error instead of throwing

### 4. Dynamic Deregister

```python
def deregister(self, name: str) -> None:
    entry = self._tools.pop(name, None)
    # If the toolset has no other tools left, clean up the check_fn
    if entry.toolset in self._toolset_checks and not any(
        e.toolset == entry.toolset for e in self._tools.values()
    ):
        self._toolset_checks.pop(entry.toolset, None)
```

**Use case**: MCP dynamic tool discovery — when an MCP server sends `notifications/tools/list_changed`, the old tools must be nuked and re-registered.

### 5. Query Helper Methods

| Method | Purpose |
|--------|---------|
| `get_all_tool_names()` | Return all registered tool names (sorted) |
| `get_schema(name)` | Get raw schema bypassing check_fn, used for token estimation |
| `get_toolset_for_tool(name)` | Look up which toolset a tool belongs to |
| `get_emoji(name)` | Get the emoji corresponding to a tool |
| `get_tool_to_toolset_map()` | Return `{tool_name: toolset_name}` mapping |
| `is_toolset_available(toolset)` | Check whether a toolset's requirements are met |
| `check_toolset_requirements()` | Return availability status of all toolsets |
| `get_available_toolsets()` | Return toolset metadata (tool list, env deps, etc.) |
| `check_tool_availability()` | Return available / unavailable toolset categorization |

## Design Strengths: Comparison with the Old Architecture

| Dimension | Old approach (scattered in model_tools.py) | New approach (Tool Registry) |
|-----------|--------------------------------------------|------------------------------|
| Data structures | Multiple parallel dicts maintained separately | Single registry |
| Circular imports | Easy to break | Zero deps, import-safe |
| Extensibility | Adding a tool requires editing model_tools.py | Just call register() in the tool file |
| Dynamic discovery | Not supported | Supports deregister + re-register |
| Testing | Hard to mock | Singleton can be swapped |
| Availability checks | Scattered logic | Centralized cache |

### Single Responsibility Principle

- **Registry**: only handles registration, querying, and dispatch
- **Tool files**: only implement and register themselves
- **Model tools**: only handles discovery and routing
- **Run agent**: only handles the execution loop

Each module has a clear responsibility and dependencies flow in one direction.

## See Also

- [[tool-registry-architecture]] — Overview and architecture summary
- [[toolsets-system]] — Registry organizes tools by toolset
- [[model-tools-dispatch]] — model_tools.py discovers tools through the Registry
- [[mcp-and-plugins]] — MCP uses deregister/register for dynamic tool discovery
