---
title: Gateway Session Management Architecture
created: 2026-04-08
updated: 2026-04-08
type: concept
tags: [architecture, module, component, gateway, session-store, multi-platform]
sources: [gateway/session.py, gateway/config.py]
---

# Gateway Session — Gateway Session Management Architecture

## Overview

Gateway Session is located in `gateway/session.py` (44KB/1081 lines), managing the gateway's **session lifecycle**: session context tracking, message persistence, reset policy evaluation, dynamic system prompt injection.

Core principle: **Each platform/user/thread combination has an independent session, and the session knows where it comes from and where it's going.**

## Architecture Principles

### Core Data Model

```text
SessionSource (message source)
    ↓
SessionContext (complete session context)
    ↓
SessionEntry (session storage entry)
    ↓
SessionStore (session storage manager)
```

### SessionSource — Message Source Description

```python
@dataclass
class SessionSource:
    platform: Platform           # telegram, discord, slack, whatsapp...
    chat_id: str                 # Chat ID
    chat_name: Optional[str]     # Chat name
    chat_type: str               # "dm", "group", "channel", "thread"
    user_id: Optional[str]       # User ID
    user_name: Optional[str]     # Username
    thread_id: Optional[str]     # Thread/topic ID
    chat_topic: Optional[str]    # Channel topic
    user_id_alt: Optional[str]   # Signal UUID and other alternative IDs
    chat_id_alt: Optional[str]   # Signal group internal ID
```

**Multi-platform adaptation**: Different platforms use different ID formats (Telegram uses numeric IDs, Signal uses UUID + group internal ID), SessionSource provides unified abstraction.

### SessionKey Construction Rules

```python
def build_session_key(source, group_sessions_per_user=True, thread_sessions_per_user=False):
    """
    DM session:
    → agent:main:{platform}:dm:{chat_id}
    → agent:main:{platform}:dm:{chat_id}:{thread_id}  (with thread)
    
    Group session:
    → agent:main:{platform}:group:{chat_id}:{user_id}  (isolated by user)
    → agent:main:{platform}:group:{chat_id}            (shared session)
    
    Thread session:
    → agent:main:{platform}:thread:{chat_id}:{thread_id}  (default shared)
    → agent:main:{platform}:thread:{chat_id}:{thread_id}:{user_id}  (per-user)
    """
```

**Design considerations**:
- DM session: Isolated by chat, ensuring private conversations are independent
- Group session: Default isolated by user (each user has their own conversation)
- Thread session: Default shared (all participants see the same conversation), can enable isolation via `thread_sessions_per_user`

### PII Redaction

```python
_PHONE_RE = re.compile(r"^\+?\d[\d\-\s]{6,}$")

def _hash_id(value: str) -> str:
    """Deterministic 12-character hex hash"""
    return hashlib.sha256(value.encode()).hexdigest()[:12]

def _hash_sender_id(value: str) -> str:
    return f"user_{_hash_id(value)}"

def _hash_chat_id(value: str) -> str:
    """Preserve platform prefix: telegram:12345 → telegram:<hash>"""
    colon = value.find(":")
    if colon > 0:
        return f"{value[:colon]}:{_hash_id(value[colon+1:])}"
    return _hash_id(value)
```

**Discord exception**: Discord uses `<@user_id>` mention system, LLM needs real IDs to @ users, so Discord is not in `_PII_SAFE_PLATFORMS`.

### SessionContext — Dynamic System Prompt Injection

```python
def build_session_context_prompt(context, redact_pii=False):
    """
    Generate context information injected into system prompt:
    
    ## Current Session Context
    **Source:** Telegram (DM with lnisang La)
    **User:** lnisang La
    **Connected Platforms:** local, telegram: Connected ✓
    
    **Delivery options for scheduled tasks:**
    - "origin" → Back to this chat (lnisang La)
    - "local" → Save to local files only
    - "telegram" → Home channel (...)
    """
```

**Platform-specific behavior hints**:

```python
if platform == SLACK:
    "You do NOT have access to Slack-specific APIs..."
elif platform == DISCORD:
    "You do NOT have access to Discord-specific APIs..."
```

Prevents Agent from promising operations it cannot complete.

### SessionStore — Session Storage Manager

```python
class SessionStore:
    def __init__(self, sessions_dir, config):
        # Prioritize SQLite (SessionDB)
        # Fallback to JSONL files
        self._db = SessionDB()  # If available
```

**Dual storage strategy**:
1. **SQLite** (priority): Via `hermes_state.SessionDB`, supports FTS5 full-text search
2. **JSONL** (fallback): Simple JSON file storage

