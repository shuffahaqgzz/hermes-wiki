---
title: Provider Transport Architecture
created: 2026-04-18
updated: 2026-04-18
type: concept
tags: [architecture, module, provider, transport, api-dispatch]
sources: [agent/transports/base.py, agent/transports/anthropic.py, agent/transports/chat_completions.py, agent/transports/bedrock.py, agent/transports/codex.py, agent/transports/types.py, agent/transports/__init__.py, run_agent.py]
confidence: high

---

# Provider Transport — Unified API Path Abstraction

## Overview

Provider Transport is an architecture-level refactor introduced in **v2026.4.17+** that uses a unified ABC to abstract all provider API data paths (Anthropic Messages, OpenAI Chat Completions, OpenAI Responses API, AWS Bedrock). Located in `agent/transports/` (1217 lines), it replaces the previously scattered `if api_mode == "anthropic_messages": ... elif ...` branch logic throughout `run_agent.py`.

**Core principle**: **A provider's message conversion, tool conversion, parameter building, and response normalization should be aggregated in a single class, not scattered across call sites.**

## Architecture Principles

### Four Abstract Methods + Three Optional Hooks

```python
# agent/transports/base.py
class ProviderTransport(ABC):
    @property
    @abstractmethod
    def api_mode(self) -> str:
        """The api_mode string handled (e.g. 'anthropic_messages')"""

    @abstractmethod
    def convert_messages(self, messages, **kwargs) -> Any:
        """OpenAI format messages → provider native format"""

    @abstractmethod
    def convert_tools(self, tools) -> Any:
        """OpenAI tool definitions → provider native format"""

    @abstractmethod
    def build_kwargs(self, model, messages, tools=None, **params) -> Dict:
        """Assemble complete API call kwargs (typically calls the first two methods internally)"""

    @abstractmethod
    def normalize_response(self, response, **kwargs) -> NormalizedResponse:
        """Raw response → shared NormalizedResponse type (the only method returning a transport-layer type)"""

    # ── Optional hooks ───────────────────────────────────────────
    def validate_response(self, response) -> bool: ...       # Structural validation
    def extract_cache_stats(self, response) -> Optional[Dict]: ...  # Cache hit/create extraction
    def map_finish_reason(self, raw_reason) -> str: ...      # Stop reason mapping
```

**Design points**:
- Transport is **only responsible for the data path** — it does not manage client lifecycle, streaming, auth, credential refresh, retry, or interrupt handling — those remain on `AIAgent`
- `normalize_response` is the only method returning a transport-layer type (`NormalizedResponse`); other methods return provider-native structures

### Implemented Transports

| Transport | File | Lines | api_mode | Coverage |
|-----------|------|-------|----------|----------|
| `AnthropicTransport` | `agent/transports/anthropic.py` | 177 | `anthropic_messages` | Claude (direct, Nous Portal) |
| `ChatCompletionsTransport` | `agent/transports/chat_completions.py` | 387 | `chat_completions`, `openai`, etc. | OpenAI, OpenRouter, Gemini, xAI, custom OpenAI-compatible |
| `ResponsesApiTransport` | `agent/transports/codex.py` | 217 | `openai_responses` | OpenAI Codex, Responses API |
| `BedrockTransport` | `agent/transports/bedrock.py` | 154 | `bedrock_converse` | AWS Bedrock (Converse API) |
| `NormalizedResponse` | `agent/transports/types.py` | 142 | — | Shared response type |
| Base class + registry | `agent/transports/base.py` + `__init__.py` | 89 + 51 | — | ABC + `get_transport()` lazy discovery |

### Registry: Lazy Discovery

```python
# agent/transports/__init__.py
def get_transport(api_mode: str) -> ProviderTransport:
    """Import the corresponding transport module on demand, triggering module-level register_transport() calls"""
    ...

def register_transport(api_mode: str, transport_cls: type) -> None:
    """Called by transport modules at import time to register themselves in the registry"""
    ...
```

