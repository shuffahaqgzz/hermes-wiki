---
title: "Mixture of Agents & Background Review"
created: 2026-04-08
updated: 2026-06-13
type: concept
tags: [agent, multi-agent, mixture-of-agents, background-review, concurrency]
sources: [tools/delegate_tool.py, tools/mixture_of_agents_tool.py, run_agent.py]
confidence: high

---

Part of [[multi-agent-architecture]].

# Mixture of Agents & Background Review

## Mixture of Agents — Multi-Model Collaborative Reasoning

Not child agents, but **multiple external LLMs collaborating to answer the same question**.

### Architecture

```text
                    User Question
                       │
          ┌────────────┼────────────┐
          ▼            ▼            ▼            ▼
    Claude Opus    Gemini Pro    GPT-5.4     DeepSeek V3
    (temp=0.6)     (temp=0.6)   (temp=0.6)   (temp=0.6)
          │            │            │            │
          └────────────┼────────────┘
                       ▼
                Claude Opus Aggregator
                  (temp=0.4)
                       │
                  Synthesized Best Answer
```

### Constants

```python
# tools/mixture_of_agents_tool.py
REFERENCE_MODELS = [
    "anthropic/claude-opus-4.6",
    "google/gemini-3-pro-preview",
    "openai/gpt-5.4-pro",
    "deepseek/deepseek-v3.2",
]
AGGREGATOR_MODEL = "anthropic/claude-opus-4.6"

REFERENCE_TEMPERATURE = 0.6     # Diversity
AGGREGATOR_TEMPERATURE = 0.4    # Consistency
MIN_SUCCESSFUL_REFERENCES = 1   # Min 1 success to aggregate
```

### Difference from Delegate Task

|        | Delegate Task | Mixture of Agents       |
| ------ | ------------- | ----------------------- |
| **Purpose** | Execute different tasks in parallel | Same question from multiple perspectives |
| **Isolation** | Complete conversation isolation | Only share reference responses |
| **Models** | Same model or overridable | 4 reference + 1 aggregator (5 API calls) |
| **Output** | Independent summary per task | Single synthesized answer |
| **Scenarios** | Research, debugging, multi-workflow | Complex math, algorithms, high-difficulty reasoning |

---

## Background Review — Background Experience Extraction

Agent automatically **forks a silent agent** during conversation to review dialogue and create/improve skills.

### Trigger Conditions

```python
# run_agent.py
self._iters_since_skill  # +1 per tool call
self._skill_nudge_interval = 10  # Trigger review every 10 times
```

### Fork Mechanism

```python
def _spawn_background_review(self, messages_snapshot, review_memory, review_skills):
    # Daemon thread (non-blocking)
    fork = AIAgent(
        model=self.model,
        provider=self.provider,
        max_iterations=8,         # Lightweight, max 8 steps
        quiet_mode=True,          # stdout → /dev/null
        conversation_history=messages_snapshot,  # Parent conversation snapshot
        skip_context_files=True,
    )
    # fork shares parent's _memory_store and skill directory
    # Can call skill_manage(action='create/patch')
```

### Three Review Prompts

| Prompt | Focus |
|--------|-------|
| `_MEMORY_REVIEW_PROMPT` | Extract facts worth remembering → write to MEMORY.md |
| `_SKILL_REVIEW_PROMPT` | Distill reusable processes → create/improve skill |
| `_COMBINED_REVIEW_PROMPT` | Do both memory + skill review |

### Difference from Delegate Task

| | Delegate Task | Background Review |
|---|---|---|
| **Trigger** | Agent actively calls | Auto-trigger every 10 iterations |
| **Blocking** | Blocks parent agent waiting for result | Daemon thread, completely non-blocking |
| **Isolation** | Complete isolation | **Shares** memory store and skill directory |
| **Result** | JSON structured summary | Callback notification: "💾 Skill 'xxx' updated" |
| **Purpose** | Execute user tasks in parallel | Auto-extract experience, improve skills |

## See Also

- [[multi-agent-architecture]] — Overview and trigger mechanisms for all multi-agent systems
- [[delegate-task]] — Subagent delegation and child agent isolation model
- [[multi-agent-communication-and-infra]] — Inter-agent communication, iteration budget, and configuration
