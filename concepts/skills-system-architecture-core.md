---
title: Skills System Architecture — Core
created: 2026-04-07
updated: 2026-06-13
type: concept
tags: [skill, architecture, module, prompt-builder, plugin]
sources: [tools/skills_tool.py, tools/skill_manager_tool.py, agent/prompt_builder.py, hermes_cli/plugins.py, agent/skill_utils.py]
confidence: high

---

Part of [[skills-system-architecture]].

# Skills System Architecture — Core

This page covers the core components, discovery flow, conditional activation, platform filtering, and plugin namespaced skills of the Hermes skills system. For lifecycle management (secret handling, auto-review, curator, pinned skills), see [[skills-system-architecture-lifecycle]].

## Core Components

### 1. Tool Layer (`tools/skills_tool.py`)

Provides two tools:
- **`skills_list`** — Returns skill metadata list (name, description, category), token-efficient
- **`skill_view`** — Loads full skill content (SKILL.md + optional reference files)

### 2. Prompt Building Layer (`agent/prompt_builder.py`)

During each system prompt construction:
- Scans the `~/.hermes/skills/` directory
- Parses each SKILL.md's YAML frontmatter
- Builds a skill index manifest injected into the system prompt
- Uses [[prompt-builder-architecture]] to cache results

### 3. Skill Directory Structure

```
~/.hermes/skills/
├── my-skill/
│   ├── SKILL.md              # Main instruction file (required)
│   ├── references/           # Supporting documents
│   │   ├── api.md
│   │   └── examples.md
│   ├── templates/            # Output templates
│   └── assets/               # Supplementary files (agentskills.io standard)
└── category/                 # Category directory
    └── another-skill/
        └── SKILL.md
```

### 4. SKILL.md Format

```yaml
---
name: skill-name                    # Required, max 64 characters
description: Brief description      # Required, max 1024 characters
version: 1.0.0                      # Optional
license: MIT                        # Optional
platforms: [macos]                  # Optional — restrict OS platforms
prerequisites:                      # Optional — runtime requirements
  env_vars: [API_KEY]               #   Environment variables
  commands: [curl, jq]              #   Command checks
setup:                              # Optional — interactive setup
  help: "Get key at https://..."    #   Help text
  collect_secrets:                  #   Secret collection
    - env_var: API_KEY
      prompt: "Enter your API key"
      secret: true
metadata:                           # Optional
  hermes:
    tags: [fine-tuning, llm]
    related_skills: [peft, lora]
---

# Skill Title

Full instructions and content here...
```

## Skill Discovery Flow

```python
# 1. Get all skill directories
get_all_skills_dirs() → [Path, Path, ...]

# 2. Parse each SKILL.md's frontmatter
parse_frontmatter(raw_content) → (dict, body)

# 3. Check platform compatibility
skill_matches_platform(frontmatter) → bool

# 4. Extract conditional activation rules
extract_skill_conditions(frontmatter) → {
    "requires_tools": [...],
    "requires_toolsets": [...],
    "fallback_for_tools": [...],
    "fallback_for_toolsets": [...]
}

# 5. Build skill index and inject into system prompt
_build_skills_index(available_tools, available_toolsets) → str
```

## Conditional Activation Mechanism

Skills can be conditionally displayed based on currently available tools/toolsets:

- **`requires_tools`** — Only shown when specific tools are available
- **`requires_toolsets`** — Only shown when specific toolsets are available
- **`fallback_for_tools`** — Hidden when the primary tool is available (acts as fallback)
- **`fallback_for_toolsets`** — Hidden when the primary toolset is available

## Platform Filtering

Restrict skills to load only on specific OS via the `platforms` frontmatter field:
- `macos` → `sys.platform == "darwin"`
- `linux` → `sys.platform == "linux"`
- `windows` → `sys.platform == "win32"`

## Plugin Namespaced Skills (2026-04-14)

In addition to the flat directory scan of `~/.hermes/skills/`, plugins can also register **namespaced skills** to avoid name conflicts with built-in skills.

### Registration Method

```python
# Plugin's __init__.py
def register(ctx):
    ctx.register_skill(
        name="deploy",
        path=Path(__file__).parent / "skills" / "deploy" / "SKILL.md",
        description="Deploy a service to production",
    )
```

`PluginContext.register_skill()` internally stores it as a qualified name in `{plugin_name}:{name}` format. For example, the `deploy` skill registered by plugin `myops` has the actual name `myops:deploy`.

**Validation rules** (`hermes_cli/plugins.py:1037`):
- `name` cannot contain `:` (namespace is automatically derived from plugin name)
- `name` must match `[a-zA-Z0-9_-]+`
- `path` must point to an existing SKILL.md

### Dispatch Logic

`skill_view(name)` at `tools/skills_tool.py:855` detects the `:` separator:
- **Name with `:`** → `parse_qualified_name(name)` → routes to `_serve_plugin_skill(namespace, bare)`
- **Bare name** → continues with the original `~/.hermes/skills/` flat tree scan

Plugin skill loading runs full protection:
1. Plugin is disabled → returns error (with `hermes plugins enable` hint)
2. Platform mismatch (`skill_matches_platform`) → returns UNSUPPORTED
3. Injection pattern scan (`_INJECTION_PATTERNS`) → logs but still loads (consistent with local skills)
4. Returns with **bundle context banner**, listing other skills from the same plugin for agent reference

### Not Included in System Prompt Index

**Key distinction**: Plugin skills **do not appear** in the system prompt's `<available_skills>` list. They are **explicit opt-in** — the agent must know the name (via documentation or plugin README) to call `skill_view("myops:deploy")`.

Design rationale:
- Avoid plugins polluting the main prompt (system prompt is already large)
- Avoid prefix cache invalidation due to fluctuating third-party plugin count
- The agent should not automatically be aware of all installed plugins

### Related API

| Symbol | Location | Purpose |
|---|---|---|
| `PluginContext.register_skill()` | `hermes_cli/plugins.py:1037` | Plugin registration entry point |
| `PluginManager._plugin_skills` | `hermes_cli/plugins.py` | Registry storage |
| `parse_qualified_name()` | `agent/skill_utils.py:652` | Decompose `ns:bare` |
| `is_valid_namespace()` | `agent/skill_utils.py` | Namespace validity check |
| `_serve_plugin_skill()` | `tools/skills_tool.py:751` | Load + protection + banner |
| `_INJECTION_PATTERNS` | `tools/skills_tool.py` (module level) | Injection detection shared with local skills |

## See Also

- [[skills-system-architecture]] — Overview and lifecycle management
- [[skills-system-architecture-lifecycle]] — Secret management, auto-review, curator, pinned skills
- [[prompt-builder-architecture]] — Skill index building and conditional activation
- [[security-defense-system]] — Skill security scanning and trust level policies
