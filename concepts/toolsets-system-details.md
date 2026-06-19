---
title: Toolsets Implementation Details
created: 2026-04-07
updated: 2026-06-13
type: concept
tags: [toolset, tool, tool-registry, architecture, implementation]
sources: [hermes-agent source code analysis 2026-04-07]
confidence: high

---

Part of [[toolsets-system]].

# Toolsets Implementation Details

This page covers the implementation details of the Toolsets System: how toolsets are defined, how they are resolved, how plugins extend them, and how tools are registered and configured.

## Toolset Definitions

Toolsets are defined in `toolsets.py` as a dictionary mapping names to tool collections. Each entry specifies a list of direct tools and optionally references other toolsets via `includes`.

```python
TOOLSETS = {
    # Basic toolset
    "web": {
        "description": "Web research and content extraction tools",
        "tools": ["web_search", "web_extract"],
        "includes": []  # Does not include other toolsets
    },
    
    # Composite toolset
    "debugging": {
        "description": "Debugging and troubleshooting toolkit",
        "tools": ["terminal", "process"],
        "includes": ["web", "file"]  # Combines other toolsets
    },
    
    # Platform-specific toolset
    "hermes-telegram": {
        "description": "Telegram bot toolset",
        "tools": _HERMES_CORE_TOOLS,  # Uses core tool list
        "includes": []
    },
    
    "hermes-acp": {
        "description": "Editor integration (VS Code, Zed, JetBrains)",
        "tools": [...],  # Coding-specific, no messaging/audio/clarify
        "includes": []
    },
    
    "hermes-api-server": {
        "description": "OpenAI-compatible API server",
        "tools": [...],  # Full toolset, no interactive UI tools
        "includes": []
    },
    
    # Note: "all" is not an entry in TOOLSETS
    # It is handled as a special case in resolve_toolset()
    # if name in {"all", "*"}: ...
}
```

## Recursive Resolution

Toolsets that reference other toolsets via `includes` are resolved recursively. The resolver handles cycle detection and the special `"all"` / `"*"` alias.

```python
def resolve_toolset(name: str, visited: Set[str] = None) -> List[str]:
    """Recursively resolve toolsets, handling composite dependencies"""
    
    # Special alias: all or *
    if name in {"all", "*"}:
        all_tools = set()
        for toolset_name in get_toolset_names():
            resolved = resolve_toolset(toolset_name, visited.copy())
            all_tools.update(resolved)
        return list(all_tools)
    
    # Cycle detection
    if name in visited:
        return []  # Silent return
    
    visited.add(name)
    toolset = TOOLSETS.get(name)
    
    # Collect direct tools
    tools = set(toolset.get("tools", []))
    
    # Recursively resolve included toolsets
    for included_name in toolset.get("includes", []):
        included_tools = resolve_toolset(included_name, visited)
        tools.update(included_tools)
    
    return list(tools)
```

## Plugin Extensions

Toolsets support dynamic plugin registration. Plugins can register new tools and optionally assign them to new or existing toolsets.

```python
def _get_plugin_toolset_names() -> Set[str]:
    """Return toolset names registered by plugins"""
    from tools.registry import registry
    return {
        entry.toolset
        for entry in registry._tools.values()
        if entry.toolset not in TOOLSETS
    }
```

## Tool Registry

Each tool is registered centrally in the tool registry. Tool files auto-register on import.

```python
# tools/registry.py
class ToolRegistry:
    def register(self, name, toolset, schema, handler, ...):
        """Register a tool to the central registry (requires toolset parameter)"""
    
    def get_schema(self, name):
        """Get the schema definition for a tool"""
    
    def get_all_tool_names(self):
        """Get all registered tool names"""
```

Each tool file auto-registers on import:

```python
# tools/terminal_tool.py
from tools.registry import registry

registry.register(
    name="terminal",
    toolset="terminal",
    schema=TERMINAL_SCHEMA,
    handler=terminal_handler,
    ...
)
```

## Tool Enable/Disable

Tools can be disabled per-platform via configuration:

```yaml
# ~/.hermes/config.yaml
tools:
  disabled:
    telegram: ["image_generate"]
    discord: ["text_to_speech"]
```

This is managed via the `hermes tools` command or directly in the config file.

## File Dependency Chain

```
tools/registry.py  (no dependencies — imported by all tool files)
       ↑
tools/*.py  (each calls registry.register() on import)
       ↑
model_tools.py  (imports tools/registry + triggers tool discovery)
       ↑
run_agent.py, cli.py, batch_runner.py, environments/
```

## See Also

- [[toolsets-system]] — Overview of the Toolsets System
- [[tool-registry-architecture]] — Central tool registry design
- [[model-tools-dispatch]] — Tool orchestration layer
- [[mcp-and-plugins]] — Plugins that extend toolsets
