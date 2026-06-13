---
title: Large Tool Result Handling and Context Protection
created: 2026-04-07
updated: 2026-04-11
type: concept
tags: [architecture, context-management, performance]
sources: [tools/tool_result_storage.py, tools/budget_config.py, run_agent.py]
---

# Large Tool Result Handling and Context Protection

## Design Principles

Tools can return large results (e.g., `search_files` searching an entire codebase, `terminal` executing commands with long output). If placed directly into conversation history, they would rapidly consume the context window. Hermes implements an **intelligent persistence mechanism** that saves large results to disk while retaining only previews.

## Three-Layer Overflow Protection

Large tool results are protected through three progressive layers (`tools/tool_result_storage.py` + `tools/budget_config.py`):

```text
Layer 1: In-tool truncation   — Each tool pre-truncates its own output (search_files, etc.)
Layer 2: Single result persist — Over 100K chars → writes to sandbox disk, context keeps only 1.5K preview
Layer 3: Turn aggregate budget — All results in a single turn exceed 200K total → largest overflow to disk
```

### Threshold Configuration (`tools/budget_config.py`)

```python
DEFAULT_RESULT_SIZE_CHARS  = 100_000   # Layer 2: Single result persistence threshold
DEFAULT_TURN_BUDGET_CHARS  = 200_000   # Layer 3: Turn aggregate limit
DEFAULT_PREVIEW_SIZE_CHARS = 1_500     # Inline preview size after persistence

# read_file is pinned to ∞, prevents "persistence→reads→re-persistence" death loop
PINNED_THRESHOLDS = {"read_file": float("inf")}
```

Threshold resolution priority: `PINNED_THRESHOLDS > tool_overrides > registry per-tool > default`

### Layer 2: Single Result Persistence (`maybe_persist_tool_result()`)

After a tool returns, if output exceeds threshold:
1. Via `env.execute()`, writes full result to sandbox at `/tmp/hermes-results/{tool_use_id}.txt`
2. Context content replaced with `<persisted-output>` tag containing 1,500 char preview + file path
3. Agent can access full output via `read_file`
4. Falls back to inline truncation if sandbox write fails

### Layer 3: Turn Aggregate Budget (`enforce_turn_budget()`)

If multiple medium-sized results within a single turn exceed 200K chars total:
- Sort non-persisted results by size descending
- Overflow to disk one by one until total is under budget

This layer catches the "each individual result is under limit but combined total exceeds limit" scenario.

## Context Window Protection

### Preflight Compression

```python
# Before entering main loop, check if loaded conversation history already exceeds context threshold
if (
    self.compression_enabled
    and len(messages) > self.context_compressor.protect_first_n
                    + self.context_compressor.protect_last_n + 1
):
    # Include tool schema tokens — can add 20-30K+ tokens with many tools
    _preflight_tokens = estimate_request_tokens_rough(
        messages,
        system_prompt=active_system_prompt or "",
        tools=self.tools or None,
    )
    
    if _preflight_tokens >= self.context_compressor.threshold_tokens:
        # Proactively compress rather than waiting for API error
        for _pass in range(3):  # Max 3 passes
            _orig_len = len(messages)
            messages, active_system_prompt = self._compress_context(...)
            if len(messages) >= _orig_len:
                break  # Cannot compress further
            if _preflight_tokens < self.context_compressor.threshold_tokens:
                break  # Already below threshold
```

### 413 Error Handling

```python
is_payload_too_large = (
    status_code == 413
    or 'request entity too large' in error_msg
    or 'payload too large' in error_msg
)

if is_payload_too_large:
    compression_attempts += 1
    if compression_attempts > max_compression_attempts:
        return {"error": "Request payload too large: max compression attempts reached."}
    
    # Attempt compression then retry
    messages, active_system_prompt = self._compress_context(...)
    if len(messages) < original_len:
        time.sleep(2)  # Brief pause after compression
        restart_with_compressed_messages = True
        break
```

### Context Length Error Detection

```python
is_context_length_error = any(phrase in error_msg for phrase in [
    'context length', 'context size', 'maximum context',
    'token limit', 'too many tokens', 'reduce the length',
    'exceeds the limit', 'context window',
    'request entity too large',  # OpenRouter/Nous 413 safety net
    'prompt is too long',  # Anthropic
    'prompt exceeds max length',  # Z.AI / GLM
])

# Heuristic: Anthropic sometimes returns generic 400 error
if not is_context_length_error and status_code == 400:
    ctx_len = getattr(self.context_compressor, 'context_length', 200000)
    is_large_session = approx_tokens > ctx_len * 0.4 or len(api_messages) > 80
    is_generic_error = len(error_msg.strip()) < 30
    if is_large_session and is_generic_error:
        is_context_length_error = True  # Treat as context overflow

# Server disconnect may also indicate context too large
if not is_context_length_error and not status_code:
    _is_server_disconnect = (
        'server disconnected' in error_msg
        or 'peer closed connection' in error_msg
    )
    if _is_server_disconnect and approx_tokens > ctx_len * 0.6:
        is_context_length_error = True  # Treat as context overflow
```

### 429 Long Context Tier Error

