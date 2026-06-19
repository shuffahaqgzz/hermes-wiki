---
title: Prompt Builder System Prompt Construction Architecture
created: 2026-04-08
updated: 2026-06-14
type: concept
tags: [architecture, module, component, agent, prompt-builder]
sources: [agent/prompt_builder.py]
confidence: high
---

# Prompt Builder — System Prompt Construction Architecture

## Overview

Prompt Builder is located in `agent/prompt_builder.py` (78KB/1621 lines), responsible for **assembling system prompts**—identity definition, platform prompts, skill index, context files. All functions are stateless, called by `AIAgent._build_system_prompt()` to concatenate modules.

Core principle: **System prompt is modularly assembled, each component can be independently tested and replaced.**

## Architecture Principles

### Prompt Component Hierarchy (Verified Structure)

`_build_system_prompt()` concatenates `prompt_parts` array in fixed order, finally `"\n\n".join(prompt_parts)` returns complete system prompt. Real structure verified based on actual API request capture (~36K chars / 10K tokens):

```
system prompt =
  ① Agent identity — SOUL.md (~/.hermes/SOUL.md, used if exists, otherwise DEFAULT_AGENT_IDENTITY)
  ② Tool use enforcement (TOOL_USE_ENFORCEMENT_GUIDANCE, filtered by model family)
  ③ Model-specific execution guidance (OpenAI/Google specific, filtered by model family)
  ④ User/Gateway system message (if run_conversation passes system_message)
  ⑤ Memory guidance (hardcoded prompt telling model how to use memory tool)
  ⑥ MEMORY snapshot — ~/.hermes/memories/MEMORY.md (frozen, unchanged for entire session)
  ⑦ USER PROFILE snapshot — ~/.hermes/memories/USER.md (frozen, unchanged for entire session)
  ⑧ External Memory Provider block (mem0/honcho/holographic etc., if enabled)
  ⑨ Skills index (build_skills_system_prompt, scans ~/.hermes/skills/)
  ⑩ Project context files (.hermes.md → AGENTS.md → CLAUDE.md → .cursorrules, first match wins)
  ⑪ Session metadata (timestamp, Model, Provider, Session ID)
  ⑫ Platform hints (PLATFORM_HINTS, Telegram/Discord/CLI etc.)
  ⑬ Session context (Gateway injection: source, Home Channel, delivery options)
```

**Key Points**:
- **SOUL.md is loaded independently**, does not participate in "project context files" first-match-wins competition
- **Memory snapshots use frozen mode** — system prompt is built once per session and cached (`self._cached_system_prompt`), only rebuilt after context compression, protecting prefix cache
- **The entire system prompt is a single message** (`role: "system"`), not multiple messages concatenated

## Core Components

The prompt builder implements several key subsystems. See [[prompt-builder-details]] for full technical specifications.

1. **Context File Discovery** — Two independent loading paths: SOUL.md (agent identity, globally unique) and project context files (`.hermes.md` → `AGENTS.md` → `CLAUDE.md` → `.cursorrules`, first match wins, mutually exclusive)
2. **Skill Index and Caching** — Scans `~/.hermes/skills/`, parses frontmatter, checks platform compatibility, with disk snapshot for cold start optimization
3. **Context File Injection Protection** — Multi-layer threat detection: regex pattern matching + invisible Unicode character detection, replacing threats with `[BLOCKED]` markers
4. **Platform Hints** — Platform-specific behavior guidance for Telegram, Discord, CLI, cron, WhatsApp, Slack, Signal, email, SMS
5. **Model-Specific Execution Guidance** — Different tool persistence and verification guidance for OpenAI/GPT vs Gemini/Gemma model families

## Design Superiority

### Modular Advantages

| Dimension | Monolithic Prompt | Modular Prompt Builder |
|---|---|---|
| test | Hard to unit test | Each component tested independently |
| Customization | Requires full replacement | Dynamically assembled by platform/model/skill |
| security | Injection hard to detect | Context files scanned independently |
| Maintenance | Changing one part affects everything | Components evolve independently |
| cache | Cannot cache | Skill index can be cached |

### Security Protection

Traditional context file injection has no protection. Prompt Builder uses **multi-layer detection** to ensure injected content won't change Agent behavior:
1. Threat pattern regex matching (10 common patterns)
2. Invisible Unicode character detection (5 zero-width + 5 bidirectional controls)
3. Replace with `[BLOCKED: filename contained potential prompt injection]` marker rather than silent discard

## Configuration and Operations

### Custom Agent Identity

Create `~/hermes-agent/SOUL.md` to define personalized identity.

### Project-Level Configuration

Create `.hermes.md` in project root, content will be injected into system prompt.

### Disable Specific Skills

```yaml
# config.yaml
skills:
  disabled: ["some-skill", "another-skill"]
```

## Relationship with Other Systems

- [[tool-registry-architecture]] — Skill conditional activation depends on available toolsets
- [[context-compressor-architecture]] — Compressed message list passed to prompt builder to rebuild prompt
- [[memory-system-architecture]] — Memory guidance is part of the prompt
- [[agent-loop-and-prompt-assembly]] — Prompt builder is called by agent loop

## See Also

- [[prompt-builder-details]] — Technical implementation details and code specifications
