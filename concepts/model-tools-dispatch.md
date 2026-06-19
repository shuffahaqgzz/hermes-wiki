---
title: Model Tools Orchestration and Dispatch Architecture
created: 2026-04-08
updated: 2026-06-13
type: concept
tags: [architecture, module, component, tool, toolset]
sources: [model_tools.py, tools/registry.py, toolsets.py]
confidence: high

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

Model Tools is built around six core components that together provide the full orchestration pipeline:

| Component | Purpose |
|---|---|
| **Async Bridging** | Single source of truth for sync-to-async conversion across all execution contexts |
| **Tool Discovery** | Three-tier mechanism: static import, MCP discovery, and plugin discovery |
| **Tool Definition Retrieval** | Toolset filtering, schema delivery, and dynamic schema adjustment |
| **Argument Type Coercion** | Safely converts LLM-typed arguments (e.g., `"42"` → `42`) against JSON Schema |
| **Function Call Dispatch** | Orchestrates the full call pipeline: coercion → interception → hooks → registry dispatch |
| **Backward Compatibility Mapping** | Maps legacy toolset names to current tool name lists |

For detailed implementation of each component, see [[model-tools-dispatch-core-components]].

## Design Excellence

The refactoring reduced model_tools.py from 2,400+ lines to 577 lines by delegating all data structures to Registry. The key design wins are:

- **Dynamic schema adjustment**: Tool definitions are rebuilt at runtime to reflect only actually available tools, preventing model hallucination from referencing unavailable capabilities.
- **Centralized async bridging**: A single `_run_async()` handles three distinct execution contexts (gateway event loops, worker threads, CLI main thread).
- **Registry as single source of truth**: No parallel data maintenance; all availability checks and data structures live in Tool Registry.

## Relationship with Other Systems

- [[tool-registry-architecture]] — All data comes from Registry
- [[toolsets-system]] — Toolset resolution and validation via toolsets.py
- [[large-tool-result-handling]] — execute_code schema dynamic adjustment
- [[mcp-and-plugins]] — MCP and plugin tools integrated via discover mechanism
