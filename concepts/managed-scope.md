---
title: Managed Scope — IT-Pushed Config Layer
created: 2026-06-19
updated: 2026-06-19
type: concept
tags: [architecture, configuration, managed-scope, security, isolation, deployment]
sources: [hermes_cli/managed_scope.py, website/docs/user-guide/managed-scope.md]
confidence: high

---

# Managed Scope — IT-Pushed Config Layer

Part of [[configuration-and-profiles]].

## Overview

Managed scope lets an administrator push a baseline of configuration and secrets that a standard (non-root) user **cannot override**. Intended for fleet/org deployments where IT needs to pin specific values (model provider, shared API base URL, `security.redact_secrets: true`) across every user on a machine.

**Distinct from** the package-manager–managed install lock (`HERMES_MANAGED` / `is_managed()`): that lock blocks *all* config mutation; managed scope injects *specific immutable values* on a per-key basis. The two are independent and can coexist.

## Architecture

```
/etc/hermes/              # System-level directory (root-owned, 0755)
├── config.yaml           # Managed config layer (wins over ~/.hermes/config.yaml)
└── .env                  # Managed env layer (wins over ~/.hermes/.env + shell)
```

**Enforcement is filesystem permissions only** — directory mode `0755`, files `0644`. Readable by everyone, writable only by root.

### Resolution Order

| Tier | config.yaml | .env |
|------|-------------|------|
| 1 (highest) | `/etc/hermes/config.yaml` (managed) | `/etc/hermes/.env` (managed) |
| 2 | `~/.hermes/config.yaml` (user) | `~/.hermes/.env` (user) |
| 3 | built-in defaults | pre-existing shell environment |

Merging is **leaf-level**: pinning `model.default` does not freeze the rest of `model.*`.

### Override

`HERMES_MANAGED_DIR` env var relocates the managed directory (for containers/non-`/etc` deployments). Set by the administrator, never persisted by Hermes. `hermes doctor` reports the resolved managed directory.

## Key Components

| Module | Responsibility |
|--------|---------------|
| `hermes_cli/managed_scope.py` | `get_managed_dir()` — resolve managed directory; `_cached_read()` — mtime-keyed config/env loading with thread-safe cache; `invalidate_managed_cache()` — test/reload support |

### Resolution Logic (`get_managed_dir()`)

1. Check `$HERMES_MANAGED_DIR` — deployment override (non-empty + directory exists)
2. Check `/etc/hermes` — POSIX default (ignored under pytest to prevent test leakage)
3. Return `None` if neither exists (no managed scope, cheap + side-effect-free)

### Caching

Config and env files are cached with `(mtime_ns, size)` keys. Cache is invalidated on `invalidate_managed_cache()` calls. Parse failures are logged loudly but never raise — a malformed managed file can't brick startup.

## CLI Integration

```bash
hermes config      # Shows header naming managed source + pinned keys
hermes doctor      # Reports resolved managed dir + pinned key counts
hermes config set model.default my/model
# → Cannot set 'model.default': it is managed by your administrator
#   (/etc/hermes/config.yaml) and cannot be changed.
```

## Setup (Administrators)

```bash
sudo mkdir -p /etc/hermes
sudo tee /etc/hermes/config.yaml >/dev/null <<'YAML'
model:
  provider: nous
security:
  redact_secrets: true
YAML
sudo chmod 0755 /etc/hermes
sudo chmod 0644 /etc/hermes/config.yaml
```

## Security Model (v1)

- **Enforcement is filesystem permissions only.** If a user has write access to the managed directory (or runs as root), managed scope is advisory.
- **The managed `.env` is world-readable** (`0644`). Use for shared, non-sensitive values (org API base URL, feature defaults) rather than high-sensitivity secrets.
- **Agent tools are not hard-blocked** from a managed env value. v1 is a management-convenience boundary, not an un-escapable sandbox.

### Out of Scope (v1)

- Hard boundary the agent itself cannot escape
- Native managed locations on macOS/Windows (v1 is Linux/POSIX-first)
- Drop-in fragment directories (`managed.d/`)
- Signed/integrity-checked managed files
- Remote/MDM delivery

## Related Pages

- [[configuration-and-profiles]] — Full configuration hierarchy including managed scope
- [[profile-management]] — Profile isolation architecture
- [[credential-pool-and-isolation]] — Credential isolation across profiles

## Key Source Code

| File | Responsibility |
|------|---------------|
| `hermes_cli/managed_scope.py` (214 lines) | Managed scope resolver, loaders, cache, key extraction |
| `hermes_cli/config.py` | `load_config()` — integrates managed scope into config resolution |
| `website/docs/user-guide/managed-scope.md` | Official documentation |
