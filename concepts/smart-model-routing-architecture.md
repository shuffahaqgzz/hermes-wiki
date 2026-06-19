---
title: "Smart Model Routing — Architecture & Core Components"
created: 2026-04-08
updated: 2026-06-13
type: concept
tags: [architecture, model-routing, context-length, cache, detection]
sources: [agent/model_metadata.py, agent/models_dev.py, hermes_cli/model_switch.py, hermes_cli/model_normalize.py]
confidence: high
---

Part of [[smart-model-routing]].

# Smart Model Routing — Architecture & Core Components

This page covers the internal architecture of Hermes Agent's model metadata resolution and context length detection system.

## Architecture Principles

### Context Length Resolution Chain (10 Levels)

```python
def get_model_context_length(model, base_url, api_key, config_context_length, provider):
    """
    0. config explicit override → user knows best
    1. Persistent cache (previously probed model@base_url)
    2. Active endpoint metadata (/models endpoint, custom endpoints only)
    3. Local server query (Ollama/LM Studio/vLLM/llama.cpp)
    4. Anthropic /v1/models API (API Key only, not OAuth)
    5. models.dev registry (provider-aware, with Nous suffix matching)
    6. OpenRouter live API metadata
    7. Hardcoded defaults (fuzzy match, longest key priority)
    8. Local server last attempt
    9. Default fallback: 128K
    """
```

**Design philosophy**: From most precise to most lenient, each level only falls through to the next on failure.

### Local Server Auto-Detection

```python
def detect_local_server_type(base_url):
    """
    Detection order:
    1. LM Studio → /api/v1/models (most specific)
    2. Ollama → /api/tags (verify response contains "models")
    3. llama.cpp → /v1/props or /props (check default_generation_settings)
    4. vLLM → /version (check "version" field)
    """
```

Each server type has a different metadata retrieval method:

| Server | Endpoint | Context Length Source |
|---|---|---|
| Ollama | /api/show | model_info.context_length or num_ctx parameter |
| LM Studio | /api/v1/models | loaded_instances.config.context_length |
| vLLM | /v1/models/{model} | max_model_len |
| llama.cpp | /v1/props | n_ctx (actually allocated context) |

### Endpoint Metadata Retrieval

```python
def fetch_endpoint_model_metadata(base_url, api_key):
    """
    1. Try {base_url}/models and {base_url}/v1/models
    2. Parse each model's context_length, max_completion_tokens, pricing
    3. If llama.cpp → additionally query /v1/props to get actual n_ctx
    4. Cache for 5 minutes
    """
```

### Persistent Cache

```python
# Cache key: model@base_url
# The same model name served from different providers may have different limits
def save_context_length(model, base_url, length):
    # Write to ~/.hermes/context_length_cache.yaml
    # Format: {context_lengths: {"qwen3@http://localhost:11434/v1": 131072}}
```

### Context Length Extraction from Error Messages

```python
def parse_context_limit_from_error(error_msg):
    """
    Extract actual context limit from API error messages:
    - "maximum context length is 32768 tokens"
    - "context_length_exceeded: 131072"
    - "250000 tokens > 200000 maximum"
    """
```

## Core Components

### 1. models.dev Integration

4000+ models across 109+ providers. Offline-first: bundled snapshot → disk cache → network fetch → background refresh (60 min). Key fields: `context_window`, `max_output`, `cost_input/output/cache_read`, `reasoning`, `tool_call`, `attachment` (vision).

**Three-level cache**: Memory (1 hr TTL) → Disk (`~/.hermes/models_dev_cache.json`) → Network (`https://models.dev/api.json`).

### 2. Model Capability Query

`get_model_capabilities(provider, model)` returns: `supports_tools`, `supports_vision`, `supports_reasoning`, `context_window`, `max_output_tokens`, `model_family`.

### 3. Model Switching System

`switch_model(raw_input, ...)` resolves model identity in two paths:
- **With `--provider`**: resolve provider → resolve credentials → resolve alias or use as-is → auto-detect from endpoint if no model given.
- **Without `--provider`**: try alias on current provider → fall back to other authenticated providers → aggregator slug conversion → aggregator directory search → `detect_provider_for_model()` fallback → resolve credentials → normalize model name.

### 4. Alias System

`MODEL_ALIASES` maps short names to `ModelIdentity(provider, model)` — e.g. `"sonnet"` → `("anthropic", "claude-sonnet")`, `"gpt5"` → `("openai", "gpt-5")`, with 20+ short aliases. Resolution is **dynamic** — it queries models.dev to find the matching latest model version.

### 5. Provider Prefix Handling

`_strip_provider_prefix(model)` removes provider prefixes (e.g. `"local:my-model"` → `"my-model"`) while preserving Ollama's `model:tag` format (e.g. `"qwen3.5:27b"` stays as-is). The prefix list includes `openrouter`, `nous`, `anthropic`, `google`, `deepseek`, `qwen`, etc.

### 6. Smart Fuzzy Matching

Context length defaults use **longest key priority** fuzzy matching — e.g. `"claude-sonnet-4.6"` (1M) takes priority over `"claude"` (200K). Only checks `default_model` in `model` (not reverse) to avoid `"claude-sonnet-4"` incorrectly matching `"claude-sonnet-4-6"`.

### 7. Context Probe Degradation

`CONTEXT_PROBE_TIERS = [128_000, 64_000, 32_000, 16_000, 8_000]` — starts from 128K and degrades step by step on error.

### 8. Token Estimation

`estimate_tokens_rough(text)` uses ~4 chars/token. `estimate_request_tokens_rough(messages, system_prompt, tools)` estimates full request size including tool schemas (50+ tools can reach 20-30K tokens).

## Design Superiority

### Comparison with Hardcoded Approach

| Dimension | Hardcoded | Smart Model Routing |
|---|---|---|
| New model support | Requires code update | models.dev auto-updates |
| Local servers | Manual configuration | Auto-detects 4 server types |
| Context length | Static dictionary | 10-level resolution chain (0-9) |
| Credential management | Hardcoded | Resolved via runtime_provider |
| Error recovery | None | Extracts limits from error messages |
| Offline support | None | Bundled snapshot + disk cache |

## See Also

- [[smart-model-routing]] — Overview of the full system
- [[smart-model-routing-providers]] — Provider integrations, OpenRouter routing, and session tracking