The first call to `get_transport("anthropic_messages")` triggers the import of `agent/transports/anthropic.py` — **deferred until actual use**, so startup isn't slowed by importing a bunch of SDKs.

## Integration Points in run_agent.py

`AnthropicTransport`, `ChatCompletionsTransport`, `BedrockTransport`, `ResponsesApiTransport` replace **20+ locations** in `run_agent.py` that directly called provider adapter functions:

| Scenario | New Method |
|----------|------------|
| Main kwargs building (dispatched by api_mode) | `transport.build_kwargs(...)` |
| Memory flush (build_kwargs + normalize) | `_tflush.build_kwargs` / `_tfn.normalize_response` |
| Iteration limit summary + retry | `_tsum.build_kwargs` / `_tsum.normalize_response` |
| Response structural validation | `transport.validate_response` |
| Finish reason mapping (Anthropic stop_reason → OpenAI) | `transport.map_finish_reason` |
| Truncated response normalization | `transport.normalize_response` |
| Cache hit/create statistics extraction | `transport.extract_cache_stats` |
| Main normalize loop | `transport.normalize_response` |

All adapter imports in transport method call paths are fully converged into the transport classes — `run_agent.py` itself no longer directly imports `anthropic_adapter` and similar functions.

**Zero direct adapter imports remaining** (in transport method call paths).

The auxiliary client (`agent/auxiliary_client.py`) has also migrated to transport (compression, memory flush, session summarization paths).

## Design Advantages

### Comparison with Old Architecture

| Dimension | Old Approach | Transport ABC |
|-----------|--------------|---------------|
| Branch code | Scattered `if api_mode == ...` checks in `run_agent.py` | Single point `get_transport(api_mode)` |
| Adding new provider | Modify multiple places (conversion, normalize, cache stats...) | Add one transport subclass |
| Testing | Hard to unit test message/tool conversion in isolation | Each method independently unit-testable |
| Circular dependencies | Prone to them | Zero — transport only imports `base` / `types` |
| Startup overhead | Potentially eager-imports all SDKs | Lazy import, loaded on demand |

### Single Responsibility

- **Transport**: Message/tool format conversion + response normalization
- **AIAgent**: Client lifecycle, streaming, auth, retry, interrupt
- **Adapter** (legacy code): Retained, transport delegates to it internally, gradually being deprecated

### Migration Status

| Provider | Transport Coverage | Status |
|----------|-------------------|--------|
| Anthropic | AnthropicTransport (delegates to `anthropic_adapter.py`) | All paths complete |
| Chat Completions (OpenAI-compatible) | ChatCompletionsTransport | All paths complete |
| OpenAI Responses API (Codex) | ResponsesApiTransport | All paths complete |
| AWS Bedrock | BedrockTransport | All paths complete |
| Auxiliary Client (compression/memory) | Migrated to Transport | Complete |

## Relationship with Other Systems

- [[auxiliary-client-architecture]] — auxiliary_client has migrated to Transport
- [[smart-model-routing]] — Transport dispatches based on api_mode, works with model routing
- [[interrupt-and-fault-tolerance]] — Interrupts and retry remain at the AIAgent layer, not a transport responsibility
- [[prompt-caching-optimization]] — Cache statistics exposed via the `extract_cache_stats` hook

## Related Files

- `agent/transports/base.py` (89 lines) — `ProviderTransport` ABC
- `agent/transports/types.py` (142 lines) — `NormalizedResponse` shared type
- `agent/transports/__init__.py` (51 lines) — Registry + lazy discovery
- `agent/transports/anthropic.py` (177 lines) — Anthropic Messages
- `agent/transports/chat_completions.py` (387 lines) — Chat Completions
- `agent/transports/codex.py` (217 lines) — OpenAI Responses API
- `agent/transports/bedrock.py` (154 lines) — AWS Bedrock Converse
- `run_agent.py` — 10+ integration points
- `agent/auxiliary_client.py` — Auxiliary paths migrated
