---
title: Context Compressor — Core Components
created: 2026-04-08
updated: 2026-06-13
type: concept
tags: [architecture, module, context-compression, components, algorithm]
sources: [agent/context_compressor.py, plugins/context_engine/__init__.py]
confidence: high
---
Part of [[context-compressor-architecture]].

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
`_prune_old_tool_results()` does three things without calling LLM:

**Pass 1 — MD5 deduplication**: Identical tool results (>200 chars, non-multimodal) are deduplicated by MD5 hash, keeping only the latest copy; old copies replaced with `[Duplicate tool output — same content as a more recent call]`. Typical scenario: repeatedly reading the same file, or repeatedly searching the same pattern.
**Pass 2 — Smart Collapse** (2026-04-14): Looks up tool name + arguments by `tool_call_id`, generates an **informative 1-line summary** replacing the old generic placeholder:
```text
[terminal] ran `npm test` -> exit 0, 47 lines output
[read_file] read config.py from line 1 (1,200 chars)
[search_files] content search for 'compress' in agent/ -> 12 matches
[patch] replace in config.py (1,500 chars result)
[web_search] query='cache control' (5,200 chars result)
[delegate_task] 'refactor auth module' (8,400 chars result)
[memory] save on long-term
```
Compared to old `_PRUNED_TOOL_PLACEHOLDER`, summaries preserve **specific commands / file paths / result sizes**, so the model still knows "what was done before." Built-in templates cover terminal / read_file / write_file / search_files / patch / browser_* / web_search / web_extract / delegate_task / execute_code / skill_* / vision_analyze / memory / todo / clarify / text_to_speech / cronjob / process; other tools use a generic fallback.
**Pass 3 — tool_call argument truncation**: If `tool_calls.function.arguments` exceeds 500 chars, truncate to first 200 chars + `...[truncated]`. Fixes `write_file(content=50KB)` calls still occupying context after result pruning.
**Multimodal protection**: All three Passes detect `isinstance(content, list)` and skip multimodal messages to avoid breaking image/audio content.
### 3. Summary Budget Calculation
```python
def _compute_summary_budget(turns_to_summarize):
    content_tokens = estimate_messages_tokens_rough(turns_to_summarize)
    budget = int(content_tokens * 0.20)  # Compress to 20%
    return max(2000, min(budget, self.max_summary_tokens))
```
**Design**: Summary budget is proportional to content being compressed, bounded by upper and lower limits.
### 4. Serialization to Summary Text
```python
def _serialize_for_summary(turns):
    """Serialize conversation turns to labeled text:
    [TOOL RESULT xxx]: content (truncated to 3000 chars: first 2000 + ... + last 800)
    [ASSISTANT]: content + [Tool calls: tool_name(args), ...]
    [USER]: content (truncated to 3000 chars)"""
```
**Key**: Includes tool call names and arguments, enabling the summarizer to preserve specific file paths, commands, and outputs.
### 5. Structured Summary Generation
#### First Compression (v3 action-log template, 2026-04-14)
```text
## Goal — What the user wants to accomplish
## Constraints & Preferences — User preferences, coding style, constraints, important decisions
## Completed Actions — Numbered list: N. ACTION target — outcome [tool: name]
  1. READ config.py:45 — found `==` should be `!=` [tool: read_file]
  2. PATCH config.py:45 — changed `==` to `!=` [tool: patch]
  3. TEST `pytest tests/` — 3/50 failed: test_parse, test_validate, test_edge [tool: terminal]
  Requires: file paths, commands, line numbers, results must all be preserved
## Active State — Working directory, branch, modified/created files, test status, running processes, key env info
## In Progress — Work in progress when compression triggered
## Blocked — Unresolved blockers/errors, including full error messages
## Key Decisions — Important technical decisions and their WHY
## Resolved Questions — Already-answered questions with answers (to avoid next agent repeating)
## Pending User Asks — Questions the user asked but haven't been answered yet
## Remaining Work — Incomplete tasks
## Relevant Files — Files read/modified/created
## Critical Context — Specific values, error messages, config details that must not be lost
```

#### v2 Summary Template (previous version, for reference)
The v2 template used `## Progress > ### Done/In Progress/Blocked` sections with free text, plus a separate `## Tools & Patterns` section. Compared to v3: no forced numbering, no format examples, no `## Active State`, no explicit prohibition on vague descriptions, and a more lenient 2× summary budget multiplier.

#### v2 → v3 Prompt Differences

