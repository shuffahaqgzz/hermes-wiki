---
title: Auto-Resume After Gateway Restart
created: 2026-04-14
updated: 2026-06-13
type: concept
tags: [architecture, reliability, fault-tolerance, gateway]
sources: [gateway/run.py]
confidence: high

---

# Auto-Resume After Gateway Restart

Part of [[interrupt-and-fault-tolerance]].

When the Gateway process is restarted (SIGTERM, crash, `drain_timeout`) **after** the agent calls a tool but **before** generating the final reply, the session transcript stops at a `role: "tool"` message. The previous approach required users to manually `/retry` (replaying from scratch, losing all progress) or say "continue". Now when the next user message arrives, the Gateway detects that the history tail is a tool result and automatically injects a system note:

```
[System note: Your previous turn was interrupted before you could process the
last tool result(s). The conversation history contains tool outputs you haven't
responded to yet. Please finish processing those results and summarize what was
accomplished, then address the user's new message below.]

<user's new message verbatim>
```

## Implementation

The injection point is in `gateway/run.py` (lines 8679-8692), inside the `_run_agent()` run_sync closure, **immediately before** `agent.run_conversation()`:

```python
# Auto-continue: if the loaded history ends with a tool result,
# the previous agent turn was interrupted mid-work
if agent_history and agent_history[-1].get("role") == "tool":
    message = SYSTEM_NOTE + "\n\n" + message
```

The Agent sees the complete history (including unprocessed tool results) plus this system note, then continues running — it first summarizes the previous work, then handles the user's new message.

## Key Design Decisions

| Design Decision | Explanation |
|---|---|
| **No schema changes** | No new session flags or persistence fields added, purely detects tail message role |
| **Covers all restart scenarios** | Clean shutdown / crash / SIGTERM / drain timeout all covered |
| **Preserves user message** | User's original message still appears after the system note, nothing is lost |
| **Suspended sessions don't trigger** | If the session is in suspended state (abnormal closure), history is discarded, user starts fresh, avoiding mistaken auto-continue of stale content |
| **Shutdown notice wording updated** | Shutdown notification changed from "Use /retry after restart to continue" to "Send any message after restart to resume where it left off" — now this is accurate |

## Comparison with Old Behavior

```text
Old flow (manual /retry):
  User: "deploy v2.3"
  agent: [calls terminal "kubectl apply"] → [tool result: "deployment started"]
  [Gateway crash/restart]
  User: "did it work?"
  → User must manually type /retry to replay conversation → agent re-runs kubectl apply (may duplicate deployment!)

New flow (auto-continue):
  User: "deploy v2.3"
  agent: [calls terminal "kubectl apply"] → [tool result: "deployment started"]
  [Gateway crash/restart]
  User: "did it work?"
  → Gateway detects tail is tool → injects system note → agent sees tool result + user's new message
  → agent: "Deployment has started (kubectl apply succeeded). Regarding your question..."
```

**Key safety point**: The old `/retry` flow would replay side effects (re-run kubectl apply); the new flow only has the agent interpret **already-occurred** tool results without re-executing them.

## See Also

- [[interrupt-mechanism]] — Interrupt flag, propagation, and streaming interruption
- [[fault-tolerance-mechanisms]] — Credential pool rotation, fallback models, and error classification
- [[multi-agent-architecture]] — Sub-agent interrupt propagation and budget isolation
- [[agent-loop-and-prompt-assembly]] — AIAgent interrupt flag and main loop
