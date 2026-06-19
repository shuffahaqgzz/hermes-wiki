---
title: Messaging Gateway — Operations and Deployment
created: 2026-04-07
updated: 2026-06-13
type: concept
tags: [gateway, operations, deployment, systemd, launchd, proxy, service-management]
sources: [gateway/run.py, hermes_cli/gateway.py]
confidence: high

---

# Messaging Gateway — Operations and Deployment

Part of [[messaging-gateway-architecture]].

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

`gateway/run.py:12733` onwards:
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
      + Authorization: Bearer <GATEW...KEY>
      + body: { messages: [...], stream: true }
    ↓ SSE stream arrives
    Stream chunks via GatewayStreamConsumer to platform
    ↓ E2EE encryption (Gateway side)
Send back to user
```

## See Also

- [[messaging-gateway-architecture]] — Gateway overview and core architecture
- [[messaging-gateway-platforms]] — Platform adapter details and plugin system
- [[gateway-session-management]] — Gateway session management architecture
