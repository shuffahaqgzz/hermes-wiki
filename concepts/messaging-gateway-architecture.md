---
title: Messaging Gateway Architecture
created: 2026-04-07
updated: 2026-04-29
type: concept
tags: [gateway, architecture, module, telegram, discord, messaging, qq, proxy]
sources: [gateway/run.py, gateway/platforms/, hermes_cli/config.py]
---

# Messaging Gateway Architecture

## Overview

Gateway is Hermes Agent's **unified messaging gateway**, supporting 14+ messaging platforms, managing all platform connections and message dispatch from a single process.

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

## Platform Support

| Platform | Type | Features |
|------|------|------|
| Telegram | Bot API | Groups/DMs, voice transcription, stickers, proxy support, link preview control |
| Discord | Bot API | Servers/DMs, voice channels, Slash Commands, role-based access control, channel_prompts |
| Slack | Bot API | Workspace integration, Thread support |
| WhatsApp | Bridge (Node.js) | Groups/DMs, allowlist |
| Signal | Bot API | Encrypted messages, native formatting, reply quoting, reactions (v2026.4.23+) |
| Email | IMAP/SMTP | Email interaction |
| SMS | Twilio | Text messages, character limits |
| Home Assistant | WebSocket | Smart home events |
| Matrix | E2E Encryption | Decentralized messaging |
| Mattermost | Bot API | Self-hosted team messaging |
| DingTalk | Stream | Enterprise messaging, QR scan authentication, require_mention + allowed_users access control |
| Feishu/Lark | Stream | Enterprise messaging |
| WeCom | Stream | Enterprise WeChat messaging |
| BlueBubbles | REST + Webhook | iMessage (macOS), tapback, read receipts |
| WeChat | iLink Bot API | Long-polling for messages, AES-128-ECB media encryption, QR login |
| QQ Bot | Official API v2 | WebSocket inbound (C2C/group/channel/DM) + REST outbound, voice transcription (Tencent ASR), allowlist + DM pairing |
| Webhook | HTTP | External event reception |
| **Tencent Yuanbao** | API | Native text+media delivery, sticker support (v2026.4.23+) |
| **IRC** (plugin) | TLS asyncio | Zero external dependencies, TLS, PING/PONG, nick collision, NickServ, channel addressing (v2026.4.23+, reference implementation) |

## Platform Adapter Plugin System (v2026.4.23+)

`gateway/platform_registry.py` introduces a `PlatformRegistry` singleton + `PlatformEntry` dataclass, allowing anyone to integrate new platforms (IRC, Viber, Line, etc.) as **pure plugins** without modifying gateway core code.

```python
# Plugin registration entry point
def register(ctx):
    ctx.register_platform(
        name="irc",
        label="IRC",
        adapter_factory=create_irc_adapter,
        check_fn=check_irc_available,
        validate_config=validate_irc_config,
        required_env=["IRC_NICK", "IRC_PASS"],
        install_hint="pip install ...",
    )
```

### Key Modifications

| Module | Modification |
|------|------|
| `Platform` enum | `_missing_()` accepts unknown strings, creates cached pseudo-members (`Platform('irc') is Platform('irc')` always true) |
| `GatewayConfig.from_dict` | Parses plugin platform names from config.yaml, no longer rejects unknown platforms |
| `_create_adapter()` in `gateway/run.py` | Checks registry first, falls through to built-in if/elif chain on miss |
| `get_connected_platforms()` | Delegates unknown platforms to registry |
| `PluginContext.register_platform()` | Mirrors `register_tool()` / `register_hook()` pattern |

### IRC Reference Implementation

