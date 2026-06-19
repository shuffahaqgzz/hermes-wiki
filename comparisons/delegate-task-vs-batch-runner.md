---
title: "Delegate Task vs Batch Runner"
created: 2026-06-13
updated: 2026-06-13
type: comparison
tags: [agent, delegation, batch, comparison, multi-agent]
sources: [tools/delegate_tool.py, batch_runner.py, run_agent.py, trajectory-and-data-generation.md, delegate-task.md]
confidence: high
---

Part of [[multi-agent-architecture]].

# Delegate Task vs Batch Runner

## Comparison Table

| Dimension | [[delegate-task]] | [[trajectory-and-data-generation]] |
|-----------|----------------------------------|--------------------------------------------------|
| **Purpose** | Parallel subtask execution within a live agent conversation — the parent agent delegates independent subtasks to child agents and collects summaries | Scaled training data production — runs a dataset of tasks to generate ShareGPT-format trajectories for model fine-tuning |
| **Trigger** | LLM tool call — the model decides autonomously during reasoning whether to delegate | CLI script (`python batch_runner.py --dataset_file=...`) — explicitly invoked by the operator |
| **Execution model** | `ThreadPoolExecutor(max_workers=3)` — lightweight in-process threads; max 3 concurrent children | `multiprocessing.Pool` — true OS-level multi-process parallelism; batch size configurable |
| **Isolation level** | **Partial isolation**: child agent has blank conversation history and invisible reasoning, but shares parent's working directory, credential pool, and platform reference. Can write files visible to other children and the parent. | **Full process isolation**: each worker is an independent process. No shared state except the output JSONL files on disk. `skip_context_files=True` and `skip_memory=True` by default. |
| **Toolset control** | Child tools = (user-specified ∩ parent-available) − `DELEGATE_BLOCKED_TOOLS` (delegate_task, clarify, memory, send_message, execute_code) | Configurable via `toolset_distributions.py` — probability-weighted random toolset sampling per task |
| **Nesting** | Supports nested delegation up to `max_spawn_depth` (default 1, configurable 2–3) with `orchestrator` role | Flat — no nesting; each task runs independently |
| **Resumability** | No — if the conversation ends, in-flight children are interrupted | Yes — checkpoint mechanism with `--resume` flag |
| **Result handling** | Parent receives a structured JSON summary per child: status, summary, api_calls, duration, tokens, tool_trace. **Intermediate reasoning is opaque.** | Full trajectory saved as ShareGPT-format JSONL. Every tool call, reasoning step, and tool result is recorded for training consumption. |
| **Use cases** | Parallel coding tasks (fix bug + refactor + write tests simultaneously), research queries, heterogeneous orchestration via ACP (e.g. delegate to Claude Code) | Batch-generate tool-calling training data, RL environment integration via Atropos, debugging single trajectories with `--save_trajectories` |
| **Overhead** | Low — threads share memory space; child agents inherit model/provider/API key from parent. Credential pool rotation synced within same provider. | High — separate processes with independent interpreters; each task spawns a full `AIAgent` instance. Checkpoint writes add I/O overhead. |
| **Concurrency limit** | `MAX_CONCURRENT_CHILDREN = 3` (hardcoded lower bound; configurable upward) | Configurable via `--batch_size` (e.g. 10, 50, 100) |
| **Visibility to user** | Results returned inline in the conversation; user sees the summary | Results written to disk (`trajectory_samples.jsonl`); user interacts via CLI output only |
| **Default state** | Always available in any agent conversation | Off by default (`save_trajectories=False`); must be explicitly enabled |
| **Heterogeneous agents** | Yes — ACP protocol supports delegating to external agents (e.g. Claude Code) via `acp_command`/`acp_args` | No — all workers use the same Hermes agent runtime |

## Key Architectural Differences

### Delegate Task is conversational; Batch Runner is industrial

`delegate_task` is a **runtime tool** — the LLM invokes it like `read_file` or `web_search`, deciding on its own that a subtask is worth delegating. It operates within a live conversation and returns results that the parent agent uses to continue reasoning.

`batch_runner.py` is a **standalone pipeline** — an operator points it at a JSONL dataset and it grinds through tasks in parallel, writing training data. It has no conversation context and no interactive feedback loop.

### Isolation trade-off

Delegate Task's partial isolation (shared filesystem, shared credential pool) enables **cross-agent file coordination** — concurrent child agents writing to the same codebase won't lose patches. But it also means child agents can see each other's file changes.

Batch Runner's full process isolation means zero interference between tasks, which is critical for **data quality** — each trajectory must be independent and reproducible for training purposes.

### Result richness

Delegate Task returns a **summary** — the parent agent only knows *what* was accomplished, not *how*. This is by design: keeping child agent reasoning opaque prevents context pollution.

Batch Runner saves the **full trajectory** — every `<think>` block, every `<tool_call>`, every `<tool_response>`. This is essential for SFT (supervised fine-tuning) training where the model needs to learn the reasoning process, not just the outcome.

## Verdict

Choose **Delegate Task** when you need the agent to intelligently divide work within a conversation — it's the runtime's built-in parallelism primitive, optimized for low overhead and seamless integration with the agent's reasoning loop.

Choose **Batch Runner** when you need to generate large volumes of high-quality training data from a predefined task dataset — it's an offline production tool optimized for throughput, resumability, and complete trajectory capture.

They solve fundamentally different problems: **delegation is about agent intelligence**; **batch running is about data infrastructure**.
