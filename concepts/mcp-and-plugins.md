---
title: MCP Integration and Plugin System
created: 2026-04-07
updated: 2026-06-13
type: concept
tags: [architecture, mcp, plugins, extensibility]
sources: [hermes-agent source code analysis 2026-04-07]
confidence: high

---

# MCP Integration and Plugin System

## Design Principles

Hermes achieves extensibility through **MCP (Model Context Protocol)** and the **Plugin System**, allowing connection to external tools and custom behaviors.

## Overview

### MCP Integration

Hermes connects to external tool servers using the Model Context Protocol. MCP servers can be connected via **stdio** (subprocess) or **HTTP** transport. Each server exposes a set of tools that are registered into the agent's tool registry using a `server:tool` naming convention. See [[mcp-and-plugins-implementation#mcp-integration]] for implementation details.

Hermes also supports **OAuth** and **API key** authentication for MCP servers, enabling secure connections to remote tool providers. See [[mcp-and-plugins-implementation#mcp-oauth-support]] for details.

### Plugin System

Plugins extend Hermes through a hook-based architecture. Plugins implement lifecycle methods (`on_load`, `on_unload`) and register callbacks for hooks such as `on_session_start`, `pre_llm_call`, `post_llm_call`, `on_tool_call`, and `on_session_end`. See [[mcp-and-plugins-implementation#plugin-system]] for the full implementation.

The built-in **Honcho Memory Plugin** demonstrates plugin capabilities: it warms a cache on session start, injects context before LLM calls, and persists session data on session end.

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
- [[mcp-and-plugins-implementation]] — Detailed MCP and Plugin implementation

## Related Files

- `tools/mcp_tool.py` — MCP server tasks
- `tools/mcp_oauth.py` — MCP OAuth
- `hermes_cli/plugins.py` — Plugin system
- `plugins/` — Plugin directory
