---
title: Fuzzy Matching Engine
created: 2026-04-07
updated: 2026-06-13
type: concept
tags: [architecture, tool, reliability, fuzzy-matching]
sources: [hermes-agent source code analysis 2026-04-07]
confidence: high

---

# Fuzzy Matching Engine

## Design Principles

When Agent modifies files, it needs to find the text to replace. LLM-generated text may have subtle differences from original (spaces, indentation, escape sequences, etc.). Hermes implements an **8-strategy chain**, gradually degrading from exact match to fuzzy match, maximizing match success rate.

Inspired by OpenCode's fuzzy matching implementation.

## Strategy Overview

The engine applies strategies in order, stopping at the first successful match:

1. **Exact match** — Direct string matching
2. **Line trimmed** — Remove leading/trailing whitespace per line before matching
3. **Whitespace normalized** — Collapse multiple spaces/tabs to single space
4. **Indentation flexible** — Completely ignore indentation differences
5. **Escape normalized** — Convert literal escape sequences to actual characters
6. **Trimmed boundary** — Only trim whitespace from first and last lines
7. **Block anchor** — Anchor on first/last lines, use similarity matching for middle content
8. **Context aware** — Line-by-line similarity matching with 50% threshold

For detailed implementation of each strategy, see [[fuzzy-matching-engine-strategies]].

## Advantages Analysis

### Match Success Rate

| Scenario | Exact Match | 8 Strategy Chain |
|------|----------|----------|
| Completely identical | ✅ | ✅ |
| Leading/trailing space differences | ❌ | ✅ Strategy 2/6 |
| Indentation differences | ❌ | ✅ Strategy 4 |
| Escape sequence differences | ❌ | ✅ Strategy 5 |
| Smart quotes | ❌ | ✅ Strategy 7 |
| Middle content tweaks | ❌ | ✅ Strategy 7/8 |

### Comparison with Other Tools

| Feature | Hermes | sed/awk | Cursor |
|------|--------|---------|--------|
| Exact match | ✅ | ✅ | ✅ |
| Whitespace tolerance | ✅ 8 strategies | ❌ | ✅ Partial |
| Unicode normalization | ✅ | ❌ | ✅ |
| Similarity matching | ✅ | ❌ | ❌ |
| Position mapping | ✅ Precise | N/A | ✅ |

## Related Pages

- [[model-tools-dispatch]] — Tool orchestration and dispatch (upper layer calling fuzzy matching)
- [[tool-registry-architecture]] — Tool registration system (file tools registered via registry)
- [[skills-system-architecture]] — Skill management tools use fuzzy matching

## Related Files

- `tools/fuzzy_match.py` — Fuzzy matching engine implementation
- `tools/skill_manager_tool.py` — Skill management calls fuzzy matching
- `tools/file_tools.py` — File tools call fuzzy matching
