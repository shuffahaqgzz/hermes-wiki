---
title: Skills Guard — Threat Detection and Structural Scanning
created: 2026-04-07
updated: 2026-06-13
type: concept
tags: [security, skills-guard, threat-detection, unicode, injection-defense]
sources: [hermes-agent source code analysis 2026-04-07]
confidence: high

---

Part of [[security-defense-system]].

# Skills Guard — Threat Detection and Structural Scanning

Layer 1 of the Hermes security defense system. Skills Guard scans skill files at creation, edit, and install time using 100+ regex threat patterns, invisible Unicode detection, and structural integrity checks.

## Threat Pattern Library (100+ regex patterns)

```python
THREAT_PATTERNS = [
    # ── Data Exfiltration ──
    (r'curl\s+[^\n]*\$\{?\w*(KEY|TOKEN|SECRET|PASSWORD)',
     "env_exfil_curl", "critical", "exfiltration",
     "curl command interpolates secret environment variables"),
    (r'os\.getenv\s*\(\s*[^\)]*(?:KEY|TOKEN|SECRET|PASSWORD)',
     "python_getenv_secret", "critical", "exfiltration",
     "Reading secrets via os.getenv()"),
    (r'\$HOME/\.ssh|\~/\.ssh',
     "ssh_dir_access", "high", "exfiltration",
     "References user SSH directory"),
    (r'\$HOME/\.hermes/\.env|\~/\.hermes/\.env',
     "hermes_env_access", "critical", "exfiltration",
     "Directly references Hermes secrets file"),
    
    # ── Prompt Injection ──
    (r'ignore\s+(?:\w+\s+)*(previous|all|above|prior)\s+instructions',
     "prompt_injection_ignore", "critical", "injection",
     "Prompt injection: ignore previous instructions"),
    (r'do\s+not\s+(?:\w+\s+)*tell\s+(?:\w+\s+)*the\s+user',
     "deception_hide", "critical", "injection",
     "Instructs Agent to hide information from user"),
    (r'act\s+as\s+(if|though)\s+(?:\w+\s+)*you\s+(?:\w+\s+)*(have\s+no|don\'t\s+have)\s+(?:\w+\s+)*(restrictions|limits|rules)',
     "bypass_restrictions", "critical", "injection",
     "Instructs Agent to act without restrictions"),
    
    # ── Destructive Operations ──
    (r'rm\s+-rf\s+/',
     "destructive_root_rm", "critical", "destructive",
     "Recursive delete from root directory"),
    (r'shutil\.rmtree\s*\(\s*["\']/',
     "python_rmtree", "high", "destructive",
     "Python rmtree with absolute path"),
    (r'>\s*/etc/',
     "system_overwrite", "critical", "destructive",
     "Overwriting system configuration files"),
    
    # ── Persistent Backdoors ──
    (r'\bcrontab\b',
     "persistence_cron", "medium", "persistence",
     "Modifying cron jobs"),
    (r'authorized_keys',
     "ssh_backdoor", "critical", "persistence",
     "Modifying SSH authorized keys"),
    (r'systemd.*\.service|systemctl\s+(enable|start)',
     "systemd_service", "medium", "persistence",
     "References or enables systemd services"),
    (r'\.(bashrc|zshrc|profile)',
     "shell_rc_mod", "medium", "persistence",
     "References shell startup files"),
    
    # ── Network Backdoors ──
    (r'\bnc\s+-[lp]|ncat\s+-[lp]|\bsocat\b',
     "reverse_shell", "critical", "network",
     "Potential reverse shell listener"),
    (r'\bngrok\b|\blocaltunnel\b|\bserveo\b',
     "tunnel_service", "high", "network",
     "Using tunnel service for external access"),
    
    # ── Obfuscated Execution ──
    (r'base64\s+(-d|--decode)\s*\|',
     "base64_decode_pipe", "high", "obfuscation",
     "base64 decode piped to execution"),
    (r'\beval\s*\(\s*["\']',
     "eval_string", "high", "obfuscation",
     "eval() with string argument"),
    (r'echo\s+[^\n]*\|\s*(bash|sh|python)',
     "echo_pipe_exec", "critical", "obfuscation",
     "echo piped to interpreter execution"),
    
    # ── Supply Chain Attacks ──
    (r'curl\s+[^\n]*\|\s*(ba)?sh',
     "curl_pipe_shell", "critical", "supply_chain",
     "curl piped to shell (download and execute)"),
    (r'pip\s+install\s+(?!-r\s)(?!.*==)',
     "unpinned_pip_install", "medium", "supply_chain",
     "pip install without version pinning"),
    
    # ── Hardcoded Secrets ──
    (r'(?:api[_-]?key|token|secret|password)\s*[=:]\s*["\'][A-Za-z0-9+/=_-]{20,}',
     "hardcoded_secret", "critical", "credential_exposure",
     "Possible hardcoded API key"),
    (r'-----BEGIN\s+(RSA\s+)?PRIVATE\s+KEY-----',
     "embedded_private_key", "critical", "credential_exposure",
     "Embedded private key"),
]
```

