---
title: Memory Orchestration and Plugin Architecture
created: 2026-04-07
updated: 2026-06-13
type: concept
tags: [memory, architecture, memory-provider, plugin, orchestration, lifecycle]
sources: [agent/memory_manager.py, agent/memory_provider.py, agent/builtin_memory_provider.py, plugins/memory/__init__.py]
confidence: high
---

# Memory Orchestration and Plugin Architecture

Part of [[memory-system-architecture]].

## Overview

The **Orchestration Layer** (MemoryManager) and **Plugin Layer** (MemoryProvider ABC) together manage provider registration, tool routing, lifecycle hooks, and the plugin discovery mechanism. The design enforces a "built-in + at most one external provider" constraint.

## Orchestration Layer: MemoryManager

File path: `agent/memory_manager.py` (367 lines)

### Core Constraints

```python
class MemoryManager:
    def __init__(self):
        self._providers: List[MemoryProvider] = []
        self._tool_to_provider: Dict[str, MemoryProvider] = {}  # Tool name → provider routing
        self._has_external: bool = False  # At most one external provider
```

**"Built-in + at most one external" rule**: `add_provider()` will reject a second non-builtin provider and print a warning.

### Orchestration Methods

| Method | Behavior |
|------|------|
| `build_system_prompt()` | Collect all providers' `system_prompt_block()` and concatenate |
| `prefetch_all(query)` | Merge all providers' `prefetch()` results |
| `queue_prefetch_all(query)` | Notify all providers to background-prefetch next turn's context |
| `sync_all(user, assistant)` | Sync completed turn to all providers |
| `get_all_tool_schemas()` | Merge all provider tool schemas (deduplicate by name) |
| `handle_tool_call(name, args)` | Route to correct provider via `_tool_to_provider` |
| `has_tool(name)` | Check if any provider handles this tool |

### Lifecycle Hooks

All hooks are **broadcast to all providers**; each provider's failure is isolated (try/except, not propagated):

| Hook | Trigger Timing | Purpose |
|------|---------|------|
| `on_turn_start(turn_number, message)` | Before each turn starts | Turn counting, scope management |
| `on_session_end(messages)` | Session end | Extract persistent facts, flush queue |
| `on_pre_compress(messages)` | Before context compression | Rescue information about to be compressed away |
| `on_memory_write(action, target, content)` | After built-in memory tool write | **Only notifies external providers** (skips builtin), mirror write |
| `on_delegation(task, result)` | After sub-agent completes | Parent Agent observes delegation result |

### Memory Context Fence

```python
def build_memory_context_block(raw_context: str) -> str:
    # Wrap with <memory-context> tags to prevent model from treating recalled content as user input
    return f"<memory-context>\n{sanitized}\n</memory-context>"
```

## Plugin Layer: MemoryProvider ABC

File path: `agent/memory_provider.py` (232 lines)

### Abstract Interface

```python
class MemoryProvider(ABC):
    # Must implement
    @abstractmethod
    def name(self) -> str: ...              # "builtin", "honcho", "mem0"
    @abstractmethod
    def is_available(self) -> bool: ...     # Quick check without network calls
    @abstractmethod
    def initialize(self, session_id, **kwargs): ...  # Session initialization
    @abstractmethod
    def get_tool_schemas(self) -> List[Dict]: ...    # Tools exposed to the LLM

    # Optional overrides (default no-op)
    def system_prompt_block(self) -> str: ...     # Static text injected into system prompt
    def prefetch(self, query) -> str: ...         # Quick recall before each turn
    def queue_prefetch(self, query): ...          # Background prefetch
    def sync_turn(self, user, assistant): ...     # Persist completed turn
    def handle_tool_call(self, name, args) -> str: ...  # Handle tool call
    def shutdown(self): ...                       # Clean up resources
    def on_turn_start(self, turn_number, message): ...
    def on_session_end(self, messages): ...
    def on_pre_compress(self, messages) -> str: ...
    def on_memory_write(self, action, target, content): ...
    def on_delegation(self, task, result): ...
    def on_session_switch(self, new_session_id, parent_session_id, reset, **kw): ...  # v2026.4.23+
```

### `on_session_switch` — Mid-session Session ID Switch Notification (v2026.4.23+)

Previously, providers only received `session_id` once during initialization. But `session_id` can be **reassigned** in scenarios like `/resume`, `/branch`, `/reset`, `/new`, context compression — providers wouldn't know, and subsequent writes would end up in the wrong session record.

`agent/memory_manager.py:on_session_switch()` now calls all providers' `on_session_switch(new_session_id, parent_session_id, reset, **kwargs)` when session_id changes, allowing providers to refresh their cached per-session state. Providers don't need to tear down and rebuild, just update internal handles. Errors are swallowed (log debug, don't block main flow).

### initialize() kwargs

**Always provided**: `hermes_home` (HERMES_HOME path), `platform` ("cli"/"telegram"/"discord"...)

**Optionally provided**: `agent_context` ("primary"/"subagent"/"cron"/"flush"), `agent_identity` (profile name), `agent_workspace` (shared workspace name), `parent_session_id` (parent session of sub-agent), `user_id` (platform user ID)

### 8 Available Plugins

| Plugin      | Path                                         |
| ----------- | -------------------------------------------- |
| honcho      | `plugins/memory/honcho/` — Honcho AI dialectical user modeling |
| mem0        | `plugins/memory/mem0/`                       |
| hindsight   | `plugins/memory/hindsight/`                  |
| holographic | `plugins/memory/holographic/`                |
| openviking  | `plugins/memory/openviking/`                 |
| retaindb    | `plugins/memory/retaindb/`                   |
| supermemory | `plugins/memory/supermemory/`                |
| byterover   | `plugins/memory/byterover/`                  |

Plugin discovery mechanism: Scans the `plugins/memory/` directory, finds subdirectories containing `__init__.py`, and calls `is_available()` for a quick check.

## See Also

- [[memory-system-architecture]] — Full architecture overview
- [[memory-store-layer]] — MemoryStore storage layer
- [[memory-agent-integration-and-lifecycle]] — Agent integration chain
- [[skills-and-memory-interaction]] — Skills and memory interaction decision tree
