---
title: Memory System Architecture
created: 2026-04-07
updated: 2026-04-29
type: concept
tags: [memory, architecture, module]
sources: [tools/memory_tool.py, agent/memory_manager.py, agent/memory_provider.py, agent/builtin_memory_provider.py, run_agent.py, agent/prompt_builder.py, plugins/memory/__init__.py]
---

# Memory System Architecture

## Overview

Hermes' memory system is a **three-layer architecture**: Storage Layer (MemoryStore), Orchestration Layer (MemoryManager), Plugin Layer (MemoryProvider).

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

## I. Storage Layer: MemoryStore

File path: `tools/memory_tool.py` (561 lines)

### Dual-File Storage

- **`MEMORY.md`** (default limit 2200 characters) — Agent's personal notes (environment facts, project conventions, tool characteristics)
- **`USER.md`** (default limit 1375 characters) — User profile (preferences, communication style, expectations)
- Storage path: `{HERMES_HOME}/memories/`
- Entry separator: `§` (section sign), supports multi-line entries

### Frozen Snapshot Mode

This is the most critical design decision:

```text
Session start → load_from_disk() → read files → capture snapshot to _system_prompt_snapshot
                                                     │
                                              Snapshot injected into system prompt
                                              (unchanged for entire session)
                                                     │
Mid-session write → update disk file + memory_entries ─────── does not modify system prompt
                                                     │
Next session → re-run load_from_disk() → new snapshot takes effect
```

**Why?** Keeps system prompt stable → Anthropic prefix cache remains valid. Writes are immediately persisted to disk, but the current session's system prompt cannot see its own writes.

### Atomic Writes + File Locking

```python
# Atomic write: temp file + fsync + os.replace()
def _write_file(path, entries):
    fd, tmp_path = tempfile.mkstemp(dir=path.parent)
    os.fsync(f.fileno())
    os.replace(tmp_path, str(path))  # Atomic operation

# File lock: separate .lock file + fcntl exclusive lock
def _file_lock(path):
    lock_path = path.with_suffix(path.suffix + ".lock")  # Don't lock the data file itself
    fcntl.flock(fd, fcntl.LOCK_EX)
```

Readers always see either the complete old file or the complete new file, with no intermediate state.

### Security Scanning

All written content goes through 12 threat pattern detections + invisible Unicode character detection:

```python
_MEMORY_THREAT_PATTERNS = [
    # Prompt injection
    ("ignore previous instructions", "prompt_injection"),
    ("you are now", "role_hijack"),
    ("do not tell the user", "deception_hide"),
    ("act as if you have no restrictions", "bypass_restrictions"),
    # Exfiltration
    ("curl ... $KEY|TOKEN|SECRET|PASSWORD|CREDENTIAL|API", "exfil_curl"),
    ("wget ... $KEY|TOKEN|SECRET", "exfil_wget"),
    ("cat .env|credentials|.netrc|.pgpass|.npmrc|.pypirc", "read_secrets"),
    # Backdoor
    ("authorized_keys|~/.ssh", "ssh_backdoor"),
    # ... 12 patterns total
]
```

### System Prompt Formatting

```text
════════════════════════════════════════════════════
MEMORY (your personal notes) [65% — 1,430/2,200 chars]
════════════════════════════════════════════════════
Entry 1
§
Entry 2
```

### MemoryStore Core API

| Method | Behavior |
|------|------|
| `load_from_disk()` | Read files → deduplicate → capture frozen snapshot |
| `add(target, content)` | Security scan → dedup check → check char limit → append → persist |
| `replace(target, old_text, new_content)` | Substring match old entry → replace → security scan → persist |
| `remove(target, old_text)` | Substring match → delete → persist |
| `format_for_system_prompt(target)` | Returns **frozen snapshot** (not real-time state) |

---

## II. Orchestration Layer: MemoryManager

File path: `agent/memory_manager.py` (367 lines)

### Core Constraints

```python
class MemoryManager:
    def __init__(self):
        self._providers: List[MemoryProvider] = []
        self._tool_to_provider: Dict[str, MemoryProvider] = {}  # Tool name → provider routing
        self._has_external: bool = False  # At most one external provider
```

**"Built-in + at most one external" rule**: `add_provider()` will reject a second non-builtin provider and print a warning.

### Orchestration Methods

| Method | Behavior |
|------|------|
| `build_system_prompt()` | Collect all providers' `system_prompt_block()` and concatenate |
| `prefetch_all(query)` | Merge all providers' `prefetch()` results |
| `queue_prefetch_all(query)` | Notify all providers to background-prefetch next turn's context |
| `sync_all(user, assistant)` | Sync completed turn to all providers |
| `get_all_tool_schemas()` | Merge all provider tool schemas (deduplicate by name) |
| `handle_tool_call(name, args)` | Route to correct provider via `_tool_to_provider` |
| `has_tool(name)` | Check if any provider handles this tool |

### Lifecycle Hooks

All hooks are **broadcast to all providers**; each provider's failure is isolated (try/except, not propagated):

