---
title: Hermes Multi-Agent Architecture
created: 2026-04-08
updated: 2026-06-13
type: concept
tags: [architecture, module, agent, delegation, concurrency]
sources: [tools/delegate_tool.py, tools/mixture_of_agents_tool.py, run_agent.py]
confidence: high

---

# Hermes Multi-Agent Architecture

## Overview

Hermes' multi-agent capabilities are divided into **three runtime mechanisms**, all triggered during agent conversations without external scripts or offline tools:

| Mechanism             | Trigger Method                | Purpose                          |
| --------------------- | ----------------------------- | -------------------------------- |
| [[delegate-task|**Delegate Task**]]     | LLM tool call (model decides) | Parallel subtasks, max 3 workers |
| [[mixture-of-agents-and-background-review|**Mixture of Agents**]] | LLM tool call (model decides) | Multi-model collaborative reasoning |
| [[mixture-of-agents-and-background-review|**Background Review**]] | System counter auto-trigger   | Background experience extraction → create/improve skills |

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

## Architecture

Each mechanism is documented in detail on its dedicated page:

- **[[delegate-task]]** — Core multi-agent capability: parent agent spawns isolated child agents for independent tasks. Covers child agent isolation model, orchestrator role, ACP heterogeneous orchestration, credential pool sharing, interrupt propagation, and result structure.

- **[[mixture-of-agents-and-background-review]]** — Two complementary mechanisms: Mixture of Agents routes questions through multiple frontier LLMs for collaborative reasoning; Background Review silently extracts experience from conversations to auto-create and improve skills.

- **[[multi-agent-communication-and-infra]]** — The communication and resource infrastructure: inter-agent communication (threads, async, fire-and-forget), the IterationBudget system for resource management, and delegation configuration.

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

- [[delegate-task]] — Subagent delegation (child agents, isolation, ACP)
- [[mixture-of-agents-and-background-review]] — Multi-model reasoning and background skill extraction
- [[multi-agent-communication-and-infra]] — Inter-agent communication, iteration budget, and configuration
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
