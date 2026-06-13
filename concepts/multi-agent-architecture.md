---
title: Hermes Multi-Agent Architecture
created: 2026-04-08
updated: 2026-04-18
type: concept
tags: [architecture, module, agent, delegation, concurrency]
sources: [tools/delegate_tool.py, tools/mixture_of_agents_tool.py, run_agent.py]
---

# Hermes Multi-Agent Architecture

## Overview

Hermes' multi-agent capabilities are divided into **three runtime mechanisms**, all triggered during agent conversations without external scripts or offline tools:

| Mechanism             | Trigger Method                | Purpose                          |
| --------------------- | ----------------------------- | -------------------------------- |
| **Delegate Task**     | LLM tool call (model decides) | Parallel subtasks, max 3 workers |
| **Mixture of Agents** | LLM tool call (model decides) | Multi-model collaborative reasoning |
| **Background Review** | System counter auto-trigger   | Background experience extraction → create/improve skills |

## Trigger Mechanisms

Four mechanisms divided into two trigger types:

### LLM Autonomous Invocation (Delegate Task / MoA)

Exactly like `web_search` and `read_file` — the model sees tool descriptions in the system prompt and **decides itself** whether to call based on user questions, with no code logic forcing the trigger.

```text
User question → LLM reasoning → Decides to call delegate_task / mixture_of_agents
                              │
                              ▼
                  run_agent._invoke_tool()
                              │
            ┌─────────────────┼──────────────────┐
            ▼                                    ▼
    delegate_task                          registry.dispatch()
    (special branch, needs                 → mixture_of_agents
     parent_agent injection)
```

Tool descriptions the LLM sees:

| Tool                | LLM-visible description (decision basis)                                                                     |
| ------------------- | ------------------------------------------------------------------------------------------------------------ |
| `delegate_task`     | *"Spawn subagents to work on tasks in isolated contexts. Only the final summary is returned."*              |
| `mixture_of_agents` | *"Route a hard problem through multiple frontier LLMs collaboratively. Makes 5 API calls — use sparingly."* |

`delegate_task` has an explicit branch in `_invoke_tool()` (line 6108) because it needs `parent_agent` injection. `mixture_of_agents` goes through generic registry dispatch.

### System Auto-Trigger (Background Review)

**LLM does not participate in decision**. Two independent counters silently increment in the main loop, and when thresholds are reached, they auto-trigger **after the user receives the response**:

```python
# run_agent.py — Two independent counters

# Memory review: +1 per LLM turn (line 7008)
self._turns_since_memory += 1
if self._turns_since_memory >= self._memory_nudge_interval:  # default 10
    _should_review_memory = True
    self._turns_since_memory = 0

# Skill review: +1 per tool call (line 7242)
self._iters_since_skill += 1
if self._iters_since_skill >= self._skill_nudge_interval:    # default 10
    _should_review_skills = True
    self._iters_since_skill = 0
```

```text
User question → Agent reasoning + tool calls → Response delivered to user
                                        │
                                  Check counters (line 9158)
                                        │
                                   Over threshold? ──No──→ Do nothing
                                        │
                                       Yes
                                        │
                                        ▼
                              _spawn_background_review()
                              (daemon thread, non-blocking)
                                        │
                                        ▼
                                  Silent AIAgent fork
                                  max_iterations=8
                                  stdout → /dev/null
                                        │
                                  Review conversation history
                                  "Any trial-error or strategy changes?"
                                        │
                              ┌─────────┴─────────┐
                              ▼                   ▼
                      skill_manage()         memory.add()
                      create/improve skill   extract persistent facts
                              │                   │
                              └─────────┬─────────┘
                                        ▼
                              callback: "💾 Skill updated"
```

**Key difference**: User already received response, review is background silent behavior. Like GC (garbage collection) — runs periodically and automatically, user unaware.

## I. Delegate Task — Subagent Delegation

Core multi-agent capability of the agent runtime. Parent agent spawns isolated child agents to execute independent tasks.

### Core Constants

```python
# tools/delegate_tool.py
DELEGATE_BLOCKED_TOOLS = frozenset([
    "delegate_task",   # Prohibit recursive delegation
    "clarify",         # Child agents cannot ask user questions
    "memory",          # Cannot write to shared MEMORY.md
    "send_message",    # Cannot produce cross-platform side effects (send_message is message delivery tool, not part of multi-agent mechanism)
    "execute_code",    # Child agents should reason step-by-step
])

MAX_DEPTH = 2                # Parent(0) → Child(1) → Grandchild rejected(2)
MAX_CONCURRENT_CHILDREN = 3  # Max 3 parallel child agents
DEFAULT_MAX_ITERATIONS = 50  # Default iteration limit per child agent
DEFAULT_TOOLSETS = ["terminal", "file", "web"]
```

