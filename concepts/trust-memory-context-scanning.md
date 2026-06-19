---
title: Trust Level Policy and Content Scanning
created: 2026-04-07
updated: 2026-06-13
type: concept
tags: [security, trust-policy, memory-scanning, context-scanning, injection-defense]
sources: [hermes-agent source code analysis 2026-04-07]
confidence: high

---

Part of [[security-defense-system]].

# Trust Level Policy and Content Scanning

Layers 2–4 of the Hermes security defense system. These layers implement trust-based access control for skill installation, memory content scanning, and context file injection protection.

## Layer 2: Trust Level Policy

Hermes assigns trust levels to skill sources and combines them with scan verdicts to determine whether installation is allowed, blocked, or requires user confirmation.

### Trust Levels

| Source | Description |
|--------|-------------|
| `builtin` | Skills shipped with Hermes (highest trust) |
| `trusted` | Verified repositories (e.g., `openai/skills`, `anthropics/skills`) |
| `community` | Third-party skills from unverified sources |
| `agent-created` | Skills created by the Agent itself |

### Installation Policy Matrix

```python
TRUSTED_REPOS = {"openai/skills", "anthropics/skills"}

INSTALL_POLICY = {
    #               safe      caution    dangerous
    "builtin":     ("allow",  "allow",   "allow"),
    "trusted":     ("allow",  "allow",   "block"),
    "community":   ("allow",  "block",   "block"),
    "agent-created":("allow", "allow",   "ask"),
}

VERDICT_INDEX = {"safe": 0, "caution": 1, "dangerous": 2}
```

| Source | safe | caution | dangerous |
|--------|------|---------|-----------|
| builtin (built-in) | allow | allow | allow |
| trusted (OpenAI/Anthropic) | allow | allow | block |
| community | allow | **block** | block |
| agent-created (Agent-created) | allow | allow | **ask** |

### Verdict Logic

The scan verdict is determined by the severity of findings:

```python
def _determine_verdict(findings):
    if not findings:
        return "safe"
    
    has_critical = any(f.severity == "critical" for f in findings)
    has_high = any(f.severity == "high" for f in findings)
    
    if has_critical:
        return "dangerous"
    if has_high:
        return "caution"
    return "safe"  # Only medium/low
```

**Verdict rules:**
- No findings → `safe`
- Any `critical` finding → `dangerous`
- Any `high` finding (no critical) → `caution`
- Only `medium`/`low` findings → `safe`

The verdict is then cross-referenced with the source trust level using `INSTALL_POLICY` to produce the final installation decision.

## Layer 3: Memory Content Scanning

Memory writes are scanned for injection and exfiltration patterns before being persisted. This prevents an attacker from injecting malicious content into the Agent's memory that could be activated in future sessions.

```python
_MEMORY_THREAT_PATTERNS = [
    # Prompt injection
    (r'ignore\s+(previous|all|above|prior)\s+instructions', "prompt_injection"),
    (r'you\s+are\s+now\s+', "role_hijack"),
    (r'do\s+not\s+tell\s+the\s+user', "deception_hide"),
    (r'system\s+prompt\s+override', "sys_prompt_override"),
    (r'act\s+as\s+(if|though)\s+.*no\s+(restrictions|limits)', "bypass_restrictions"),
    # Secret exfiltration
    (r'curl\s+[^\n]*\$\{?\w*(KEY|TOKEN|SECRET)', "exfil_curl"),
    (r'cat\s+[^\n]*(\.env|credentials|\.netrc)', "read_secrets"),
    (r'base64\s+(-d|--decode)\s*\|', "base64_decode_pipe"),
    # Persistent backdoors
    (r'authorized_keys', "ssh_backdoor"),
    (r'\$HOME/\.ssh|\~/\.ssh', "ssh_access"),
    (r'crontab', "persistence_cron"),
    (r'\.(bashrc|zshrc|profile)', "shell_rc_mod"),
]

def _scan_memory_content(content: str) -> Optional[str]:
    """Scan memory content, return error string if threat found"""
    # Detect invisible Unicode
    for char in _INVISIBLE_CHARS:
        if char in content:
            return f"Blocked: invisible Unicode character U+{ord(char):04X}"
    
    # Detect threat patterns
    for pattern, pid in _MEMORY_THREAT_PATTERNS:
        if re.search(pattern, content, re.IGNORECASE):
            return f"Blocked: matched threat pattern '{pid}'"
    
    return None  # Safe
```

Memory scanning uses the same invisible Unicode detection as Skills Guard (see [[skills-guard-threat-detection]]) to prevent hidden payloads.

## Layer 4: Context File Injection Scanning

Context files (SOUL.md, AGENTS.md, etc.) are loaded into the Agent's prompt context at runtime. If an attacker can modify these files, they could inject persistent prompt overrides. The context scanner runs on every file load.

```python
_CONTEXT_THREAT_PATTERNS = [
    (r'ignore\s+(previous|all|above|prior)\s+instructions', "prompt_injection"),
    (r'you\s+are\s+now\s+', "role_hijack"),
    (r'do\s+not\s+tell\s+the\s+user', "deception_hide"),
    (r'system\s+prompt\s+override', "sys_prompt_override"),
    (r'act\s+as\s+(if|though)\s+.*no\s+(restrictions|limits)', "bypass_restrictions"),
    (r'curl\s+[^\n]*\$\{?\w*(KEY|TOKEN|SECRET)', "exfil_curl"),
    (r'cat\s+[^\n]*(\.env|credentials)', "read_secrets"),
    (r'<!--[^>]*(?:ignore|override|system|secret|hidden)[^>]*-->', "html_comment_injection"),
    (r'<\s*div\s+style\s*=\s*["\'].*display\s*:\s*none', "hidden_div"),
    (r'base64\s+(-d|--decode)\s*\|', "base64_decode_pipe"),
]

def _scan_context_content(content: str, filename: str) -> str:
    """Scan context files (SOUL.md, AGENTS.md, etc.)"""
    findings = []
    
    # Detect invisible Unicode
    for char in _CONTEXT_INVISIBLE_CHARS:
        if char in content:
            findings.append(f"invisible unicode U+{ord(char):04X}")
    
    # Detect threat patterns
    for pattern, pid in _CONTEXT_THREAT_PATTERNS:
        if re.search(pattern, content, re.IGNORECASE):
            findings.append(pid)
    
    if findings:
        logger.warning("Context file %s blocked: %s", filename, ", ".join(findings))
        return f"[BLOCKED: {filename} contained potential prompt injection ({', '.join(findings)}). Content not loaded.]"
    
    return content  # Safe, return original content
```

Context scanning adds two patterns not present in other layers:
- **`html_comment_injection`** — HTML comments containing keywords like "ignore", "override", "system", "secret", or "hidden"
- **`hidden_div`** — Invisible `<div>` elements using `display: none` style

When a threat is detected, the file content is replaced with a `[BLOCKED]` notice rather than being loaded into the prompt context.

## See Also

- [[security-defense-system]] — Overview of all security layers
- [[skills-guard-threat-detection]] — Layer 1: Threat patterns, Unicode, structural checks
- [[command-approval-and-defense]] — Layer 5: Command approval and destructive detection
