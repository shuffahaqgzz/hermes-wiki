---
title: Interrupt Propagation and Fault Tolerance
created: 2026-04-07
updated: 2026-06-13
type: concept
tags: [architecture, reliability, fault-tolerance, interrupt]
sources: [run_agent.py, gateway/run.py, agent/error_classifier.py, tools/credential_pool.py]
confidence: high

---

# Interrupt Propagation and Fault Tolerance

An Agent may execute long-running tasks (multiple tool calls, sub-agent delegation). Users need to be able to:
1. **Interrupt the current operation** — send a new message or press Ctrl+C
2. **Handle failures gracefully** — API errors, network disconnections, credential expiration
3. **Recover automatically** — retry, fallback, credential rotation

Hermes implements a **multi-layer interrupt and fault tolerance mechanism**.

## Interrupt Mechanism

The interrupt system provides graceful halting of agent execution at multiple levels. When a user sends a new message or presses Ctrl+C, the interrupt flag is set on the parent agent and propagated to all active sub-agents. Long-running API calls run in background threads that check for interrupts every 300ms, and streaming responses can be stopped mid-flight.

**See [[interrupt-mechanism]] for full details** — interrupt flag, propagation to sub-agents, API call interruption, main loop checks, and streaming interruption.

## Fault Tolerance Mechanisms

Hermes implements five layers of fault tolerance for API errors and provider failures:

- **Credential Pool Rotation** — Automatically rotates API keys on billing exhaustion (402), rate limits (429), and authentication failures (401). First 429 is retried; second rotates to next credential.
- **Fallback Model Chain** — When a primary model fails, the agent switches to the next model in the configured chain (e.g., Claude → GPT-4o → Gemini).
- **Structured Error Classification** — Centralized classifier (introduced 2026-04-09) maps all API errors to 13 `FailoverReason` types with structured recovery hints (`ClassifiedError`), replacing scattered string matching.
- **Connection Health Check** — Dead TCP connections from provider failures are detected and cleaned up automatically before each conversation turn.
- **Credential Auto-Refresh** — Nous Portal and Anthropic OAuth credentials are refreshed transparently before expiration.

**See [[fault-tolerance-mechanisms]] for full details** — credential pool rotation, fallback model chain, error classification, connection health, credential auto-refresh, and activity tracking.

## Auto-Resume After Gateway Restart

When the Gateway restarts (SIGTERM, crash, `drain_timeout`) after a tool call but before the agent generates its reply, the session transcript ends at a `role: "tool"` message. The Gateway now detects this tail condition and injects a system note prompting the agent to finish processing the previous tool results before handling the new user message. This replaces the old `/retry` approach which replayed tool calls (potentially duplicating side effects).

**See [[gateway-auto-resume]] for full details** — implementation, design decisions, and comparison with old behavior.

## Activity Tracking

Activity tracking provides timeout detection for the gateway and "still working" notifications. The agent maintains `_last_activity_ts`, `_last_activity_desc`, `_current_tool`, and `_api_call_count` fields, updated via `_touch_activity()` on each significant operation. The `get_status()` method returns elapsed time and budget usage for timeout detection by the gateway.

## Superiority Analysis

| Feature | Hermes | Cursor | OpenCode |
|------|--------|--------|----------|
| User interrupt | ✅ Ctrl+C/new message | ✅ | ✅ |
| Sub-agent interrupt propagation | ✅ | N/A | N/A |
| Credential pool rotation | ✅ Multi-key auto-rotation | ❌ | ❌ |
| Fallback model chain | ✅ Auto-switch | ❌ | ❌ |
| Connection health check | ✅ Auto-cleanup | ❌ | ❌ |
| Credential auto-refresh | ✅ OAuth/token | ❌ | ❌ |
| Activity tracking | ✅ Timeout detection | ❌ | ❌ |

## Configuration Guide

```bash
# Nous credential refresh
HERMES_NOUS_MIN_KEY_TTL_SECONDS=1800  # Minimum key TTL
HERMES_NOUS_TIMEOUT_SECONDS=15        # Refresh timeout

# Streaming read timeout
HERMES_STREAM_READ_TIMEOUT=60.0       # Stream read timeout (seconds)
HERMES_API_TIMEOUT=1800.0             # API total timeout (seconds)
```

## Related Pages

- [[interrupt-mechanism]] — Interrupt flag, propagation, API call interruption, streaming
- [[fault-tolerance-mechanisms]] — Credential pool, fallback chain, error classification, health checks
- [[gateway-auto-resume]] — Auto-continue after gateway restart
- [[credential-pool-and-isolation]] — Credential pool and rotation mechanism
- [[multi-agent-architecture]] — Sub-agent interrupt propagation and budget isolation
- [[agent-loop-and-prompt-assembly]] — AIAgent interrupt flag and main loop

### Related Files

- `agent/error_classifier.py` — Structured API error classification (13 FailoverReason types)
- `run_agent.py` — Interrupt mechanism, retry loop
- `agent/credential_pool.py` — Credential pool
- `tools/interrupt.py` — Interrupt tool
