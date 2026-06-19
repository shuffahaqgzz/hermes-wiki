---
title: Trajectory Storage and Training Data Generation
created: 2026-04-07
updated: 2026-04-14
type: concept
tags: [architecture, data-generation, training, trajectory, batch-runner]
sources: [agent/trajectory.py, batch_runner.py, toolset_distributions.py, environments/, run_agent.py]
confidence: high

---

# Trajectory Storage and Training Data Generation

## What This System Solves

The Hermes repository ships with a **training data production infrastructure** (disabled by default, must be explicitly enabled). Core idea: have the Agent execute real tasks and save the conversation (with tool calls and reasoning) in a standard format for Nous Research to train the next generation of tool-calling models. Daily usage does not involve this feature at all.

```
Batch task dataset (JSONL)
    ↓ batch_runner.py (multi-process parallel execution)
AIAgent really executes each task
    ↓ save_trajectories=True
Conversation trajectory format conversion (ShareGPT format)
    ↓ trajectory.py
JSONL training data
    ↓ environments/ + Atropos
RL reinforcement learning training
```

## When Would You Use This

| Scenario | Description |
|----------|-------------|
| **Nous Research internal** | Batch generate tool-calling training data, iterate on the Hermes model series |
| **Model fine-tuning** | When training your own tool-calling model, use batch_runner to generate high-quality SFT data |
| **One-off debugging** | `--save_trajectories` saves a single conversation trajectory for analyzing Agent behavior |
| **RL training** | Plug into the Atropos framework via environments/ for reinforcement learning |
| **Daily usage** | Off by default (`save_trajectories=False`); does not affect normal conversations |

## Trajectory Saving (trajectory.py)

When `save_trajectories=True`, trajectories are saved automatically at the end of every conversation.

**Trigger location**: the `_save_trajectory()` method in `run_agent.py` (line 2358), invoked at the end of `run_conversation()`.

**Output format**: ShareGPT-format JSONL. Each record contains:

```json
{
  "conversations": [
    {"from": "system", "value": "You are a function calling AI model..."},
    {"from": "human", "value": "user question"},
    {"from": "gpt", "value": "<think>\nreasoning process\n</think>\n<tool_call>\n{...}\n</tool_call>"},
    {"from": "tool", "value": "<tool_response>\n{...}\n</tool_response>"},
    {"from": "gpt", "value": "<think>\n...\n</think>\nfinal answer"}
  ],
  "timestamp": "2026-04-14T...",
  "model": "qwen3.6-plus",
  "completed": true
}
```

**Output files**:
- Successful conversations → `trajectory_samples.jsonl`
- Failed conversations → `failed_trajectories.jsonl`

### Format Conversion Details

`_convert_to_trajectory_format()` (`run_agent.py:2193`) converts the internal OpenAI format to the training format:

| Conversion Rule | Description |
|-----------------|-------------|
| `role: assistant` → `from: gpt` | Role mapping |
| `role: user` → `from: human` | Role mapping |
| `role: tool` → `from: tool` | Tool results wrapped in `<tool_response>` XML |
| reasoning field → `<think>` tags | Native chain-of-thought preserved |
| `<REASONING_SCRATCHPAD>` → `<think>` | Non-native reasoning unified into the same format |
| No reasoning content → empty `<think></think>` | Ensures every gpt turn has a consistent format for training |
| tool_calls → `<tool_call>` XML | Tool calls wrapped in XML |

## Batch Runner (batch_runner.py)

The core component for scaled data generation, 1287 lines.

**Usage**:

```bash
# Basic usage: batch execution from a dataset
python batch_runner.py --dataset_file=data.jsonl --batch_size=10 --run_name=my_run

# Resume an interrupted run
python batch_runner.py --dataset_file=data.jsonl --batch_size=10 --run_name=my_run --resume

# Specify toolset distribution
python batch_runner.py --dataset_file=data.jsonl --batch_size=10 --run_name=my_run --distribution=image_gen
```

**Key features**:

| Feature | Implementation |
|---------|----------------|
| Parallel execution | `multiprocessing.Pool` (not a thread pool), true multi-process |
| Resumable runs | Checkpoint mechanism; `--resume` after an interruption |
| Toolset sampling | Random toolset selection by probability distribution via `toolset_distributions.py` |
| Auto trajectory saving | Each subtask uses `save_trajectories=True`, `skip_context_files=True` |
| Tool statistics | Aggregates tool usage statistics across all batches |
| HuggingFace compatible | Output JSONL schema is normalized, can be uploaded directly to HF datasets |

### Toolset Distribution (toolset_distributions.py)

Controls which tool combinations are enabled during data generation and their probability of appearing:

```python
DISTRIBUTIONS = {
    "default": {...},        # All tools 100%
    "image_gen": {...},      # Emphasis on image generation tools
    "web_research": {...},   # Emphasis on web search tools
    ...
}
```

This allows targeted generation of training data for specific tool combinations.

### Data Generation Config Examples

The `datagen-config-examples/` directory provides ready-made configs:

```
trajectory_compression.yaml    # Trajectory compression config
web_research.yaml              # Web research task config
run_browser_tasks.sh           # Browser task batch script
example_browser_tasks.jsonl    # Sample browser task dataset
```

## RL Training Environments (environments/)

Reinforcement learning environments integrated with the Tinker-Atropos framework:

| Environment | Purpose |
|-------------|---------|
| `hermes_base_env.py` | Base Agent environment |
| `agentic_opd_env.py` | Agentic interaction environment |
| `web_research_env.py` | Web research task environment |
| `terminal_test_env/` | Terminal command testing environment |
| `hermes_swe_env/` | Software engineering task environment |
| `tool_call_parsers/` | Tool call parsers |
| `agent_loop.py` | Bridge between the Agent loop and the environment |

## Do Regular Users Need to Care?

**Generally no.** The whole system is off by default and does not affect day-to-day chats.

If you do want to use it:

```bash
# Save trajectory for a single conversation (debugging)
python run_agent.py --save_trajectories --query="your question"

# Batch generate training data (for model training)
python batch_runner.py --dataset_file=your_tasks.jsonl --batch_size=10 --run_name=run1
```

## Related Pages

- [[agent-loop-and-prompt-assembly]] — `save_trajectories` parameter and the `_convert_to_trajectory_format()` method
- [[multi-agent-architecture]] — Batch Runner as a large-scale batch processing engine
- [[context-compressor-architecture]] — Compressed trajectory data is more compact

## Related Files

- `agent/trajectory.py` — Trajectory file writing and format conversion utilities
- `run_agent.py:2193-2371` — `_convert_to_trajectory_format()` + `_save_trajectory()`
- `batch_runner.py` — Batch runner (1287 lines)
- `toolset_distributions.py` — Toolset probability distribution definitions
- `environments/` — RL training environments
- `datagen-config-examples/` — Data generation config examples
