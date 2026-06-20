---
title: Skills and Memory Interaction
created: 2026-04-07
updated: 2026-04-07
type: concept
tags: [skill, memory, architecture, best-practice]
sources: [hermes-agent source code analysis 2026-04-07]
confidence: medium

---

# Skills and Memory Interaction

## Design Philosophy

Skills and Memory are two **different types of persistence mechanisms** in Hermes Agent — they complement rather than compete with each other:

| Dimension | Memory | Skills |
|-----------|--------|--------|
| **Stored Content** | Facts, preferences, lessons learned | Procedural knowledge, workflows |
| **Capacity** | MEMORY.md: 2200 chars<br>USER.md: 1375 chars | No hard limit |
| **Format** | Entry list (§ delimited) | Markdown documents + file structure |
| **Purpose** | Quick lookup of stable facts | Complete guides for complex tasks |
| **Loading Method** | Injected into system prompt | Progressive disclosure (metadata → full content) |
| **When to Use** | User preferences, environment facts, tool quirks | Complex workflows with 5+ tool calls |

## Decision Tree

```text
After completing a task, ask:

Is this knowledge...
├─ A simple stable fact? → Save to Memory
│   (e.g. "user prefers Chinese", "server is at /root")
│
└─ A complex procedural process? → Create as Skill
    (e.g. "steps to deploy ML model", "workflow for debugging X")
```

## Behavioral Guidance

### Memory Guidance (injected into system prompt)

```text
You have persistent memory across sessions. Save durable facts using the memory tool:
user preferences, environment details, tool quirks, and stable conventions.
Memory is injected into every turn, so keep it compact and focused on facts
that will still matter later.

Prioritize what reduces future user steering — the most valuable memory is one
that prevents the user from having to correct or remind you again.

Do NOT save task progress, session outcomes, completed-work logs, or temporary
TODO state to memory; use session_search to recall those from past transcripts.
```

### Skills Guidance (injected into system prompt)

```text
After completing a complex task (5+ tool calls), fixing a tricky error,
or discovering a non-trivial workflow, save the approach as a skill
with skill_manage so you can reuse it next time.

When using a skill and finding it outdated, incomplete, or wrong,
patch it immediately with skill_manage(action='patch') — don't wait to be asked.
Skills that aren't maintained become liabilities.
```

## Skill Self-Improvement Loop

```text
1. Agent executes complex task (5+ tool calls)
   ↓
2. Detects new pattern or workflow
   ↓
3. Uses skill_manage(action='create') to create skill
   ↓
4. Next time a similar task is encountered → skills_list discovers the skill
   ↓
5. skill_view loads full instructions
   ↓
6. Issues found during execution → skill_manage(action='patch') to fix
   ↓
7. Skill continuously improves
```

## The Role of Session Search

`session_search` is the third persistence mechanism, used to recall **past conversations**:

```text
When the user references something from a past conversation or you suspect
relevant cross-session context exists, use session_search to recall it before
asking them to repeat themselves.
```

Comparison of the three mechanisms:

| Mechanism | Content | Retrieval Method |
|-----------|---------|------------------|
| **Memory** | Stable facts | Automatically injected into system prompt every turn |
| **Skills** | Procedural knowledge | Loaded on demand (progressive disclosure) |
| **Session Search** | Past conversation records | FTS5 full-text search + LLM summarization |

## Practical Examples

### Saving to Memory

```python
# User correction
memory(action='add', target='user', content='User prefers communicating in Chinese')

# Environment fact
memory(action='add', target='memory', content='Server is Ubuntu 22.04, Python 3.11')

# Tool quirk
memory(action='add', target='memory', content='patch tool uses fuzzy matching, minor whitespace differences won\'t break it')
```

### Creating as a Skill

```python
# Complex workflow
skill_manage(
    action='create',
    name='deploy-ml-model',
    content='---\nname: deploy-ml-model\n...'
)
```

## Maintenance Priority

```text
Memory > Skills > Session Search
```

- **Memory** is most important — injected every turn, directly affects behavior
- **Skills** are next — loaded on demand, but affect complex task quality
- **Session Search** is last — used for recalling context, not core behavior

## Related Pages

- [[skills-system-architecture]] — Skills system progressive disclosure architecture
- [[memory-system-architecture]] — Memory system frozen snapshots and atomic writes
- [[session-search-and-sessiondb]] — Session search as the third persistence mechanism

## Related Files

- `agent/prompt_builder.py` — Guidance text definitions
- `tools/memory_tool.py` — Memory implementation
- `tools/skills_tool.py` — Skills implementation
- `tools/session_search_tool.py` — Session Search implementation
- `hermes_state.py` — SessionDB (FTS5 search)
