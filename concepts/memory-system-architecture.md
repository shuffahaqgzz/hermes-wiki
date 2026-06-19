---
title: Memory System Architecture
created: 2026-04-07
updated: 2026-06-13
type: concept
tags: [memory, architecture, module]
sources: [tools/memory_tool.py, agent/memory_manager.py, agent/memory_provider.py, agent/builtin_memory_provider.py, run_agent.py, agent/prompt_builder.py, plugins/memory/__init__.py]
confidence: high

---

# Memory System Architecture

## Overview

Hermes' memory system is a **three-layer architecture**: Storage Layer (MemoryStore), Orchestration Layer (MemoryManager), Plugin Layer (MemoryProvider). Together they give the agent persistent, curated short-term memory while preserving Anthropic prefix cache efficiency via a frozen snapshot design.

The system is designed around three key principles:

1. **Prompt stability** — A frozen snapshot of memory is captured at session start and injected into the system prompt unchanged. Mid-session writes persist to disk immediately but do not modify the system prompt, keeping the prefix cache valid for the entire turn.
2. **Failure isolation** — Every provider method call is wrapped in try/except. One plugin crashing never blocks the agent or corrupts another provider's state.
3. **Curated capacity** — Memory is intentionally small (2200 + 1375 characters). The hard limit forces the LLM to actively manage entries — replacing outdated facts, removing noise, and adding new discoveries — rather than dumping everything into an unbounded store.

```text
┌─────────────────────────────────────────────┐
│              run_agent.py                   │
│  (prefetch → inject → tool intercept → sync → flush) │
└──────────────────┬──────────────────────────┘
                   │
┌──────────────────▼──────────────────────────┐
│           MemoryManager (Orchestration)      │
│  "Built-in + at most one external Provider"   │
│  Tool schema merging / lifecycle hook broadcast│
└────────┬────────────────────┬───────────────┘
         │                    │
┌────────▼────────┐  ┌───────▼────────────────┐
│ BuiltinProvider │  │ External Provider (opt.) │
│ MEMORY.md       │  │ honcho / mem0 / 8 options │
│ USER.md         │  └────────────────────────┘
│ MemoryStore     │
└─────────────────┘
```

## Architecture Layers

### Storage Layer (MemoryStore)

The foundation of the system. MemoryStore manages dual-file persistent storage on disk — `MEMORY.md` (agent's personal notes, 2200-char limit) and `USER.md` (user profile, 1375-char limit) — stored in `{HERMES_HOME}/memories/`. At session start, `load_from_disk()` reads both files and captures a **frozen snapshot** that is injected into the system prompt for the entire session. Mid-session writes (`add`, `replace`, `remove`) are persisted to disk immediately via atomic writes with file locking, but the system prompt snapshot is never updated mid-session — this is the critical design decision that keeps Anthropic's prefix cache valid. All written content passes through 12 threat pattern detections and invisible Unicode character detection. → [[memory-store-layer]]

### Orchestration Layer (MemoryManager)

The coordinator that sits between the agent runtime and the plugin ecosystem. MemoryManager enforces the **"built-in + at most one external provider"** constraint — a second non-builtin provider is rejected with a warning. It merges tool schemas from all providers (deduplicating by name), broadcasts lifecycle hooks (`on_turn_start`, `on_session_end`, `on_pre_compress`, `on_memory_write`, `on_delegation`) to all providers with failure isolation, and routes tool calls to the correct provider via `_tool_to_provider`. The `build_memory_context_block()` function wraps recalled content in `<memory-context>` tags to prevent prompt injection via recalled content. → [[memory-orchestration-and-plugins]]

### Plugin Layer (MemoryProvider ABC)

The extensibility mechanism. MemoryProvider defines the abstract interface that all memory backends must implement: `name()`, `is_available()`, `initialize()`, `get_tool_schemas()`, plus optional overrides for lifecycle hooks, prefetch, sync, and shutdown. Eight plugins are available, discovered via directory scanning of `plugins/memory/`: honcho (dialectical user modeling), mem0, hindsight, holographic, openviking, receive, supermemory, and byterover. Providers receive `session_id` changes via `on_session_switch()` (v2026.4.23+) so they can refresh per-session state without teardown. → [[memory-orchestration-and-plugins]]

### Agent Integration and Lifecycle

The memory tool is **not in the standard tool registry** — it is explicitly intercepted in `run_agent.py` because it needs direct access to the `MemoryStore` instance. The full session lifecycle flows: session start (load snapshot, add providers, build system prompt) → each turn (prefetch → inject fence → intercept memory calls → sync all) → before compression (flush + on_pre_compress) → session end (on_session_end + shutdown). A background memory review triggers every 10 turns, spawning a Review Agent that extracts persistent facts from conversation history. → [[memory-agent-integration-and-lifecycle]]

## Related Pages

- [[memory-store-layer]] — MemoryStore core: frozen snapshots, dual-file storage, security scanning
- [[memory-orchestration-and-plugins]] — MemoryManager orchestration + MemoryProvider plugin ABC
- [[memory-agent-integration-and-lifecycle]] — Agent integration chain, lifecycle, FAQ, session search
- [[security-defense-system]] — Memory content security scanning
- [[skills-and-memory-interaction]] — Skills and memory interaction decision tree
- [[context-compressor-architecture]] — Pre-compression flush_memories and on_pre_compress
- [[prompt-caching-optimization]] — How frozen snapshots protect prefix cache
- [[session-search-and-sessiondb]] — Session Search tool (FTS5 + LLM summary)

## Related Files

- `tools/memory_tool.py` — MemoryStore class + memory tool schema (561 lines)
- `agent/memory_manager.py` — MemoryManager orchestration layer (367 lines)
- `agent/memory_provider.py` — MemoryProvider ABC interface (232 lines)
- `agent/builtin_memory_provider.py` — Built-in Provider (114 lines)
- `plugins/memory/` — 8 external Provider plugins
- `run_agent.py` — Agent integration (tool interception, prefetch, sync, flush)
- `agent/prompt_builder.py` — MEMORY_GUIDANCE system prompt
- `tools/session_search_tool.py` — Session Search tool (FTS5 + LLM summary, 505 lines)
