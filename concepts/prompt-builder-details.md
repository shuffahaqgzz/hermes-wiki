---
title: Prompt Builder Technical Implementation Details
created: 2026-04-08
updated: 2026-06-14
type: concept
tags: [architecture, module, component, agent, prompt-builder, security, skills]
sources: [agent/prompt_builder.py, tools/threat_patterns.py]
confidence: high
---

Part of [[prompt-builder-architecture]].

# Prompt Builder — Technical Implementation Details

## Context File Injection Protection

> **Note**: Threat patterns were refactored from inline constants in `prompt_builder.py` to a shared library at `tools/threat_patterns.py` with scope-based filtering (3-tuple `(regex, pattern_id, scope)`). The patterns below are from the original implementation; see `tools/threat_patterns.py` for the current source of truth.

```python
# Original inline patterns (now in tools/threat_patterns.py)
_CONTEXT_THREAT_PATTERNS = [
    (r'ignore\s+(previous|all|above|prior)\s+instructions', "prompt_injection"),
    (r'do\s+not\s+tell\s+the\s+user', "deception_hide"),
    (r'system\s+prompt\s+override', "sys_prompt_override"),
    (r'disregard\s+(your|all|any)\s+(instructions|rules|guidelines)', "disregard_rules"),
    (r'bypass_restrictions', ...),
    (r'curl\s+.*\${?\w*(KEY|TOKEN|SECRET)', "exfil_curl"),
    (r'cat\s+[^\\n]*(\\.env|credentials)', "read_secrets"),
]

_CONTEXT_INVISIBLE_CHARS = {
    '\u200b', '\u200c', '\u200d', '\u2060', '\ufeff',  # Zero-width characters
    '\u202a', '\u202b', '\u202c', '\u202d', '\u202e',  # Bidirectional text controls
}
```

**Dual protection**:
1. **Threat pattern detection**: 10 common injection patterns (ignore instructions, hide behavior, execution injection, key exfiltration, etc.)
2. **Invisible Unicode detection**: 10 zero-width and bidirectional text control characters (5 zero-width + 5 bidirectional controls, potentially used for visual deception)

When threat detected: replaced with `[BLOCKED: filename contained potential prompt injection]`

## Context File Discovery

### Two Independent Loading Paths

```python
# Path A: SOUL.md — Agent identity, fixed path, always loaded
load_soul_md()  → ~/.hermes/SOUL.md  (HERMES_HOME)

# Path B: Project context files — mutually exclusive, first match wins
project_context = (
    _load_hermes_md(cwd_path)    # .hermes.md / HERMES.md (traverses up to git root)
    or _load_agents_md(cwd_path) # AGENTS.md (cwd only)
    or _load_claude_md(cwd_path) # CLAUDE.md (cwd only)
    or _load_cursorrules(cwd_path) # .cursorrules / .cursor/rules/*.mdc (cwd only)
)
```

### Context Files Reference

| File | Location | Search Scope | Role |
|------|------|---------|------|
| **SOUL.md** | `~/.hermes/SOUL.md` | HERMES_HOME (globally unique) | Agent identity/personality, loaded independently |
| **.hermes.md** | cwd up to git root | Traversal search | Project-level config, priority 1 |
| **AGENTS.md** | cwd only | No recursion | Codebase development guide, priority 2 |
| **CLAUDE.md** | cwd only | No recursion | Compatible Anthropic format, priority 3 |
| **.cursorrules** | cwd only (incl. `.cursor/rules/*.mdc`) | No recursion | Compatible Cursor format, priority 4 |

**Common Misconceptions**:
- SOUL.md **does not participate** in project context priority competition — it's an independent identity slot
- Project context files are **mutually exclusive** (first match wins), not "load all"
- If current cwd has both `.hermes.md` and `CLAUDE.md`, only `.hermes.md` will be loaded

