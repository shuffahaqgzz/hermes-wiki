---
title: Code Execution Sandbox (execute_code)
created: 2026-04-10
updated: 2026-04-10
type: concept
tags: [sandbox, code-execution, tools, architecture]
sources: [tools/code_execution_tool.py]
confidence: medium

---

# Code Execution Sandbox

## Overview

The `execute_code` tool lets the LLM write a Python script and execute it in an isolated subprocess. The script can call back into a limited set of Hermes tools via RPC, compressing multi-step tool chains into a single inference, reducing token consumption and latency.

## Core Value

```text
Traditional: 10 tool call rounds = 10 LLM inferences + 10x context bloat
execute_code: 1 LLM script write + 1 execution, intermediate results stay out of context
```

## Sandbox Limits

### Allowed Tools (only 7)

```python
SANDBOX_ALLOWED_TOOLS = [
    "web_search",      # Search
    "web_extract",     # Web page extraction
    "read_file",       # Read file
    "write_file",      # Write file
    "search_files",    # Search files
    "patch",           # Modify file
    "terminal",        # Terminal command
]
```

### Resource Limits

```python
DEFAULT_TIMEOUT = 300         # 5 minute timeout
DEFAULT_MAX_TOOL_CALLS = 50   # Max 50 tool calls
MAX_STDOUT_BYTES = 50_000     # Output limit 50KB
MAX_STDERR_BYTES = 10_000     # Error output limit 10KB
```

Overridable via `code_execution.*` in config.yaml.

## Two Communication Modes

| Mode | Applicable Backend | Communication Method |
|------|---------|---------|
| **UDS (Unix Domain Socket)** | local | Parent process opens RPC listener, child process calls tools via socket |
| **File-based RPC** | Docker / SSH / Modal / Daytona | Child writes request file → Parent polls → Writes response file |

### Flow

```text
1. Parent generates hermes_tools.py stub (containing RPC functions)
2. Parent starts RPC listener (UDS socket or file polling thread)
3. Child process executes the LLM-written script
4. Script calls hermes_tools.web_search(...) etc.
   → Sent back to parent via RPC → Parent calls the real tool → Returns result
5. Only final stdout is returned to LLM, intermediate results stay out of context
```

## Relationship with Terminal Backend

execute_code scripts **execute in the current terminal backend**. If the backend is Docker, the script runs inside Docker and calls back to host tools via file-based RPC.

## Related Pages

- [[terminal-backends]] — Which backend the script executes in
- [[large-tool-result-handling]] — Overflow protection for tool results

## Key Source Code

- `tools/code_execution_tool.py` (1347 lines) — Complete sandbox implementation
