---
title: Memory Agent Integration and Lifecycle
created: 2026-04-07
updated: 2026-06-13
type: concept
tags: [memory, agent, lifecycle, faq, session-search, failure-isolation]
sources: [run_agent.py, agent/prompt_builder.py, tools/session_search_tool.py]
confidence: high
---

# Memory Agent Integration and Lifecycle

Part of [[memory-system-architecture]].

## Overview

This page covers how the memory system integrates with the Hermes agent runtime, the full session lifecycle, design highlights for reliability, frequently asked questions, and the relationship with Session Search.
## Agent Integration Chain

### Special Interception of Memory Tool

The Memory tool is **not in the tool registry**. It is explicitly intercepted in `run_agent.py`:

```python
# run_agent.py:6078-6100 — Special branch, does not go through registry.dispatch()
elif function_name == "memory":
    result = memory_tool(
        action=args.get("action"),
        target=args.get("target", "memory"),
        content=args.get("content"),
        old_text=args.get("old_text"),
        store=self._memory_store,
    )
    # Notify external provider for mirror write
    if self._memory_manager and args.get("action") in ("add", "replace"):
        self._memory_manager.on_memory_write(action, target, content)
```

**Why not go through registry?** Because the memory tool needs direct access to the `self._memory_store` instance, and the registry's handler signature doesn't pass agent internal state.

### Full Lifecycle

```text
Session start
    │
    ├── MemoryStore.load_from_disk() → frozen snapshot
    ├── MemoryManager.add_provider(builtin)
    ├── MemoryManager.add_provider(honcho)  ← if configured
    ├── provider.initialize(session_id, hermes_home=..., platform=...)
    └── system prompt = builtin.system_prompt_block() + external.system_prompt_block()
Each conversation turn
    │
    ├── [Before API call]
    │   ├── prefetch_all(user_message) → merge all provider recalls
    │   └── Wrap with <memory-context> fence → inject into current turn's user message
    │       (temporary injection, does not modify original message, not persisted to session)
    │
    ├── [Tool calls]
    │   ├── "memory" → special intercept → MemoryStore.add/replace/remove
    │   │                        → on_memory_write() notifies external provider
    │   └── "honcho_*" etc. → MemoryManager.handle_tool_call() → route to external provider
    │
    └── [After API call]
        ├── sync_all(user_message, assistant_response) → persist to all providers
        └── queue_prefetch_all(user_message) → background prefetch next turn's context

Before context compression
    │
    ├── flush_memories(messages) → let model write important info to memory
    └── on_pre_compress(messages) → notify external provider to rescue info
Session end
    │
    ├── on_session_end(messages) → full history handed to provider
    └── shutdown_all() → clean up resources
```
### Background Memory Review

The system automatically triggers a background review every 10 turns (`_memory_nudge_interval`):

```python
# run_agent.py — turn counter
self._turns_since_memory += 1
if self._turns_since_memory >= 10:
    _should_review_memory = True  # Triggers _spawn_background_review() after main loop ends
```

The Review Agent uses `_MEMORY_REVIEW_PROMPT` to examine conversation history and automatically calls the memory tool to extract persistent facts.
## Design Highlights

### Failure Isolation

Every provider method call in MemoryManager is wrapped in try/except. One provider crashing does not affect other providers and does not block Agent execution.

### Built-in Memory Write Mirroring

When the LLM calls `memory(action="add", target="user", content="user prefers dark mode")`:
1. MemoryStore writes to `USER.md` (local file)
2. `on_memory_write("add", "user", "user prefers dark mode")` notifies external provider
3. External provider (e.g., Honcho) can sync this fact to its own backend

**Only add and replace trigger mirroring; remove does not.**

### Prefetch Cache

`prefetch_all()` is called once before each API call, with results cached in `_ext_prefetch_cache`. Multiple tool calls within the same turn won't repeat prefetch (avoids 10 tool calls = 10x latency).
## FAQ

### Q1: How does the current session see just-written memories under the frozen snapshot?

**Through tool return values as fallback.** After each `memory(action="add/replace/remove")` call, the return value contains **all entries in real-time**:

