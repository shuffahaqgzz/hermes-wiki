---
title: Browser Backends Comparison
created: 2026-06-13
updated: 2026-06-13
type: comparison
tags: [browser, automation, backends, comparison, tools]
confidence: high
sources: [concepts/browser-tool-architecture.md, concepts/browser-tool-details.md]

---

# Browser Backends Comparison

Compares the four primary browser backends available in [[browser-tool-architecture]] across key operational dimensions. All backends expose the identical [[browser-tool-details]] 10-tool interface to the Agent.

## Comparison Matrix

| Dimension | Local (Chromium) | Cloud (Browserbase) | CDP Direct | Camofox |
|---|---|---|---|---|
| **Setup** | `npm install -g agent-browser && agent-browser install --with-deps` | API key + Project ID in `config.yaml` | `export BROWSER_CDP_URL="ws://localhost:9222/..."` | `export CAMOFOX_URL="http://camofox-server:8080"` |
| **Speed** | Fast — local process, no network latency | Moderate — cloud round-trip per command | Fast — connects to existing browser, no overhead | Moderate — anti-detection layer adds overhead |
| **Stealth** | Low — standard Chromium fingerprint, easy to detect | Moderate — Browserbase handles some fingerprinting | Depends on target browser config | **Highest** — purpose-built anti-detection, randomized fingerprints |
| **Cost** | **Free** — zero cost, runs locally | Pay-per-use | **Free** — uses existing browser instance | Self-hosted (free) or paid managed service |
| **Screenshot Support** | Full — `browser_vision` with `--annotate` overlay | Full — same tool interface, cloud screenshot | Full — screenshot via CDP protocol | Full — screenshot via managed browser |
| **JS Execution** | Full — `browser_console(expression="...")` | Full — same interface | Full — CDP natively supports JS execution | Full — same interface |

## Detailed Notes

### Local Chromium

The default backend. Runs [[browser-tool-details]] agent-browser as a local CLI daemon. Uses temp files (not pipes) to avoid deadlocks with background processes. Supports [[browser-tool-details]] concurrent task isolation via independent socket directories.

- **Strengths**: Zero cost, full control, offline capable, no SSRF restrictions
- **Weaknesses**: Easiest to detect (standard Chromium fingerprint), requires local Chromium installation

### Cloud (Browserbase)

Managed cloud browser via the [[browser-tool-details#Unified Provider Interface|CloudBrowserProvider]] abstraction. Creates sessions that return CDP WebSocket URLs for command execution.

- **Strengths**: No local dependencies, managed infrastructure, fingerprint variation
- **Weaknesses**: Pay-per-use cost, network latency, SSRF protection enabled, requires API credentials

### CDP Direct Connection

Connects to any browser instance exposing a Chrome DevTools Protocol endpoint. Bypasses the agent-browser CLI entirely.

- **Strengths**: Works with any CDP-compatible browser, no extra setup if browser already running
- **Weaknesses**: Depends on external browser availability, no session lifecycle management (background cleanup thread doesn't apply), stealth depends on target browser config

### Camofox Anti-detection

Purpose-built for stealth. Runs a managed browser with anti-fingerprinting measures. Connects via the same CDP-style interface as cloud providers.

- **Strengths**: Best anti-detection capabilities, randomizes fingerprints, designed for sites with bot protection
- **Weaknesses**: Requires Camofox server deployment or paid service, additional latency layer, SSRF protection skipped (local-equivalent trust)

## Backend Selection Guide

```
Need zero cost + full control? → Local Chromium
Need stealth for bot-protected sites? → Camofox
Have a browser already running? → CDP Direct Connection
Need managed cloud infrastructure? → Browserbase
```

The resolution chain in [[browser-tool-architecture#Backend Resolution Chain]] automatically selects the backend based on configuration priority:

1. Explicit `cloud_provider` in `config.yaml`
2. Browser Use (Nous gateway or direct API key)
3. Browserbase (direct credentials)
4. `cloud_provider: local` forces local mode, disabling all cloud fallback

## See Also

- [[browser-tool-architecture]] — Full architecture overview and configuration
- [[browser-tool-details]] — Implementation internals (session management, security, concurrency)
- [[security-defense-system]] — Three-layer security protection details
