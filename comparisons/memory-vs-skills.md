---
title: Memory System vs Skills System
created: 2026-06-13
updated: 2026-06-13
type: comparison
tags: [memory, skills, comparison, architecture]
sources:
  - concepts/skills-and-memory-interaction.md
  - concepts/memory-store-layer.md
  - concepts/skills-system-architecture.md
  - concepts/skills-system-architecture-core.md
confidence: high
---

# Memory System vs Skills System

Hermes Agent provides two distinct persistence mechanisms: **Memory** for stable facts and **Skills** for procedural knowledge. They complement each other rather than compete — understanding when to use each is critical for effective agent behavior.

## Comparison Table

| Dimension | Memory System | Skills System |
|-----------|--------------|---------------|
| **Purpose** | Quick lookup of stable facts — user preferences, environment details, tool quirks | Complete guides for complex tasks — multi-step workflows, deployment procedures |
| **Stored Content** | Facts, preferences, lessons learned (§-delimited entries) | Procedural knowledge, workflows, markdown documents with file structure |
| **Storage Mechanism** | Dual markdown files on disk: `MEMORY.md` (2200 chars) + `USER.md` (1375 chars), path `{HERMES_HOME}/memories/` | Directory structure under `~/.hermes/skills/`: `SKILL.md` + optional `references/`, `templates/`, `assets/` |
| **Format** | Flat entry list with `§` separator | Structured YAML frontmatter + markdown body + supporting files |
| **Update Frequency** | On-demand via `memory` tool (add/replace/remove); background nudge every N turns | On-demand via `skill_manage`; curator background maintenance (active → stale → archived); auto-review every N tool calls |
| **Token Cost** | **Always injected** into system prompt every turn — fixed overhead, but limited by char cap (2200/1375) | **Progressive disclosure** — only metadata (name, description) in system prompt; full content loaded on demand via `skill_view` |
| **Loading Method** | Frozen snapshot captured at session start, injected into system prompt unchanged for entire session | Lazy load: `skills_list` returns metadata only; `skill_view` loads full SKILL.md + references on request |
| **Security Model** | 12 threat pattern detections + invisible Unicode character scanning on all writes | Injection pattern scanning (`_INJECTION_PATTERNS`), platform filtering, trust level policies, pinned skill protection |
| **Persistence Pattern** | **Frozen snapshot** — writes persist to disk immediately but don't affect current session's system prompt until next session | **On-demand** — content is read from disk each time `skill_view` is called; no frozen state |
| **Capacity** | Hard character limits (2200 for MEMORY.md, 1375 for USER.md) | No hard limit — can scale with multiple skills and reference files |
| **Self-Improvement** | Manual — user or agent adds/updates entries | Autonomous — curator tracks usage via `.usage.json`, archives idle skills, agent can auto-create after complex tasks |

## When to Use Each

### Use Memory When:
- Recording a **simple stable fact** (e.g., "user prefers Chinese", "server is at /root")
- Storing **user preferences** and communication style
- Capturing **environment details** that affect all interactions
- The knowledge is **compact enough** to fit in a 2200-character file

### Use Skills When:
- Documenting a **complex procedural process** (e.g., "steps to deploy ML model")
- The workflow involves **5+ tool calls** and is non-trivial
- You need **supporting files** (templates, references, assets)
- The knowledge benefits from **structured formatting** with YAML metadata

## Decision Tree

```text
After completing a task, ask:

Is this knowledge...
├─ A simple stable fact? → Save to Memory
│   (e.g., "user prefers Chinese", "server is at /root")
│
└─ A complex procedural process? → Create as Skill
    (e.g., "steps to deploy ML model", "workflow for debugging X")
```

## Architecture Differences

### Memory Architecture
```
Session Start → load_from_disk() → capture frozen snapshot
                                         ↓
                                 Injected into system prompt
                                 (unchanged for entire session)
                                         ↓
Mid-session write → persist to disk ──── does NOT modify prompt
                                         ↓
Next session → re-run load_from_disk() → new snapshot takes effect
```

### Skills Architecture
```
System Prompt Build → scan ~/.hermes/skills/ → parse YAML frontmatter
                                                     ↓
                                              Inject skill INDEX only
                                              (name + description metadata)
                                                     ↓
Agent encounters task → skills_list() → see available skills
                                         ↓
                              skill_view("name") → load full content
                                         ↓
                              Execute workflow → skill_manage(patch) to fix
```

## Token Efficiency Trade-off

The key architectural difference is in token management:

- **Memory** trades a **fixed token cost** (always present in prompt) for **zero latency** — facts are immediately available without tool calls
- **Skills** trade **on-demand loading** (requires tool call) for **minimal baseline cost** — only metadata sits in the prompt, full content loaded only when needed

This is why Memory is limited to ~3500 characters total while Skills have no hard limit — Memory must fit in every prompt, while Skills are loaded lazily.

## Security Model Comparison

| Aspect | Memory | Skills |
|--------|--------|--------|
| **Write Scanning** | 12 threat patterns + invisible Unicode detection | Injection pattern scanning (`_INJECTION_PATTERNS`) |
| **Trust Levels** | All writes scanned equally | Platform filtering, conditional activation rules |
| **Pinning** | No pinning concept | Pinned skills protected from writes by `_pinned_guard()` |
| **Source Control** | Manual (frozen snapshot) | Curator tracks usage, archives idle skills |

## Interaction with Session Search

Both Memory and Skills work alongside a third persistence mechanism — **[[session-search-and-sessiondb]]**:

| Mechanism | Content | Retrieval Method |
|-----------|---------|------------------|
| **Memory** | Stable facts | Automatically injected into system prompt every turn |
| **Skills** | Procedural knowledge | Loaded on demand (progressive disclosure) |
| **Session Search** | Past conversation records | FTS5 full-text search + LLM summarization |

## Verdict

Memory and Skills serve **complementary roles** in the Hermes persistence architecture:

- **Memory** is the **fast path** — always available, zero latency, but limited in capacity and best for simple facts
- **Skills** are the **deep path** — scalable and structured, but require explicit loading and are better for complex procedures

The optimal strategy is to use **Memory for facts that reduce future user corrections** (preferences, environment, quirks) and **Skills for workflows that are complex enough to benefit from structured documentation** (procedures, guides, multi-step processes). Neither replaces the other — together they provide a complete persistence layer that balances token efficiency with comprehensive knowledge coverage.

## Related Pages

- [[skills-and-memory-interaction]] — Decision tree and interaction design
- [[memory-store-layer]] — MemoryStore frozen snapshot architecture
- [[skills-system-architecture]] — Skills progressive disclosure architecture
- [[skills-system-architecture-core]] — Skills discovery, filtering, and plugin namespacing
- [[session-search-and-sessiondb]] — The third persistence mechanism
- [[prompt-builder-architecture]] — How both systems integrate with the system prompt