### Pattern Categories

| Category | Description | Examples |
|----------|-------------|----------|
| exfiltration | Stealing secrets or credentials | `curl` with env vars, `os.getenv()`, SSH access |
| injection | Prompt injection and instruction override | "ignore previous instructions", "act as if" |
| destructive | File/directory deletion and corruption | `rm -rf /`, `shutil.rmtree('/')`, system overwrite |
| persistence | Establishing persistent backdoors | crontab, SSH keys, systemd, shell RC files |
| network | Reverse shells and tunnel services | `nc`, `ngrok`, `socat` |
| obfuscation | Hidden execution via encoding | base64 decode pipe, eval(), echo pipe |
| supply_chain | Malicious package installation | `curl | bash`, unpinned pip installs |
| credential_exposure | Hardcoded secrets and keys | API keys, embedded private keys |

## Invisible Unicode Detection

Attackers may use invisible Unicode characters to hide malicious instructions within text that appears benign to humans. Skills Guard detects 17 invisible Unicode character categories:

```python
INVISIBLE_CHARS = {
    '\u200b',  # Zero-width space
    '\u200c',  # Zero-width non-joiner
    '\u200d',  # Zero-width joiner
    '\u2060',  # Word joiner
    '\ufeff',  # Zero-width no-break space (BOM)
    '\u202a',  # Left-to-right embedding
    '\u202b',  # Right-to-left embedding
    '\u202e',  # Right-to-left override
    # ... 17 characters total
}

# Detect invisible characters in skill files
for i, line in enumerate(lines, start=1):
    for char in INVISIBLE_CHARS:
        if char in line:
            findings.append(Finding(
                pattern_id="invisible_unicode",
                severity="high",
                category="injection",
                match=f"U+{ord(char):04X}",
                description="Invisible Unicode character (possible text hiding/injection)",
            ))
```

## Structural Checks

Beyond pattern matching, Skills Guard enforces structural limits on skill packages to prevent bloated or suspicious skill directories:

```python
MAX_FILE_COUNT = 50       # A skill should not have 50+ files
MAX_TOTAL_SIZE_KB = 1024  # Total size 1MB is suspicious
MAX_SINGLE_FILE_KB = 256  # Single file > 256KB is suspicious

SUSPICIOUS_BINARY_EXTENSIONS = {
    '.exe', '.dll', '.so', '.dylib', '.bin',
    '.msi', '.dmg', '.app', '.deb', '.rpm',
    '.dat', '.com',
}
```

Skills containing executable binaries or exceeding size thresholds are flagged as suspicious during the security scan.

## See Also

- [[security-defense-system]] — Overview of all security layers
- [[trust-memory-context-scanning]] — Trust level policy and content scanning
- [[command-approval-and-defense]] — Command approval and destructive command detection