| Section | v2 | v3 | Reason |
|---------|----|----|--------|
| Completion record | `## Progress > ### Done` free text | `## Completed Actions` forced numbering `N. ACTION target — outcome [tool: name]` | Free text produces vague descriptions; numbered format forces specific paths, commands, line numbers |
| Format examples | None | Gave 3 examples (READ/PATCH/TEST) | Few-shot guides LLM to follow the format |
| Current state | No independent section, info scattered in Progress | New `## Active State` (working directory, branch, modified files, test status, running processes) | Continuing agent most needs "where am I now, what's the status" |
| Tool patterns | `## Tools & Patterns` independent section | **Removed**, merged into Completed Actions' `[tool: name]` | Tools bound to operations; separate section is redundant and wastes tokens |
| Specificity | "Be specific — include file paths, command outputs, error messages, and concrete values" | "Be CONCRETE — include file paths, command outputs, error messages, **line numbers**, and specific values. **Avoid vague descriptions like 'made some changes' — say exactly what changed.**" | Explicitly prohibits vague descriptions, adds line numbers requirement |
| Iterative update | "ADD new progress. Move from 'In Progress' to 'Done'" | "ADD new completed actions to numbered list **(continue numbering)**. Update 'Active State'. **Remove only if clearly obsolete.**" | "continue numbering" prevents reset on each compression; "only if clearly obsolete" prevents over-deletion |
| Summary budget | `max_tokens = budget × 2` | `max_tokens = budget × 1.3` | 2× too lenient causing summary bloat, 1.3× more compact |

**Core philosophy**: v2's template gave the LLM too much freedom, resulting in unstable output quality; v3 uses forced numbering, specific examples, and explicit prohibitions to turn "how to write a summary" from open-ended to fill-in-the-blank, making compression output more predictable and information-dense.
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
        self._summary_failure_cooldown_until = time.monotonic() + 600  # No provider — 10 min cooldown
    except Exception:
        self._summary_failure_cooldown_until = time.monotonic() + 60  # Transient error — 1 min cooldown
```
**Design** (2026-04-14): Distinguishes two failure types — `RuntimeError` indicates configuration issues with 10-minute cooldown; other exceptions default to transient issues with 60-second cooldown for faster recovery.

### 6b. Anti-Thrashing Protection (2026-04-14)
```python
def should_compress(self, prompt_tokens=None) -> bool:
    if tokens < self.threshold_tokens:
        return False
    if self._ineffective_compression_count >= 2:
        logger.warning(
            "Compression skipped — last %d compressions saved <10%% each. "
            "Consider /new to start a fresh session, or /compress <topic> ..."
        )
        return False
    return True
```
After each compression, calculates savings percentage based on `saved_estimate / display_tokens`: `>= 10%` → reset count; `< 10%` → increment count. **Problem solved**: When tail + head + summary are already large, compression can only squeeze 1-2 messages each round (thrashing loop). After two consecutive ineffective compressions, it stops and prompts user to `/new` or `/compress <topic>`.

### 7. Tool Call Pair Integrity Guarantee
```python
def _sanitize_tool_pairs(messages):
    """Fix orphaned tool_call / tool_result pairs after compression:
    Mode 1: Tool result references removed assistant tool_call → delete orphan results
    Mode 2: Assistant tool_calls with discarded results → insert stub "[Result from earlier conversation]"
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

**v0.10.0 fix**: Added `_ensure_last_user_message_in_tail()` method, called at the end of `_find_tail_cut_by_tokens`, ensuring **the last user message always stays in the tail**. Previously, compression could push user's active task instructions into the summary region, causing the agent to lose current task context, stall, or repeat already-completed work (#10896).

### 9. Tail Token Budget Protection
```python
def _find_tail_cut_by_tokens(messages, head_end, token_budget):
    min_tail = min(3, n - head_end - 1)       # Hard floor: protect at least 3 tail messages
    soft_ceiling = int(token_budget * 1.5)     # Soft ceiling: allow 1.5x overshoot
    # Accumulate from end backwards until exceeding soft_ceiling and min_tail satisfied
    # If budget insufficient → fall back to n - min_tail (force protect 3 messages)
    # If budget covers everything → force cut after head to ensure compression executes
```
Key change (2026-04-09): Changed from fixed message count protection to **token budget + hard floor min_tail=3**, more reasonable for both long and short messages.

### 10. Summary Role Selection
```python
# Choose appropriate role to avoid consecutive same-role messages
if last_head_role in ("assistant", "tool"):
    summary_role = "user"
else:
    summary_role = "assistant"
# If chosen role conflicts with tail, try flipping; if both conflict → merge into first tail message
```

## See Also
- [[context-compressor-architecture]] — Overview and architectural principles
- [[context-compressor-context-management]] — Context management, configuration, and comparisons
