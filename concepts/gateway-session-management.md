---
title: Gateway Session Management Architecture
created: 2026-04-08
updated: 2026-06-13
type: concept
tags: [architecture, module, component, gateway, session-store, multi-platform]
sources: [gateway/session.py, gateway/config.py]
confidence: high
---

# Gateway Session Management Architecture

## Overview

Gateway Session is located in `gateway/session.py` (44KB/1081 lines), managing the gateway's **session lifecycle**: session context tracking, message persistence, reset policy evaluation, dynamic system prompt injection.

Core principle: **Each platform/user/thread combination has an independent session, and the session knows where it comes from and where it's going.**

## Core Data Model

```text
SessionSource (message source)
    ↓
SessionContext (complete session context)
    ↓
SessionEntry (session storage entry)
    ↓
SessionStore (session storage manager)
```

## Key Components

### SessionSource — Message Source Description

Multi-platform abstraction that unifies different ID formats (Telegram numeric IDs, Signal UUIDs, etc.) into a single dataclass with `platform`, `chat_id`, `user_id`, `thread_id`, and platform-specific alternative IDs.

### SessionKey Construction

Session keys follow patterns like `agent:main:{platform}:{type}:{ids}`:

| Scenario | Default Behavior | Configurable |
|---|---|---|
| DM | Isolated by chat | Not changeable |
| Group | Isolated by user | `group_sessions_per_user=False` → shared |
| Thread | Shared | `thread_sessions_per_user=True` → isolated by user |

### SessionStore — Dual Storage

1. **SQLite** (priority): Via `hermes_state.SessionDB`, supports FTS5 full-text search
2. **JSONL** (fallback): Simple JSON file storage

### Session Reset Policy

Sessions expire based on idle timeout or daily reset, with background expiration monitoring. When expired, the gateway injects a notification on the next message.

### Token Tracking & Cost Estimation

Each `SessionEntry` tracks input/output/cache tokens, estimated cost in USD, and compression pre-check markers.

### PII Redaction

Deterministic hash-based redaction preserves platform prefixes while hiding sensitive identifiers. Exception: Discord is exempted because the LLM needs real user IDs for the `<@user_id>` mention system.

## Configuration

```yaml
gateway:
  reset_policy:
    dm: idle:24h
    group: daily
    thread: idle:12h
  group_sessions_per_user: true
  thread_sessions_per_user: false
```

## Design Comparison

| Dimension | Simple Approach | Gateway Session |
|---|---|---|
| Multi-platform | Manual handling | SessionSource unified abstraction |
| Session isolation | Fixed policy | Configurable (per-user / shared) |
| PII protection | None | Automatic hash redaction |
| Context injection | None | Dynamic system prompt |
| Reset policy | None | idle/daily auto-reset |
| Cost tracking | None | Token usage + cost estimation |
| Persistence | Memory | SQLite + JSON dual storage |

## Sub-pages

- [[gateway-session-interruption-handling]] — Processing new messages while the agent is running, interrupt/queue semantics, and cross-session isolation.

## Relationships with Other Systems

- [[messaging-gateway-architecture]] — Session is core component of gateway
- [[multi-agent-architecture]] — Interrupt propagates to child agents (`_active_children`)
- [[session-search-and-sessiondb]] — SQLite SessionDB provides FTS5 search
- [[cron-scheduling]] — Session origin used for cron delivery routing
- [[memory-system-architecture]] — Expired sessions trigger memory flush

## See Also

- [[gateway-session-interruption-handling]]
