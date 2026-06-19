---
title: Gateway Session Interruption Handling
created: 2026-04-08
updated: 2026-06-13
type: concept
tags: [gateway, session, interruption, concurrency, agent-running]
sources: [gateway/run.py]
confidence: high
---

Part of [[gateway-session-management]].

# Gateway Session Interruption Handling

## Overview

When a new message arrives for the same session while the agent is executing (implemented in `gateway/run.py` line 1920+), the gateway applies a routing table to determine whether to interrupt, queue, or reject the incoming message.

## Command Routing Table

```text
New message received for same session
    │
    ├── /stop         → Hard interrupt: interrupt + force clear _running_agents lock, immediately unlock session
    ├── /reset /new   → Interrupt + clear pending queue (prevent old text replay #2170) → execute reset
    ├── /queue <text> → Queue: don't interrupt, wait for current round to finish then use as next input
    ├── /status       → Don't interrupt, directly return current status
    ├── /model        → Reject: "Agent is running — wait or /stop first"
    ├── /approve /deny→ Bypass interrupt, directly route to approval handler (agent blocked on approval event)
    ├── Photo         → Queue without interrupt, multiple photos auto-merge into same pending event
    └── Plain text    → interrupt(event.text) + text appended to _pending_messages
```

## Plain Text Interruption Flow

```python
# gateway/run.py line 2033-2038
running_agent.interrupt(event.text)      # Set interrupt signal
if _quick_key in self._pending_messages:
    self._pending_messages[_quick_key] += "\n" + event.text  # Append
else:
    self._pending_messages[_quick_key] = event.text          # Create new
```

The agent discovers the interrupt signal at the next checkpoint, stops its current round, and the pending text is used as input for the new round.

## Cross-Session Isolation

The `_running_agents` dictionary key is `_quick_key` (composed of `platform + user_id + chat_id`). Different sessions have independent keys, so they execute truly in parallel via `run_in_executor` in a thread pool.

| Scenario | Interrupted? | Reason |
|------|:---:|------|
| Plain text in same chat window | ✅ | `interrupt()` interrupts current agent |
| /queue in same chat window | ❌ | Queue and wait for current to complete |
| Photo in same chat window | ❌ | Auto-queue and merge |
| Different chat window / different user | ❌ | Different `_quick_key`, independent threads in parallel |

## Key Design Decisions

- **Approval messages bypass interruption**: `/approve` and `/deny` route directly to the approval handler without interrupting the agent, since the agent is blocked on an approval event.
- **Photos are queued, not interrupting**: Multiple photos arriving during execution are auto-merged into the same pending event rather than triggering an interrupt.
- **Pending queue prevents stale replay**: When `/reset` or `/new` is used, the pending queue is cleared to prevent old text from being replayed (issue #2170).
- **Hard stop with `/stop`**: Force-clears the `_running_agents` lock and immediately unlocks the session, unlike the soft interrupt of plain text which waits for the next checkpoint.

## See Also

- [[gateway-session-management]] — Parent concept: session lifecycle, storage, and configuration
- [[messaging-gateway-architecture]] — Gateway message routing infrastructure
- [[multi-agent-architecture]] — Interrupt propagation to child agents
