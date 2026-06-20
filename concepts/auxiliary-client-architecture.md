---
title: Auxiliary Client Architecture
created: 2026-04-08
updated: 2026-06-13
type: concept
tags: [architecture, module, component, agent, tool]
sources: [agent/auxiliary_client.py]
confidence: high

---

# Auxiliary Client — Architecture

## Overview

Auxiliary Client is located at `agent/auxiliary_client.py` (85KB/2127 lines) and serves as the **auxiliary LLM client router** for Hermes Agent. It provides a unified provider resolution and invocation interface for all non-primary-conversation LLM tasks (context compression, session search summarization, vision analysis, web extraction, skill snapshot generation, etc.).

Core philosophy: **All auxiliary tasks share the same provider resolution chain, avoiding each consumer from re-implementing fallback logic.**

For detailed information on core components (adapters, router, caching, payment fallback), see [[auxiliary-client-core-components]].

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

## Relationships with Other Systems

- [[context-compressor-architecture]] — Uses get_text_auxiliary_client("compression")
- [[tool-registry-architecture]] — web_tools and browser_tool register through registry
- [[credential-pool-and-isolation]] — Uses load_pool() to obtain credentials
- [[prompt-builder-architecture]] — Auxiliary client does not participate in primary conversation prompt building
- [[model-tools-dispatch]] — model_tools.py handles side tasks through auxiliary_client

## See Also

- [[auxiliary-client-core-components]] — Core components, adapters, caching, and configuration details
- [[context-compressor-architecture]] — Consumer of auxiliary client for compression tasks
- [[credential-pool-and-isolation]] — Credential management system
