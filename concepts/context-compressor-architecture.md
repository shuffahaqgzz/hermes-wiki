---
title: Context Compressor Architecture
created: 2026-04-08
updated: 2026-04-17
type: concept
tags: [architecture, module, component, agent, context-compression]
sources: [agent/context_engine.py, agent/context_compressor.py, run_agent.py, hermes_state.py, plugins/context_engine/__init__.py]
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

#### Old Version (v2) vs New Version (v3) Execution Comparison

**Old version had only one step**: tokens reach threshold → send intermediate conversation as-is to LLM for summarization → replace. The problem is tool outputs are often several KB (`npm test` 200 lines, `read_file` reading entire files), feeding all of it to the LLM for summarization **makes the summarization itself very token-expensive**; same file read 5 times means 5 complete copies; poor compression results trigger repeatedly, each time calling LLM for nothing.

**New version three phases**: Phase 1 is zero-cost local operations (string hashing, regex replacement, truncation), often cutting 30-50% of tokens alone. Phase 3's LLM call processes much less data as a result. Combined with the anti-thrashing mechanism (stop after 2 consecutive ineffective compressions), both the total number of LLM calls and the input size per call are significantly reduced.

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

## Core Components

### 1. Token Budget Management

```python
class ContextCompressor:
    def __init__(self, model, threshold_percent=0.50):
        self.context_length = get_model_context_length(model)
        self.threshold_tokens = int(self.context_length * 0.50)  # 50% trigger
        self.tail_token_budget = int(self.threshold_tokens * 0.20)  # Tail budget
        self.max_summary_tokens = min(int(self.context_length * 0.05), 12_000)  # Summary cap
```

**Scaling design**: Tail budget and summary cap are proportional to the model's context window; larger window models get richer summaries.

### 2. Tool Output Pruning (Three-Stage Preprocessing)

`_prune_old_tool_results()` now does three things, all without calling LLM:

**Pass 1 — MD5 deduplication**: Identical tool results (>200 chars, non-multimodal) are deduplicated by MD5 hash, keeping only the latest copy; old copies are replaced with:
```
[Duplicate tool output — same content as a more recent call]
```
Typical scenario: repeatedly reading the same file, or repeatedly searching the same pattern.

**Pass 2 — Smart Collapse** (2026-04-14): Looks up tool name + arguments by `tool_call_id`, generates an **informative 1-line summary** replacing the old generic placeholder. Different tools have different templates:

```text
[terminal] ran `npm test` -> exit 0, 47 lines output
[read_file] read config.py from line 1 (1,200 chars)
[search_files] content search for 'compress' in agent/ -> 12 matches
[patch] replace in config.py (1,500 chars result)
[web_search] query='cache control' (5,200 chars result)
[delegate_task] 'refactor auth module' (8,400 chars result)
[memory] save on long-term
```

Compared to the old `_PRUNED_TOOL_PLACEHOLDER`, summaries preserve **specific commands / file paths / result sizes**, so the model still knows "what was done before" when reviewing history. Built-in templates cover terminal / read_file / write_file / search_files / patch / browser_* / web_search / web_extract / delegate_task / execute_code / skill_* / vision_analyze / memory / todo / clarify / text_to_speech / cronjob / process; other tools use a generic fallback.

**Pass 3 — tool_call argument truncation**: If `tool_calls.function.arguments` in assistant messages exceeds 500 chars, truncate to first 200 chars + `...[truncated]`. Fixes the scenario where `write_file(content=50KB)` calls still occupy context even after tool results are pruned.

**Multimodal protection**: All three Passes detect `isinstance(content, list)` and skip multimodal messages to avoid breaking image/audio content.

### 3. Summary Budget Calculation

```python
def _compute_summary_budget(turns_to_summarize):
    content_tokens = estimate_messages_tokens_rough(turns_to_summarize)
    budget = int(content_tokens * 0.20)  # Compress to 20%
    return max(2000, min(budget, self.max_summary_tokens))
```

**Design**: Summary budget is proportional to content being compressed, but bounded by upper and lower limits.

### 4. Serialization to Summary Text

```python
def _serialize_for_summary(turns):
    """
    Serialize conversation turns to labeled text:
    [TOOL RESULT xxx]: content (truncated to 3000 chars: first 2000 + ... + last 800)
    [ASSISTANT]: content + [Tool calls: tool_name(args), ...]
    [USER]: content (truncated to 3000 chars)
    """
```

**Key**: Includes tool call names and arguments, enabling the summarizer to preserve specific file paths, commands, and outputs.

### 5. Structured Summary Generation

#### First Compression (v3 action-log template, 2026-04-14)

