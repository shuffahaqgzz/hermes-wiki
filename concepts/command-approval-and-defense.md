---
title: Command Approval System and Defense Comparisons
created: 2026-04-07
updated: 2026-06-13
type: concept
tags: [security, command-approval, destructive-detection, terminal-security]
sources: [hermes-agent source code analysis 2026-04-07]
confidence: high

---

Part of [[security-defense-system]].

# Command Approval System and Defense Comparisons

Layer 5 of the Hermes security defense system plus the dangerous command approval system, scan execution timing, rollback mechanisms, and comparisons with other agent frameworks.

## Layer 5: Terminal Command Heuristic Detection

When the Agent executes terminal commands, a heuristic scanner checks whether the command matches destructive patterns before allowing execution:

```python
_DESTRUCTIVE_PATTERNS = re.compile(
    r"""(?:^|\s|&&|\|\||;|`)(?:
        rm\s|rmdir\s|
        mv\s|
        sed\s+-i|
        truncate\s|
        dd\s|
        shred\s|
        git\s+(?:reset|clean|checkout)\s
    )""",
    re.VERBOSE,
)

_REDIRECT_OVERWRITE = re.compile(r'[^>]>[^>]|^>[^>]')

def _is_destructive_command(cmd: str) -> bool:
    """Heuristic: does this terminal command look like it modifies/deletes files?"""
    if not cmd:
        return False
    if _DESTRUCTIVE_PATTERNS.search(cmd):
        return True
    if _REDIRECT_OVERWRITE.search(cmd):
        return True
    return False
```

### Detection Categories

| Pattern | Description |
|---------|-------------|
| `rm`/`rmdir` | File and directory deletion |
| `mv` | File moves (can overwrite) |
| `sed -i` | In-place file modification |
| `truncate` | File size truncation |
| `dd` | Low-level block device operations |
| `shred` | Secure file deletion |
| `git reset/clean/checkout` | Destructive git operations |
| `>>` / `>` | Redirect overwrite patterns |

## Dangerous Command Approval System

When a terminal command executed by the agent matches a dangerous pattern, the system intercepts it and requires user confirmation (`tools/approval.py` — 877 lines).

### Three Approval Modes

```yaml
# config.yaml
approvals:
  mode: smart   # manual | smart | off
```

| Mode | Behavior |
|------|----------|
| `manual` | All commands matching dangerous patterns require manual confirmation |
| `smart` | First uses auxiliary LLM to assess risk, auto-approves low risk, only asks user for high risk |
| `off` (yolo) | Skips all approvals (dangerous, only for trusted environments) |

### Approval Options (CLI Interaction)

When the user sees a dangerous command, they can choose:
- **once** — allow this time
- **session** — allow similar commands for this session
- **always** — permanently allow (written to config.yaml)
- **deny** — refuse execution

Timeout with no response (45 seconds) → default deny (fail-closed).

### Dangerous Pattern Detection

Matching rules cover:
- Destructive operations: `rm -rf`, `mkfs`, `dd`, `truncate`, etc.
- Privilege escalation: `sudo`, `su`, `chmod 777`
- Sensitive file writes: `/etc/`, `~/.ssh/`, `~/.hermes/.env`
- Network operations: `curl | bash`, port listening
- Environment variable manipulation: overwriting `PATH`, `LD_PRELOAD`

### Per-session State

Approval state is isolated per session (`contextvars.ContextVar`), so concurrent gateway multi-user sessions don't interfere with each other. "Session"-level approvals are only valid for the current session and don't persist across sessions.

## Security Scan Execution Timing

| Timing | Scanned Content | Scanner |
|--------|----------|--------|
| Skill creation | Entire skill directory | Skills Guard |
| Skill edit/patch | Entire skill directory | Skills Guard |
| Memory write | Entry content | Memory Scanner |
| Context file load | SOUL.md, AGENTS.md, etc. | Context Scanner |
| Skill install (Hub) | Entire skill directory | Skills Guard |

## Rollback Mechanism

```python
# Scan after skill creation/edit
scan_error = _security_scan_skill(skill_dir)
if scan_error:
    # Automatically rollback to pre-modification state
    _atomic_write_text(target, original_content)
    return {"success": False, "error": scan_error}
```

When a security scan fails, the system automatically rolls back to the pre-modification state using atomic writes. This ensures no partial or dangerous state persists after a failed scan.

## Comparison with Other Agent Frameworks

| Feature | Hermes | Cursor | Claude Desktop |
|---------|--------|--------|----------------|
| Skill security scanning | ✅ 100+ patterns | N/A | N/A |
| Trust level policy | ✅ 4 levels | N/A | N/A |
| Memory content scanning | ✅ | N/A | N/A |
| Context file scanning | ✅ | N/A | N/A |
| Unicode injection detection | ✅ 17 characters | ❌ | ❌ |
| Automatic rollback | ✅ | N/A | N/A |
| Destructive command detection | ✅ Heuristic | ❌ | ❌ |

Hermes is notable among agent frameworks for its comprehensive security posture: multi-layer scanning, trust-based access control, and automatic rollback on security failures.

## Additional Security Layers

Beyond the core 5-layer system, Hermes includes supplementary security tools:

- `tools/tirith_security.py` — Tirith security policy engine (homograph URL, pipe-to-shell, terminal injection)
- `tools/url_safety.py` — URL safety checks (SSRF protection: blocks private networks, cloud metadata addresses, validates redirects)
- `tools/osv_check.py` — Dependency malware scanning (OSV database)

## See Also

- [[security-defense-system]] — Overview of all security layers
- [[skills-guard-threat-detection]] — Layer 1: Threat patterns, Unicode, structural checks
- [[trust-memory-context-scanning]] — Layers 2–4: Trust policy, memory scanning, context scanning
