---
title: Auxiliary Client — Core Components
created: 2026-04-08
updated: 2026-06-13
type: concept
tags: [architecture, module, component, agent, tool, adapter, caching]
sources: [agent/auxiliary_client.py]
confidence: high

---

Part of [[auxiliary-client-architecture]].

# Auxiliary Client — Core Components

This page covers the internal architecture of `agent/auxiliary_client.py`: the adapter layer, central router, auto-detection, caching, payment fallback, public API, and configuration.

## Core Components

### 1. Adapter Layer (Adapter Pattern)

Auxiliary Client's greatest architectural highlight is the **adapter pattern** — making all different API formats uniformly behave as the `client.chat.completions.create()` interface.

#### Codex Responses API Adapter

```python
class _CodexCompletionsAdapter:
    """Drop-in shim: accepts chat.completions.create() kwargs,
    routes to Codex Responses streaming API"""

class CodexAuxiliaryClient:
    """OpenAI client-compatible wrapper, routed through Codex Responses API"""
```

**Conversion details**:
- chat.completions `content` format → Responses API `input` format
- `{"type": "text", "text": "..."}` → `{"type": "input_text", "text": "..."}`
- `{"type": "image_url", ...}` → `{"type": "input_image", ...}`
- Streaming response → collect output items + text deltas → reconstruct chat.completions format
- Supports tool calls (function_call)
- When `get_final_response()` returns empty, backfill from stream events

#### Anthropic Messages API Adapter

```python
class _AnthropicCompletionsAdapter:
    """OpenAI client-compatible wrapper, based on native Anthropic client"""
```

Bidirectional conversion is implemented through `build_anthropic_kwargs` and `normalize_anthropic_response` in `agent.anthropic_adapter`.

#### Async Adapters

The async adapters (`_AsyncCodexCompletionsAdapter`, `AsyncCodexAuxiliaryClient`) wrap the synchronous ones via `asyncio.to_thread()`, matching the `AsyncOpenAI.chat.completions.create()` interface.

### 2. Central Router (resolve_provider_client)

```python
def resolve_provider_client(
    provider: str,          # "openrouter", "nous", "openai-codex", "auto"...
    model: str = None,      # model override
    async_mode: bool = False,
    raw_codex: bool = False,
    explicit_base_url: str = None,
    explicit_api_key: str = None,
) -> Tuple[client, resolved_model]:
```

**Single entry point**: All auxiliary consumers should obtain clients through this function or public helper functions. Ad-hoc credential environment variable lookups are prohibited.

### 3. Auto-Detection (_resolve_auto)

```python
def _resolve_auto():
    # Step 1: Non-aggregator primary provider → use primary model directly
    main_provider = _read_main_provider()
    if main_provider not in {"openrouter", "nous"}:
        client, resolved = resolve_provider_client(main_provider, main_model)
        if client: return client, resolved
    
    # Step 2: Aggregator/fallback chain
    for label, try_fn in _get_provider_chain():
        client, model = try_fn()
        if client: return client, model
```

**Advantage**: Uses primary provider first (reduces extra configuration), then falls through the degradation chain (ensures reliability).

### 4. Task-Level Configuration System

```python
def _resolve_task_provider_model(task, provider, model, base_url, api_key):
    """
    Priority:
      1. Explicit parameters (provider/model/base_url/api_key)
      2. Environment variable overrides (AUXILIARY_{TASK}_*, CONTEXT_{TASK}_*)
      3. Config file (auxiliary.{task}.* or compression.*)
      4. "auto" (full auto-detection chain)
    """
```

**Config keys** follow the pattern `auxiliary.{task}.provider`, `auxiliary.{task}.model`, etc. in `config.yaml`. Environment variables override these with `AUXILIARY_{TASK}_PROVIDER`, `AUXILIARY_{TASK}_MODEL`, etc.

### 5. Client Caching and Event Loop Management

```python
_client_cache: Dict[tuple, tuple] = {}
_client_cache_lock = threading.Lock()
```

**Caching strategy**:
- Key: `(provider, async_mode, base_url, api_key, loop_id)`
- Async clients include **event loop ID** to prevent cross-loop reuse causing deadlocks
- Automatically cleans up stale cache when a closed loop is detected

**Event loop safety guards**: `neuter_async_httpx_del()` disables the async HTTPX client's `__del__` handler that would schedule `aclose()` on the wrong event loop. `cleanup_stale_async_clients()` runs after each agent loop iteration. `shutdown_cached_clients()` cleans up all cached clients before CLI shutdown.

This is the key code for Hermes Agent solving the **prompt_toolkit + async OpenAI SDK** compatibility issue.

### 6. Payment/Quota Exhaustion Auto-Fallback

```python
def _is_payment_error(exc: Exception) -> bool:
    """Detect HTTP 402 and insufficient balance errors"""
    if status_code == 402: return True
    if "credits" in err or "insufficient funds" in err: return True
    if "can only afford" in err or "billing" in err: return True

def _try_payment_fallback(failed_provider, task):
    """Skip the failed provider, try the next available provider in the chain"""
```

**Workflow**: Call LLM API → if max_tokens error, retry with max_completion_tokens → if payment error (402/insufficient balance), automatically switch to next available provider → log and notify user.

### 7. Public API

| Function | Purpose |
|---|---|
| `get_text_auxiliary_client(task)` | Get sync client for text tasks |
| `get_async_text_auxiliary_client(task)` | Get async client for text tasks |
| `get_vision_auxiliary_client()` | Get sync client for vision tasks |
| `get_async_vision_auxiliary_client()` | Get async client for vision tasks |
| `call_llm(task, messages, ...)` | Central synchronous LLM call entry point |
| `async_call_llm(task, messages, ...)` | Central asynchronous LLM call entry point |
| `extract_content_or_reasoning(response)` | Extract response content, supports reasoning models |
| `get_available_vision_backends()` | Get list of currently available vision backends |
| `get_auxiliary_extra_body()` | Get provider-specific extra_body |
| `auxiliary_max_tokens_param(value)` | Return the correct max tokens parameter name |

## Configuration and Operations

### config.yaml Configuration

```yaml
auxiliary:
  compression:
    provider: auto        # or openrouter, nous, custom
    model: gemini-3-flash
    timeout: 30
  vision:
    provider: auto
    model: claude-sonnet-4-5-20250514
  web_extract:
    provider: openrouter
    model: google/gemini-3-flash-preview
    api_key: sk-xxx
    base_url: https://custom-endpoint.com/v1
```

### Environment Variable Overrides

```bash
export AUXILIARY_VISION_PROVIDER=anthropic
export AUXILIARY_COMPRESSION_MODEL=claude-haiku-4-5
export AUXILIARY_WEB_EXTRACT_BASE_URL=https://my-endpoint/v1
export AUXILIARY_WEB_EXTRACT_API_KEY=sk-xxx
```

Use `get_available_vision_backends()` to dynamically query which vision backends are currently configured and available.

## See Also

- [[auxiliary-client-architecture]] — High-level overview and architectural principles
- [[context-compressor-architecture]] — Consumer of auxiliary client for compression tasks
- [[credential-pool-and-isolation]] — Credential management system
- [[model-tools-dispatch]] — model_tools.py dispatches side tasks through auxiliary_client
