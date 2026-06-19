---
title: Context References (@ Reference System)
created: 2026-04-10
updated: 2026-04-10
type: concept
tags: [context, references, input, architecture]
sources: [agent/context_references.py, cli.py]
confidence: medium

---

# Context References (@ Reference System)

## Overview

Hermes supports using `@` prefixed references in user input to inject external content. The system automatically expands these into actual content and injects them into the message before sending to the LLM.

## Supported Reference Types

| Syntax | Function | Example |
|------|------|------|
| `@file:path` | Inject file content | `@file:src/main.py` |
| `@file:path:lines` | Inject specific lines of a file | `@file:main.py:10-50` |
| `@folder:path` | Inject directory structure | `@folder:src/` |
| `@diff` | Inject current git diff | `Check @diff for issues` |
| `@staged` | Inject git staged changes | `Review @staged code` |
| `@url:address` | Fetch and inject web page content | `@url:https://example.com` |
| `@git:ref` | Inject git object content | `@git:HEAD~1` |

## Processing Flow

```text
User input: "Help me review @file:main.py and @diff for issues"
    ↓
parse_context_references() — Regex matches all @ references
    ↓
_expand_reference() — Expands each into actual content
    ↓
Security checks:
  - Path must be within cwd or allowed_root (prevent path escape)
  - Reject sensitive files (.ssh/*, .env, .netrc, etc.)
  - Total injection must not exceed 50% of context window (hard limit), warn above 25%
    ↓
Inject into "--- Attached Context ---" block at end of message
    ↓
Send to LLM (@ reference markers removed from original text)
```

## Security Mechanisms

**Sensitive file interception**: The following paths are rejected from injection:
- `~/.ssh/*` (keys, config)
- `~/.bashrc`, `~/.zshrc`, `~/.profile` (shell configuration)
- `~/.netrc`, `~/.pgpass`, `~/.npmrc`, `~/.pypirc` (credential files)
- `skills/.hub/` (skill repository internal files)

**Injection volume limits**:
- Hard limit: Injected content must not exceed **50%** of model context window
- Soft limit: Print warning when exceeding **25%**
- When hard limit is exceeded, the entire reference operation is rejected (`blocked=True`)

**Path safety**: Reference paths are resolved to absolute paths and must be within `cwd` or `allowed_root` scope, preventing path traversal attacks like `@file:../../etc/passwd`.

## Difference from Context Files

| | Context References (@ references) | Context Files (AGENTS.md, etc.) |
|---|---|---|
| Trigger | User explicitly writes `@` in input | System auto-loads |
| Injection location | End of user message | system prompt |
| Content source | File/diff/URL/git | Fixed filenames |
| Lifecycle | Single turn | Entire session |

## Related Pages

- [[prompt-builder-architecture]] — Loading mechanism for Context Files (AGENTS.md, etc.)
- [[security-defense-system]] — Security check system

## Key Source Code

| File | Responsibility |
|------|------|
| `agent/context_references.py` | Reference parsing, expansion, security checks |
| `cli.py` | Entry point calling `preprocess_context_references()` |