### Session Reset Policy

```python
def _is_session_expired(self, entry):
    """
    Check if session is expired:
    1. Check for active background processes (if yes, not expired)
    2. Get reset policy for platform/chat type
    3. Check idle timeout or daily reset
    """
```

**Background expiration monitoring**:

```python
# When session expires:
entry.was_auto_reset = True
entry.auto_reset_reason = "idle"  # or "daily"
entry.reset_had_activity = bool(entry.total_tokens > 0)
```

When next message arrives, gateway injects notification:

```
"⚠️ Previous session expired (idle for 24h). Starting fresh conversation."
```

### Token Tracking

```python
@dataclass
class SessionEntry:
    input_tokens: int = 0
    output_tokens: int = 0
    cache_read_tokens: int = 0
    cache_write_tokens: int = 0
    total_tokens: int = 0
    estimated_cost_usd: float = 0.0
    cost_status: str = "unknown"
    last_prompt_tokens: int = 0  # For compression pre-check
    memory_flushed: bool = False  # Memory flush marker (persisted)
```

### Atomic Save

```python
def _save(self):
    """Atomic write to sessions.json using tempfile + os.replace"""
    fd, tmp_path = tempfile.mkstemp(dir=sessions_dir, suffix=".tmp")
    with os.fdopen(fd, "w") as f:
        json.dump(data, f, indent=2)
        f.flush()
        os.fsync(f.fileno())
    os.replace(tmp_path, sessions_file)  # Atomic replacement
```

**Why atomic write**: Prevents incomplete sessions.json writes when gateway crashes.

## Design Excellence

### Session Isolation Flexibility

| Scenario | Default Behavior | Configurable |
|---|---|---|
| DM | Isolated by chat | Not changeable |
| Group | Isolated by user | group_sessions_per_user=False → shared |
| Thread | Shared | thread_sessions_per_user=True → isolated by user |

### Comparison with Simple Session Management

| Dimension | Simple Approach | Gateway Session |
|---|---|---|
| Multi-platform | Manual handling required | SessionSource unified abstraction |
| Session isolation | Fixed policy | Configurable (per-user / shared) |
| PII protection | None | Automatic hash redaction |
| Context injection | None | Dynamic system prompt |
| Reset policy | None | idle/daily auto-reset |
| Cost tracking | None | Token usage + cost estimation |
| Persistence | Memory | SQLite + JSON dual storage |

## Configuration and Operations

### Session Reset Policy

```yaml
# config.yaml
gateway:
  reset_policy:
    dm: idle:24h        # DM resets after 24h inactivity
    group: daily        # Group resets daily
    thread: idle:12h    # Thread resets after 12h inactivity
```

### Session Isolation

```yaml
gateway:
  group_sessions_per_user: true    # Each user has independent session in groups
  thread_sessions_per_user: false  # Shared session in threads (default)
```

### View Active Sessions

```python
# Via gateway internal API
store._entries  # Dict[session_key, SessionEntry]
```

## Handling New Messages When Agent is Running (gateway/run.py line 1920+)

Processing logic when a new message arrives for the same session while agent is executing:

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

### Complete Flow for Plain Text Interruption

```python
# gateway/run.py line 2033-2038
running_agent.interrupt(event.text)      # Set interrupt signal
if _quick_key in self._pending_messages:
    self._pending_messages[_quick_key] += "\n" + event.text  # Append
else:
    self._pending_messages[_quick_key] = event.text          # Create new
```

Agent discovers interrupt signal at next checkpoint → stops current round → pending text used as input for new round.

### Complete Isolation Across Sessions

`_running_agents` key is `_quick_key` (composed of platform + user_id + chat_id), different sessions have independent keys:

| Scenario | Interrupted? | Reason |
|------|:---:|------|
| Plain text in same chat window | ✅ | interrupt() interrupts current agent |
| /queue in same chat window | ❌ | Queue and wait for current to complete |
| Photo in same chat window | ❌ | Auto-queue and merge |
| Different chat window / different user | ❌ | Different _quick_key, independent threads in parallel |

Agents for different sessions execute in thread pool via `run_in_executor`, truly parallel.

## Relationships with Other Systems

- [[messaging-gateway-architecture]] — Session is core component of gateway
- [[multi-agent-architecture]] — Interrupt propagates to child agents (`_active_children`)
- [[session-search-and-sessiondb]] — SQLite SessionDB provides FTS5 search
- [[cron-scheduling]] — Session origin used for cron delivery routing
- [[memory-system-architecture]] — Expired sessions trigger memory flush
