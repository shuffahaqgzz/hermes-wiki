---
title: Context Compressor — Context Management & Comparisons
created: 2026-04-08
updated: 2026-06-13
type: concept
tags: [architecture, context-compression, session-management, persistence, comparison]
sources: [agent/context_compressor.py, hermes_state.py, run_agent.py]
confidence: high
---

Part of [[context-compressor-architecture]].

## Context Management Panorama

### Unlimited Conversation Turns

Hermes **does not limit conversation turns**. No `max_history`, no fixed turn truncation. All conversation history is kept in memory, maintained by the compressor's cyclic compression:

```text
Conversation starts → Messages accumulate → Reaches 50% of context window → Auto compress
                                              │
                                        Prune + Summarize + Reassemble
                                              │
                                        Continue accumulating → Reach 50% again → Compress again → ...
```

Theoretically supports infinite conversation. Each compression generates an iteratively updated summary, not re-summarizing from scratch.

### Session Splitting

During compression, the session is **split**, with the purpose of preserving complete original messages for `session_search` retrieval later.

```text
Before compression:
  session "abc" (DB already has msg 0-49 complete original messages)
  In-memory msg 2-40 about to be compressed into summary

After compression:
  session "abc" (ended, reason="compression")
    → DB msg 0-49 fully preserved ← session_search can find original content

  session "abc-2" (newly created, parent_session_id="abc")
    → Summary + tail messages + subsequent new messages
    → _last_flushed_db_idx reset to 0

Multiple compressions form a chain:
  abc → abc-2 → abc-3 → ...
  Each segment is complete, linked via parent_session_id chain for lineage
```

**Why not replace in-place?** If compressed messages overwrite the same session, the DB would have original messages in the first half and summaries in the second half — `session_search` would find inconsistent data. Splitting guarantees each session segment has complete, consistent content.

### Message Persistence Mechanism

Messages are **not written to DB in real-time one by one**, but batch-flushed at exit points:

```python
def _flush_messages_to_session_db(self, messages, conversation_history):
    # Incremental write: start from last watermark, only write new messages
    flush_from = max(start_idx, self._last_flushed_db_idx)
    for msg in messages[flush_from:]:
        db.append_message(session_id, role, content, ...)
    self._last_flushed_db_idx = len(messages)  # Update watermark
```

**Trigger timing** (20 call sites in code, covering all exit paths):

| Scenario | Guarantee |
|------|------|
| Conversation completes normally | ✅ Written |
| API error max retry exhausted | ✅ Written before giving up |
| User interrupt (Ctrl+C) | ✅ Written before interrupt |
| Interrupted during rate limit wait | ✅ Written |
| 413/context overflow compression failure | ✅ Written |
| Tool execution exception | ✅ Written |
| All fallback providers failed | ✅ Written |

**Watermark prevents duplicates**: `_last_flushed_db_idx` records the written position. Even if multiple exit paths repeatedly call `_persist_session()`, the same message won't be written twice (fixed issue #860).

```text
First flush:  messages[0:15] → DB,  watermark = 15
Second flush: messages[15:23] → DB, watermark = 23
Third flush:  messages[23:23] → skipped (no new messages)
```

## Configuration and Operations

### Configuration Parameters

```yaml
# config.yaml
compression:
  summary_provider: auto      # or openrouter, nous, custom
  summary_model: ""           # empty=auto-select
  threshold_percent: 0.50     # Trigger at 50% context usage
```

### Environment Variables

```bash
# Set specific model for compression tasks
export AUXILIARY_COMPRESSION_MODEL=claude-haiku-4-5
export CONTEXT_COMPRESSION_PROVIDER=openrouter
```

### Runtime Status

```python
compressor.get_status()
# Returns: {
#   "last_prompt_tokens": 45000,
#   "threshold_tokens": 65536,
#   "context_length": 131072,
#   "usage_percent": 34,
#   "compression_count": 2
# }
```

## Comparison with OpenClaw (Claude Code) Compression Mechanism

OpenClaw's compression implementation is in `src/agents/compaction.ts`, using a **chunked summarization** strategy, forming a stark contrast with Hermes's **three-stage preprocessing + single summarization**.

### Overall Architecture Differences

