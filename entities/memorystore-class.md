---
title: MemoryStore Class
created: 2026-04-07
updated: 2026-04-07
type: entity
tags: [component, memory, module]
sources: [hermes-agent source code analysis 2026-04-07]
confidence: medium

---

# MemoryStore Class

## Location

`tools/memory_tool.py`

## Overview

MemoryStore is the core class of the memory system, managing read and write operations for MEMORY.md and USER.md.

## Constructor

```python
class MemoryStore:
    def __init__(self, memory_char_limit=2200, user_char_limit=1375):
        self.memory_entries: List[str] = []
        self.user_entries: List[str] = []
        self.memory_char_limit = memory_char_limit
        self.user_char_limit = user_char_limit
        self._system_prompt_snapshot: Dict[str, str] = {"memory": "", "user": ""}
```

## Core Methods

### `load_from_disk()`

Loads entries from disk and captures frozen snapshot.

### `add(target, content) -> Dict`

Adds new entry, checks for duplicates and character limits.

### `replace(target, old_text, new_content) -> Dict`

Replaces entry using short unique substring matching.

### `remove(target, old_text) -> Dict`

Removes entry containing specified text.

### `format_for_system_prompt(target) -> Optional[str]`

Returns frozen snapshot for system prompt injection.

## Key Design

- **Frozen snapshot pattern** — System prompt remains unchanged during session
- **Atomic writes** — Temporary file + os.replace() ensures consistency
- **File locking** — fcntl.flock() for concurrency safety
- **Security scanning** — Detects injection and leak patterns

## Related Pages

- [[memory-system-architecture]] — Overall memory system architecture
- [[skills-and-memory-interaction]] — Interaction design between skills and memory
- [[security-defense-system]] — Memory content security scanning

## Related Files

- `tools/memory_tool.py` — Implementation
- `agent/memory_manager.py` — Manager
- `agent/prompt_builder.py` — System prompt integration
