---
title: Gateway Hooks
created: 2026-04-08
updated: 2026-06-13
type: concept
tags: [architecture, hooks, gateway, events]
sources: [gateway/hooks.py]
confidence: high

---

Part of [[hook-system-architecture]].

# Gateway Hooks

Gateway Hooks is a **lightweight event system** (227 lines) that triggers handlers at key points in the gateway lifecycle.

## HookRegistry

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

## Event Emission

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

## Built-in Hook: boot-md

```python
# gateway/builtin_hooks/boot_md.py
# Runs ~/.hermes/BOOT.md at gateway startup
# Allows users to inject custom initialization instructions at gateway startup
```

## Hook Directory Structure

```
~/.hermes/hooks/
  notify-on-start/
    HOOK.yaml          # name: notify-on-start
                       # events: [agent:start]
    handler.py         # async def handle(event_type, context):
                       #     ...
```

## See Also

- [[hook-system-architecture]] — Overview and architecture principles
- [[hook-system-plugins]] — Plugin System core components
- [[messaging-gateway-architecture]] — Gateway lifecycle where hooks trigger
