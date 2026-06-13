---
title: Browser Tool Architecture
created: 2026-04-08
updated: 2026-04-08
type: concept
tags: [tool, toolset, architecture, component, browser]
sources: [tools/browser_tool.py, tools/browser_providers/]
---

# Browser Tool — Browser Automation Architecture

## Overview

Browser Tool is located in `tools/browser_tool.py` (84KB/2202 lines), providing **multi-backend browser automation** capabilities. Supports 4 runtime modes, all modes expose identical tool interface to Agent (navigate/click/type/scroll/vision etc.).

Core principle: **Text-based page representation based on accessibility tree (ariaSnapshot)**, enabling LLM Agent to operate web pages without vision capabilities.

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

**Key design**: If `cloud_provider` is set to `local`, completely disables cloud fallback, forcing use of local Chromium.

## Core Components

### 1. Unified Provider Interface

```python
class CloudBrowserProvider:
    """Abstract base class for all cloud browser providers"""
    def is_configured() -> bool
    def create_session(task_id) -> Dict  # returns {session_name, cdp_url, features}
    def close_session(session_id) -> None
    def provider_name() -> str

# Concrete implementations
class BrowserbaseProvider(CloudBrowserProvider)
class BrowserUseProvider(CloudBrowserProvider)
class FirecrawlProvider(CloudBrowserProvider)
```

**Advantage**: Adding new backend only requires implementing 4 methods, tool logic remains unchanged.

### 2. Session Management (Thread-safe)

```python
_active_sessions: Dict[str, Dict[str, str]] = {}  # task_id → session_info
_session_last_activity: Dict[str, float] = {}     # task_id → timestamp
_cleanup_lock = threading.Lock()
```

**Design details**:
- Each task_id has independent session, supports parallel browser operations by sub-agents
- Double-checked locking pattern: network calls executed outside lock, avoiding blocking other threads while holding lock
- Race condition protection: re-check `_active_sessions` after network call completes, preventing duplicate creation

### 3. Command Execution Architecture

```python
def _run_browser_command(task_id, command, args, timeout):
    # 1. Find agent-browser CLI
    # 2. Get session info (create/reuse)
    # 3. Build command: --cdp <websocket> (cloud) or --session <name> (local)
    # 4. Use temp file (not pipe) to capture stdout/stderr
    # 5. Parse JSON output
```

**Key decision — temp file instead of pipe**:

`agent-browser` starts background daemon process, daemon inherits file descriptors. If using `capture_output=True` (pipe), daemon keeps pipe fd open, causing `communicate()` to wait forever for EOF and timeout.

Solution: use `os.open()` to create temp file, close fd immediately after execution, daemon no longer blocks reading.

### 4. Concurrency Safety — Independent Socket Directories

```python
task_socket_dir = os.path.join(
    tempfile.gettempdir(),
    f"agent-browser-{session_name}"
)
os.makedirs(task_socket_dir, mode=0o700, exist_ok=True)
browser_env["AGENT_BROWSER_SOCKET_DIR"] = task_socket_dir
```

**Problem**: Parallel sub-agents sharing default socket path, causing "Failed to create socket directory: Permission denied".

**Solution**: Each task_id has independent socket directory, permission 0o700 ensures isolation.

### 5. macOS Unix Socket Path Fix

```python
def _socket_safe_tmpdir():
    """macOS TMPDIR=/var/folders/xx/.../T/ (~51 chars)
    appending agent-browser-hermes_... exceeds 104 byte AF_UNIX limit
    → macOS forces use of /tmp"""
    if sys.platform == "darwin":
        return "/tmp"
    return tempfile.gettempdir()
```

## Security Design

### Three-layer Security Protection

| Layer | Protection | Implementation |
|---|---|---|
| **URL Injection Protection** | Block API Keys embedded in URLs | `_PREFIX_RE` detects sk-ant- etc. prefixes |
| **SSRF Protection** | Block access to private/internal addresses | `_is_safe_url()` detects 10.x/192.168x/localhost |
| **Website Policy** | Blacklist domain blocking | `check_website_access(url)` |
| **Post-redirect Check** | Block redirects to internal addresses | Check final_url after navigation |
| **Key Redaction** | Redact before sending snapshot to auxiliary LLM | `redact_sensitive_text()` |

**Important**: SSRF protection only enabled for cloud backends. Local backends (Camofox/local Chromium) skip this check, because Agent already has full local network access via terminal tool.

### Bot Detection Warning

```python
blocked_patterns = ["access denied", "bot detected", "cloudflare", 
                    "captcha", "just a moment", "checking your browser"]
if any(pattern in title_lower for pattern in blocked_patterns):
    response["bot_detection_warning"] = "..."
```

