---
title: Browser Tool — Implementation Details
created: 2026-04-08
updated: 2026-06-13
type: concept
tags: [tool, toolset, architecture, component, browser, implementation]
sources: [tools/browser_tool.py, tools/browser_providers/]
confidence: high

---

Part of [[browser-tool-architecture]].

# Browser Tool — Implementation Details

Deep-dive into the internal components, security mechanisms, tool implementations, lifecycle management, and design rationale of the Browser Tool.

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

**Advantage**: Adding a new backend only requires implementing 4 methods; tool logic remains unchanged.

### 2. Session Management (Thread-safe)

```python
_active_sessions: Dict[str, Dict[str, str]] = {}  # task_id → session_info
_session_last_activity: Dict[str, float] = {}     # task_id → timestamp
_cleanup_lock = threading.Lock()
```

**Design details**:
- Each task_id has an independent session, supporting parallel browser operations by sub-agents
- Double-checked locking pattern: network calls executed outside the lock, avoiding blocking other threads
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

**Key decision — temp file instead of pipe**: `agent-browser` starts a background daemon process that inherits file descriptors. Using `capture_output=True` (pipe) causes the daemon to keep the pipe fd open, making `communicate()` wait forever for EOF and timeout. The solution is to use `os.open()` to create a temp file and close the fd immediately after execution.

### 4. Concurrency Safety

Each task_id gets an independent socket directory with permission `0o700`, solving the "Permission denied" error when parallel sub-agents share the default socket path.

### 5. macOS Unix Socket Path Fix

On macOS, `TMPDIR` paths (~51 chars) plus the socket name exceed the 104-byte `AF_UNIX` limit. The fix forces `/tmp` on Darwin:

## Security Design

### Three-layer Security Protection

| Layer | Protection | Implementation |
|---|---|---|
| **URL Injection Protection** | Block API Keys embedded in URLs | `_PREFIX_RE` detects sk-ant- etc. prefixes |
| **SSRF Protection** | Block access to private/internal addresses | `_is_safe_url()` detects 10.x/192.168x/localhost |
| **Website Policy** | Blacklist domain blocking | `check_website_access(url)` |
| **Post-redirect Check** | Block redirects to internal addresses | Check final_url after navigation |
| **Key Redaction** | Redact before sending snapshot to auxiliary LLM | `redact_sensitive_text()` |

**Important**: SSRF protection is only enabled for cloud backends. Local backends (Camofox/local Chromium) skip this check, because the Agent already has full local network access via the terminal tool.

### Bot Detection Warning

```python
blocked_patterns = ["access denied", "bot detected", "cloudflare",
                    "captcha", "just a moment", "checking your browser"]
if any(pattern in title_lower for pattern in blocked_patterns):
    response["bot_detection_warning"] = "..."
```

When navigation returns a page title containing bot detection keywords, the tool proactively warns and provides solutions (delay operations / enable stealth mode / switch sites).

## Toolset

### Auto-snapshot Optimization

`browser_navigate` **automatically gets a compact snapshot** after success, so the model doesn't need an extra `browser_snapshot` call. This reduces one API round-trip.

### Vision Tool

```python
def browser_vision(question, annotate=False):
    # 1. Screenshot (supports --annotate to overlay element labels)
    # 2. Base64 encode
    # 3. Call vision model via call_llm(task="vision")
    # 4. Return analysis result + screenshot path
    # 5. Keep screenshot file for user viewing on failure
```

**Graceful degradation**: If screenshot succeeds but vision analysis fails, the screenshot file is kept and the user is informed they can view it via `MEDIA:<path>`.

### JavaScript Evaluation

`browser_console(expression="...")` executes JavaScript in page context, equivalent to the DevTools Console:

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

**Only use atexit, don't hijack SIGINT/SIGTERM**: Early versions installed signal handlers calling `sys.exit()`, but this conflicted with prompt_toolkit's async event loop, causing the process to be unable to be killed.

### Auto-recording

```yaml
# config.yaml
browser:
  record_sessions: true
```

Auto-starts recording on first navigation, saves `.webm` file on session close. Recordings over 72 hours are auto-cleaned.

## Design Advantages

### Comparison with Traditional Selenium/Playwright Solutions

| Dimension | Traditional Solution | Hermes Browser Tool |
|---|---|---|
| Page representation | HTML/DOM (hard for LLM to understand) | accessibility tree (structured text) |
| Element location | XPath/CSS selectors | ref ID (@e1, @e5) |
| Multi-backend | Need to rewrite code | Unified interface, auto backend selection |
| Security | No built-in protection | SSRF + injection + policy three-layer protection |
| Concurrency | Need manual management | task_id auto-isolation |
| Cleanup | Easy to leak | Background thread + atexit dual guarantee |
| Vision | Need extra integration | Built-in vision tool |

### Accessibility Tree Advantages

Traditional HTML snapshots contain lots of style and structural noise. The accessibility tree only keeps:
- Interactive elements (buttons, links, input fields)
- Semantic roles (heading, button, link, textbox)
- Visible text content
- Element relationships

This enables the LLM to understand page structure and make operation decisions with fewer tokens.

## See Also

- [[browser-tool-architecture]] — Overview, configuration, and architecture principles
- [[auxiliary-client-architecture]] — How browser_vision integrates with the auxiliary LLM
- [[tool-registry-architecture]] — How browser tools are registered in the tool system
- [[security-defense-system]] — Broader security context for SSRF and injection protection
