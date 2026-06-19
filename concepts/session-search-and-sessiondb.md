---
title: Session Search and SessionDB
created: 2026-04-07
updated: 2026-04-18
type: concept
tags: [session-search, session-store, memory, architecture]
sources: [hermes-agent source code analysis 2026-04-07]
confidence: medium

---

# Session Search and SessionDB

## Overview

`session_search` provides **cross-session conversation recall capability**, using SQLite FTS5 full-text search + LLM summary generation.

## SessionDB

```python
class SessionDB:
    """SQLite-based session persistence store"""
    
    def __init__(self, db_path: Path = None, read_only: bool = False):
        # Create session table and FTS5 virtual table
        ...
    
    def create_session(self, session_id, ...):
        """Create a new session row"""
    
    def append_message(self, session_id, message, ...):
        """Append a message to a session"""
    
    def search_sessions(self, source, limit, offset):
        """List sessions with pagination"""
```

## FTS5 Search

Uses SQLite's FTS5 extension for efficient full-text search:

```sql
-- FTS5 virtual table (indexes messages table)
CREATE VIRTUAL TABLE messages_fts USING fts5(
    content,
    content=messages,
    content_rowid=id
);

-- Search query
SELECT * FROM messages_fts WHERE messages_fts MATCH 'elevenlabs OR baseten OR funding';
```

Search syntax supports:
- **Keyword OR** — `elevenlabs OR baseten`
- **Phrase matching** — `"docker networking"`
- **Boolean logic** — `python NOT java`
- **Prefix matching** — `deploy*`

## Session Search Tool

```python
def session_search(query: str, role_filter: str = None, limit: int = 3):
    """
    Search past conversation sessions
    
    Two modes:
    1. No query — Browse recent sessions (titles, previews, timestamps)
    2. With query — Keyword search + LLM summary generation
    """
```

### Mode 1: Browse Recent Sessions

```text
Call without parameters → Returns recent session list:
- Session title
- Content preview
- Timestamp
Zero LLM cost, instant return
```

### Mode 2: Keyword Search

```text
Call with query → FTS5 search → LLM generates summary:
- Search matching messages
- LLM summarizes session content
- Returns structured summary
```

## Search Tips

```text
Use OR to connect keywords for best results:
  elevenlabs OR baseten OR funding

FTS5 defaults to AND, which misses sessions mentioning only some keywords.
If broad OR query returns no results, try searching individual keywords in parallel.
```

## Difference from Memory

| Dimension | Memory | Session Search |
|------|--------|----------------|
| **Content** | Stable facts, preferences | Complete conversation history |
| **Capacity** | Limited (~3500 chars) | Unlimited (SQLite) |
| **Retrieval** | Auto-injected every turn | On-demand search |
| **Format** | Entry list | Structured conversations |
| **Purpose** | Core behavior guidance | Context recall |

## Use Cases

```text
When user says:
- "We did this before" → session_search
- "Remember when..." → session_search
- "Last time we..." → session_search
- "What did we do about X?" → session_search

When you suspect:
- Relevant context exists in past sessions → session_search
- Don't make user repeat themselves → session_search
```

## Data Flow

```text
Session ends
  ↓
SessionDB.save_session()
  ↓
Writes SQLite + FTS5 index
  ↓
User initiates search
  ↓
FTS5 full-text search
  ↓
LLM generates summary
  ↓
Returns structured results
```

## Session Deletion and Pruning

`delete_session()` and `prune_sessions()` use an **orphan strategy** rather than cascade deletion:

- When deleting a parent session, child sessions' `parent_session_id` is set to `NULL` (orphaned), not deleted together
- Child sessions created by compression splits remain searchable after parent session is cleaned up
- `prune_sessions(older_than_days=90)` only cleans ended sessions, active sessions are unaffected

Design intent: Protect historical data integrity, avoid cleanup operations accidentally deleting valuable conversation records.

### Auto-Prune + VACUUM on Startup (v2026.4.18+)

`state.db` previously grew indefinitely—a heavy user (gateway + cron) reported 384MB / 982 sessions / 68K messages causing performance degradation. Manual `hermes sessions prune --older-than 7` + `VACUUM` reduced it to 43MB. v2026.4.18+ auto-executes on startup:

```python
# hermes_state.py
class SessionDB:
    def vacuum(self): ...

    def maybe_auto_prune_and_vacuum(
        self,
        retention_days: int = 90,        # Clean sessions ended 90+ days ago
        min_interval_hours: int = 24,    # Default once per day
        vacuum: bool = True,
    ) -> Dict[str, Any]:
        """Idempotent: state_meta table records last_auto_prune, shared lock across processes in same HERMES_HOME
        returns {'skipped', 'pruned', 'vacuumed', 'error'?}"""
```

- New `state_meta` key/value table stores last run timestamp (key: `last_auto_prune`)
- Shared across all Hermes processes under same `HERMES_HOME`, no-op within `min_interval_hours`
- **Smart VACUUM**: Only executes VACUUM when `pruned > 0` (`hermes_state.py:1567`), empty cleanups don't waste I/O
- Never throws exceptions—failures log warning without affecting startup

## `/usage` Displays Account Limits (v2026.4.18+)

The `/usage` command appends **account-level quota information** below the original token table (remaining balance, billing cycle, rate limits returned by provider):

- CLI (`cli.py`): `concurrent.futures.ThreadPoolExecutor(max_workers=1)` + 10s timeout fetch, slow providers don't block prompt
- Gateway (`gateway/run.py`): via `asyncio.to_thread` fetch; when no agent is resident, resolves provider from `billing_provider` / `billing_base_url` persisted fields
- New module `agent/account_usage.py` (326 lines) provides `fetch_account_usage(provider, base_url, api_key)` and `render_account_usage_lines(snapshot, markdown)` as two entry points

## Related Pages

- [[gateway-session-management]] — Gateway session management (SessionStore uses SessionDB)
- [[cli-architecture]] — Session management and search commands in CLI
- [[skills-and-memory-interaction]] — Session Search as a third persistence mechanism

## Related Files

- `hermes_state.py` — SessionDB implementation
- `tools/session_search_tool.py` — Session Search tool
- `agent/trajectory.py` — Trajectory saving helper