```text
## Goal
[What the user wants to accomplish]

## Constraints & Preferences
[User preferences, coding style, constraints, important decisions]

## Completed Actions
[Numbered action list, each in format: N. ACTION target — outcome [tool: name]
Examples:
1. READ config.py:45 — found `==` should be `!=` [tool: read_file]
2. PATCH config.py:45 — changed `==` to `!=` [tool: patch]
3. TEST `pytest tests/` — 3/50 failed: test_parse, test_validate, test_edge [tool: terminal]
Requires specifics: file paths, commands, line numbers, results must all be preserved]

## Active State
[Current working state:
- Working directory and branch
- Modified/created files with brief descriptions
- Test status (X/Y passing)
- Running processes or servers
- Key environment information]

## In Progress
[Work in progress when compression triggered]

## Blocked
[Unresolved blockers/errors, including full error messages]

## Key Decisions
[Important technical decisions and their WHY]

## Resolved Questions
[Questions the user asked that were already answered — include the answer to avoid the next agent repeating it]

## Pending User Asks
[Questions the user asked but haven't been answered yet]

## Remaining Work
[Incomplete tasks]

## Relevant Files
[Files read/modified/created]

## Critical Context
[Specific values, error messages, configuration details, and other information that must not be lost]
```

#### v2 Summary Template (old version, for comparison reference)

```text
## Goal
[What the user is trying to accomplish]

## Constraints & Preferences
[User preferences, coding style, constraints, important decisions]

## Progress
### Done
[Completed work — include specific file paths, commands run, results obtained]
### In Progress
[Work currently underway]
### Blocked
[Any blockers or issues encountered]

## Key Decisions
[Important technical decisions and why they were made]

## Resolved Questions
[Questions the user asked that were ALREADY answered — include the answer]

## Pending User Asks
[Questions or requests from the user that have NOT yet been answered]

## Relevant Files
[Files read, modified, or created — with brief note on each]

## Remaining Work
[What remains to be done — framed as context, not instructions]

## Critical Context
[Any specific values, error messages, configuration details]

## Tools & Patterns
[Which tools were used, how they were used effectively, and any tool-specific discoveries]
```

#### v2 → v3 Prompt Differences Item by Item

| Section | v2 | v3 | Reason for Change |
|------|----|----|----------|
| Completion record | `## Progress > ### Done` free text | `## Completed Actions` forced numbering + fixed format `N. ACTION target — outcome [tool: name]` | Free text easily produces vague descriptions ("modified some files"); numbered format forces LLM to give specific paths, commands, line numbers |
| Format examples | None | Gave 3 examples (READ/PATCH/TEST) | Few-shot guides LLM to follow the format |
| Current state | No independent section, info scattered in Progress | New `## Active State` (working directory, branch, modified files, test status, running processes) | The continuing agent most needs "where am I now, what's the status"; old version had no clear place for this |
| Tool patterns | `## Tools & Patterns` independent section | **Removed**, tool info merged into Completed Actions' `[tool: name]` | Tools are bound to operations themselves; separate section is redundant and wastes tokens |
| Specificity requirement | "Be specific — include file paths, command outputs, error messages, and concrete values" | "Be CONCRETE — include file paths, command outputs, error messages, **line numbers**, and specific values. **Avoid vague descriptions like 'made some changes' — say exactly what changed.**" | Explicitly prohibits vague descriptions, adds line numbers requirement |
| Iterative update | "ADD new progress. Move from 'In Progress' to 'Done'" | "ADD new completed actions to numbered list **(continue numbering)**. Update 'Active State' to reflect current state. **Remove information only if it is clearly obsolete.**" | "continue numbering" prevents numbering reset on each compression causing info loss; "only if clearly obsolete" prevents over-deletion |
| Summary budget | `max_tokens = budget × 2` | `max_tokens = budget × 1.3` | 2× too lenient causing summary bloat, 1.3× more compact |

**Core design philosophy**: v2's template gave the LLM too much freedom, resulting in unstable output quality; v3 uses forced numbering, specific examples, and explicit prohibitions to turn "how to write a summary" from open-ended to fill-in-the-blank, making compression output more predictable and information-dense.

#### Preamble (Role Definition) — Same in Both Versions

```text
You are a summarization agent creating a context checkpoint.
Your output will be injected as reference material for a DIFFERENT
assistant that continues the conversation.
Do NOT respond to any questions or requests in the conversation —
only output the structured summary.
Do NOT include any preamble, greeting, or prefix.
```

Inspiration: OpenCode's "do not respond to any questions" + Codex's "another language model" framing. Unchanged between versions.

#### Iterative Update

When a previous summary exists, the Prompt becomes:

```text
PREVIOUS SUMMARY: [old summary]
NEW TURNS TO INCORPORATE: [new turns]

Update the summary, preserving all still-useful old information.
ADD new completed actions to the numbered list (continue numbering).
Move "In Progress" to "Completed Actions" (when completed).
Move answered questions to "Resolved Questions".
Update "Active State" to reflect current state.
Only remove information when clearly obsolete.
```

