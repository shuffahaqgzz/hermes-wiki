---
title: Fault Tolerance Mechanisms
created: 2026-04-07
updated: 2026-06-13
type: concept
tags: [architecture, reliability, fault-tolerance, credentials]
sources: [run_agent.py, agent/error_classifier.py, tools/credential_pool.py]
confidence: high

---

# Fault Tolerance Mechanisms

Part of [[interrupt-and-fault-tolerance]].

Hermes implements multiple recovery strategies to handle API errors, network disconnections, credential expiration, and provider outages automatically.

## Credential Pool Rotation

The credential pool automatically rotates API keys when errors occur, handling billing exhaustion (402), rate limits (429), and authentication failures (401):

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

## Fallback Model Chain

When a primary model fails, the agent automatically switches to the next model in the configured fallback chain:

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

## Structured Error Classification

The centralized error classifier (introduced 2026-04-09) replaces scattered string matching with structured error types. All API errors are classified into 13 `FailoverReason` types, each with a corresponding recovery strategy:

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

## Connection Health Check

Dead TCP connections from provider failures are detected and cleaned up automatically:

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

## Credential Auto-Refresh

Credentials are refreshed transparently before expiration, supporting both Nous Portal and Anthropic OAuth flows:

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
    self._is_anthropic_oauth = _is_oauth_token(new_token)
    return True
```

## See Also

- [[interrupt-mechanism]] — Interrupt flag, propagation, and streaming interruption
- [[gateway-auto-resume]] — Auto-continue after gateway restart
- [[credential-pool-and-isolation]] — Credential pool and rotation mechanism
- [[multi-agent-architecture]] — Sub-agent interrupt propagation and budget isolation
- [[agent-loop-and-prompt-assembly]] — AIAgent interrupt flag and main loop