### Orchestrator Role + Configurable Depth (v2026.4.18+)

`delegate_task` added `role` parameter, supporting `leaf` (default) and `orchestrator`:

```yaml
# config.yaml
delegation:
  max_concurrent_children: 3   # Concurrency lower bound, no upper limit
  max_spawn_depth: 1           # 1=flat (default), 2-3 unlocks nested delegation
  orchestrator_enabled: true   # Global switch
```

- **leaf**: Same as before, child agent cannot delegate further
- **orchestrator**: Child agent retains `delegation` toolset, can continue spawning its own workers

**Default flat posture**: When `max_spawn_depth=1`, orchestrator role silently downgrades to leaf. User must actively set `max_spawn_depth` to 2 or 3 to unlock nested delegation.

Added `DelegateEvent` enum (with legacy string backward compatibility) for gateway/ACP/CLI progress consumers.

### Cross-Agent File State Coordination (v2026.4.18+)

When multiple concurrent child agents modify files simultaneously, parent agent now sees consistent file state:
- Files written by child agents are visible to other child agents
- Parent agent sees all child agent file operations when receiving summary
- Prevents concurrent patch loss

### Function Signature

```python
def delegate_task(
    goal: Optional[str] = None,          # Single task mode
    context: Optional[str] = None,       # Background information
    toolsets: Optional[List[str]] = None,# Available toolsets
    tasks: Optional[List[Dict]] = None,  # Batch mode (max 3)
    max_iterations: Optional[int] = None,
    acp_command: Optional[str] = None,   # ACP subprocess command
    acp_args: Optional[List[str]] = None,
    parent_agent=None,                   # Auto-injected by framework
) -> str:  # Returns JSON
```

Two modes:
- **Single task**: Pass `goal`, execute directly (no thread pool overhead)
- **Batch**: Pass `tasks` array, `ThreadPoolExecutor(max_workers=3)` parallel

### Isolation Model

```text
Inherited from Parent Agent          Child Agent Exclusive (Fully Isolated)
─────────────────                     ─────────────────────
✓ Model / Provider / API Key          ✗ Conversation history (starts blank)
✓ Working directory (cwd)             ✗ Terminal session (independent)
✓ Credential Pool (same provider)     ✗ Intermediate tool calls (invisible to parent)
✓ Platform / session_db reference     ✗ Reasoning process (invisible to parent)
✓ Max tokens / reasoning config       ✗ Context files (skip_context_files=True)
                                       ✗ Memory (skip_memory=True)
```

### Child Agent Build Flow (_build_child_agent)

```python
def _build_child_agent(
    task_index: int,              # Index in batch
    goal: str,                    # Delegation goal
    context: Optional[str],       # Background
    toolsets: Optional[List[str]],# Toolsets (intersect with parent, minus blacklist)
    model: Optional[str],         # Can override parent model
    max_iterations: int,          # Independent iteration limit
    parent_agent,                 # Parent Agent reference
    override_provider=None, override_base_url=None,
    override_api_key=None, override_api_mode=None,
    override_acp_command=None, override_acp_args=None,
):
```

**Toolset calculation rule**: Child agents can never have more tools than parent.

```text
Child agent tools = (User specified ∩ Parent available) - DELEGATE_BLOCKED_TOOLS
```

### Credential Pool Sharing

```python
def _resolve_child_credential_pool(effective_provider, parent_agent):
    # Same provider → Share parent pool (rotation synced)
    # Different provider → Load that provider's own pool
    # No pool → Inherit parent's fixed credential
```

### Interrupt Propagation

```python
# run_agent.py — Parent Agent's interrupt() method
with self._active_children_lock:
    children_copy = list(self._active_children)
for child in children_copy:
    child.interrupt(message)  # Thread-safe propagation
```

Child agents register to `_active_children` during `_build_child_agent`, and deregister in `finally` after completion.

### Result Structure

Parent Agent only sees this structured summary, **does not see child agent's intermediate tool calls and reasoning**:

