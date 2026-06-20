---
title: Prompt Caching Optimization Architecture
created: 2026-04-07
updated: 2026-04-08
type: concept
tags: [architecture, module, performance, cost-optimization, anthropic]
sources: [agent/prompt_caching.py, run_agent.py]
confidence: medium

---

# Prompt Caching — Anthropic Cache Optimization Architecture

## Overview

Prompt Caching is located in `agent/prompt_caching.py` (2KB/72 lines), implements **Anthropic `system_and_3` caching strategy**, reducing input token costs by approximately 75% in multi-turn conversations.

Core Philosophy: **Maximum 4 cache_control breakpoints — system prompt + last 3 non-system messages.**

## Architecture Principles

### system_and_3 Strategy

Anthropic's prompt cache allows marking `cache_control` breakpoints in messages. Content before breakpoints is cached, and subsequent requests hitting the cache only incur minimal cache_read fees (approximately 10% of normal cost).

Anthropic limits to **maximum 4 breakpoints**, Hermes' allocation strategy:

| Breakpoint | Position | Cached Content | Stability |
|---|---|---|---|
| 1 | system prompt | Identity + platform hints + skill index | Highest (unchanged across all turns) |
| 2 | 3rd-to-last message | Early conversation content | High (unchanged for first 2 turns) |
| 3 | 2nd-to-last message | Mid conversation content | Medium (unchanged for first 1 turn) |
| 4 | Last message | Recent conversation content | Low (rolls every turn) |

### Rolling Window Mechanism

```
Turn 1: [system prompt★] [user1★] [assistant1] [assistant2]
                        ↑breakpoint2 ↑breakpoint3  ↑breakpoint4

Turn 2: [system prompt★] [user1] [assistant1★] [user2★] [assistant2★]
                        ↑new breakpoint2 ↑new breakpoint3 ↑new breakpoint4

Turn 3: [system prompt★] [user1] [assistant1] [user2] [assistant2★] [user3★] [assistant3★]
                                                      ↑new breakpoint2 ↑new breakpoint3 ↑new breakpoint4
```

★ = cache_control marker. With each new request, the breakpoint window rolls forward.

## Core Components

### 1. cache_control Marker Injection

```python
def _apply_cache_marker(msg, cache_marker, native_anthropic=False):
    """
    Handles all message format variants:
    
    1. tool role → only mark in native_anthropic mode
    2. empty content → mark directly at message level
    3. string content → convert to [{"type": "text", "text": ..., "cache_control": ...}]
    4. list content → add cache_control to last element
    """
```

**Design Considerations**: Anthropic API accepts multiple message formats (strings, object lists, tool results), `_apply_cache_marker` handles all formats uniformly.

### 2. Main Function

```python
def apply_anthropic_cache_control(
    api_messages,
    cache_ttl="5m",        # cache TTL: 5 minutes or 1 hour
    native_anthropic=False # whether to use native Anthropic format
):
    """
    1. Deep copy messages (don't modify original data)
    2. creates marker: {"type": "ephemeral"} or {"type": "ephemeral", "ttl": "1h"}
    3. Add breakpoint to system prompt (if first message)
    4. Find last 3 non-system messages from back to front, add breakpoints
    5. Return marked message list
    """
```

### 3. Handling Different Roles

| Role | Caching Strategy |
|---|---|
| system | Always mark (most stable cache point) |
| tool | Only mark at message level in native_anthropic mode |
| assistant/user | Mark on last element of content |

## TTL Configuration

```python
marker = {"type": "ephemeral"}         # default: 5 minute TTL
marker = {"type": "ephemeral", "ttl": "1h"}  # 1 hour TTL
```

**Use Cases**:
- **5m (default)**: Suitable for rapid consecutive conversations, high cache hit rate
- **1h**: Suitable for long conversation intervals, tolerates higher cache misses

## Cost Efficiency

Assuming system prompt is 2000 tokens, average conversation is 5000 tokens per turn:

| Scenario | No Cache Cost | Cache Hit Cost | Savings |
|---|---|---|---|
| Single turn (system prompt + 1 message) | ~7000 tokens × price | ~2000 tokens × cache_read + 5000 × normal | ~70% |
| 10-turn conversation | 10 × 7000 = 70K tokens | ~2000 × cache_read + (70K-2000) × normal | ~75% |
| 50-turn conversation | 50 × 7000 = 350K tokens | ~2000 × cache_read + (350K-2000) × normal | ~85% |

## Design Superiority

### Comparison with No-Cache Approach

| Dimension | No Cache | Prompt Caching |
|---|---|---|
| System prompt cost | Pay every time | Pay only first time |
| Early conversation cost | Pay every time | Only cache_read on hit |
| Latency | No impact | Reduced on cache hit |
| Code complexity | Low | 72 lines pure function |
| Applicable Scenarios | All models | Anthropic models only |

### Pure Function Design

```python
# No class state, no AIAgent Dependencies
# Input message list → Output marked message list
# Deep copy ensures original data is not modified
```

This allows caching logic to be tested independently and doesn't affect the main conversation flow.

## Integration Point

Prompt caching is called in `_build_api_kwargs()` in `run_agent.py`:
1. Build complete message list
2. If current provider is Anthropic → invokes `apply_anthropic_cache_control()`
3. If `developer_role` needs switching → convert system message to developer role
4. Send to API

## Relationship with Other Systems

- [[smart-model-routing]] — Cache cost information from models.dev
- [[auxiliary-client-architecture]] — Auxiliary models don't use prompt caching
- [[context-compressor-architecture]] — Context compression reduces message count, indirectly affects cache breakpoint positions
