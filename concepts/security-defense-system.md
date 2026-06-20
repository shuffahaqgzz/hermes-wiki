---
title: Security Defense System — Multi-Layer Injection Detection
created: 2026-04-07
updated: 2026-06-13
type: concept
tags: [architecture, security, injection-defense, skills-guard]
sources: [hermes-agent source code analysis 2026-04-07]
confidence: high

---

# Security Defense System — Multi-Layer Injection Detection

Hermes Agent has the ability to execute code, read/write files, and access the network, so it must defend against a range of adversarial threats. This page provides an overview of the 5-layer defense system. Detailed implementation information is split into dedicated sub-pages.

## Design Principles

1. **Prompt injection** — malicious content attempting to override Agent instructions
2. **Data exfiltration** — stealing API keys, credentials
3. **Destructive operations** — deleting files, damaging the system
4. **Persistent backdoors** — modifying startup scripts, cron jobs
5. **Supply chain attacks** — malicious skills, unpinned dependencies

Hermes implements a **5-layer defense system**, from content scanning to trust policies:

| Layer | Name | Description |
|-------|------|-------------|
| 1 | Skills Guard Security Scanning | Regex-based threat pattern detection, invisible Unicode scanning, structural checks |
| 2 | Trust Level Policy | Verdict logic (safe/caution/dangerous) combined with source trust levels (builtin/trusted/community/agent-created) |
| 3 | Memory Content Scanning | Scans memory writes for prompt injection, exfiltration, and persistence patterns |
| 4 | Context File Injection Scanning | Protects SOUL.md, AGENTS.md, and other context files from embedded injection payloads |
| 5 | Terminal Command Heuristic Detection | Intercepts destructive terminal commands and requires user approval |

See the sub-pages for detailed implementation:

- [[skills-guard-threat-detection]] — Threat pattern library, Unicode detection, structural checks
- [[trust-memory-context-scanning]] — Trust level policy, memory scanning, context file scanning
- [[command-approval-and-defense]] — Command approval system, scan timing, rollback, and comparisons

## Security Scan Execution Timing

| Timing | Scanned Content | Scanner |
|--------|----------|--------|
| Skill creation | Entire skill directory | Skills Guard |
| Skill edit/patch | Entire skill directory | Skills Guard |
| Memory write | Entry content | Memory Scanner |
| Context file load | SOUL.md, AGENTS.md, etc. | Context Scanner |
| Skill install (Hub) | Entire skill directory | Skills Guard |

## Rollback Mechanism

When a security scan fails after a skill creation or edit, the system automatically rolls back to the pre-modification state using atomic writes, ensuring no partial or dangerous state persists.

## Additional Security Layers

- `tools/tirith_security.py` — Tirith security policy engine (homograph URL, pipe-to-shell, terminal injection)
- `tools/url_safety.py` — URL safety checks (SSRF protection: blocks private networks, cloud metadata addresses, validates redirects)
- `tools/osv_check.py` — Dependency malware scanning (OSV database)

## Related Pages

- [[memory-system-architecture]] — Memory content security scanning mechanism
- [[skills-system-architecture]] — Security scanning and trust policies during skill installation
- [[prompt-builder-architecture]] — Context file injection scanning protection

## Related Files

- `tools/skills_guard.py` — Skills Guard security scanning
- `tools/memory_tool.py` — Memory content scanning
- `agent/prompt_builder.py` — Context file scanning
- `run_agent.py` — Terminal command heuristic detection
- `tools/approval.py` — Command approval (31 patterns)
- `tools/tirith_security.py` — Tirith security policy
- `tools/url_safety.py` — SSRF protection
- `tools/osv_check.py` — Malware scanning

## See Also

- [[skills-guard-threat-detection]] — Layer 1 detailed implementation
- [[trust-memory-context-scanning]] — Layers 2–4 detailed implementation
- [[command-approval-and-defense]] — Layer 5, approval system, and comparisons