| Hook | Trigger Timing | Purpose |
|------|---------|------|
| `on_turn_start(turn_number, message)` | Before each turn starts | Turn counting, scope management |
| `on_session_end(messages)` | Session end | Extract persistent facts, flush queue |
| `on_pre_compress(messages)` | Before context compression | Rescue information about to be compressed away |
| `on_memory_write(action, target, content)` | After built-in memory tool write | **Only notifies external providers** (skips builtin), mirror write |
| `on_delegation(task, result)` | After sub-agent completes | Parent Agent observes delegation result |

### Memory Context Fence

```python
def build_memory_context_block(raw_context: str) -> str:
    # Wrap with <memory-context> tags to prevent model from treating recalled content as user input
    return f"<memory-context>\n{sanitized}\n</memory-context>"
```

---

## III. Plugin Layer: MemoryProvider ABC

File path: `agent/memory_provider.py` (232 lines)

### Abstract Interface

```python
class MemoryProvider(ABC):
    # Must implement
    @abstractmethod
    def name(self) -> str: ...              # "builtin", "honcho", "mem0"
    @abstractmethod
    def is_available(self) -> bool: ...     # Quick check without network calls
    @abstractmethod
    def initialize(self, session_id, **kwargs): ...  # Session initialization
    @abstractmethod
    def get_tool_schemas(self) -> List[Dict]: ...    # Tools exposed to the LLM

    # Optional overrides (default no-op)
    def system_prompt_block(self) -> str: ...     # Static text injected into system prompt
    def prefetch(self, query) -> str: ...         # Quick recall before each turn
    def queue_prefetch(self, query): ...          # Background prefetch
    def sync_turn(self, user, assistant): ...     # Persist completed turn
    def handle_tool_call(self, name, args) -> str: ...  # Handle tool call
    def shutdown(self): ...                       # Clean up resources
    def on_turn_start(self, turn_number, message): ...
    def on_session_end(self, messages): ...
    def on_pre_compress(self, messages) -> str: ...
    def on_memory_write(self, action, target, content): ...
    def on_delegation(self, task, result): ...
    def on_session_switch(self, new_session_id, parent_session_id, reset, **kw): ...  # v2026.4.23+
```

### `on_session_switch` — Mid-session Session ID Switch Notification (v2026.4.23+)

Previously, providers only received `session_id` once during initialization. But `session_id` can be **reassigned** in scenarios like `/resume`, `/branch`, `/reset`, `/new`, context compression — providers wouldn't know, and subsequent writes would end up in the wrong session record.

`agent/memory_manager.py:on_session_switch()` now calls all providers' `on_session_switch(new_session_id, parent_session_id, reset, **kwargs)` when session_id changes, allowing providers to refresh their cached per-session state. Providers don't need to tear down and rebuild, just update internal handles. Errors are swallowed (log debug, don't block main flow).

### initialize() kwargs

**Always provided**: `hermes_home` (HERMES_HOME path), `platform` ("cli"/"telegram"/"discord"...)

**Optionally provided**: `agent_context` ("primary"/"subagent"/"cron"/"flush"), `agent_identity` (profile name), `agent_workspace` (shared workspace name), `parent_session_id` (parent session of sub-agent), `user_id` (platform user ID)

### 8 Available Plugins

| Plugin      | Path                                         |
| ----------- | -------------------------------------------- |
| honcho      | `plugins/memory/honcho/` — Honcho AI dialectical user modeling |
| mem0        | `plugins/memory/mem0/`                       |
| hindsight   | `plugins/memory/hindsight/`                  |
| holographic | `plugins/memory/holographic/`                |
| openviking  | `plugins/memory/openviking/`                 |
| retaindb    | `plugins/memory/retaindb/`                   |
| supermemory | `plugins/memory/supermemory/`                |
| byterover   | `plugins/memory/byterover/`                  |

Plugin discovery mechanism: Scans the `plugins/memory/` directory, finds subdirectories containing `__init__.py`, and calls `is_available()` for a quick check.

---

## IV. Agent Integration Chain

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

---

## V. Memory Tool as Seen by the LLM

```python
# tools/memory_tool.py:489-538 — tool schema
{
    "name": "memory",
    "description": "Save durable facts about the user or environment...",
    "parameters": {
        "action": "add | replace | remove",
        "target": "memory | user",
        "content": "Content to add/replace",
        "old_text": "Old text to match (required for replace/remove)"
    }
}
```

Guidance in the system prompt (`prompt_builder.py:144-156`):

```text
MEMORY_GUIDANCE:
- Save user preferences, environment details, tool characteristics, stable conventions
- Prioritize saving information that "reduces future user corrections"
- Do not save: task progress, session results, completed work logs, temporary TODOs
- Discovered a new method? Save with the skill tool, not memory
```

---

## VI. Configuration

```yaml
# config.yaml
memory:
  memory_enabled: true           # Enable MEMORY.md (default false)
  user_profile_enabled: true     # Enable USER.md (default false)
  memory_char_limit: 2200        # MEMORY.md character limit
  user_char_limit: 1375          # USER.md character limit
  nudge_interval: 10             # How many turns before triggering background memory review
  flush_min_turns: 6             # Minimum turns before compression allows flush
  provider: honcho               # External provider name (optional)
```

---

## VII. Design Highlights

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

---

## VIII. FAQ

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

---

## IX. Relationship with Session Search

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

## Related Pages

- [[memory-system-architecture]] — MemoryStore core class detailed API (this page)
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