`plugins/platforms/irc/` is the first plugin platform:
- Fully async (`asyncio` stdlib, zero external dependencies)
- TLS connection, PING/PONG heartbeat, nick collision rename, NickServ auto-authentication
- Channel messages require `nick: msg` addressing, all DMs are dispatched
- Output Markdown auto-stripped (IRC doesn't support it), message chunking (IRC length limits)
- Interactive `setup` wizard (v2026.4.23+)

### Platform Plugin Full Coverage of 12 Integration Points

`feat: complete plugin platform parity` (2e20f6ae2) + `feat: final platform plugin parity` (e464cde58) make plugin platforms behave identically to built-in platforms:
- webhook delivery, PLATFORM_HINTS, `get_connected_platforms`, cron delivery, dynamic toolset generation, setup wizard, etc.
- Bundled plugin platforms (e.g., IRC) auto-load at startup (`feat(plugins): bundled platform plugins auto-load by default`)

## Platform Adapter Base Class

```python
# gateway/platforms/base.py
class BasePlatform:
    """Platform adapter base class"""
    
    def __init__(self, config: dict, gateway):
        self.config = config
        self.gateway = gateway
        self.platform_name = self.__class__.__name__.lower()
    
    async def start(self):
        """Start platform connection"""
        raise NotImplementedError
    
    async def stop(self):
        """Stop platform connection"""
        raise NotImplementedError
    
    async def send_message(self, chat_id: str, text: str, **kwargs):
        """Send message"""
        raise NotImplementedError
    
    async def handle_message(self, event: MessageEvent):
        """Handle received message"""
        await self.gateway.process_event(event)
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

## Gateway Service Management

### Linux (systemd)

```ini
# ~/.config/systemd/user/hermes-gateway.service
[Unit]
Description=Hermes Agent Gateway
After=network-online.target

[Service]
ExecStart=/path/to/hermes gateway run
Restart=on-failure
RestartSec=10

[Install]
WantedBy=default.target
```

```bash
hermes gateway start    # Start service
hermes gateway stop     # Stop service
hermes gateway status   # Check status
```

Service unit: `hermes-gateway.service` or `hermes-gateway-<profile>.service`

### macOS (launchd)

```xml
<!-- ~/Library/LaunchAgents/com.nousresearch.hermes-gateway.plist -->
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>com.nousresearch.hermes-gateway</string>
    <key>ProgramArguments</key>
    <array>
        <string>/path/to/hermes</string>
        <string>gateway</string>
        <string>run</string>
    </array>
    <key>RunAtLoad</key>
    <true/>
    <key>KeepAlive</key>
    <true/>
</dict>
</plist>
```

```bash
hermes gateway start    # Start launchd service
hermes gateway stop     # Stop
hermes gateway status   # Status
```

Label: `com.nousresearch.hermes-gateway`

## Auto-Restart on Update

`hermes update` command automatically:
1. Discovers all running gateway services
2. Restarts systemd/launchd services
3. Stops manually-run non-service processes

## Platform-Specific Features

### Telegram
- Supports groups and DMs
- Group messages require @mention to trigger
- Voice message transcription
- Sticker support
- Topic/thread support
- **Proxy support** (v0.10.0): `TELEGRAM_PROXY` environment variable or `proxy_url` in `config.yaml`
- **Link preview control** (v0.10.0): `telegram.disable_link_preview` in `config.yaml` to disable message link previews

### Discord
- Supports servers and DMs
- Requires @mention or DM
- Voice channel support
- Opus audio encoding
- Slash commands integration
- **Role-based access control** (v0.10.0): `DISCORD_ALLOWED_ROLES` environment variable, comma-separated Role IDs. OR relationship with `DISCORD_ALLOWED_USERS` — either user ID or role match grants access; if neither is configured, everyone has access
- **channel_prompts** (v0.10.0): Inject different system prompts per channel/topic, also extended to Telegram (groups/forum topics), Slack, Mattermost
- **@everyone and role ping blocking**: `allowed_mentions` blocks bot from triggering mass notifications by default

### DingTalk
- Stream protocol connection
- **QR scan authentication** (v0.10.0): `hermes_cli/dingtalk_auth.py` (292 lines) implements Device Flow — renders QR code in terminal, user scans with DingTalk, automatically obtains AppKey/AppSecret without manually creating an app
- **require_mention + allowed_users access control** (v0.10.0): Aligned with Telegram/Discord
- Supports dingtalk-stream 0.24+ SDK and oapi webhooks

### WeChat
- SILK encoded voice replies (v0.10.0)
- Media attachment extraction and sending
- Native Markdown rendering
- CDN allowlist SSRF protection (security fix)
- macOS SSL certificate fix

### WhatsApp
- Requires WhatsApp Bridge (Node.js)
- Group messages require prefix trigger
- Allowlist control

### Home Assistant
- Smart home event monitoring
- Device control
- Automation triggers

### Gateway Operations Enhancements (v0.10.0)
- **Agent cache LRU + idle TTL eviction**: `_agent_cache` adds upper limit and idle timeout to prevent memory leaks in long-running gateways
- **Temporary agent shutdown**: Temporary agents are automatically shut down after one-off tasks complete
- **WebSocket reconnection wait**: Waits for reconnection to complete before sending, avoiding lost messages

### v2026.4.18+ Enhancements

- **WeCom QR scan authentication**: Setup wizard (`hermes_cli/gateway.py:_setup_wecom`) uses `gateway.platforms.wecom.qr_scan_for_bot_info` to scan QR code for bot credentials, no manual configuration needed
- **Plugin slash commands cross-platform native integration**: Plugin commands registered via `register_command()` are automatically exposed as Discord native slash commands, Telegram BotCommands, Slack `/hermes` subcommands, without reimplementing for each platform
- **Decision-type command hook**: `command:<name>` hooks can return `{"decision": "deny"|"handled"|"rewrite"|"allow"}` to intercept before core processing
- **Slack reaction lifecycle**: `SLACK_REACTIONS` environment variable toggle controls bot reactions (emoji) when sending/receiving messages
- **Feishu @mention context preservation**: Inbound messages preserve @mention context
- **Feishu streaming edit newline fix**: Streaming output no longer prepends extra blank lines
- **Session state maintenance**: `hermes_state.py` adds `maybe_auto_prune_and_vacuum()`, executed idempotently at startup (cross-process via `state_meta` table recording last run time). Prevents sessions and FTS5 index from growing indefinitely (one heavy user reported 384MB/982 sessions impacting performance, prune + VACUUM reduced to 43MB)
- **MEDIA: tag extension**: Supports automatic extraction for PDF, document, and archive file extensions
- **Global tunnel/proxy URL toggle**: `security.allow_private_urls` / `HERMES_ALLOW_PRIVATE_URLS` allows resolving private IP ranges (198.18.0.0/15, 100.64.0.0/10), solving OpenWrt / TUN proxy (Clash/Mihomo/Sing-box) / enterprise VPN / Tailscale scenarios. Cloud metadata endpoints (169.254.169.254 etc.) are always blocked
- **Platform hints**: `PLATFORM_HINTS` overrides system prompts for Matrix, Mattermost, Feishu

### Comparison with Other Agent Frameworks

| Feature | Hermes | OpenClaw | Claude |
|------|--------|----------|--------|
| Platform count | 14+ | 14+ | 1 |
| Unified gateway | Single process | Supported | N/A |
| Session sharing | Cross-platform | Supported | N/A |
| Voice transcription | Telegram/Discord | Supported | N/A |
| Group support | Multi-platform | Supported | N/A |
| Service management | systemd/launchd | Supported | N/A |

## Gateway Proxy Mode (Thin Relay Mode, 2026-04-14)

Normally Gateway and Agent run in the same process: Gateway receives message → directly calls `AIAgent.run_conversation()`. **Proxy mode** separates the two — Gateway only handles platform I/O (encryption, chunking, media), and all Agent work is forwarded to a remote Hermes API server.

### Typical Use Case

```
[Matrix/Discord/...]  ↔  [Gateway (Linux Docker, E2EE keys)]
                                    │ POST /v1/chat/completions (SSE)
                                    ↓
                              [Hermes API server (macOS host)]
                                    │
                                    ↓
                     Local files, memory, skills, unified session store
```

**Problem solved**: Want to use Matrix E2EE, but E2EE requires persistent encryption keys which are more stable running in Docker; while the agent itself wants to run on macOS host to access local files/skills/memory. Previously you had to choose one or the other; proxy mode connects them together.

### Enabling

```yaml
# ~/.hermes/config.yaml — config takes priority
gateway:
  proxy_url: "http://host.docker.internal:8080"
```

Or environment variable (Docker-friendly, no config mount needed):

```bash
GATEWAY_PROXY_URL=http://host.docker.internal:8080
GATEWAY_PROXY_KEY=<matches upstream API_SERVER_KEY>
```

### Implementation Location

`gateway/run.py:7709` onwards:
- `_get_proxy_url()` — checks env var first, then config.yaml
- `_run_agent_via_proxy()` — HTTP + SSE streaming forwarding, parses streaming response
- `_run_agent()` — uses proxy path when proxy_url is detected, otherwise uses local agent
- `GatewayStreamConsumer` works as usual, streaming chunking still happens on the Gateway side

### Key Features

| Mechanism | Description |
|---|---|
| `X-Hermes-Session-Id` header | Carries session id to ensure cross-request session continuity |
| `GATEWAY_PROXY_KEY` | Matches remote `API_SERVER_KEY`, uses Bearer authentication |
| SSE streaming | Response arrives in chunks, Gateway streams to platform |
| Error compatibility | Returned result dict structure is consistent with local agent, session store records normally |
| Platform agnostic | Not just Matrix, any platform adapter can use proxy mode |

### Call Chain

```
User sends message in Matrix
    ↓ E2EE decryption (Gateway side)
gateway.process_event()
    ↓
_run_agent() → proxy_url detected
    ↓
_run_agent_via_proxy():
    POST {proxy_url}/v1/chat/completions
      + X-Hermes-Session-Id: <sid>
      + Authorization: Bearer <GATEWAY_PROXY_KEY>
      + body: { messages: [...], stream: true }
    ↓ SSE stream arrives
    Stream chunks via GatewayStreamConsumer to platform
    ↓ E2EE encryption (Gateway side)
Send back to user
```

## Related Pages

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
