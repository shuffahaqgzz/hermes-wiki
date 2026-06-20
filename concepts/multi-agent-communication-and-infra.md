---
title: "Inter-Agent Communication, Iteration Budget & Configuration"
created: 2026-04-08
updated: 2026-06-13
type: concept
tags: [agent, multi-agent, communication, iteration-budget, configuration]
sources: [tools/delegate_tool.py, tools/mixture_of_agents_tool.py, run_agent.py]
confidence: high

---

Part of [[multi-agent-architecture]].

# Inter-Agent Communication, Iteration Budget & Configuration

## Inter-Agent Communication Mechanism

Hermes' inter-agent communication has **no message queues, no shared memory, no IPC**—all completed within a single process via Python native mechanisms.

### Delegate Task Communication

Parent-child agents communicate via **ThreadPoolExecutor + Future**, essentially inter-thread function calls:

```python
# delegate_tool.py line 619-633
# Parent thread: Submit tasks to thread pool
with ThreadPoolExecutor(max_workers=MAX_CONCURRENT_CHILDREN) as executor:
    for i, t, child in children:
        future = executor.submit(
            _run_single_child,              # Child agent execution function
            task_index=i, goal=t["goal"],
            child=child, parent_agent=parent_agent,
        )
        futures[future] = i

    # Parent thread: Block and wait, collect whoever finishes first
    for future in as_completed(futures):
        entry = future.result()             # ← This is "communication"
        results.append(entry)
```

```python
# Inside _run_single_child (line 373)
result = child.run_conversation(user_message=goal)  # Child agent completes
summary = result.get("final_response") or ""         # Directly get return value
```

**Single task is simpler**, doesn't even need thread pool (line 612):
```python
result = _run_single_child(0, _t["goal"], child, parent_agent)
```

### Mixture of Agents Communication

MoA doesn't even have threads, it's **async HTTP requests + in-memory aggregation within the same thread**:

```python
# mixture_of_agents_tool.py line 311
# 4 HTTP requests sent concurrently (asyncio coroutines, not multi-threading)
model_results = await asyncio.gather(*[
    _run_reference_model_safe(model, user_prompt, REFERENCE_TEMPERATURE)
    for model in ref_models
])

# Results collected in list (pure memory variable)
successful_responses = []
for model_name, content, success in model_results:
    if success:
        successful_responses.append(content)

# Construct prompt and send 5th request
aggregator_system_prompt = _construct_aggregator_prompt(
    AGGREGATOR_SYSTEM_PROMPT, successful_responses
)
```

Intermediate answers from 4 models stored in function stack list, garbage collected after aggregation, not persisted.

### Between Child Agents

**No communication at all.** Multiple child agents run in parallel in their own threads, unaware of each other's existence, no coordination mechanism.

### Result Handling During Interruption

When user sends new message during child agent execution:

```python
# run_agent.py line 2527-2538
def interrupt(self, message):
    self._interrupt_requested = True
    # Propagate to all running child agents
    with self._active_children_lock:
        children_copy = list(self._active_children)
    for child in children_copy:
        child.interrupt(message)    # Interrupt one by one
```

After interruption:
- Child agent returns `status: "interrupted"`, partial results already produced are retained in return value
- Parent agent's `_persist_session` triggers, writes message containing interrupt result to SQLite
- **But interrupt result won't be shown to user as valid answer**—parent agent marks `completed: False`, enters next round to handle new message
- Child agent itself has `persist_session=False`, won't write DB independently—its partial result exists in DB as "tool return message in parent agent conversation"

### Communication Model Summary
| Mechanism | Communication Method | Concurrency Model | Intermediate Result Storage |
|------|---------|---------|------------|
| Delegate Task | `Future.result()` (inter-thread return value) | ThreadPoolExecutor multi-threading | Not persisted, function return value |
| Mixture of Agents | `asyncio.gather` (async coroutine collection) | Single-thread async | Not persisted, memory list |
| Background Review | Daemon thread fire-and-forget | Separate daemon thread | Directly write skill/memory files |

**In one sentence: All completed within single process, no inter-process communication.**

---

## Iteration Budget System

Resource management layer shared by all multi-agent mechanisms.
### IterationBudget Class

```python
class IterationBudget:
    """Thread-safe iteration counter (run_agent.py:167-209)"""
    
    def __init__(self, max_total: int):
        self.max_total = max_total
        self._used = 0
        self._lock = threading.Lock()
    
    def consume(self) -> bool:
        """Atomic check+decrement. Called once per LLM turn."""
    
    def refund(self) -> None:
        """Refund once (refunded after execute_code call, encourages more verification)."""
    
    @property
    def remaining(self) -> int: ...
```

### Budget Isolation

```text
Parent Agent:  IterationBudget(90)   ← Default 90
Child Agent A:  IterationBudget(50)   ← Independent, doesn't consume parent budget
Child Agent B:  IterationBudget(50)   ← Independent
Child Agent C:  IterationBudget(50)   ← Independent
──────────────────────────────
Theoretical total iterations: 90 + 150 = 240
```

### Budget Pressure Warnings

```python
self._budget_caution_threshold = 0.7   # 70% — "Start wrapping up"
self._budget_warning_threshold = 0.9   # 90% — "Respond immediately"
```

Warnings injected into tool result JSON (doesn't break message structure, doesn't invalidate prompt cache).
---

## Configuration

```yaml
# config.yaml
delegation:
  provider: openrouter            # Optional: child agents use dedicated provider
  model: google/gemini-3-flash    # Optional: child agents use cheaper model
  max_iterations: 50              # Max iterations per child agent
  reasoning_effort: low           # Optional: control child agent reasoning depth (low/medium/high/xhigh)
  # Or directly specify endpoint
  base_url: https://api.openai.com/v1
  api_key: sk-xxx
```

### Usage Examples

```python
# Single task
delegate_task(
    goal="Debug the login failure issue",
    context="User reports 500 error on /api/login",
    toolsets=["terminal", "file"]
)

# Parallel 3 tasks
delegate_task(tasks=[
    {"goal": "Fix login bug", "toolsets": ["terminal", "file"]},
    {"goal": "Update API docs", "toolsets": ["terminal", "file"]},
    {"goal": "Run test suite", "toolsets": ["terminal"]},
])

# Multi-model collaborative reasoning
mixture_of_agents(user_prompt="What is the strongest known result proving P ≠ NP?")
```

## See Also

- [[multi-agent-architecture]] — Overview and trigger mechanisms for all multi-agent systems
- [[delegate-task]] — Subagent delegation and child agent isolation model
- [[mixture-of-agents-and-background-review]] — Multi-model collaborative reasoning and background experience extraction
