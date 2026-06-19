---
title: Messaging Gateway Architecture
created: 2026-04-07
updated: 2026-06-19
type: concept
tags: [gateway, architecture, module, telegram, discord, messaging, qq, proxy]
sources: [gateway/run.py, gateway/platforms/, hermes_cli/config.py]
confidence: high

---

# Messaging Gateway Architecture

## Overview
Gateway is Hermes Agent's **unified messaging gateway**, supporting 18+ messaging platforms, managing all platform connections and message dispatch from a single process. Supports **profile multiplexing** — serving multiple profiles from one gateway process (opt-in via `gateway.multiplex_profiles`).

It is split into three wiki pages:

- **[[messaging-gateway-platforms]]** — Platform support, adapter base class, plugin system, and platform-specific features
- **[[messaging-gateway-operations]]** — Service management (systemd/launchd), auto-restart, and proxy mode (thin relay)
- **[[gateway-multiplex]]** — Profile multiplexing: serve multiple profiles from one gateway process
- This page — Core architecture, message flow, sessions, slash commands, and media handling

## Architecture

```
gateway/
├── run.py              # Main loop, slash commands, message dispatch
├── session.py          # SessionStore — conversation persistence
├── delivery.py         # Message delivery
├── config.py           # Gateway configuration
├── hooks.py            # Hook system
├── pairing.py          # DM pairing
├── status.py           # Status management
├── mirror.py           # Cross-platform mirroring
├── sticker_cache.py    # Sticker cache
├── stream_consumer.py  # Stream consumer
├── channel_directory.py # Channel directory
└── platforms/          # Platform adapters
    ├── telegram.py
    ├── telegram_network.py
    ├── discord.py
    ├── slack.py
    ├── whatsapp.py
    ├── signal.py
    ├── email.py
    ├── sms.py
    ├── matrix.py
    ├── mattermost.py
    ├── dingtalk.py
    ├── feishu.py
    ├── wecom.py
    ├── weixin.py
    ├── bluebubbles.py
    ├── homeassistant.py
    ├── webhook.py
    ├── api_server.py
    └── base.py
```

## Message Processing Flow

```
User sends message
  ↓
Platform adapter receives
  ↓
Create MessageEvent
  ↓
GatewayRunner.process_event(event)
  ↓
Parse slash commands (if any)
  ↓
Find or create Session
  ↓
Call AIAgent
  ↓
Get response
  ↓
Send reply via platform adapter
```

## Session Management

```python
# gateway/session.py
class SessionStore:
    """Conversation persistence store"""
    
    def get_or_create_session(self, chat_id, platform):
        """Get or create session"""
    
    def save_session(self, session_id, messages):
        """Save session"""
    
    def get_session(self, session_id):
        """Get session"""
```

## Slash Commands

Slash command system shared with CLI:

| Command | Description |
|------|------|
| `/new` | New conversation |
| `/reset` | Reset conversation |
| `/model [provider:model]` | Switch model |
| `/personality [name]` | Set personality |
| `/retry` | Retry last response |
| `/undo` | Undo last response |
| `/compress` | Compress context |
| `/usage` | Check token usage |
| `/insights [days]` | Usage insights |
| `/skills` | Browse skills |
| `/stop` | Interrupt current work |
| `/status` | Platform status |
| `/sethome` | Set home platform |

## DM Pairing

Control who can talk to the bot via the `GATEWAY_ALLOWED_USERS` environment variable:

```bash
# Allowed Telegram user IDs
GATEWAY_ALLOWED_USERS=telegram:123456789,discord:987654321
```

When unauthorized users send messages, the bot does not respond (silent ignore).

## Media Handling

```
User sends image/file
  ↓
Platform adapter downloads
  ↓
Save to temporary directory
  ↓
Pass to Agent (vision_analyze or file processing)
  ↓
Agent response contains MEDIA: path
  ↓
Extract local file
  ↓
Send via platform native method
```

## Related Pages

- [[messaging-gateway-platforms]] — Platform adapters, plugin system, platform-specific features
- [[messaging-gateway-operations]] — Gateway service management, proxy mode, deployment
- [[gateway-multiplex]] — Profile multiplexing for multi-profile single-process deployment
- [[gateway-session-management]] — Gateway session management architecture
- [[cron-scheduling]] — Cron scheduler driven by gateway
- [[hook-system-architecture]] — Gateway event hook system

## Related Files

- `gateway/run.py` — Main loop and message dispatch
- `gateway/session.py` — SessionStore
- `gateway/platforms/base.py` — Platform base class
- `gateway/delivery.py` — Message delivery
- `gateway/config.py` — Gateway configuration
- `gateway/platforms/` — Platform adapter directory
- `hermes_cli/gateway.py` — Gateway CLI commands
