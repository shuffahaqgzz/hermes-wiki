---
title: Browser Tool Architecture
created: 2026-04-08
updated: 2026-06-13
type: concept
tags: [tool, toolset, architecture, component, browser]
sources: [tools/browser_tool.py, tools/browser_providers/]
confidence: high

---

# Browser Tool — Browser Automation Architecture

## Overview

Browser Tool is located in `tools/browser_tool.py` (84KB/2202 lines), providing **multi-backend browser automation** capabilities. Supports multiple runtime modes; all modes expose an identical tool interface to the Agent (navigate/click/type/scroll/vision etc.).

Core principle: **Text-based page representation based on the accessibility tree (ariaSnapshot)**, enabling the LLM Agent to operate web pages without vision capabilities.

For implementation details, see [[browser-tool-details]].

## Architecture Principles

### Multiple Backends

| Backend | Mode | Dependencies | Cost |
|---|---|---|---|
| **Local Chromium** | Default | `agent-browser` CLI + Chromium | Zero cost |
| **Browser Use** | Cloud | BROWSER_USE_API_KEY or Nous hosted | Pay-per-use |
| **Browserbase** | Cloud | BROWSERBASE_API_KEY + PROJECT_ID | Pay-per-use |
| **Firecrawl** | Cloud | FIRECRAWL_API_KEY | Pay-per-use |
| **Camofox** | Anti-detection | CAMOFOX_URL environment variable | Self-hosted/paid |
| **CDP Override** | Direct connection | BROWSER_CDP_URL | Existing browser instance |

### Backend Resolution Chain

```python
def _get_cloud_provider():
    """Resolution priority:
    1. config.yaml browser.cloud_provider (explicit specification)
    2. Browser Use (managed Nous gateway or direct API key)
    3. Browserbase (direct credentials)
    4. None → local mode
    """
```

**Key design**: If `cloud_provider` is set to `local`, cloud fallback is completely disabled, forcing use of local Chromium.

## Core Components

The tool is built on a **unified provider interface** (`CloudBrowserProvider` abstract base class) with concrete implementations for each cloud backend. Session management is thread-safe with double-checked locking, and command execution uses temp files (not pipes) to avoid deadlocks with background daemon processes. Concurrency is handled via independent socket directories per task_id.

For full implementation details, see [[browser-tool-details#Core Components]].

## Security Design

Three-layer security protection: **URL injection protection** (blocks API keys in URLs), **SSRF protection** (blocks private/internal addresses), and **website policy** (domain blacklisting). A post-redirect check catches redirects to internal addresses, and key redaction strips secrets before sending snapshots to auxiliary LLMs. Bot detection warnings are issued when navigation hits captcha/challenge pages.

SSRF protection is only enabled for cloud backends — local backends skip it because the Agent already has full local network access via the terminal tool.

For full details, see [[browser-tool-details#Security Design]].

## Toolset (10 tools)

| Tool | Function |
|---|---|
| `browser_navigate` | Navigate to URL, auto-return compact snapshot |
| `browser_snapshot` | Get page accessibility tree snapshot |
| `browser_click` | Click ref-identified element (@e1, @e5) |
| `browser_type` | Type text in input field |
| `browser_scroll` | Scroll up/down |
| `browser_back` | Browser back |
| `browser_press` | Press key (Enter/Tab/Escape etc.) |
| `browser_console` | Get console output and JS errors |
| `browser_get_images` | Extract page image URLs and alt text |
| `browser_vision` | Screenshot + vision AI analysis |

`browser_navigate` automatically returns a compact snapshot after success, saving an API round-trip. The vision tool supports annotated screenshots and graceful degradation on vision model failure.

For tool implementation details, see [[browser-tool-details#Toolset]].

## Configuration and Operations

### Local Mode (Zero Cost)

```bash
npm install -g agent-browser
agent-browser install --with-deps  # Download Chromium + system libraries
```

### Cloud Mode

```yaml
# config.yaml
browser:
  cloud_provider: browser-use  # or browserbase, firecrawl, local
  allow_private_urls: false    # SSRF protection (default enabled)
  command_timeout: 30          # Command timeout (seconds)
  record_sessions: false       # Auto-recording
```

### CDP Direct Connection

```bash
export BROWSER_CDP_URL="ws://localhost:9222/devtools/browser/xxx"
# or HTTP discovery
export BROWSER_CDP_URL="http://localhost:9222"
```

### Camofox Anti-detection

```bash
export CAMOFOX_URL="http://camofox-server:8080"
```

## Relationships with Other Systems

- [[auxiliary-client-architecture]] — browser_vision calls via call_llm(task="vision")
- [[tool-registry-architecture]] — 10 browser tools registered via registry.register()
- [[web-tools-architecture]] — Documentation recommends simple info retrieval prioritize web_search/web_extract
- [[security-defense-system]] — Browser tool's SSRF and injection protection is part of overall security
