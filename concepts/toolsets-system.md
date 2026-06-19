---
title: Toolsets System
created: 2026-04-07
updated: 2026-06-13
type: concept
tags: [toolset, tool, tool-registry, architecture]
sources: [hermes-agent source code analysis 2026-04-07]
confidence: high

---

# Toolsets System

## Overview

Toolsets is the **tool grouping system** for Hermes Agent, allowing tools to be combined into meaningful collections and enabling different toolsets for different scenarios/platforms.

## Core Design

Toolsets are defined in `toolsets.py` as a dictionary mapping names to tool collections. Each entry specifies a set of direct tools and optionally includes other toolsets, which are resolved recursively at startup.

```python
# toolsets.py
_HERMES_CORE_TOOLS = [
    # Web
    "web_search", "web_extract",
    # Terminal + process management
    "terminal", "process",
    # File manipulation
    "read_file", "write_file", "patch", "search_files",
    # Vision + image generation
    "vision_analyze", "image_generate",
    # Skills
    "skills_list", "skill_view", "skill_manage",
    # Browser automation
    "browser_navigate", "browser_snapshot", "browser_click",
    "browser_type", "browser_scroll", "browser_back",
    "browser_press", "browser_get_images",
    "browser_vision", "browser_console",
    # Text-to-speech
    "text_to_speech",
    # Planning & memory
    "todo", "memory",
    # Session history search
    "session_search",
    # Clarifying questions
    "clarify",
    # Code execution + delegation
    "execute_code", "delegate_task",
    # Cronjob management
    "cronjob",
    # Cross-platform messaging
    "send_message",
    # Home Assistant
    "ha_list_entities", "ha_get_state", "ha_list_services", "ha_call_service",
]
```

## Platform Toolsets

| Toolset | Platform | Features |
|---------|----------|----------|
| `hermes-cli` | Terminal CLI | Full toolset |
| `hermes-telegram` | Telegram | Full toolset |
| `hermes-discord` | Discord | Full toolset |
| `hermes-whatsapp` | WhatsApp | Full toolset |
| `hermes-slack` | Slack | Full toolset |
| `hermes-signal` | Signal | Full toolset |
| `hermes-homeassistant` | Home Assistant | Smart home control |
| `hermes-email` | Email (IMAP/SMTP) | Email interaction |
| `hermes-sms` | SMS (Twilio) | SMS, character limit |
| `hermes-mattermost` | Mattermost | Self-hosted team messaging |
| `hermes-matrix` | Matrix | Decentralized encrypted messaging |
| `hermes-dingtalk` | DingTalk | Enterprise messaging |
| `hermes-feishu` | Feishu/Lark | Enterprise messaging |
| `hermes-wecom` | WeCom | Enterprise WeChat messaging |
| `hermes-webhook` | Webhook | Receive external events |
| `hermes-acp` | Editor integration | Coding-specific |
| `hermes-api-server` | HTTP API | Access via HTTP |

## Related Pages

- [[tool-registry-architecture]] — Central tool registry (Registry organizes tools by toolset)
- [[model-tools-dispatch]] — Tool orchestration layer filters tool definitions by toolset
- [[mcp-and-plugins]] — Plugins dynamically register to extend toolsets

## Related Files

- `toolsets.py` — Toolset definitions and resolution
- `tools/registry.py` — Central tool registry
- `model_tools.py` — Tool orchestration, `_discover_tools()`, `handle_function_call()`
- `hermes_cli/tools_config.py` — Tool enable/disable configuration

## See Also

- [[toolsets-system-details]] — Toolset definitions, resolution, registry, and enable/disable
