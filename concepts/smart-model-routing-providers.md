---
title: "Smart Model Routing — Providers, Configuration & Operations"
created: 2026-04-08
updated: 2026-06-13
type: concept
tags: [architecture, providers, openrouter, session, pricing, oauth]
sources: [agent/model_metadata.py, agent/models_dev.py, hermes_cli/model_switch.py, agent/bedrock_adapter.py, agent/google_oauth.py]
confidence: high
---

Part of [[smart-model-routing]].

# Smart Model Routing — Providers, Configuration & Operations

This page covers provider integrations, configuration options, OpenRouter routing, metadata caching, reasoning support, session state tracking, and the new provider additions.

## Configuration & Operations

### Explicit Override

```yaml
# config.yaml
model:
  context_length: 128000  # Directly overrides all detection
```

### Alias Extension

```yaml
# config.yaml
model_aliases:
  qwen:
    model: "qwen3.5:397b"
    provider: custom
    base_url: "https://ollama.com/v1"
```

## Pricing Estimation

`estimate_usage_cost(model, prompt_tokens, completion_tokens)` computes cost from a pricing table keyed by model name (per-million-token rates for input/output), with a default fallback of $5/$15 per MTok.

## OpenRouter Provider Routing

Provider preferences are set via `providers_allowed`, `providers_ignored`, `providers_order`, and `provider_sort` fields, then passed in `extra_body["provider"]`. Sort options: `price`, `throughput`, `latency`.

## Metadata Cache

OpenRouter model metadata uses a 1-hour TTL in-memory cache (`_model_metadata_cache`). On cache miss, a background thread warms the cache via `fetch_model_metadata()`.

## Reasoning Model Support

`_supports_reasoning_extra_body()` returns `True` for direct Nous Portal requests, and for OpenRouter models matching known reasoning prefixes: `deepseek/`, `anthropic/`, `openai/`, `x-ai/`, `google/gemini-2`, `qwen/qwen3`.

## Session State Tracking

Tracks cumulative per-session metrics: `session_prompt_tokens`, `session_completion_tokens`, `session_total_tokens`, `session_api_calls`, `session_input_tokens`, `session_output_tokens`, `session_cache_read_tokens`, `session_cache_write_tokens`, `session_reasoning_tokens`, `session_estimated_cost_usd`. `reset_session_state()` zeroes all counters.

## New Providers (v0.10.0, 2026-04-16)

### AWS Bedrock (Native Converse API)

Dual-path architecture (`agent/bedrock_adapter.py`, 1098 lines):
- **Claude models** → AnthropicBedrock SDK (preserves prompt caching, thinking budgets)
- **Non-Claude models** → Converse API via boto3 (Nova, DeepSeek, Llama, Mistral)

Features:
- IAM credential chain + Bedrock API Key dual authentication modes
- `ListFoundationModels` + `ListInferenceProfiles` dynamic model discovery
- Streaming + delta callbacks + guardrails
- `/usage` pricing support for 7 Bedrock models
- `hermes doctor` + `hermes auth` integration

### Google Gemini CLI OAuth

Accesses Gemini through the Cloud Code Assist backend (`cloudcode-pa.googleapis.com`), using the same backend as Google's official `gemini-cli`.

Two new modules (under `agent/`):
- `google_oauth.py` (1048 lines): PKCE Authorization Code flow, cross-process file lock (fcntl POSIX / msvcrt Windows), refresh token auto-renewal, concurrent refresh deduplication
- `gemini_cloudcode_adapter.py`: provider registration, model discovery, streaming

Supports free tier (personal account daily quota) and paid tier (Standard/Enterprise via GCP project).

### Ollama Cloud

Registered as a built-in provider (same level as gemini, xai, etc.):
- `OLLAMA_API_KEY` environment variable authentication
- Provider alias: `ollama` → custom (local), `ollama_cloud` → ollama-cloud
- models.dev integration for accurate context length
- Dynamic model discovery + disk cache (1 hour TTL)
- Preserves Ollama `model:tag` format (no normalization)

### MiniMax OAuth (v2026.4.23+)

Added `minimax-oauth` as a first-class provider, using PKCE device-code flow (ported from `openclaw/extensions/minimax/oauth.ts`). New additions to `hermes_cli/auth.py`:

- 8 `MINIMAX_OAUTH_*` constants (client ID, scope, grant type, global/CN base URLs, inference URLs, refresh skew)
- `auth_type="oauth_minimax"` provider type, alongside device-code/external OAuth
- Aliases: `minimax-portal` / `minimax-global` / `minimax_oauth`
- Standard OAuth2 refresh_token grant auto-renewal, `invalid_grant` / `refresh_token_reused` triggers relogin
- Interfaces with MiniMax-M2.7 model (`agent/minimax_oauth_provider.py`)

### Step Plan (v2026.4.18+)

StepFun's first API-key provider (Step Plan), supporting international and China region settings. Dynamically discovers models from `/step_plan/v1/models`, with an offline fallback directory.

### Vercel AI Gateway (v2026.4.18+)

Added `ai-gateway` provider (alias `vercel-ai-gateway`), providing unified access to multiple model providers through Vercel AI Gateway:
- Custom model list (`VERCEL_AI_GATEWAY_MODELS` in `hermes_cli/models.py`, OSS first, Kimi K2.5 recommended default)
- Live pricing translation (Vercel input/output → prompt/completion format)
- Automatically promotes free Moonshot models to top of picker
- Provider picker sort priority elevated
- Uses Vercel's deep-link to create API key

### OpenRouter Tool Support Filtering (v2026.4.18+)

hermes-agent is a tool-calling-first agent; only models that support `tools` can drive the agent loop. `fetch_openrouter_models()` now filters out models whose `supported_parameters` explicitly lack `tools` (e.g., image-only, completion-only models).

Permissive mode: When `supported_parameters` is missing, models are allowed by default (Nous Portal, private mirrors, old snapshots may not populate this field). Only models that explicitly declare parameters but don't include `tools` are hidden.

### Tool Gateway (Nous Subscription-based Tool Gateway)

Routes API calls for web search, TTS, browser, image generation and other tools to a Nous-hosted unified gateway, so users don't need their own API keys for each service:

```yaml
# config.yaml — opt-in by tool category
web:
  use_gateway: true
tts:
  use_gateway: true
image_gen:
  use_gateway: true
browser:
  use_gateway: true
```

- `managed_nous_tools_enabled()` checks Nous login status + subscription tier
- `prefers_gateway(section)` shared helper function, used uniformly by 4 tool runtimes
- `hermes model` interactive flow: after Nous login, displays available tool list; user chooses to enable all / only unconfigured / skip
- Free tier users see upgrade prompt

## See Also

- [[smart-model-routing]] — Overview of the full system
- [[smart-model-routing-architecture]] — Architecture principles and core components
