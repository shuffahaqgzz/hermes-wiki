---
title: Large Tool Result Handling and Context Protection
created: 2026-04-07
updated: 2026-06-13
type: concept
tags: [architecture, context-management, performance]
sources: [tools/tool_result_storage.py, tools/budget_config.py, run_agent.py]
confidence: high

---

# Large Tool Result Handling and Context Protection

## Design Principles

Tools can return large results (e.g., `search_files` searching an entire codebase, `terminal` executing commands with long output). If placed directly into conversation history, they would rapidly consume the context window. Hermes implements an **intelligent persistence mechanism** that saves large results to disk while retaining only previews.

## Three-Layer Overflow Protection

Large tool results are protected through three progressive layers (`tools/tool_result_storage.py` + `tools/budget_config.py`):

```text
Layer 1: In-tool truncation   — Each tool pre-truncates its own output (search_files, etc.)
Layer 2: Single result persist — Over 100K chars → writes to sandbox disk, context keeps only 1.5K preview
Layer 3: Turn aggregate budget — All results in a single turn exceed 200K total → largest overflow to disk
```

### Threshold Configuration (`tools/budget_config.py`)

```python
DEFAULT_RESULT_SIZE_CHARS  = 100_000   # Layer 2: Single result persistence threshold
DEFAULT_TURN_BUDGET_CHARS  = 200_000   # Layer 3: Turn aggregate limit
DEFAULT_PREVIEW_SIZE_CHARS = 1_500     # Inline preview size after persistence

# read_file is pinned to ∞, prevents "persistence→reads→re-persistence" death loop
PINNED_THRESHOLDS = {"read_file": float("inf")}
```

Threshold resolution priority: `PINNED_THRESHOLDS > tool_overrides > registry per-tool > default`

### Layer 2: Single Result Persistence (`maybe_persist_tool_result()`)

After a tool returns, if output exceeds threshold:
1. Via `env.execute()`, writes full result to sandbox at `/tmp/hermes-results/{tool_use_id}.txt`
2. Context content replaced with `<persisted-output>` tag containing 1,500 char preview + file path
3. Agent can access full output via `read_file`
4. Falls back to inline truncation if sandbox write fails

### Layer 3: Turn Aggregate Budget (`enforce_turn_budget()`)

If multiple medium-sized results within a single turn exceed 200K chars total:
- Sort non-persisted results by size descending
- Overflow to disk one by one until total is under budget

This layer catches the "each individual result is under limit but combined total exceeds limit" scenario.

## Context Window Protection

Beyond tool result persistence, Hermes protects the context window through several mechanisms:

- **Preflight compression**: Proactively compresses conversation history before API calls when tokens exceed the threshold
- **413 error handling**: Detects "payload too large" errors and triggers compression retry
- **Context length error detection**: Heuristic detection of context overflow from various error messages, including generic 400 errors and server disconnects
- **429 long context tier error**: Handles Anthropic subscription tier limits for long context requests

See [[large-tool-result-handling-context-protection]] for implementation details including code samples.

## Safe Stdio and Text Sanitization

Hermes includes runtime safety mechanisms for output handling:

- **Safe stdio writer**: Wraps stdout/stderr to catch broken pipe errors in systemd/Docker environments
- **Surrogate character cleanup**: Replaces invalid UTF-8 surrogates (from clipboard paste) that would crash JSON serialization
- **Budget warning cleanup**: Removes turn-scoped budget warnings from history to prevent GPT models from misinterpreting them as instructions

See [[large-tool-result-handling-context-protection]] for implementation details.

## Excellence Analysis

### Context Savings

| Scenario | Without Protection | With Protection | Savings |
|------|--------|--------|------|
| Large search output | 100K chars | 1.5K + file reference | ~98.5% |
| Long terminal output | 50K chars | 1.5K + file reference | ~97% |
| Preflight compression | Wait for API error | Proactive compression | Avoid failure |

### Comparison with Other Agent Frameworks

| Feature | Hermes | Cursor | OpenCode |
|------|--------|--------|----------|
| Large result fileization | ✅ Automatic | ✅ Automatic | ❌ Truncation |
| Configurable thresholds | ✅ BudgetConfig | ❌ Fixed | N/A |
| Preflight compression | ✅ | ✅ | ❌ |
| Surrogate cleanup | ✅ | ❌ | ❌ |
| Budget warning cleanup | ✅ | N/A | N/A |
| Safe stdio | ✅ | N/A | N/A |

## Related Pages

- [[large-tool-result-handling-context-protection]] — Context window protection, safe stdio, and text sanitization implementation
- [[context-compressor-architecture]] — Context compression and preflight compression mechanism
- [[parallel-tool-execution]] — Scenarios where parallel tool execution produces large results
- [[model-tools-dispatch]] — Tool results go through unified format processing

## Related Files

- `tools/tool_result_storage.py` — Three-layer overflow protection (Layer 2 + Layer 3)
- `tools/budget_config.py` — Threshold configuration and priority resolution
- `run_agent.py` — Surrogate cleanup, budget warning cleanup
- `agent/context_compressor.py` — Context compression
