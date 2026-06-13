---
title: Interrupt Propagation and Fault Tolerance
created: 2026-04-07
updated: 2026-04-15
type: concept
tags: [architecture, reliability, fault-tolerance, interrupt]
sources: [run_agent.py, gateway/run.py, agent/error_classifier.py, tools/credential_pool.py]
---

# Interrupt Propagation and Fault Tolerance

## Design Principles

An Agent may execute long-running tasks (multiple tool calls, sub-agent delegation). Users need to be able to:
1. **Interrupt the current operation** — send a new message or press Ctrl+C
2. **Handle failures gracefully** — API errors, network disconnections, credential expiration
3. **Recover automatically** — retry, fallback, credential rotation

Hermes implements a **multi-layer interrupt and fault tolerance mechanism**.

## Interrupt Mechanism

### Interrupt Flag

```python
class AIAgent:
    def __init__(self):
        self._interrupt_requested = False
        self._interrupt_message = None
    
    @property
    def is_interrupted(self) -> bool:
        """Check if an interrupt has been requested"""
        return self._interrupt_requested
    
    def clear_interrupt(self):
        """Clear the interrupt state"""
        self._interrupt_requested = False
        self._interrupt_message = None
```

### Interrupt Propagation to Sub-Agents

```python
# Parent agent can interrupt all sub-agents
def _propagate_interrupt(self):
    with self._active_children_lock:
        for child in self._active_children:
            child._interrupt_requested = True
```

### API Call Interruption

```python
def _interruptible_api_call(self, api_kwargs: dict):
    """Run API call in a background thread so the main loop can detect interrupts"""
    
    result = {"response": None, "error": None}
    request_client_holder = {"client": None}
    
    def _call():
        try:
            if self.api_mode == "codex_responses":
                request_client_holder["client"] = self._create_request_openai_client(...)
                result["response"] = self._run_codex_stream(...)
            elif self.api_mode == "anthropic_messages":
                result["response"] = self._anthropic_messages_create(api_kwargs)
            else:
                request_client_holder["client"] = self._create_request_openai_client(...)
                result["response"] = request_client_holder["client"].chat.completions.create(**api_kwargs)
        except Exception as e:
            result["error"] = e
        finally:
            # Clean up request client
            request_client = request_client_holder.get("client")
            if request_client is not None:
                self._close_request_openai_client(request_client, reason="request_complete")
    
    t = threading.Thread(target=_call, daemon=True)
    t.start()
    
    while t.is_alive():
        t.join(timeout=0.3)  # Check for interrupts every 300ms
        if self._interrupt_requested:
            # Force close in-progress HTTP connections
            try:
                if self.api_mode == "anthropic_messages":
                    self._anthropic_client.close()
                    self._anthropic_client = build_anthropic_client(...)
                else:
                    request_client = request_client_holder.get("client")
                    if request_client is not None:
                        self._close_request_openai_client(request_client, reason="interrupt_abort")
            except Exception:
                pass
            raise InterruptedError("Agent interrupted during API call")
    
    if result["error"] is not None:
        raise result["error"]
    return result["response"]
```

### Main Loop Interrupt Check

```python
while api_call_count < self.max_iterations and self.iteration_budget.remaining > 0:
    # Check for interrupt requests
    if self._interrupt_requested:
        interrupted = True
        if not self.quiet_mode:
            self._safe_print("⚠️ Interrupted by user")
        break
    
    # ... normal processing
```

### Streaming API Call Interruption

```python
def _interruptible_streaming_api_call(self, api_kwargs: dict, ...):
    """Streaming variant with real-time token delivery support"""
    
    for chunk in stream:
        if self._interrupt_requested:
            break  # Stop receiving stream
        
        # ... process chunk
    
    # Cleanup
    if self._interrupt_requested:
        raise InterruptedError("Agent interrupted during streaming")
```

## Fault Tolerance Mechanisms

### Credential Pool Rotation

```python
def _recover_with_credential_pool(self, *, status_code, has_retried_429, ...):
    """Attempt recovery through credential pool rotation"""
    
    pool = self._credential_pool
    if pool is None or status_code is None:
        return False, has_retried_429
    
    if status_code == 402:
        # Billing exhausted — rotate immediately
        next_entry = pool.mark_exhausted_and_rotate(status_code=402, ...)
        if next_entry is not None:
            self._swap_credential(next_entry)
            return True, False
    
    if status_code == 429:
        if not has_retried_429:
            return False, True  # First 429, retry with same credential
        # Second 429, rotate to next credential
        next_entry = pool.mark_exhausted_and_rotate(status_code=429, ...)
        if next_entry is not None:
            self._swap_credential(next_entry)
            return True, False
    
    if status_code == 401:
        # Try refreshing current credential
        refreshed = pool.try_refresh_current()
        if refreshed is not None:
            self._swap_credential(refreshed)
            return True, has_retried_429
        # Refresh failed — rotate to next credential
        next_entry = pool.mark_exhausted_and_rotate(status_code=401, ...)
        if next_entry is not None:
            self._swap_credential(next_entry)
            return True, False
    
    return False, has_retried_429
```

