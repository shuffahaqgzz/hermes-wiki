# Wiki Schema

## Domain
Hermes Agent — Architectural and implementation details of the AI Agent framework, focusing on Skills System, Memory System, Tool System, and their interaction mechanisms. Covers the Nous Research hermes-agent open source project.

## Conventions
- Filenames: lowercase + hyphens, no spaces (e.g., `skills-system.md`)
- Each wiki page must start with YAML frontmatter
- Use wiki bidirectional links (e.g., [[tool-registry-architecture]]) to connect pages (at least 2 outbound links per page)
- When updating pages, must update the `updated` date
- New pages must be added to the corresponding category in `index.md`
- Each operation must be appended to `log.md`

## Frontmatter
```yaml
---
title: Page Title
created: YYYY-MM-DD
updated: YYYY-MM-DD
type: entity | concept | comparison | query | summary
tags: [from taxonomy below]
sources: [raw/articles/source-filename.md]
---
```

## Tag Taxonomy
- **Architecture**: architecture, module, component, interface, reliability, fault-tolerance, interrupt, extensibility
- **Meta**: comparison, architecture-diagram, code-pattern, best-practice
- **Skills**: skill, skill-sync, skill-management, skill-lifecycle, skills-guard
- **Memory**: memory, memory-provider, session-search, user-profile, session-store
- **Tools**: tool, toolset, tool-registry, terminal-tool, browser-tool, terminal, environments
- **Agent**: agent, agent-loop, prompt-builder, context-compression, delegation
- **Gateway**: gateway, platform, telegram, discord, messaging, multi-platform
- **CLI**: cli, command, setup, config, ux, profile
- **Performance**: performance, concurrency, cost-optimization, caching, model-routing, fuzzy-matching
- **Security**: security, injection-defense, credentials, isolation
- **Data**: data-generation, training, trajectory
- **Operations**: cron, automation, scheduling, mcp, plugins, configuration
- **Context**: context-management
- **Model**: anthropic

## Page Thresholds
- **Create page**: When an entity/concept appears in 2+ sources, or is core content of a source
- **Update existing page**: When source mentions already covered content
- **Don't create page**: For incidental mentions, minor details, or out-of-domain content
- **Split page**: When exceeding ~200 lines, split into sub-topics and cross-link
- **Archive page**: When content is completely superseded, move to `_archive/` and remove from index

## Entity Pages
One page per entity. Includes:
- Overview / What it is
- Key facts (file paths, class names, key functions)
- Relationships with other entities (use wiki bidirectional links)
- Source code references

## Concept Pages
One page per concept. Includes:
- Definition / Explanation
- Current knowledge state
- Open questions or controversies
- Related concepts (use wiki bidirectional links)

## Comparison Pages
Comparative analysis. Includes:
- What is being compared and why
- Comparison dimensions (table format recommended)
- Conclusions or synthesis
- Sources

## Update Policy
When new information conflicts with existing content:
1. Check dates — newer source code typically overrides older source code
2. If truly contradictory, record both statements and note dates and sources
3. Mark in frontmatter: `contradictions: [page-name]`
4. Flag in lint report for user review