When navigation returns page title containing bot detection keywords, proactively warns and provides solutions (delay operations/enable stealth mode/switch sites).

## Toolset (10 tools)

| Tool | Function |
|---|---|
| `browser_navigate` | Navigate to URL, auto-return compact snapshot |
| `browser_snapshot` | Get page accessibility tree snapshot |
| `browser_click` | Click ref-identified element (@e1, @e5) |
| `browser_type` | Type text in input field |
| `browser_scroll` | Scroll up/down (repeat 5 times to ensure effective movement) |
| `browser_back` | Browser back |
| `browser_press` | Press key (Enter/Tab/Escape etc.) |
| `browser_console` | Get console output and JS errors |
| `browser_get_images` | Extract page image URLs and alt text |
| `browser_vision` | Screenshot + vision AI analysis |

### Auto-snapshot Optimization

`browser_navigate` **automatically gets compact snapshot** after success, model doesn't need extra `browser_snapshot` call. This reduces one API round-trip.

### Vision Tool

```python
def browser_vision(question, annotate=False):
    # 1. Screenshot (supports --annotate to overlay element labels)
    # 2. Base64 encode
    # 3. Call vision model via call_llm(task="vision")
    # 4. Return analysis result + screenshot path
    # 5. Keep screenshot file for user viewing on failure
```

**Graceful degradation**: If screenshot succeeds but vision analysis fails, keep screenshot file and inform user they can view via `MEDIA:<path>`.

### JavaScript Evaluation

`browser_console(expression="...")` executes JavaScript in page context, equivalent to DevTools Console:

```javascript
// Example: get page title
document.title

// Example: count links
document.querySelectorAll("a").length
```

## Lifecycle Management

### Background Cleanup Thread

```python
BROWSER_SESSION_INACTIVITY_TIMEOUT = 300  # 5 minutes inactive

def _browser_cleanup_thread_worker():
    """Check every 30 seconds, clean sessions inactive for over 5 minutes"""
    while _cleanup_running:
        _cleanup_inactive_browser_sessions()
        time.sleep(30)
```

**Design consideration**: Timeout set to 5 minutes, giving LLM reasoning enough time (especially when sub-agents execute multi-step browser tasks).

### Emergency Cleanup

```python
atexit.register(_emergency_cleanup_all_sessions)  # On process exit
```

**Only use atexit, don't hijack SIGINT/SIGTERM**: Early version installed signal handlers calling `sys.exit()`, but conflicted with prompt_toolkit's async event loop, causing process unable to be killed.

### Auto-recording

```yaml
# config.yaml
browser:
  record_sessions: true
```

Auto-start recording on first navigation, save `.webm` file on session close. Recordings over 72 hours auto-cleaned.

## Design Advantages

### Comparison with Traditional Selenium/Playwright Solutions

| Dimension | Traditional Solution | Hermes Browser Tool |
|---|---|---|
| Page representation | HTML/DOM (hard for LLM to understand) | accessibility tree (structured text) |
| Element location | XPath/CSS selectors | ref ID (@e1, @e5)|
| Multi-backend | Need to rewrite code | Unified interface, auto backend selection |
| Security | No built-in protection | SSRF + injection + policy three-layer protection |
| Concurrency | Need manual management | task_id auto-isolation |
| Cleanup | Easy to leak | Background thread + atexit dual guarantee |
| Vision | Need extra integration | Built-in vision tool |

### Accessibility Tree Advantages

Traditional HTML snapshots contain lots of style and structural noise. Accessibility tree only keeps:
- Interactive elements (buttons, links, input fields)
- Semantic roles (heading, button, link, textbox)
- Visible text content
- Element relationships

This enables LLM to understand page structure and make operation decisions with fewer tokens.

## Configuration and Operations

### Local Mode (Zero Cost)

```bash
# Install agent-browser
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

### CDP Direct Connection Mode

```bash
export BROWSER_CDP_URL="ws://localhost:9222/devtools/browser/xxx"
# or HTTP discovery endpoint
export BROWSER_CDP_URL="http://localhost:9222"
```

### Camofox Anti-detection Mode

```bash
export CAMOFOX_URL="http://camofox-server:8080"
```

After setting, all browser operations route through Camofox REST API.

## Relationships with Other Systems

- [[auxiliary-client-architecture]] — browser_vision calls via call_llm(task="vision")
- [[tool-registry-architecture]] — 10 browser tools registered via registry.register()
- [[web-tools-architecture]] — Documentation recommends simple info retrieval prioritize web_search/web_extract
- [[security-defense-system]] — Browser tool's SSRF and injection protection is part of overall security
