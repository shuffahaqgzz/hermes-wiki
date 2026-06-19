---
title: Smart Model Routing
created: 2026-04-08
updated: 2026-06-13
type: concept
tags: [architecture, module, model-routing, performance, caching, anthropic]
sources: [agent/model_metadata.py, agent/models_dev.py, hermes_cli/model_switch.py, hermes_cli/model_normalize.py]
confidence: high
---

# Smart Model Routing

> **Note**: This page covers the **collaboration of multiple modules**, not just `agent/smart_model_routing.py`. `smart_model_routing.py` itself is only a lightweight ~195-line heuristic module responsible for cheap/strong message routing (deciding whether to use a cheap model or a strong model to handle the current message). The broader model infrastructure discussed on this page — metadata resolution, context length probing, model switching pipeline — is distributed across the following four core modules.

Smart Model Routing is Hermes Agent's **model metadata resolution and automatic context length detection** system, composed of four core modules:

| Module | Source | Responsibility |
|---|---|---|
| **model_metadata.py** | 36KB/941 lines | Context length detection, endpoint probing, token estimation |
| **models_dev.py** | 25KB/781 lines | models.dev 4000+ model database integration |
| **model_switch.py** | 32KB/927 lines | Model switching pipeline (alias resolution → credentials → metadata) |
| **model_normalize.py** | External module | Model name normalization for each provider |

Core philosophy: **10-level context length resolution chain + models.dev 4000+ model database + local server auto-detection.**

## Key Concepts

The system is built around several interlocking mechanisms:

- **10-level context length resolution chain** — from explicit config overrides through persistent caches, endpoint probing, local server detection, models.dev registry, and hardcoded defaults, down to a 128K fallback.
- **models.dev integration** — offline-first access to 4000+ models across 109+ providers, with a three-level cache (memory → disk → network).
- **Local server auto-detection** — supports Ollama, LM Studio, vLLM, and llama.cpp with per-server metadata retrieval.
- **Model switching pipeline** — alias resolution → credentials → normalization, supporting 20+ short aliases resolved dynamically against models.dev.
- **Persistent context length cache** — `~/.hermes/context_length_cache.yaml` stores previously probed values keyed by `model@base_url`.
- **Context probe degradation** — tiered probing from 128K down to 8K on error.

## Sub-pages

For detailed coverage, see:

- [[smart-model-routing-architecture]] — Architecture principles (resolution chain, local server detection, endpoint metadata, cache), core components (models.dev, capabilities, switching, aliases, fuzzy matching, token estimation), and design superiority.
- [[smart-model-routing-providers]] — Provider integrations (AWS Bedrock, Google Gemini CLI OAuth, Ollama Cloud, MiniMax, Step Plan, Vercel AI Gateway, Tool Gateway), configuration & operations, OpenRouter routing, metadata cache, reasoning support, pricing estimation, and session state tracking.

## Relationship with Other Systems

- [[context-compressor-architecture]] — Uses get_model_context_length() to determine context limits
- [[prompt-caching-optimization]] — Cache cost information comes from models.dev
- [[auxiliary-client-architecture]] — Auxiliary models resolve context length via models.dev