### 6. Adaptive Failure Cooldown Mechanism

```python
_SUMMARY_FAILURE_COOLDOWN_SECONDS = 600   # 10 minutes, for no provider
_TRANSIENT_COOLDOWN_SECONDS      = 60    # 1 minute, for transient errors

def _generate_summary(self, turns):
    if time.monotonic() < self._summary_failure_cooldown_until:
        return None  # Skip during cooldown

    try:
        response = call_llm(task="compression", ...)
        self._summary_failure_cooldown_until = 0.0  # Reset on success
    except RuntimeError:
        # No provider configured — won't self-recover within 10 minutes
        self._summary_failure_cooldown_until = time.monotonic() + 600
    except Exception:
        # Transient error (timeout/rate-limit/network) — short cooldown for quick retry
        self._summary_failure_cooldown_until = time.monotonic() + 60
```

**Design considerations** (2026-04-14 improvement): Distinguishes two failure types — `RuntimeError` indicates configuration issues with 10-minute long cooldown; other exceptions default to transient issues with 60-second short cooldown, allowing compression to recover faster from brief failures.

### 6b. Anti-Thrashing Protection (2026-04-14)

```python
def should_compress(self, prompt_tokens=None) -> bool:
    if tokens < self.threshold_tokens:
        return False
    # 2 consecutive compressions saved <10%, skip this time
    if self._ineffective_compression_count >= 2:
        logger.warning(
            "Compression skipped — last %d compressions saved <10%% each. "
            "Consider /new to start a fresh session, or /compress <topic> ..."
        )
        return False
    return True
```

After each compression, calculates actual savings percentage based on `saved_estimate / display_tokens`:
- `>= 10%` → reset `_ineffective_compression_count = 0`
- `< 10%`  → `_ineffective_compression_count += 1`

**Problem solved**: In some scenarios (tail + head + summary itself are already large), compression can only squeeze out 1-2 messages, triggering every round but being nearly useless, forming a compression thrashing loop. After two consecutive ineffective compressions, it gives up and prompts the user to `/new` or `/compress <topic>` for manual handling.

### 7. Tool Call Pair Integrity Guarantee

```python
def _sanitize_tool_pairs(messages):
    """
    Fix orphaned tool_call / tool_result pairs after compression:
    
    Failure mode 1: Tool result references a call_id whose assistant tool_call was removed
    → API error "No tool call found for function call output..."
    → Solution: Delete orphan results
    
    Failure mode 2: Assistant has tool_calls but corresponding results were discarded
    → API error "every tool_call must be followed by a tool result..."
    → Solution: Insert stub result "[Result from earlier conversation]"
    """
```

**Importance**: Without fixing, the API rejects the entire message list, causing compression failure.

### 8. Boundary Alignment

```python
def _align_boundary_forward(messages, idx):
    """If boundary falls on a tool result, push forward to a non-tool message"""

def _align_boundary_backward(messages, idx):
    """If boundary falls in the middle of a tool call/result group, pull back to fully include the group"""
```

**Prevents data loss**: Avoids splitting assistant + tool_results groups; otherwise `_sanitize_tool_pairs` would remove tail orphan results causing silent data loss.

**v0.10.0 fix**: Added `_ensure_last_user_message_in_tail()` method, called at the end of `_find_tail_cut_by_tokens`, ensuring **the last user message always stays in the tail**. Previously in some scenarios, compression would push the user's active task instructions into the summary region, causing the agent to lose current task context, stall, or repeat already-completed work (#10896).

### 9. Tail Token Budget Protection

```python
def _find_tail_cut_by_tokens(messages, head_end, token_budget):
    # Hard floor: protect at least 3 tail messages
    min_tail = min(3, n - head_end - 1)
    
    # Soft ceiling: allow 1.5x budget overshoot to avoid cutting in the middle of oversized messages
    soft_ceiling = int(token_budget * 1.5)
    
    # Accumulate from end backwards until exceeding soft_ceiling and min_tail is satisfied
    # If budget insufficient to cover min_tail → fall back to n - min_tail (force protect 3 messages)
    # If budget covers everything → force cut after head to ensure compression still executes
```

Key change (2026-04-09): Changed from fixed message count protection to **token budget + hard floor min_tail=3**, more reasonable for both long and short messages.

### 10. Summary Role Selection

```python
# When inserting summary message, choose appropriate role to avoid consecutive same-role messages
if last_head_role in ("assistant", "tool"):
    summary_role = "user"
else:
    summary_role = "assistant"

# If chosen role conflicts with tail, try flipping
# If both roles would cause conflict → merge into the first tail message
```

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
