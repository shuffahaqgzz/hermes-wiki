---
title: Messaging Gateway — Platform Adapters
created: 2026-04-07
updated: 2026-06-19
type: concept
tags: [gateway, platforms, adapter, plugin, telegram, discord, whatsapp, signal, matrix, irc, raft]
sources: [gateway/platforms/, gateway/platform_registry.py, plugins/platforms/irc/, plugins/platforms/raft/]
confidence: high

---

# Messaging Gateway — Platform Adapters

Part of [[messaging-gateway-architecture]].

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
| **Raft** (plugin) | Wake-channel bridge | External agent via `raft agent bridge`, content-free wake hints, loopback HTTP endpoint, auto-spawn bridge child process (v2026.6.19+) |

## Platform Adapter Base Class

```python
# gateway/platforms/base.py
class BasePlatformAdapter(ABC):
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

### Raft
- Wake-channel bridge pattern: adapter starts loopback HTTP endpoint, spawns `raft agent bridge` child process
- Content-free wake hints only — no message bodies, channel names, or sender identities
- Agent reads/sends via Raft CLI (`raft message check`, `raft message send`)
- Auto-enables when `RAFT_PROFILE` env var is set
- Per-session shared token for localhost auth between bridge and endpoint

### Comparison with Other Agent Frameworks

| Feature | Hermes | OpenClaw | Claude |
|------|--------|----------|--------|
| Platform count | 14+ | 14+ | 1 |
| Unified gateway | Single process | Supported | N/A |
| Session sharing | Cross-platform | Supported | N/A |
| Voice transcription | Telegram/Discord | Supported | N/A |
| Group support | Multi-platform | Supported | N/A |
| Service management | systemd/launchd | Supported | N/A |

## See Also

- [[messaging-gateway-architecture]] — Gateway overview and core architecture
- [[messaging-gateway-operations]] — Gateway service management, proxy mode, and deployment
- [[gateway-session-management]] — Gateway session management architecture