```python
# Anthropic returns 429 "Extra usage is required for long context requests"
# When Claude Max subscription doesn't include 1M context tier
_is_long_context_tier_error = (
    status_code == 429
    and "extra usage" in error_msg
    and "long context" in error_msg
    and "sonnet" in self.model.lower()
)

if _is_long_context_tier_error:
    _reduced_ctx = 200000  # Downgrade to standard tier 200K
    compressor.context_length = _reduced_ctx
    compressor.threshold_tokens = int(_reduced_ctx * compressor.threshold_percent)
    # Don't persist — this is a subscription tier limit, not model capability
    compressor._context_probe_persistable = False
```

## Safe Stdio Writer

```python
class _SafeWriter:
    """Transparent stdio wrapper that catches broken pipe OSError/ValueError"""
    
    def write(self, data):
        try:
            return self._inner.write(data)
        except (OSError, ValueError):
            return len(data) if isinstance(data, str) else 0
    
    def flush(self):
        try:
            self._inner.flush()
        except (OSError, ValueError):
            pass

def _install_safe_stdio() -> None:
    """Wrap stdout/stderr so best-effort console output won't crash Agent"""
    for stream_name in ("stdout", "stderr"):
        stream = getattr(sys, stream_name, None)
        if stream is not None and not isinstance(stream, _SafeWriter):
            setattr(sys, stream_name, _SafeWriter(stream))
```

**Why needed?**
- In systemd services/Docker containers, stdout/stderr pipes may be unavailable
- After child agent threads exit, shared stdout handles may be closed
- Prevents `OSError: [Errno 5] Input/output error` from crashing Agent

## Surrogate Character Cleanup

```python
_SURROGATE_RE = re.compile(r'[\ud800-\udfff]')

def _sanitize_surrogates(text: str) -> str:
    """Replace isolated surrogate code points with U+FFFD (replacement character)"""
    if _SURROGATE_RE.search(text):
        return _SURROGATE_RE.sub('\ufffd', text)
    return text

# Surrogates are invalid in UTF-8, will crash json.dumps() in OpenAI SDK
def _sanitize_messages_surrogates(messages: list) -> bool:
    """Clean surrogate characters from all string content in message list"""
    found = False
    for msg in messages:
        content = msg.get("content")
        if isinstance(content, str) and _SURROGATE_RE.search(content):
            msg["content"] = _SURROGATE_RE.sub('\ufffd', content)
            found = True
    return found
```

**Why needed?**
- Clipboard paste of rich text (Google Docs, Word) may inject isolated surrogates
- Will cause JSON serialization to crash

## Budget Warning Cleanup

```python
_BUDGET_WARNING_RE = re.compile(
    r"\[BUDGET(?:\s+WARNING)?:\s+Iteration\s+\d+/\d+\..*?\]",
    re.DOTALL,
)

def _strip_budget_warnings_from_history(messages: list) -> None:
    """Remove budget pressure warnings from tool result messages"""
    for msg in messages:
        if not isinstance(msg, dict) or msg.get("role") != "tool":
            continue
        content = msg.get("content")
        if not isinstance(content, str) or "_budget_warning" not in content and "[BUDGET" not in content:
            continue
        
        # Try JSON parsing (common case)
        try:
            parsed = json.loads(content)
            if isinstance(parsed, dict) and "_budget_warning" in parsed:
                del parsed["_budget_warning"]
                msg["content"] = json.dumps(parsed, ensure_ascii=False)
                continue
        except (json.JSONDecodeError, TypeError):
            pass
        
        # Fallback: remove pattern from plain text tool results
        cleaned = _BUDGET_WARNING_RE.sub("", content).strip()
        if cleaned != content:
            msg["content"] = cleaned
```

**Why needed?**
- Budget warnings are **turn-scoped** signals, should not leak into replay history
- GPT series models will interpret them as still-active instructions, avoiding tool calls in all subsequent turns

## Excellence Analysis

### Context Savings

| Scenario | Without Protection | With Protection | Savings |
|------|--------|--------|------|
| Large search output | 100K chars | 1.5K + file reference | ~98.5% |
| Long terminal output | 50K chars | 1.5K + file reference | ~97% |
| Preflight compression | Wait for API error | Proactive compression | Avoid failure |

### Comparison with Other Agent Frameworks

| Feature | Hermes | Cursor | OpenCode |
|------|--------|--------|----------|
| Large result fileization | ✅ Automatic | ✅ Automatic | ❌ Truncation |
| Configurable thresholds | ✅ BudgetConfig | ❌ Fixed | N/A |
| Preflight compression | ✅ | ✅ | ❌ |
| Surrogate cleanup | ✅ | ❌ | ❌ |
| Budget warning cleanup | ✅ | N/A | N/A |
| Safe stdio | ✅ | N/A | N/A |

## Related Pages

- [[context-compressor-architecture]] — Context compression and preflight compression mechanism
- [[parallel-tool-execution]] — Scenarios where parallel tool execution produces large results
- [[model-tools-dispatch]] — Tool results go through unified format processing

## Related Files

- `tools/tool_result_storage.py` — Three-layer overflow protection (Layer 2 + Layer 3)
- `tools/budget_config.py` — Threshold configuration and priority resolution
- `run_agent.py` — Surrogate cleanup, budget warning cleanup
- `agent/context_compressor.py` — Context compression