```json
{
  "results": [
    {
      "task_index": 0,
      "status": "completed",
      "summary": "Fixed the login bug by...",
      "api_calls": 12,
      "duration_seconds": 45.3,
      "model": "qwen3.6-plus",
      "exit_reason": "completed",
      "tokens": {"input": 8432, "output": 2341},
      "tool_trace": [
        {"tool": "read_file", "args_bytes": 45, "result_bytes": 1234, "status": "ok"},
        {"tool": "patch", "args_bytes": 234, "result_bytes": 56, "status": "ok"}
      ]
    }
  ],
  "total_duration_seconds": 52.1
}
```

### ACP Heterogeneous Orchestration

Delegate to external agents (like Claude Code) via ACP protocol:

```python
delegate_task(
    goal="Refactor this module",
    acp_command="claude",
    acp_args=["--acp", "--stdio", "--model", "claude-opus-4-6"]
)
```

Hermes as orchestrator, external agent as executor.

---

## II. Mixture of Agents — Multi-Model Collaborative Reasoning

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

## III. Background Review — Background Experience Extraction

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

---

## IV. Inter-Agent Communication Mechanism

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

## V. Iteration Budget System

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

## VI. Configuration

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

## Two Levels of Multi-Agent

Hermes actually has two multi-agent approaches serving different scenarios:

|                  | In-session multi-agent (this page) | Multi-Profile                 |
| ---------------- | --------------------- | ------------------------- |
| Granularity      | Subtasks within one session | Completely independent agent instances |
| Context          | Child agent inherits parent agent conversation | Complete isolation, mutually invisible |
| terminal backend | Inherits parent agent, **cannot switch** | Each Profile **independently configured** |
| Memory           | Shared (same MemoryManager) | Each has independent MEMORY.md / USER.md |
| Model            | Can be different | Can be different |
| Collaboration    | Auto-dispatch + result return | Manual switching, no auto-collaboration |

**In-session multi-agent is "one brain commanding multiple hands"**—suitable for parallel division of labor within one task.

**Multi-Profile is "multiple independent people each managing their own"**—suitable for isolating different security boundaries, models, and skill sets by function. For example: `coder` Profile uses `local` backend for daily development, `ops` Profile uses `docker` backend for dangerous operations.

### Can Multi-Profiles Communicate?

**No native communication channel.** Each Profile is independent process, independent DB, independent memory, unaware of each other's existence.

But can **indirectly interact via messaging platforms**—two Profiles each bind a bot, in the same channel:

```text
Profile A (Bot A) → send_message tool actively sends message to channel
                              ↓
                      Discord / Slack channel (message relay)
                              ↓
Profile B (Bot B) → ALLOW_BOTS=all → Receives, processes as normal user message
```

Both Discord and Slack support `allow_bots` configuration (three modes: none/mentions/all):

```bash
# Discord — Bot B's .env
DISCORD_ALLOW_BOTS=none       # Default: ignore all bot messages
DISCORD_ALLOW_BOTS=mentions   # Only receive bot messages that @mention self
DISCORD_ALLOW_BOTS=all        # Receive all bot messages

# Slack — Bot B's .env
SLACK_ALLOW_BOTS=none         # Same as above
SLACK_ALLOW_BOTS=mentions
SLACK_ALLOW_BOTS=all
```

Discord also has **multi-bot filtering**: automatically skips when message @mentions other bots but not self, avoiding mutual interference in multi-bot channels.

**Note**: This is not Hermes-designed inter-agent communication, but two independent bots coincidentally interacting via platform messages. Has latency, no transaction guarantees, and easily creates infinite loops (A sends → B replies → A replies again → infinite loop), use with caution.

See → [[configuration-and-profiles]]

## Related Pages

- [[configuration-and-profiles]] — Multi-Profile architecture (another multi-agent approach)
- [[tool-registry-architecture]] — Child agents get restricted toolsets via registry
- [[auxiliary-client-architecture]] — Child agents can configure independent auxiliary models
- [[credential-pool-and-isolation]] — Credential pool sharing and rotation
- [[skills-system-architecture]] — Skills auto-created/improved by Background Review stored here
- [[trajectory-and-data-generation]] — Batch Runner (Nous internal training tool, not part of Agent runtime)

## Related Files

- `tools/delegate_tool.py` — Child agent delegation implementation
- `tools/mixture_of_agents_tool.py` — Multi-model collaborative reasoning
- `tools/send_message_tool.py` — Cross-platform message delivery (not part of multi-agent, classified under messaging-gateway)
- `run_agent.py` — IterationBudget class, Background Review, interrupt propagation
