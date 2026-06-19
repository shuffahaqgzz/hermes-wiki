---
title: Agent Loop and Prompt Assembly
created: 2026-04-07
updated: 2026-06-13
type: concept
tags: [agent-loop, prompt-builder, architecture, component]
sources: [hermes-agent source code analysis 2026-04-07]
confidence: high
---

# Agent Loop and Prompt Assembly

## AIAgent Core Loop

```python
# run_agent.py
class AIAgent:
    def __init__(self,
        model: str = "anthropic/claude-opus-4.6",
        max_iterations: int = 90,
        enabled_toolsets: list = None,
        disabled_toolsets: list = None,
        quiet_mode: bool = False,
        save_trajectories: bool = False,
        platform: str = None,           # "cli", "telegram", etc.
        session_id: str = None,
        skip_context_files: bool = False,
        skip_memory: bool = False,
        # ... more parameters
    ): ...

    def chat(self, message: str) -> str:
        """Simple interface — returns final response string"""

    def run_conversation(self, user_message, system_message=None,
                         conversation_history=None, task_id=None) -> dict:
        """Full interface — returns dict {final_response, messages}"""
```

## Conversation Loop

```python
while api_call_count < self.max_iterations and self.iteration_budget.remaining > 0:
    response = client.chat.completions.create(
        model=model,
        messages=messages,
        tools=tool_schemas
    )
    if response.tool_calls:
        for tool_call in response.tool_calls:
            result = handle_function_call(tool_call.name, tool_call.args, task_id)
            messages.append(tool_result_message(result))
        api_call_count += 1
    else:
        return response.content  # Final response
```

- Fully synchronous execution
- Message format follows OpenAI standard: `{"role": "system/user/assistant/tool", ...}`
- Reasoning content stored in `assistant_msg["reasoning"]`

## System Prompt Construction

`AIAgent._build_system_prompt()` concatenates `prompt_parts` in fixed order, then `"\n\n".join(prompt_parts)` returns the complete system prompt. The prompt is assembled in a fixed 13-layer order, starting with SOUL.md identity and ending with session context. See [[prompt-builder-architecture]] for the full modular architecture, and [[system-prompt-construction-details]] for the complete layer-by-layer breakdown.

**Caching**: the system prompt is built only once per session (`self._cached_system_prompt`) and rebuilt only after context compression, ensuring each turn reuses the same prompt → maximizing LLM prefix cache hit rate.

**Memory frozen pattern**: MEMORY.md / USER.md content is a snapshot taken at load time. New memories written during conversation take effect in the next session only — a deliberate design to protect the prefix cache.

## See Also

- [[system-prompt-construction-details]] — Full system prompt construction layer details, platform hints, execution guidance, context files, and skill caching
- [[prompt-builder-architecture]] — Modular system prompt construction architecture
- [[context-compressor-architecture]] — Context compression and summarization mechanism

## Related Files

- `run_agent.py` — AIAgent class implementation
- `agent/prompt_builder.py` — System prompt assembly (1621 lines)
- `model_tools.py` — Tool orchestration
- `agent/context_compressor.py` — Context compression
- `agent/prompt_caching.py` — Anthropic prompt caching