```json
{
  "success": true,
  "entries": ["Entry 1", "Entry 2", "Newly added Entry 3"],
  "usage": "65% — 1,430/2,200 chars",
  "entry_count": 3
}
```

The model can already see the latest content in the conversation context; no system prompt update is needed.
```text
Turn 1:  System prompt contains frozen snapshot [Entry 1, Entry 2]
Turn 3:  LLM calls memory(add, "Entry 3")
         → Return value contains [Entry 1, Entry 2, Entry 3]  ← model can see
Turn 5:  LLM calls memory(replace, old="Entry 1", new="Updated Entry 1")
         → Return value contains [Updated Entry 1, Entry 2, Entry 3]

System prompt always shows [Entry 1, Entry 2]  ← frozen, protects prefix cache
Conversation context has full real-time state   ← functionality unaffected
```

### Q2: What happens when the character limit is exceeded?

**Hard rejection + returns current entries so the model can manage space itself.** No automatic eviction, no LRU, no overflow.

```json
{
  "success": false,
  "error": "Memory at 2,100/2,200 chars. Adding this entry (200 chars) would exceed the limit. Replace or remove existing entries first.",
  "current_entries": ["Entry 1", "Entry 2", "Entry 3"],
  "usage": "2,100/2,200"
}
```

**Design intent**: Memory is not a database; it's a **carefully curated small card box**. Limiting space forces the model to curate — replace outdated entries, remove unimportant ones, add new discoveries.
### Q3: What about more historical information?

Memory only stores **persistent facts** (2200 + 1375 characters). Larger amounts of historical information are retrieved via the **session_search tool**.

The two have a clear division of labor, with the system prompt explicitly guiding the model:

```text
MEMORY_GUIDANCE:
  "Do NOT save task progress, session outcomes, completed-work logs...
   use session_search to recall those from past transcripts."
```
## Relationship with Session Search

Session Search is not part of Memory, but is a **complementary mechanism** to the Memory system.
|          | Memory Tool          | Session Search Tool                        |
| -------- | ------------------ | ---------------------------------------- |
| **What it stores**  | Persistent facts (preferences, environment, conventions)     | All historical conversation transcripts                                 |
| **Capacity**   | 2200 + 1375 chars (limited) | Unlimited (SQLite, all sessions)                          |
| **Retrieval method** | No retrieval (directly injected into system prompt)      | FTS5 keyword search + LLM summary                      |
| **Writer**  | LLM actively calls memory tool | Automatic (each turn auto-persisted to SQLite)                    |
| **Read cost** | Zero (frozen snapshot in system prompt)      | FTS5 query + Gemini Flash summary (one LLM call per session) |

### Session Search Workflow

```text
session_search(query="nginx config")
        │
  ┌─────▼──────┐
  │ FTS5 search │  BM25 ranking, take top 50 matching messages
  └─────┬──────┘
        │
  Group by session → deduplicate → exclude current session → take top 3
        │
  ┌─────▼──────────────────┐
  │ LLM summary (parallel)  │  Truncate each session at match position ±50K chars
  │ Gemini Flash, temp=0.1  │  Generate structured summary focused on search terms
  └─────┬──────────────────┘
        │
  Return per-session summaries (not raw conversation text)
```

**Note**: Session Search uses FTS5 keyword matching, not semantic vector search. Searching "nginx config" won't match sessions that only mention "reverse proxy". Search syntax supports `OR`, `NOT`, `"exact phrase"`, `prefix*`.

Two modes:
- **Empty query** → List recent sessions (zero LLM cost, only returns title/preview/timestamp)
- **With query** → FTS5 search + parallel LLM summaries (up to 3-5 sessions)
## See Also

- [[memory-system-architecture]] — Full architecture overview
- [[memory-store-layer]] — MemoryStore storage layer
- [[memory-orchestration-and-plugins]] — MemoryManager orchestration layer
- [[session-search-and-sessiondb]] — Session Search tool (FTS5 + LLM summary)
- [[context-compressor-architecture]] — Pre-compression flush_memories and on_pre_compress
