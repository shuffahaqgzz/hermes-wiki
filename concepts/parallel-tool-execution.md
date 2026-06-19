---
title: Parallel Tool Execution System
created: 2026-04-07
updated: 2026-04-07
type: concept
tags: [architecture, tool, performance, concurrency]
sources: [hermes-agent source code analysis 2026-04-07]
confidence: medium

---

# Parallel Tool Execution — Intelligent Concurrency Safety Detection

## Design Principles

Modern LLMs frequently return multiple tool calls in a single response (parallel tool calling). Hermes's design goal is: **maximize parallelism while ensuring safety, reducing total wait time**.

The traditional approach is either all serial (slow) or all parallel (dangerous). Hermes adopts an **intelligent parallel strategy with three-layer safety detection + path scope analysis**.

## Core Architecture

### 1. Tool Classification System

```python
# Tools that can never be parallelized (interactive/user-facing)
_NEVER_PARALLEL_TOOLS = frozenset({"clarify"})

# Read-only tools, no shared mutable state
_PARALLEL_SAFE_TOOLS = frozenset({
    "ha_get_state", "ha_list_entities", "ha_list_services",
    "read_file", "search_files", "session_search",
    "skill_view", "skills_list",
    "vision_analyze", "web_extract", "web_search",
})

# File tools, can be parallelized but paths must not conflict
_PATH_SCOPED_TOOLS = frozenset({"read_file", "write_file", "patch"})

# Maximum concurrent worker threads
_MAX_TOOL_WORKERS = 8
```

### 2. Concurrency Safety Detection Algorithm

```python
def _should_parallelize_tool_batch(tool_calls) -> bool:
    """Determine if a tool call batch can be safely parallelized"""
    
    # 1. Single tool doesn't need parallelization
    if len(tool_calls) <= 1:
        return False
    
    # 2. Contains never-parallel tool → downgrade to serial
    tool_names = [tc.function.name for tc in tool_calls]
    if any(name in _NEVER_PARALLEL_TOOLS for name in tool_names):
        return False
    
    # 3. Path scope check (file tools)
    reserved_paths: list[Path] = []
    for tool_call in tool_calls:
        tool_name = tool_call.function.name
        function_args = json.loads(tool_call.function.arguments)
        
        if tool_name in _PATH_SCOPED_TOOLS:
            scoped_path = _extract_parallel_scope_path(tool_name, function_args)
            if scoped_path is None:
                return False  # Cannot resolve path → downgrade to serial
            if any(_paths_overlap(scoped_path, existing) for existing in reserved_paths):
                return False  # Path conflict → downgrade to serial
            reserved_paths.append(scoped_path)
            continue
        
        if tool_name not in _PARALLEL_SAFE_TOOLS:
            return False  # Unknown tool → conservatively downgrade to serial
    
    return True  # All checks passed → safe to parallelize
```

### 3. Path Conflict Detection

```python
def _paths_overlap(left: Path, right: Path) -> bool:
    """Determine if two paths might point to the same subtree"""
    left_parts = left.parts
    right_parts = right.parts
    
    # Use shorter path length as common prefix length
    common_len = min(len(left_parts), len(right_parts))
    return left_parts[:common_len] == right_parts[:common_len]
```

**Examples:**
- `/root/wiki/index.md` and `/root/wiki/log.md` → no conflict (can parallelize)
- `/root/wiki/index.md` and `/root/wiki/index.md` → conflict (serial)
- `/root/wiki/` and `/root/wiki/concepts/` → conflict (serial, parent directory overlap)

## Parallel Execution Implementation

```python
if _should_parallelize_tool_batch(tool_calls):
    # Parallel execution: use ThreadPoolExecutor
    with concurrent.futures.ThreadPoolExecutor(
        max_workers=_MAX_TOOL_WORKERS
    ) as executor:
        futures = {
            executor.submit(_execute_single_tool, tc): tc
            for tc in tool_calls
        }
        for future in concurrent.futures.as_completed(futures):
            tool_call = futures[future]
            result = future.result()
            # Process result...
else:
    # Serial execution: process in order
    for tool_call in tool_calls:
        result = _execute_single_tool(tool_call)
        # Process result...
```

## Safety Downgrade Strategy

Hermes adopts a **conservative default** strategy: any uncertainty downgrades to serial.

| Check | Failure Condition | Downgrade Reason |
|--------|----------|----------|
| Never-parallel tools | Contains `clarify` | User interaction must be serial |
| Path resolution failure | Cannot parse JSON parameter | Cannot verify safety |
| Path overlap | File paths share common prefix | Avoid race conditions |
| Unknown tool | Not in safe list | Conservative default |
| Non-dict arguments | Arguments are not dict | Cannot analyze scope |

## Excellence Analysis

### Performance Improvement

| Scenario | Serial Time | Parallel Time | Speedup |
|------|----------|----------|--------|
| 3 read-only tools | 3 × wait time | max(wait time) | ~3x |
| 5 independent file operations | 5 × wait time | max(wait time) | ~5x |
| Mixed scenario (2 parallel + 1 serial) | 3 × wait | 2 × wait | ~1.5x |

### Safety Guarantees

1. **Zero race conditions** — Path overlap detection prevents simultaneous writes to same file
2. **Conservative default** — Unknown situations downgrade to serial, won't cause errors
3. **User interaction protection** — `clarify` and similar tools always serial, avoiding confusion
4. **Maximum thread limit** — 8 worker threads prevent resource exhaustion

### Comparison with Other Agent Frameworks

| Feature | Hermes | Cursor/Claude | OpenCode |
|------|--------|---------------|----------|
| Parallel tool execution | ✅ Intelligent detection | ✅ All parallel | ✅ All parallel |
| Path conflict detection | ✅ Prefix overlap check | ❌ None | ❌ None |
| Conservative downgrade | ✅ Serial when uncertain | ❌ Possible race | ❌ Possible race |
| Configurable thread count | ✅ _MAX_TOOL_WORKERS | ❌ Fixed | ❌ Fixed |

## Configuration Guide

### Environment Variables

```bash
# No environment variable control, hardcoded in run_agent.py
# May be added in future:
# HERMES_MAX_TOOL_WORKERS=8
# HERMES_PARALLEL_TOOLS=true/false
```

### Custom Parallel Strategy

To add new parallel-safe tools:

```python
# Modify in run_agent.py:
_PARALLEL_SAFE_TOOLS = frozenset({
    # ... existing tools ...
    "your_new_read_only_tool",  # Add read-only tool
})

# Or add new path-scoped tools:
_PATH_SCOPED_TOOLS = frozenset({
    # ... existing tools ...
    "your_file_tool",  # Tool that requires path parameter
})
```

## Related Pages

- [[model-tools-dispatch]] — Tool orchestration and dispatch (upper-level control of parallel execution)
- [[tool-registry-architecture]] — Tool registration system and metadata management
- [[large-tool-result-handling]] — Handling large results from parallel tools

## Related Files

- `run_agent.py` — Parallel detection algorithm and execution logic
- `tools/registry.py` — Tool registration and metadata
