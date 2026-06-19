---
title: Tool Registry Architecture
created: 2026-04-08
updated: 2026-06-13
type: concept
tags: [tool, toolset, tool-registry, architecture, component]
sources: [tools/registry.py, model_tools.py]
confidence: high
---

# Tool Registry — Architecture

## Overview

The Tool Registry is the **central backbone** of the Hermes Agent tool system, located at `tools/registry.py` (275 lines / 10KB). It implements a **declarative tool registration + centralized dispatch** design pattern, replacing the parallel data structures previously scattered across `model_tools.py`.

Every tool file (`tools/*.py`) is auto-registered via `registry.register()` at module import time; `model_tools.py` only queries the registry and triggers the discovery flow.

## Architecture

### Import Chain (Circular-Import Safe)

```
tools/registry.py  (zero external deps — imported by all tool files)
       ↑
tools/*.py  (each file calls registry.register() at module level)
       ↑
model_tools.py  (imports registry + triggers _discover_tools())
       ↑
run_agent.py, cli.py, batch_runner.py
```

This design **completely avoids circular imports**: the registry imports no tool files, tool files only import the registry, and model_tools is the only module that imports both the registry and all tools.

### Core Data Structures

```python
class ToolEntry:
    """Metadata for a single tool"""
    __slots__ = (
        "name", "toolset", "schema", "handler", "check_fn",
        "requires_env", "is_async", "description", "emoji",
    )

class ToolRegistry:
    """Singleton registry collecting schemas + handlers for all tools"""
    def __init__(self):
        self._tools: Dict[str, ToolEntry] = {}         # tool name → metadata
        self._toolset_checks: Dict[str, Callable] = {}  # toolset → check function
```

**Design highlight**: `__slots__` reduces memory overhead (each ToolEntry saves ~40% memory), which is significant when 100+ tools are registered.

### Built-in Tool Auto-Discovery (2026-04-14)

`tools/registry.py` provides `discover_builtin_tools()`, called by `model_tools.py` at startup. It scans `tools/*.py` using **AST-level filtering**: `_module_registers_tools()` inspects each module and only imports it if a `registry.register(...)` call is detected at the **module top level**.

**Exemption list**: `__init__.py`, `registry.py` itself, and `mcp_tool.py` (MCP tools are loaded dynamically on demand).

## Core Operations

The registry provides five core operations — see [[tool-registry-deep-dive]] for full implementation details:

| Operation | Description |
|-----------|-------------|
| **Register** | Auto-registration at import time with name conflict detection |
| **get_definitions** | Returns OpenAI-format schemas, filtered by `check_fn` availability |
| **Dispatch** | Unified handler execution with async bridging and error formatting |
| **Deregister** | Removes tools for dynamic MCP re-discovery |
| **Query helpers** | 9 helper methods for tool/toolset metadata lookup |

## Design Strengths

The registry replaced scattered parallel dicts in `model_tools.py` with a single source of truth. Key benefits: zero circular imports, centralized availability checks, dynamic register/deregister support, and easy testing via singleton swap. Each module follows single responsibility — see [[tool-registry-deep-dive]] for the full comparison.

## Configuration & Operations

- **Adding a new tool**: implement in `tools/your_tool.py`, call `registry.register(...)`, add toolset to `hermes_cli/toolsets.py`. No need to edit `model_tools.py` import lists.
- **Listing tools**: `registry.get_all_tool_names()`, `registry.get_tool_to_toolset_map()`
- **Checking availability**: `registry.check_toolset_requirements()`

## See Also

- [[tool-registry-deep-dive]] — Detailed operations, code, and design comparison
- [[toolsets-system]] — Registry organizes tools by toolset
- [[model-tools-dispatch]] — model_tools.py discovers tools through the Registry
- [[mcp-and-plugins]] — MCP uses deregister/register for dynamic tool discovery
- [[large-tool-result-handling]] — Dispatch results go through unified error formatting
- [[fuzzy-matching-engine]] — 8-layer fuzzy matching engine used by patch tools
- [[code-execution-sandbox]] — execute_code sandbox tool
