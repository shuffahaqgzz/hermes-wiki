---
title: MCP Integration and Plugin System
created: 2026-04-07
updated: 2026-04-07
type: concept
tags: [architecture, mcp, plugins, extensibility]
sources: [hermes-agent source code analysis 2026-04-07]
---

# MCP Integration and Plugin System

## Design Principles

Hermes achieves extensibility through **MCP (Model Context Protocol)** and the **Plugin System**, allowing connection to external tools and custom behaviors.

## MCP Integration

```python
# tools/mcp_tool.py (~2176 lines)

class MCPServerTask:
    """MCP server task"""
    
    def __init__(self, config: dict):
        self.servers = {}
        self.tools = {}
    
    async def connect_server(self, name: str, config: dict):
        """Connect to MCP server"""
        transport = config.get("transport", "stdio")
        
        if transport == "stdio":
            process = await asyncio.create_subprocess_exec(
                *config["command"],
                stdin=asyncio.subprocess.PIPE,
                stdout=asyncio.subprocess.PIPE,
            )
            self.servers[name] = {
                "process": process,
                "transport": transport,
            }
        elif transport == "http":
            self.servers[name] = {
                "url": config["url"],
                "transport": transport,
            }
        
        # Get server tools
        tools = await self._list_tools(name)
        for tool in tools:
            self.tools[f"{name}:{tool['name']}"] = tool
    
    async def call_tool(self, tool_name: str, args: dict) -> dict:
        """Call MCP tool"""
        server_name, tool_name = tool_name.split(":", 1)
        server = self.servers[server_name]
        
        if server["transport"] == "stdio":
            return await self._call_stdio_tool(server, tool_name, args)
        elif server["transport"] == "http":
            return await self._call_http_tool(server, tool_name, args)
```

### MCP OAuth Support

```python
# tools/mcp_oauth.py

async def authenticate_mcp_server(server_config: dict) -> dict:
    """MCP server OAuth authentication"""
    auth_type = server_config.get("auth", {}).get("type")
    
    if auth_type == "oauth":
        # Implement OAuth flow
        auth_url = server_config["auth"]["url"]
        client_id = server_config["auth"]["client_id"]
        # ...
        return {"access_token": token, "expires_at": expires}
    
    elif auth_type == "api_key":
        return {"api_key": server_config["auth"]["api_key"]}
    
    return {}
```

## Plugin System

```python
# hermes_cli/plugins.py

class Plugin:
    """Plugin base class"""
    
    name: str = ""
    version: str = "1.0.0"
    description: str = ""
    
    def on_load(self):
        """Called when plugin loads"""
        pass
    
    def on_unload(self):
        """Called when plugin unloads"""
        pass

# Hook system
_HOOKS = {
    "on_session_start": [],
    "pre_llm_call": [],
    "post_llm_call": [],
    "on_tool_call": [],
    "on_session_end": [],
}

def register_hook(hook_name: str, callback: callable):
    """Register hook callback"""
    if hook_name in _HOOKS:
        _HOOKS[hook_name].append(callback)

def invoke_hook(hook_name: str, **kwargs) -> list:
    """Invoke hook"""
    results = []
    for callback in _HOOKS.get(hook_name, []):
        try:
            result = callback(**kwargs)
            results.append(result)
        except Exception as e:
            logger.warning(f"Hook {hook_name} failed: {e}")
    return results
```

### Memory Plugin

```python
# plugins/memory/__init__.py

class MemoryPlugin(Plugin):
    """Memory plugin (Honcho integration)"""
    
    name = "honcho-memory"
    
    def on_session_start(self, session_id: str, **kwargs):
        """Warm cache when session starts"""
        self._warm_cache(session_id)
    
    def pre_llm_call(self, user_message: str, **kwargs):
        """Inject context before LLM call"""
        context = self._fetch_context(user_message)
        return {"context": context}
    
    def on_session_end(self, messages: list, **kwargs):
        """Persist when session ends"""
        self._persist_session(messages)
```

## Plugin CLI

```bash
# Plugin management
hermes plugins list           # List installed plugins
hermes plugins install <name> # Install plugin
hermes plugins remove <name>  # Remove plugin
hermes plugins update <name>  # Update plugin
```

## Configuration

```yaml
# ~/.hermes/config.yaml
mcp_servers:
  filesystem:
      command: ["npx", "-y", "@modelcontextprotocol/server-filesystem", "/root/work"]
    github:
      command: ["npx", "-y", "@modelcontextprotocol/server-github"]
      env:
        GITHUB_PERSONAL_ACCESS_TOKEN: "${GITHUB_TOKEN}"

plugins:
  enabled:
    - honcho-memory
    - custom-plugin
```

## Excellence Analysis

### Comparison with Other Agent Frameworks

| Feature | Hermes | Cursor | Claude Code |
|------|--------|--------|-------------|
| MCP support | ✅ Complete | ✅ | ✅ |
| MCP OAuth | ✅ | ❌ | ✅ |
| Plugin system | ✅ Hook system | ❌ | ❌ |
| Custom tools | ✅ Registry | ❌ | ❌ |
| Plugin CLI | ✅ | N/A | N/A |

## Related Pages

- [[tool-registry-architecture]] — Plugins register tools via registry.register()
- [[hook-system-architecture]] — Plugin hook system complements gateway event hooks
- [[model-tools-dispatch]] — MCP tools integrated into orchestration layer via discover mechanism

## Related Files

- `tools/mcp_tool.py` — MCP server tasks
- `tools/mcp_oauth.py` — MCP OAuth
- `hermes_cli/plugins.py` — Plugin system
- `plugins/` — Plugin directory
