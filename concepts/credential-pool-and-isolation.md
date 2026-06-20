---
title: Credential Pool and Environment Isolation System
created: 2026-04-07
updated: 2026-04-11
type: concept
tags: [architecture, credentials, security, isolation]
sources: [agent/credential_pool.py, hermes_cli/auth.py]
confidence: medium

---

# Credential Pool and Environment Isolation System

## Design Principles

Enterprise scenarios need multiple API keys to achieve:
1. **Load balancing** — Multiple keys share requests
2. **Failover** — Automatically switch when one key is rate-limited
3. **Cost control** — Different keys have different budgets

Hermes implements a **credential pool system**, supporting multi-key automatic rotation.

## Credential Pool Architecture

Core data structures located in `agent/credential_pool.py` (not `tools/`):

- **`PooledCredential`** — Single credential entry (dataclass), contains `runtime_api_key`, `runtime_base_url`, exhaustion state and count
- **`CredentialPool`** — Credential pool, manages selection, rotation and recovery of multiple credentials

### 4 Pool Selection Strategies

```yaml
# config.yaml
credential_pool:
  strategy: round_robin  # default
```

| Strategy | Behavior |
|------|------|
| `fill_first` | Always use first until exhausted, then switch to next |
| `round_robin` | Rotate in sequence, evenly distribute |
| `random` | Randomly select an available one |
| `least_used` | Select the one with least usage count |

### Key Methods

- `select()` — Select next available credential by strategy
- `mark_exhausted(entry)` — Mark exhausted + auto-rotate (exhaustion TTL is 1 hour, auto-recover after expiry)
- `try_refresh(entry)` — OAuth token refresh
- `has_available()` — Whether there are available credentials

## Credential Rotation Logic

```python
# 402 (billing exhausted) — immediate rotation
if status_code == 402:
    next_entry = pool.mark_exhausted_and_rotate(status_code=402, ...)
    if next_entry:
        self._swap_credential(next_entry)
        return True, False

# 429 (rate limit) — first retry, second rotation
if status_code == 429:
    if not has_retried_429:
        return False, True  # retry same credential
    next_entry = pool.mark_exhausted_and_rotate(status_code=429, ...)
    if next_entry:
        self._swap_credential(next_entry)
        return True, False

# 401 (unauthorized) — refresh first, rotate if failed
if status_code == 401:
    refreshed = pool.try_refresh_current()
    if refreshed:
        self._swap_credential(refreshed)
        return True, has_retried_429
    # Refresh failed — rotate
    next_entry = pool.mark_exhausted_and_rotate(status_code=401, ...)
    if next_entry:
        self._swap_credential(next_entry)
        return True, False
```

## Credential Swapping

```python
def _swap_credential(self, entry) -> None:
    \"\"\"Swap credential\"\"\"
    runtime_key = getattr(entry, \"runtime_api_key\", None)
    runtime_base = getattr(entry, \"runtime_base_url\", None) or self.base_url
    
    if self.api_mode == \"anthropic_messages\":
        self._anthropic_client.close()
        self._anthropic_api_key = runtime_key
        self._anthropic_base_url = runtime_base
        self._anthropic_client = build_anthropic_client(runtime_key, runtime_base)
        self._is_anthropic_oauth = _is_oauth_token(runtime_key)
        self.api_key = runtime_key
        self.base_url = runtime_base
        return
    
    # OpenAI compatible mode
    self.api_key = runtime_key
    self.base_url = runtime_base.rstrip(\"/\")
    self._client_kwargs[\"api_key\"] = self.api_key
    self._client_kwargs[\"base_url\"] = self.base_url
    self._replace_primary_openai_client(reason=\"credential_rotation\")
```

## Environment Isolation

```python
# HERMES_HOME isolation
def get_hermes_home() -> Path:
    \"\"\"Get Hermes home directory (supports Profile override)\"\"\"
    env_override = os.getenv(\"HERMES_HOME\")
    if env_override:
        return Path(env_override)
    return Path.home() / \".hermes\"

# Profile support
# ~/.hermes/ is default Profile
# HERMES_HOME=/path/to/custom uses custom Profile
```

### Profile Isolation Content

| Content | Isolated | Shared |
|------|------|------|
| Configuration (config.yaml) | ✅ | ❌ |
| Keys (.env) | ✅ | ❌ |
| Skills (~/.hermes/skills/) | ✅ | ❌ |
| Memories (~/.hermes/memories/) | ✅ | ❌ |
| Session database | ✅ | ❌ |
| Code repositories | ❌ | ✅ |

## Terminal Backend Environment Isolation

```python
# tools/environments/
# Each terminal backend provides isolated execution environment

local.py      # Local execution (shared filesystem)
docker.py     # Docker container isolation
ssh.py        # SSH remote execution
modal.py      # Modal serverless isolation
daytona.py    # Daytona sandbox isolation
singularity.py # Singularity container isolation
```

## Advantages Analysis

### Comparison with Other Agent Frameworks

| Feature | Hermes | Cursor | OpenCode |
|------|--------|--------|----------|
| Credential pool | ✅ Multi-key rotation | ❌ | ❌ |
| Auto-failover | ✅ 402/429/401 | ❌ | ❌ |
| OAuth refresh | ✅ Automatic | ❌ | ❌ |
| Profile isolation | ✅ HERMES_HOME | ❌ | ❌ |
| Terminal backend isolation | ✅ 6 backends | ❌ | ✅ Docker |

## Related Pages

- [[interrupt-and-fault-tolerance]] — Interrupt propagation and fault tolerance mechanism (credential rotation logic)
- [[auxiliary-client-architecture]] — Auxiliary client uses credential pool for authentication
- [[configuration-and-profiles]] — Profile isolation and credential management

## Related Files

- `agent/credential_pool.py` — Credential pool (4 strategies + exhaustion recovery)
- `hermes_cli/auth.py` — Credential parsing
- `tools/environments/` — Terminal backend environments
