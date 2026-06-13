---
title: Model Tools Orchestration and Dispatch Architecture
created: 2026-04-08
updated: 2026-04-08
type: concept
tags: [architecture, module, component, tool, toolset]
sources: [model_tools.py, tools/registry.py, toolsets.py]
---

# Model Tools — Orchestration and Dispatch Architecture

## Overview

Model Tools is located in `model_tools.py` (22KB/577 lines), serving as a **lightweight orchestration layer** above Tool Registry. It handles tool discovery triggering, toolset filtering, async bridging, and function call dispatching.

Core principle: **model_tools.py no longer maintains its own data structures—all data comes from Tool Registry.**

## Architecture Principles

### File Dependency Chain

```
tools/registry.py  (zero external dependencies — imported by all tool files)
       ↑
tools/*.py  (each file calls registry.register() at module level)
       ↑
model_tools.py  (imports registry + triggers _discover_tools())
       ↑
run_agent.py, cli.py, batch_runner.py, environments/
```

### Public API (Backward Compatible)

```python
# These API signatures are preserved from the original 2400-line version, used directly by downstream code
get_tool_definitions(enabled, disabled, quiet) → list
handle_function_call(name, args, task_id, user_task) → str
TOOL_TO_TOOLSET_MAP: dict          # Used by batch_runner.py
TOOLSET_REQUIREMENTS: dict         # Used by cli.py, doctor.py
get_all_tool_names() → list
get_available_toolsets() → dict
check_tool_availability(quiet) → tuple
```

## Core Components

### 1. Async Bridging (_run_async)

This is model_tools.py's most critical infrastructure—**the single source of truth for sync-to-async conversion**:

```python
def _run_async(coro):
    """
    Three execution paths:
    
    1. Existing running event loop (gateway/RL env)
       → Launch independent thread + asyncio.run() to avoid conflicts
    
    2. Worker thread (delegate_task's ThreadPoolExecutor)
       → Use thread-level persistent loop (_get_worker_loop)
       → Avoid sharing loop with main thread while preventing GC from closing loop
    
    3. Main thread (CLI regular path)
       → Use global persistent loop (_get_tool_loop)
       → Cached httpx/AsyncOpenAI clients remain bound to active loop
    """
```

**Why not use asyncio.run()**: `asyncio.run()` creates a loop, runs the coroutine, then **closes** the loop. But cached httpx/AsyncOpenAI clients remain bound to the closed loop, triggering `RuntimeError: Event loop is closed` during GC.

### 2. Tool Discovery (_discover_tools)

```python
def _discover_tools():
    """Import all tool modules, triggering their registry.register() calls"""
    _modules = [
        "tools.web_tools",
        "tools.terminal_tool",
        "tools.file_tools",
        "tools.browser_tool",
        "tools.code_execution_tool",
        "tools.delegate_tool",
        # ... 20 tool modules
    ]
    for mod_name in _modules:
        try:
            importlib.import_module(mod_name)
        except Exception:
            pass  # Optional tool import failures don't affect other tools

# Note: MCP tool discovery is not in _discover_tools() module list,
# but handled separately outside _discover_tools() (around lines 173-177):
#   from tools.mcp_tool import discover_mcp_tools
#   discover_mcp_tools()
```

**Three-tier discovery mechanism**:
1. **Static import**: `_discover_tools()` imports predefined module list
2. **MCP discovery**: Dynamically discover tools from external MCP servers
3. **Plugin discovery**: Discover tools from user/project/pip plugins

### 3. Tool Definition Retrieval (get_tool_definitions)

```python
def get_tool_definitions(enabled_toolsets, disabled_toolsets, quiet_mode):
    """
    1. Determine tool names to include based on toolset filtering
    2. Request schemas from registry (only returns tools passing check_fn)
    3. Dynamically adjust execute_code schema (only list available sandbox tools)
    4. Dynamically adjust browser_navigate description (remove references when web tools unavailable)
    5. Record _last_resolved_tool_names for downstream use
    """
```

**Key design—dynamic schema adjustment**:

```python
# Problem: execute_code schema lists all possible sandbox tools
# But if web_search API key is not configured, model sees "web_search available"
# and tries to call non-existent tool → hallucination

# Solution: Rebuild schema based on actually available tools
if "execute_code" in available_tool_names:
    sandbox_enabled = SANDBOX_ALLOWED_TOOLS & available_tool_names
    dynamic_schema = build_execute_code_schema(sandbox_enabled)
```

Same pattern applied to browser_navigate:

```python
# When web_search/web_extract unavailable, remove
# "prefer web_search or web_extract" reference from browser_navigate description
if not {"web_search", "web_extract"} & available_tool_names:
    desc = desc.replace("For simple information retrieval, prefer web_search...", "")
```

### 4. Argument Type Coercion (coerce_tool_args)

```python
def coerce_tool_args(tool_name, args):
    """
    LLMs often return:
    - Numbers as strings: "42" instead of 42
    - Booleans as strings: "true" instead of true
    
    Compare against JSON Schema and safely convert types
    """
    # Supports: integer, number, boolean, union types [integer, string]
    # Safe: Preserve original value if conversion fails
```

### 5. Function Call Dispatch (handle_function_call)

```python
def handle_function_call(function_name, function_args, task_id, ...):
    """
    1. Argument type coercion (coerce_tool_args)
    2. Notify read-loop tracker (reset read_file consecutive counter)
    3. Intercept Agent-level tools (todo, memory, session_search, delegate_task)
    4. Trigger pre_tool_call plugin hook
    5. Dispatch to registry.dispatch()
    6. Trigger post_tool_call plugin hook
    """
```

**Agent-level tool interception**:

```python
_AGENT_LOOP_TOOLS = {"todo", "memory", "session_search", "delegate_task"}

if function_name in _AGENT_LOOP_TOOLS:
    return json.dumps({"error": f"{function_name} must be handled by the agent loop"})
```

These tools require Agent-level state (TodoStore, MemoryStore, etc.) and are handled directly in `run_agent.py`.

### 6. Backward Compatibility Mapping

```python
_LEGACY_TOOLSET_MAP = {
    "web_tools": ["web_search", "web_extract"],
    "terminal_tools": ["terminal"],
    "browser_tools": ["browser_navigate", "browser_snapshot", ...],
    "rl_tools": ["rl_list_environments", "rl_select_environment", ...],
    # ...
}
```

Old toolset names (like `"web_tools"`) automatically map to new tool name lists.

## Design Excellence

### From 2400 Lines to 577 Lines

| Metric | Before Refactor | After Refactor |
|---|---|---|
| Lines of Code | 2400+ | 577 |
| Data Structures | Parallel maintenance of multiple dicts | All delegated to Registry |
| Availability Checks | Scattered in model_tools.py | Centralized in Registry |
| Async Bridging | Duplicated in multiple places | Single _run_async() |
| Testing Difficulty | Hard to mock | Registry is replaceable |

### Superiority of Dynamic Schema Adjustment

Traditional static schemas cause the model to see references to unavailable tools. Model Tools ensures through **runtime dynamic adjustment**:
- execute_code only lists currently available sandbox tools
- browser_navigate only suggests preferring web tools when they are available
- All cross-tool references are based on actual availability state

## Relationship with Other Systems

- [[tool-registry-architecture]] — All data comes from Registry
- [[toolsets-system]] — Toolset resolution and validation via toolsets.py
- [[large-tool-result-handling]] — execute_code schema dynamic adjustment
- [[mcp-and-plugins]] — MCP and plugin tools integrated via discover mechanism