### Fallback Model Chain

```python
# Configuration example
fallback_chain:
  - model: "anthropic/claude-opus-4.6"
    provider: "anthropic"
  - model: "openai/gpt-4o"
    provider: "openrouter"
  - model: "google/gemini-2.5-pro"
    provider: "openrouter"

def _try_activate_fallback(self):
    """Activate the next fallback model"""
    if self._fallback_index >= len(self._fallback_chain):
        return False  # No more fallbacks
    
    fallback = self._fallback_chain[self._fallback_index]
    self._fallback_index += 1
    
    # Switch model/credentials
    self.model = fallback["model"]
    self.provider = fallback["provider"]
    # ... rebuild client
    
    return True
```

### Structured Error Classification (error_classifier.py)

Centralized error classifier introduced on 2026-04-09, replacing scattered string matching in `run_agent.py`. All API errors are classified into 13 `FailoverReason` types, each with a corresponding recovery strategy:

| Error Type | Recovery Strategy |
|---------|---------|
| `auth` | Refresh/rotate credentials |
| `billing` | Immediately switch Provider |
| `rate_limit` | Backoff wait then rotate |
| `context_overflow` | Compress context |
| `payload_too_large` | Compress payload |
| `timeout` | Rebuild client + retry |
| `model_not_found` | Fallback to another model |
| `server_error` / `overloaded` | Retry / backoff |
| `thinking_signature` | Anthropic thinking block signature invalid |
| `long_context_tier` | Downgrade to 200K standard tier |

The classification result is a structured `ClassifiedError` containing recovery hints:

```python
@dataclass
class ClassifiedError:
    reason: FailoverReason
    retryable: bool = True
    should_compress: bool = False
    should_rotate_credential: bool = False
    should_fallback: bool = False
```

The retry loop reads these fields directly for decision-making, no longer re-parsing error messages.

### Connection Health Check

```python
def _cleanup_dead_connections(self) -> bool:
    """Detect and clean up dead TCP connections from provider failures"""
    
    # Check shared connection pool for dead connections
    cleaned = 0
    for conn in self._connection_pool:
        if not conn.is_healthy():
            conn.close()
            cleaned += 1
    
    return cleaned > 0

# Check before each conversation turn
if self.api_mode != "anthropic_messages":
    try:
        if self._cleanup_dead_connections():
            self._emit_status(
                "🔌 Detected stale connections from a previous provider "
                "issue — cleaned up automatically."
            )
    except Exception:
        pass
```

### Credential Auto-Refresh

```python
def _try_refresh_nous_client_credentials(self, *, force: bool = True) -> bool:
    """Refresh Nous Portal credentials"""
    try:
        creds = resolve_nous_runtime_credentials(
            min_key_ttl_seconds=max(60, int(os.getenv("HERMES_NOUS_MIN_KEY_TTL_SECONDS", "1800"))),
            timeout_seconds=float(os.getenv("HERMES_NOUS_TIMEOUT_SECONDS", "15")),
            force_mint=force,
        )
    except Exception:
        return False
    
    api_key = creds.get("api_key")
    base_url = creds.get("base_url")
    if not isinstance(api_key, str) or not api_key.strip():
        return False
    
    self.api_key = api_key.strip()
    self.base_url = base_url.strip().rstrip("/")
    self._client_kwargs["api_key"] = self.api_key
    self._client_kwargs["base_url"] = self.base_url
    
    return self._replace_primary_openai_client(reason="nous_credential_refresh")

def _try_refresh_anthropic_client_credentials(self) -> bool:
    """Refresh Anthropic credentials (OAuth token rotation)"""
    if self.api_mode != "anthropic_messages" or self.provider != "anthropic":
        return False
    
    try:
        new_token = resolve_anthropic_token()
    except Exception:
        return False
    
    if not isinstance(new_token, str) or not new_token.strip():
        return False
    if new_token == self._anthropic_api_key:
        return False  # No change
    
    self._anthropic_client.close()
    self._anthropic_client = build_anthropic_client(new_token, self._anthropic_base_url)
    self._anthropic_api_key = new_token
    
    # Update OAuth flag — token type may have changed
    self._is_anthropic_oauth = _is_oauth_token(new_token)
    return True
```

## Activity Tracking

```python
# Used for gateway timeout handler and "still working" notifications
self._last_activity_ts: float = time.time()
self._last_activity_desc: str = "initializing"
self._current_tool: str | None = None
self._api_call_count: int = 0

def _touch_activity(self, description: str):
    """Update activity timestamp"""
    self._last_activity_ts = time.time()
    self._last_activity_desc = description

def get_status(self) -> dict:
    """Get current status (used for timeout detection)"""
    elapsed = time.time() - self._last_activity_ts
    return {
        "last_activity_ts": self._last_activity_ts,
        "last_activity_desc": self._last_activity_desc,
        "seconds_since_activity": round(elapsed, 1),
        "current_tool": self._current_tool,
        "api_call_count": self._api_call_count,
        "budget_used": self.iteration_budget.used,
        "budget_max": self.iteration_budget.max_total,
    }
```

