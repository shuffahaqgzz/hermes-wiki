---
title: Memory Store Layer (MemoryStore)
created: 2026-04-07
updated: 2026-06-13
type: concept
tags: [memory, architecture, storage, memory-store, frozen-snapshot, security]
sources: [tools/memory_tool.py]
confidence: high
---

# Memory Store Layer (MemoryStore)

Part of [[memory-system-architecture]].

## Overview

MemoryStore is the **Storage Layer** of Hermes' memory system. It manages persistent facts stored in dual markdown files on disk, with a critical **frozen snapshot** design that keeps the system prompt stable across an entire session.

File path: `tools/memory_tool.py` (561 lines)

## Dual-File Storage

- **`MEMORY.md`** (default limit 2200 characters) — Agent's personal notes (environment facts, project conventions, tool characteristics)
- **`USER.md`** (default limit 1375 characters) — User profile (preferences, communication style, expectations)
- Storage path: `{HERMES_HOME}/memories/`
- Entry separator: `§` (section sign), supports multi-line entries

## Frozen Snapshot Mode

This is the most critical design decision:

```text
Session start → load_from_disk() → read files → capture snapshot to _system_prompt_snapshot
                                                     │
                                              Snapshot injected into system prompt
                                              (unchanged for entire session)
                                                     │
Mid-session write → update disk file + memory_entries ─────── does not modify system prompt
                                                     │
Next session → re-run load_from_disk() → new snapshot takes effect
```

**Why?** Keeps system prompt stable → Anthropic prefix cache remains valid. Writes are immediately persisted to disk, but the current session's system prompt cannot see its own writes.

## Atomic Writes + File Locking

```python
# Atomic write: temp file + fsync + os.replace()
def _write_file(path, entries):
    fd, tmp_path = tempfile.mkstemp(dir=path.parent)
    os.fsync(f.fileno())
    os.replace(tmp_path, str(path))  # Atomic operation

# File lock: separate .lock file + fcntl exclusive lock
def _file_lock(path):
    lock_path = path.with_suffix(path.suffix + ".lock")  # Don't lock the data file itself
    fcntl.flock(fd, fcntl.LOCK_EX)
```

Readers always see either the complete old file or the complete new file, with no intermediate state.

## Security Scanning

All written content goes through 12 threat pattern detections + invisible Unicode character detection:

> **Note**: Threat patterns were refactored from inline constants to a shared library at `tools/threat_patterns.py`. The patterns below are from the original implementation; see `tools/threat_patterns.py` for the current source of truth.

```python
# Original inline patterns (now in tools/threat_patterns.py)
_MEMORY_THREAT_PATTERNS = [
    # Prompt injection
    ("ignore previous instructions", "prompt_injection"),
    ("you are now", "role_hijack"),
    ("do not tell the user", "deception_hide"),
    ("act as if you have no restrictions", "bypass_restrictions"),
    # Exfiltration
    ("curl ... $KEY|TOKEN|SECRET|PASSWORD|CREDENTIAL|API", "exfil_curl"),
    ("wget ... $KEY|TOKEN|SECRET", "exfil_wget"),
    ("cat .env|credentials|.netrc|.pgpass|.npmrc|.pypirc", "read_secrets"),
    # Backdoor
    ("authorized_keys|~/.ssh", "ssh_backdoor"),
    # ... 12 patterns total
]
```

## System Prompt Formatting

```text
════════════════════════════════════════════════════
MEMORY (your personal notes) [65% — 1,430/2,200 chars]
════════════════════════════════════════════════════
Entry 1
§
Entry 2
```

## MemoryStore Core API

| Method | Behavior |
|------|------|
| `load_from_disk()` | Read files → deduplicate → capture frozen snapshot |
| `add(target, content)` | Security scan → dedup check → check char limit → append → persist |
| `replace(target, old_text, new_content)` | Substring match old entry → replace → security scan → persist |
| `remove(target, old_text)` | Substring match → delete → persist |
| `format_for_system_prompt(target)` | Returns **frozen snapshot** (not real-time state) |

## Memory Tool as Seen by the LLM

```python
# tools/memory_tool.py:489-538 — tool schema
{
    "name": "memory",
    "description": "Save durable facts about the user or environment...",
    "parameters": {
        "action": "add | replace | remove",
        "target": "memory | user",
        "content": "Content to add/replace",
        "old_text": "Old text to match (required for replace/remove)"
    }
}
```

Guidance in the system prompt (`agent/prompt_builder.py:143-157`):

```text
MEMORY_GUIDANCE:
- Save user preferences, environment details, tool characteristics, stable conventions
- Prioritize saving information that "reduces future user corrections"
- Do not save: task progress, session results, completed work logs, temporary TODOs
- Discovered a new method? Save with the skill tool, not memory
```

## Configuration

```yaml
# config.yaml
memory:
  memory_enabled: true           # Enable MEMORY.md (default false)
  user_profile_enabled: true     # Enable USER.md (default false)
  memory_char_limit: 2200        # MEMORY.md character limit
  user_char_limit: 1375          # USER.md character limit
  nudge_interval: 10             # How many turns before triggering background memory review
  flush_min_turns: 6             # Minimum turns before compression allows flush
  provider: honcho               # External provider name (optional)
```

## See Also

- [[memory-system-architecture]] — Full architecture overview
- [[memory-orchestration-and-plugins]] — MemoryManager orchestration layer
- [[memory-agent-integration-and-lifecycle]] — Agent integration chain
- [[security-defense-system]] — Memory content security scanning
- [[prompt-caching-optimization]] — How frozen snapshots protect prefix cache