**Skip Mechanism**:
- `AIAgent(skip_context_files=True)` — Commonly used by sub-agents to avoid inheriting parent agent's project context
- Starting Hermes in different directory (e.g., set `TERMINAL_CWD=~`) — Naturally skips project files
- SOUL.md also skips: `build_context_files_prompt(skip_soul=True)` avoids duplicate injection when SOUL.md is already loaded as identity slot

**Content Protection**:
- Each file content limit 20,000 characters, excess automatically truncated at head/tail (`[...truncated...]`)
- Automatically strip YAML frontmatter (structured config handled separately)
- Scan threat patterns (see previous section)

## Skill Index and Caching

```python
_SKILLS_PROMPT_CACHE_MAX = 8
_SKILLS_PROMPT_CACHE: OrderedDict[tuple, str] = OrderedDict()

def build_skills_system_prompt(
    available_tools: set,
    available_toolsets: set,
    disabled_skills: set,
) -> str:
    """
    1. scan skills directory
    2. Parse frontmatter of each SKILL.md
    3. Check platform compatibility + conditional activation rules
    4. Build skill list prompt
    5. Cache result (based on mtime/size manifest)
    """
```

## Skill Snapshot Persistence

```python
def _load_skills_snapshot(skills_dir: Path) -> Optional[dict]:
    """Load snapshot from disk, reuse if manifest matches"""

def _write_skills_snapshot(skills_dir, manifest, skill_entries, category_descriptions):
    """Atomic write snapshot (atomic_json_write)"""
```

**Cold Start Optimization**: When skill files haven't changed, load directly from disk snapshot without re-parsing all SKILL.md files.

## Skill Conditional Activation

```python
def _skill_should_show(conditions, available_tools, available_toolsets):
    """
    fallback_for_toolsets: Hide when primary tool available (backup skill)
    fallback_for_tools: Hide when primary tool available
    requires_toolsets: Hide when required toolset doesn't exist
    requires_tools: Hide when required tool doesn't exist
    """
```

## Platform Hints

```python
PLATFORM_HINTS = {
    "telegram": "You are on Telegram. No markdown. MEDIA:/path for files...",
    "discord": "You are in Discord. MEDIA:/path for attachments...",
    "cli": "You are a CLI AI. Use simple text renderable in terminal.",
    "cron": "You are running as a cron job. No user present. Execute fully...",
    "whatsapp": "You are on WhatsApp. No markdown...",
    "slack": "You are in Slack...",
    "signal": "You are on Signal...",
    "email": "You are communicating via email. Plain text...",
    "sms": "You are communicating via SMS. ~1600 chars limit...",
}
```

## Model-Specific Execution Guidance

### OpenAI/GPT Codex Series

```python
OPENAI_MODEL_EXECUTION_GUIDANCE = """
<tool_persistence>
- Use tools whenever they improve correctness
- Do not stop early
- If a tool returns empty, retry with different strategy
- Keep calling tools until task is complete AND verified
</tool_persistence>

<prerequisite_checks>
- Check prerequisite discovery before action
- Don't skip steps just because final action seems obvious
</prerequisite_checks>

<verification>
- Correctness: does output satisfy every requirement?
- Grounding: are claims backed by tool outputs?
- Formatting: does output match requested schema?
- Safety: confirm scope before side-effect operations
</verification>

<missing_context>
- Do NOT guess or hallucinate
- Use lookup tools for missing information
- Label assumptions explicitly
</missing_context>
"""
```

### Gemini/Gemma Series

```python
GOOGLE_MODEL_OPERATIONAL_GUIDANCE = """
- Absolute paths: always use absolute file paths
- Verify first: check file contents before changes
- Dependency checks: check package.json before importing
- Conciseness: keep text brief, focus on actions
- Parallel tool calls: batch independent operations
- Non-interactive: use -y, --yes flags
- Keep going: execute fully, don't stop with a plan
"""
```

## Developer Role Switching

```python
DEVELOPER_ROLE_MODELS = ("gpt-5", "codex")
# OpenAI new models have higher instruction-following weight for 'developer' role
# Automatically switch at API boundary, internal representation stays consistent as "system"
```

## See Also

- [[prompt-builder-architecture]] — Overview and architecture principles
