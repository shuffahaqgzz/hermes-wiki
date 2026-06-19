---
title: Gateway Multiplex — Multi-Profile Single-Process
created: 2026-06-19
updated: 2026-06-19
type: concept
tags: [gateway, architecture, multiplex, profile, deployment, lifecycle]
sources: [tui_gateway/server.py, gateway/run.py, website/docs/user-guide/multi-profile-gateways.md]
confidence: high

---

# Gateway Multiplex — Multi-Profile Single-Process

Part of [[messaging-gateway-architecture]].

## Overview

Gateway multiplexing lets a **single gateway process** serve messages for *every* profile on a box. Opt-in via `gateway.multiplex_profiles: true` on the default profile. When off (default), every behavior below is inert — one process per profile.

## When to Use Multiplexing

| Prefer multiplexing | Prefer one-process-per-profile |
|---------------------|-------------------------------|
| Container/VPS where N supervisor units are a burden | Hard process-level isolation between profiles |
| Many low-traffic profiles that don't each justify a full process | Separate memory footprints, independent crash domains |
| Single thing to start, monitor, and restart | Ability to restart one profile without touching others |

## Opt-In

```bash
hermes config set gateway.multiplex_profiles true
hermes gateway restart
```

Or in `~/.hermes/config.yaml`:

```yaml
gateway:
  multiplex_profiles: true
```

## What Changes When Multiplexing Is On

### 1. Secondary Profiles Must Not Start Their Own Gateway

A named-profile `hermes gateway start` / `run` is a **hard error** pointing back at the multiplexer. Pass `--force` only for deliberate separate-process override.

### 2. HTTP-Inbound Platforms Use `/p/<profile>/` URL Prefix

```
# default profile
POST http://host:8644/webhooks/<route>
# secondary profile
POST http://host:8644/p/coder/webhooks/<route>
```

An unknown profile prefix returns `404`. Port-binding platforms (`webhook`, `api_server`, `msgraph_webhook`, `feishu`, `wecom_callback`, `bluebubbles`, `sms`) must be configured **only on the default profile**.

### 3. Per-Credential Platforms Need Their Own Token Per Profile

Polling/connection platforms (Telegram, Discord, Slack, Matrix, Signal, …) work fine, but each profile must supply its **own bot token**. Two profiles with the same `(platform, token)` → startup fails fast (token-conflict safety).

### 4. Session Keys Are Namespaced by Profile

Each profile's sessions live under `agent:<profile>:…` namespace. The default profile keeps `agent:main:…` byte-for-byte — no migration needed.

### 5. One PID/Lock and One Status Surface

Single process-level PID and lock. `hermes status` reports the multiplexer and profiles it serves; `hermes status -p <name>` slices to one profile.

## What Does NOT Change

- Per-profile `.env` credential isolation (stricter — never unioned into shared env)
- Kanban, skills, memory, SOUL, model routing — all behave per-profile
- Subprocesses (MCP servers, Kanban workers) only see their own profile's secrets

## Implementation

The multiplexer is implemented in `tui_gateway/server.py` with four phases:

| Phase | Commit | Description |
|-------|--------|-------------|
| Phase 0 | `d82f9fa7f` | Config flag, profile enumeration |
| Phase 1 | `f35abb122` | HTTP-inbound `/p/<profile>/` routing |
| Phase 2 | `f538470cf` | Fail-closed profile credential isolation |
| Phase 3 | `d5d02eabb` | Secondary-profile adapter registry |
| Phase 4 | `1e70df5fd` | Lifecycle guard + per-profile observability |

## Related Pages

- [[messaging-gateway-architecture]] — Gateway overview and core architecture
- [[messaging-gateway-platforms]] — Platform adapters and plugin system
- [[configuration-and-profiles]] — Configuration hierarchy including managed scope
- [[profile-management]] — Profile directory structure and activation flow

## Key Source Code

| File | Responsibility |
|------|---------------|
| `tui_gateway/server.py` | Multiplex server implementation (881+ lines added) |
| `gateway/run.py` | Gateway main loop, profile enumeration |
| `website/docs/user-guide/multi-profile-gateways.md` | Official documentation |
