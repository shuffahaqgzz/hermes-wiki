---
title: Auxiliary Client Architecture
created: 2026-04-08
updated: 2026-04-08
type: concept
tags: [architecture, module, component, agent, tool]
sources: [agent/auxiliary_client.py]
---

# Auxiliary Client — Architecture

## Overview

Auxiliary Client is located at `agent/auxiliary_client.py` (85KB/2127 lines) and serves as the **auxiliary LLM client router** for Hermes Agent. It provides a unified provider resolution and invocation interface for all non-primary-conversation LLM tasks (context compression, session search summarization, vision analysis, web extraction, skill snapshot generation, etc.).

Core philosophy: **All auxiliary tasks share the same provider resolution chain, avoiding each consumer from re-implementing fallback logic.**

## Architectural Principles

### Design Goals

Auxiliary tasks differ from primary conversation:
- **Cost-sensitive**: No need for the most expensive model; fast and cheap is sufficient
- **High reliability requirements**: A single provider running out of credits shouldn't make the entire feature unavailable
- **Multimodal needs**: Some tasks require vision capabilities
- **Async support**: Tasks like web extraction require async

Auxiliary Client solves these problems through **multi-layer provider resolution + automatic fallback + client caching**.

### Provider Resolution Chain (Text Tasks)

```
Priority (auto mode):
  1. Primary provider (if not an aggregator) → use primary model credentials directly
  2. OpenRouter (OPENROUTER_API_KEY)
  3. Nous Portal (active provider in ~/.hermes/auth.json)
  4. Custom endpoint (config.yaml model.base_url + OPENAI_API_KEY)
  5. Codex OAuth (Responses API, gpt-5.2-codex)
  6. Native Anthropic
  7. Direct API Key providers (z.ai/GLM, Kimi/Moonshot, MiniMax, etc.)
  8. None → feature unavailable
```

**Key design**: If the user's primary provider is Alibaba, DeepSeek, ZAI, or other non-aggregators, Auxiliary Client will **directly use the primary provider's credentials** without requiring additional OpenRouter key configuration. This significantly lowers the barrier to entry.

### Provider Resolution Chain (Vision Tasks)

```
  1. Primary provider (if it's a supported vision backend)
  2. OpenRouter
  3. Nous Portal
  4. Codex OAuth (gpt-5.2-codex supports vision)
  5. Native Anthropic
  6. Custom endpoint (local vision models: Qwen-VL, LLaVA, Pixtral)
  7. None
```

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

```python
class _AsyncCodexCompletionsAdapter:
    """Wraps synchronous adapter via asyncio.to_thread()"""

class AsyncCodexAuxiliaryClient:
    """Async wrapper matching AsyncOpenAI.chat.completions.create()"""
```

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

**Flexibility**: Each task can independently configure provider, model, base_url, and api_key.

### 5. Client Caching and Event Loop Management

```python
_client_cache: Dict[tuple, tuple] = {}
_client_cache_lock = threading.Lock()
```

**Caching strategy**:
- Key: `(provider, async_mode, base_url, api_key, loop_id)`
- Async clients include **event loop ID** to prevent cross-loop reuse causing deadlocks
- Automatically cleans up stale cache when a closed loop is detected

**Event loop safety guards**:
```python
def neuter_async_httpx_del():
    """Disable AsyncHttpxClientWrapper.__del__'s aclose() scheduling
    
    When an AsyncOpenAI client is GC'd, __del__ schedules aclose() on
    prompt_toolkit's event loop, but the underlying TCP transport is bound
    to a different loop, causing RuntimeError("Event loop is closed")
    """
    AsyncHttpxClientWrapper.__del__ = lambda self: None

def cleanup_stale_async_clients():
    """Clean up stale async clients after each agent loop iteration"""
    
def shutdown_cached_clients():
    """Clean up all cached clients before CLI shutdown"""
```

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

**Workflow**:
1. Call LLM API
2. If max_tokens parameter error is encountered → retry with max_completion_tokens
3. If payment error is encountered (402/insufficient balance) → automatically switch to next available provider
4. Log and notify user of the degradation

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

## Design Advantages

### Comparison with Decentralized Approach

| Dimension | Decentralized (each consumer implements independently) | Auxiliary Client (centralized) |
|---|---|---|
| Auth logic | Each file reads env/config separately | Resolved in one place, used everywhere |
| Fallback | Each consumer implements their own | Unified fallback chain |
| Payment fallback | Usually missing | Auto-detection + switching |
| Client caching | Repeatedly creates connections | Shared cache, reduced overhead |
| Event loop safety | Easy to overlook | Unified management |
| New provider onboarding | Need to modify N files | Just add one try_* function |

### Advantages of the Adapter Pattern

- **Zero caller awareness**: context_compressor, web_tools, session_search all just call `client.chat.completions.create()` without needing to know whether the underlying API is Chat Completions, Responses API, or Messages API
- **Testability**: Each adapter can be tested independently
- **Extensibility**: New API formats only require adding one adapter class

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
# Set provider for specific tasks
export AUXILIARY_VISION_PROVIDER=anthropic
export AUXILIARY_COMPRESSION_MODEL=claude-haiku-4-5
export AUXILIARY_WEB_EXTRACT_BASE_URL=https://my-endpoint/v1
export AUXILIARY_WEB_EXTRACT_API_KEY=sk-xxx
```

### View Available Vision Backends

```python
from agent.auxiliary_client import get_available_vision_backends
print(get_available_vision_backends())
# Output: ['openrouter', 'nous', 'anthropic'] (depends on configuration)
```

## Relationships with Other Systems

- [[context-compressor-architecture]] — Uses get_text_auxiliary_client("compression")
- [[tool-registry-architecture]] — web_tools and browser_tool register through registry
- [[credential-pool-and-isolation]] — Uses load_pool() to obtain credentials
- [[prompt-builder-architecture]] — Auxiliary client does not participate in primary conversation prompt building
- [[model-tools-dispatch]] — model_tools.py handles side tasks through auxiliary_client