| Dimension | Hermes v3 | OpenClaw |
|------|-----------|----------|
| Overall strategy | Local preprocessing → boundary division → single LLM summary | Chunking + multiple LLM summaries (two paths, see below) |
| LLM call count | **1 time** (only on slimmed-down middle portion) | **Multiple** (rolling N times, or parallel N+1 times) |
| Preprocessing | MD5 dedup + Smart Collapse + argument truncation (zero tokens) | `stripToolResultDetails()` removes tool details (lightweight) |
| Chunking | No chunking, head-middle-tail three segments | Two chunking strategies (see below) |

OpenClaw actually has two compression paths (`src/agents/compaction.ts`):

- **`summarizeChunks` (rolling)**: Chunks by token limit, processes serially — chunk1 summary is passed as chunk2's `previousSummary`, rolling progressively. LLM called N times.
- **`summarizeInStages` (parallel+merge)**: `splitMessagesByTokenShare()` splits into N chunks (default `DEFAULT_PARTS=2`), each chunk summarized independently, then merged with `MERGE_SUMMARIES_INSTRUCTIONS`. LLM called N+1 times.

### Summary Template Comparison

**Hermes v3 (11 sections):**

```
Goal / Constraints & Preferences / Completed Actions (numbered+formatted) /
Active State / In Progress / Blocked / Key Decisions /
Resolved Questions / Pending User Asks / Relevant Files /
Remaining Work / Critical Context
```

**OpenClaw (5 sections):**

```
Decisions / Open TODOs / Constraints/Rules /
Pending user asks / Exact identifiers
```

Hermes template is more detailed (Active State, Relevant Files, numbered Completed Actions); OpenClaw template is more concise, but has an `Exact identifiers` section explicitly requiring preservation of IDs/URLs/hashes/ports and other literal values.

### Item-by-Item Comparison

| Dimension | Hermes v3 | OpenClaw |
|------|-----------|----------|
| Operation records | `Completed Actions` numbered list `N. ACTION target — outcome [tool: name]` | No dedicated section, merged into Decisions |
| Runtime state | `Active State` (branch, test status, running processes) | None |
| Exact value preservation | `Critical Context` section | `Exact identifiers` section (IDs/URLs/hashes/ports) |
| Unanswered question tracking | `Pending User Asks` + `Resolved Questions` (distinguishes answered/unanswered) | `Pending user asks` (only tracks unanswered) |
| File tracking | `Relevant Files` independent section | None, relies on Exact identifiers to preserve paths |
| Quality validation | None (trusts LLM output) | `auditSummaryQuality()` checks 5 sections, retries on failure, generates skeleton as fallback |
| Iterative update | "continue numbering" continues from old summary numbering | `previousSummary` passed into next chunk |
| Summary cap | Compressed content × 0.2, max 12K tokens | Hard 16,000 characters |
| Anti-thrashing | 2 consecutive <10% → skip | 6 skip reason categories (`already_compacted_recently` etc.) |
| Failure handling | RuntimeError 600s / transient 60s cooldown | 15-minute safety timeout + 3 retries + structured fallback |
| Tool pair repair | `_sanitize_tool_pairs()` patches orphan pairs | `repairToolUseResultPairing()` deletes orphans |
| Tail protection | Dynamic token budget + hard floor 3 messages | `DEFAULT_RECENT_TURNS_PRESERVE=3` (max 12) |
| Multilingual | No special handling | "Write summary in the primary language" |

### Respective Strengths

**Hermes advantages:**
- Local preprocessing (MD5 dedup + Smart Collapse) cuts 30-50% tokens before LLM; OpenClaw doesn't have this layer
- Single LLM call regardless of conversation length
- More detailed template (11 sections vs 5), continuing agent gets richer context

**OpenClaw advantages:**
- Quality validation closed loop (audit → retry → fallback skeleton); Hermes doesn't have this
- Chunking strategy naturally adapts to ultra-long conversations (single LLM input window is limited; chunking avoids overflow)
- `Exact identifiers` section explicitly preserves key literal values
- More granular skip reason classification (6 reasons), helpful for debugging

## See Also

- [[context-compressor-architecture]] — Overview and architectural principles
- [[context-compressor-core-components]] — Compression algorithm internals