## Auto-Resume After Gateway Restart (2026-04-14)

When the Gateway process is restarted (SIGTERM, crash, `drain_timeout`) **after** the agent calls a tool but **before** generating the final reply, the session transcript stops at a `role: "tool"` message — the previous approach required users to manually `/retry` (replaying from scratch, losing all progress) or say "continue". Now when the next user message arrives, the Gateway detects that the history tail is a tool result and automatically injects a system note:

```
[System note: Your previous turn was interrupted before you could process the
last tool result(s). The conversation history contains tool outputs you haven't
responded to yet. Please finish processing those results and summarize what was
accomplished, then address the user's new message below.]

<user's new message verbatim>
```

### Implementation (`gateway/run.py:8679-8692`)

```python
# Auto-continue: if the loaded history ends with a tool result,
# the previous agent turn was interrupted mid-work
if agent_history and agent_history[-1].get("role") == "tool":
    message = SYSTEM_NOTE + "\n\n" + message
```

The injection point is inside the `_run_agent()` run_sync closure, **immediately before** `agent.run_conversation()`. The Agent sees the complete history (including unprocessed tool results) plus this system note, then continues running — so it first summarizes the previous work, then handles the user's new message.

### Key Design Decisions

| Design Decision | Explanation |
|---|---|
| **No schema changes** | No new session flags or persistence fields added, purely detects tail message role |
| **Covers all restart scenarios** | Clean shutdown / crash / SIGTERM / drain timeout all covered |
| **Preserves user message** | User's original message still appears after the system note, nothing is lost |
| **Suspended sessions don't trigger** | If the session is in suspended state (abnormal closure), history is discarded, user starts fresh, avoiding mistaken auto-continue of stale content |
| **Shutdown notice wording updated** | Shutdown notification changed from "Use /retry after restart to continue" to "Send any message after restart to resume where it left off" — now this is accurate |

### Comparison with Old Behavior

```text
Old flow (manual /retry):
  User: "deploy v2.3"
  agent: [calls terminal "kubectl apply"] → [tool result: "deployment started"]
  [Gateway crash/restart]
  User: "did it work?"
  → User must manually type /retry to replay conversation → agent re-runs kubectl apply (may duplicate deployment!)

New flow (auto-continue):
  User: "deploy v2.3"
  agent: [calls terminal "kubectl apply"] → [tool result: "deployment started"]
  [Gateway crash/restart]
  User: "did it work?"
  → Gateway detects tail is tool → injects system note → agent sees tool result + user's new message
  → agent: "Deployment has started (kubectl apply succeeded). Regarding your question..."
```

**Key safety point**: The old `/retry` flow would replay side effects (re-run kubectl apply); the new flow only has the agent interpret **already-occurred** tool results without re-executing them.

## Superiority Analysis

### Comparison with Other Agent Frameworks

| Feature | Hermes | Cursor | OpenCode |
|------|--------|--------|----------|
| User interrupt | ✅ Ctrl+C/new message | ✅ | ✅ |
| Sub-agent interrupt propagation | ✅ | N/A | N/A |
| Credential pool rotation | ✅ Multi-key auto-rotation | ❌ | ❌ |
| Fallback model chain | ✅ Auto-switch | ❌ | ❌ |
| Connection health check | ✅ Auto-cleanup | ❌ | ❌ |
| Credential auto-refresh | ✅ OAuth/token | ❌ | ❌ |
| Activity tracking | ✅ Timeout detection | ❌ | ❌ |

## Configuration Guide

### Environment Variables

```bash
# Nous credential refresh
HERMES_NOUS_MIN_KEY_TTL_SECONDS=1800  # Minimum key TTL
HERMES_NOUS_TIMEOUT_SECONDS=15        # Refresh timeout

# Streaming read timeout
HERMES_STREAM_READ_TIMEOUT=60.0       # Stream read timeout (seconds)
HERMES_API_TIMEOUT=1800.0             # API total timeout (seconds)
```

## Related Pages

- [[credential-pool-and-isolation]] — Credential pool and rotation mechanism
- [[multi-agent-architecture]] — Sub-agent interrupt propagation and budget isolation
- [[agent-loop-and-prompt-assembly]] — AIAgent interrupt flag and main loop

### Related Files

- `agent/error_classifier.py` — Structured API error classification (13 FailoverReason types)
- `run_agent.py` — Interrupt mechanism, retry loop
- `tools/credential_pool.py` — Credential pool
- `tools/interrupt.py` — Interrupt tool
