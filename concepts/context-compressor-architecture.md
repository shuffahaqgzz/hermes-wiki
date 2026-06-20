---
title: Context Compressor Architecture
created: 2026-04-08
updated: 2026-06-13
type: concept
tags: [architecture, module, component, agent, context-compression]
sources: [agent/context_engine.py, agent/context_compressor.py, run_agent.py, hermes_state.py, plugins/context_engine/__init__.py]
confidence: high
---

# Context Compressor — Context Compression Architecture

## Overview

Context Compressor is located at `agent/context_compressor.py` and is an **automatic context window compression** class. When conversations approach the model's context limit, it uses an auxiliary LLM (cheap/fast model) to create structured summaries of intermediate turns while protecting head and tail context.

### Context Engine Plugin System (2026-04-10)

Previously context management only had one approach — `ContextCompressor` (summary compression), and switching strategies required modifying source code. Now a `ContextEngine` ABC has been extracted, `ContextCompressor` becomes one implementation of it, and third parties can write plugins to replace it without modifying Hermes source code.

**Essence: Turned the "what to do when context is nearly full" decision from hardcoded to pluggable.**

```yaml
# config.yaml — switch with one line
context:
  engine: "compressor"   # Default summary compression; set to plugin name to switch (e.g., "lcm")
```

**Possible alternative engines:**

| Engine | Strategy | Use Case |
|------|------|------|
| compressor (built-in) | LLM summary compression | General purpose, default |
| lcm (hypothetical) | Store old conversations in vector database, semantic retrieval on demand | Ultra-long sessions, requires precise recall |
| sliding-window (hypothetical) | Simple sliding window truncation, no summarization | Low cost, doesn't need auxiliary model |

**ContextEngine ABC requires implementing 3 core methods**:
- `name` — Engine identifier (property)
- `should_compress(prompt_tokens)` — Whether compression is needed
- `compress(messages, current_tokens)` — Execute compression, return new message list

**Optional methods**: `on_session_start/end`, `get_tool_schemas` (engine can expose tools to agent, e.g., `lcm_grep`), `handle_tool_call`, `update_model`.

**Plugin directory**: `plugins/context_engine/<name>/`, containing `plugin.yaml` + `__init__.py` (implementing `register(ctx)` or exposing a `ContextEngine` subclass).

**Only one engine can be active**, same as MemoryProvider's "at most one external" constraint.

Core principle: **Long conversations don't need to discard context — replace old turns with structured summaries to preserve key information.**

## Architectural Principles

### Compression Algorithm

```text
Algorithm Flow (v3):
  Phase 1: Cheap preprocessing (purely local, no LLM calls, zero token cost)
    ├── Pass 1: MD5 deduplication — same file read 5 times, only keep the latest copy
    ├── Pass 2: Smart Collapse — replace old tool outputs with informative single-line summaries
    └── Pass 3: tool_call argument truncation — >500 chars truncated to 200
  Phase 2: Determine boundaries
    Protect head (system prompt + first turn) + protect tail by token budget
  Phase 3: LLM structured summary (only processes the slimmed-down middle portion from Phase 1)
  Phase 4: Assembly + clean up orphaned tool_call/tool_result pairs
```

### Evolution History

| Improvement | v1 | v2 | v3 (2026-04-14+) |
|---|---|---|---|
| Summary template | Unstructured | Goal/Progress/Decisions/Files/Next Steps | **Numbered Completed Actions + Active State** (action-log style) |
| Summary update | Regenerate from scratch each time | Iterative update | Iterative update (continue numbering) |
| Tail protection | Fixed message count | Token budget (proportionally scaled) | Same as v2 |
| Tool output pruning | None | Generic placeholder `_PRUNED_TOOL_PLACEHOLDER` | **Smart Collapse**: generate informative single-line summaries by tool type |
| Deduplication | None | None | **MD5 dedup**: identical tool results keep only the latest copy |
| tool_call arguments | Kept as-is | Kept as-is | **>500 chars auto-truncated to 200 chars** |
| Summary budget | Fixed | Scaled proportionally to compressed content | Same as v2, but `max_tokens` reduced from 2× to **1.3×** (prevent bloat) |
| Anti-thrashing | None | None | **2 consecutive compressions <10% → skip**, avoid thrashing loop |
| Multimodal messages | May crash | May crash | Skip list content in dedup/prune paths |
| Compression note idempotency | Only appended on first compression | Same as v1 | **Detects if already exists** then doesn't re-append |
| Failure cooldown | 10 min fixed | 10 min fixed | **No provider 10 min, transient error 60 sec** |
| Tool call integrity | May lose | _sanitize_tool_pairs fixes orphan pairs | Same as v2 |

## Design Superiority

### Compared to Discarding Old Messages

| Dimension | Discarding Old Messages | Context Compressor |
|---|---|---|
| Information retention | Completely lost | Structured summary preserves key information |
| Continuity | Agent forgets completed work | Knows progress and decisions |
| File tracking | Lost | Lists relevant files |
| Iterative update | Not applicable | Summary can be iteratively updated |
| User experience | Agent repeats work | Agent continues from summary |

### Cost Effectiveness

Compression uses an **auxiliary LLM** (cheap model, e.g., Gemini 3 Flash), not the main conversation model. Typical scenario:
- Auxiliary model cost: $0.01-0.05/compression
- Avoided rework cost: far exceeds compression cost
- Context savings: 30-70%

## Interaction with Prompt Caching

Anthropic's prompt caching is most effective for system prompt prefixes. Compression strategy coordinates with caching:

1. **Keep system prompt unchanged** — maximize cache hits
2. **Only compress conversation history** — message portion is mutable
3. **Use the same system prompt structure** — cache key stays stable

## Triggering in Agent Loop

```python
while api_call_count < max_iterations and iteration_budget.remaining > 0:
    # Check token budget
    if token_usage > threshold:
        compressed = compressor.compress(messages, current_tokens=token_usage)
        messages = [system_prompt] + [compressed] + recent_messages
```

## Relationships with Other Systems

- [[auxiliary-client-architecture]] — Compression calls via `call_llm(task="compression")`
- [[smart-model-routing]] — Uses get_model_context_length() to get context window
- [[prompt-builder-architecture]] — Compressed messages passed to prompt builder for prompt reconstruction
- [[prompt-caching-optimization]] — Compression strategy coordinates with prompt caching
- [[large-tool-result-handling]] — Tool output pruning shares philosophy with large result handling
- [[session-search-and-sessiondb]] — Original messages preserved in DB after session splitting for retrieval
- [[memory-system-architecture]] — flush_memories and on_pre_compress notification before compression

## See Also

- [[context-compressor-core-components]] — Detailed breakdown of all 10 core components (token budget, tool pruning, summary generation, etc.)
- [[context-compressor-context-management]] — Context management panorama, configuration, and comparison with OpenClaw
