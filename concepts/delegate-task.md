---
title: Delegate Task — Subagent Delegation
created: 2026-04-08
updated: 2026-06-13
type: concept
tags: [agent, delegation, multi-agent, subagent, acp]
sources: [tools/delegate_tool.py, tools/mixture_of_agents_tool.py, run_agent.py]
confidence: high

---

Part of [[multi-agent-architecture]].

# Delegate Task — Subagent Delegation

Core multi-agent capability of the agent runtime. Parent agent spawns isolated child agents to execute independent tasks.

## Core Constants

```python
# tools/delegate_tool.py
DELEGATE_BLOCKED_TOOLS = frozenset([
    "delegate_task",   # Prohibit recursive delegation
    "clarify",         # Child agents cannot ask user questions
    "memory",          # Cannot write to shared MEMORY.md
    "send_message",    # Cannot produce cross-platform side effects (send_message is message delivery tool, not part of multi-agent mechanism)
    "execute_code",    # Child agents should reason step-by-step
])

MAX_DEPTH = 2                # Parent(0) → Child(1) → Grandchild rejected(2)
MAX_CONCURRENT_CHILDREN = 3  # Max 3 parallel child agents
DEFAULT_MAX_ITERATIONS = 50  # Default iteration limit per child agent
DEFAULT_TOOLSETS = ["terminal", "file", "web"]
```

## Orchestrator Role + Configurable Depth (v2026.4.18+)

`delegate_task` added `role` parameter, supporting `leaf` (default) and `orchestrator`:

```yaml
# config.yaml
delegation:
  max_concurrent_children: 3   # Concurrency lower bound, no upper limit
  max_spawn_depth: 1           # 1=flat (default), 2-3 unlocks nested delegation
  orchestrator_enabled: true   # Global switch
```

- **leaf**: Same as before, child agent cannot delegate further
- **orchestrator**: Child agent retains `delegation` toolset, can continue spawning its own workers

**Default flat posture**: When `max_spawn_depth=1`, orchestrator role silently downgrades to leaf. User must actively set `max_spawn_depth` to 2 or 3 to unlock nested delegation.

Added `DelegateEvent` enum (with legacy string backward compatibility) for gateway/ACP/CLI progress consumers.

## Cross-Agent File State Coordination (v2026.4.18+)

When multiple concurrent child agents modify files simultaneously, parent agent now sees consistent file state:
- Files written by child agents are visible to other child agents
- Parent agent sees all child agent file operations when receiving summary
- Prevents concurrent patch loss

## Function Signature

```python
def delegate_task(
    goal: Optional[str] = None,          # Single task mode
    context: Optional[str] = None,       # Background information
    toolsets: Optional[List[str]] = None,# Available toolsets
    tasks: Optional[List[Dict]] = None,  # Batch mode (max 3)
    max_iterations: Optional[int] = None,
    acp_command: Optional[str] = None,   # ACP subprocess command
    acp_args: Optional[List[str]] = None,
    parent_agent=None,                   # Auto-injected by framework
) -> str:  # Returns JSON
```

Two modes:
- **Single task**: Pass `goal`, execute directly (no thread pool overhead)
- **Batch**: Pass `tasks` array, `ThreadPoolExecutor(max_workers=3)` parallel

## Isolation Model

```text
Inherited from Parent Agent          Child Agent Exclusive (Fully Isolated)
─────────────────                     ─────────────────────
✓ Model / Provider / API Key          ✗ Conversation history (starts blank)
✓ Working directory (cwd)             ✗ Terminal session (independent)
✓ Credential Pool (same provider)     ✗ Intermediate tool calls (invisible to parent)
✓ Platform / session_db reference     ✗ Reasoning process (invisible to parent)
✓ Max tokens / reasoning config       ✗ Context files (skip_context_files=True)
                                       ✗ Memory (skip_memory=True)
```

## Child Agent Build Flow (_build_child_agent)

```python
def _build_child_agent(
    task_index: int,              # Index in batch
    goal: str,                    # Delegation goal
    context: Optional[str],       # Background
    toolsets: Optional[List[str]],# Toolsets (intersect with parent, minus blacklist)
    model: Optional[str],         # Can override parent model
    max_iterations: int,          # Independent iteration limit
    parent_agent,                 # Parent Agent reference
    override_provider=None, override_base_url=None,
    override_api_key=None, override_api_mode=None,
    override_acp_command=None, override_acp_args=None,
):
```

**Toolset calculation rule**: Child agents can never have more tools than parent.

```text
Child agent tools = (User specified ∩ Parent available) - DELEGATE_BLOCKED_TOOLS
```

## Credential Pool Sharing

```python
def _resolve_child_credential_pool(effective_provider, parent_agent):
    # Same provider → Share parent pool (rotation synced)
    # Different provider → Load that provider's own pool
    # No pool → Inherit parent's fixed credential
```

## Interrupt Propagation

```python
# run_agent.py — Parent Agent's interrupt() method
with self._active_children_lock:
    children_copy = list(self._active_children)
for child in children_copy:
    child.interrupt(message)  # Thread-safe propagation
```

Child agents register to `_active_children` during `_build_child_agent`, and deregister in `finally` after completion.

## Result Structure

Parent Agent only sees this structured summary, **does not see child agent's intermediate tool calls and reasoning**:

```json
{
  "results": [
    {
      "task_index": 0,
      "status": "completed",
      "summary": "Fixed the login bug by...",
      "api_calls": 12,
      "duration_seconds": 45.3,
      "model": "qwen3.6-plus",
      "exit_reason": "completed",
      "tokens": {"input": 8432, "output": 2341},
      "tool_trace": [
        {"tool": "read_file", "args_bytes": 45, "result_bytes": 1234, "status": "ok"},
        {"tool": "patch", "args_bytes": 234, "result_bytes": 56, "status": "ok"}
      ]
    }
  ],
  "total_duration_seconds": 52.1
}
```

## ACP Heterogeneous Orchestration

Delegate to external agents (like Claude Code) via ACP protocol:

```python
delegate_task(
    goal="Refactor this module",
    acp_command="claude",
    acp_args=["--acp", "--stdio", "--model", "claude-opus-4-6"]
)
```

Hermes as orchestrator, external agent as executor.

## See Also

- [[multi-agent-architecture]] — Overview and trigger mechanisms for all multi-agent systems
- [[mixture-of-agents-and-background-review]] — Multi-model collaborative reasoning and background experience extraction
- [[multi-agent-communication-and-infra]] — Inter-agent communication, iteration budget, and configuration
