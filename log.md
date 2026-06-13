# Wiki Log

> Chronological record of all wiki operations. Append-only, no modifications.
> Format: `## [YYYY-MM-DD] action | subject`
> Actions: ingest, update, query, lint, create, archive, delete
> When this file exceeds 500 entries, rotate: rename to log-YYYY.md and start over.

## [2026-04-07] create | Wiki initialized
- Domain: Hermes Agent — Skills System and Memory
- Structure created with SCHEMA.md, index.md, log.md
- Directory structure: raw/{articles,papers,transcripts,assets}, entities, concepts, comparisons, queries

## [2026-04-07] create | Batch creation of 8 wiki pages
Based on deep analysis of the hermes-agent codebase (814 files):

**Concept pages (6):**
- skills-system-architecture — Progressive disclosure architecture
- memory-system-architecture — Frozen snapshot pattern
- agent-loop-and-prompt-assembly — Agent loop and prompt assembly
- skills-and-memory-interaction — Complementary relationship between Skills and Memory
- toolsets-system — Tool grouping system
- session-search-and-sessiondb — FTS5 cross-session search
- messaging-gateway-architecture — Unified gateway for 14+ platforms
- context-compression — Context compression

**Entity pages (2):**
- aiagent-class — AIAgent core class
- memorystore-class — MemoryStore core class

## [2026-04-08] create | 16 topic system analyses
Based on deep source code analysis, completed 16 topics:

**Core Architecture (6):**
- skills-system-architecture — Progressive disclosure architecture
- memory-system-architecture — Frozen snapshot pattern
- agent-loop-and-prompt-assembly — Agent loop and prompt assembly
- skills-and-memory-interaction — Complementary relationship between Skills and Memory
- toolsets-system — Tool grouping system
- session-search-and-sessiondb — FTS5 cross-session search

**Performance & Optimization (5):**
- parallel-tool-execution — Smart concurrent safety detection
- prompt-caching-optimization — Anthropic caching strategy
- fuzzy-matching-engine — 8-strategy chain fuzzy matching
- model-metadata-and-routing — Model metadata caching
- large-tool-result-handling — Large result handling

**Security & Reliability (4):**
- security-defense-system — 5-layer defense system
- interrupt-and-fault-tolerance — Interrupt propagation and fault tolerance
- credential-pool-and-isolation — Credential pool and isolation
- iteration-budget-and-delegation — Iteration budget and delegation

**Platform & Extensions (7):**
- cli-architecture — CLI architecture
- gateway-multi-platform — Multi-platform gateway
- configuration-and-profiles — Configuration and Profiles
- mcp-and-plugins — MCP and plugins
- terminal-backends — Terminal backends
- cron-scheduling — Cron scheduling
- trajectory-and-data-generation — Trajectory storage

- index.md updated to 24 pages, organized by category
- SCHEMA.md has defined complete tag taxonomy

## [2026-04-08] update | Tool Registry wiki page created
- File: concepts/tool-registry-architecture.md
- Source: tools/registry.py (10KB/275 lines)
- Core content: Central tool registry, declarative registration + centralized dispatch, circular import safe design, __slots__ memory optimization, MCP dynamic deregistration support
- Created cron job: Hermes Wiki topic authoring (one per hour), 8 repetitions
- index.md updated to 25 pages

## [2026-04-08] update | Auxiliary Client wiki page created
- File: concepts/auxiliary-client-architecture.md
- Source: agent/auxiliary_client.py (85KB/2127 lines)
- Core content: Auxiliary LLM client router, multi-provider resolution chain (8-level fallback), adapter pattern (unifying Codex/Anthropic into chat.completions interface), client cache + event loop safety, automatic fallback on payment/quota exhaustion, task-level independent configuration
- index.md updated to 26 pages

## [2026-04-08] update | Browser Tool wiki page created
- File: concepts/browser-tool-architecture.md
- Source: tools/browser_tool.py (84KB/2202 lines)
- Core content: Multi-backend browser automation (Local/Cloud/CDP/Camofox), accessibility tree page text representation, three-layer security defenses (SSRF/injection/policy), concurrent session isolation (independent socket directories), background cleanup thread + atexit double safeguard
- index.md updated to 27 pages

## [2026-04-08] update | Web Tools (search/extract) wiki page created
- File: concepts/web-tools-architecture.md
- Source: tools/web_tools.py (85KB/2099 lines)
- Core content: Multi-backend search/extract/crawl (Firecrawl/Exa/Parallel/Tavily), LLM intelligent content compression (single + chunked parallel + synthesis), Firecrawl dual-path architecture (direct API + Nous Gateway), four-layer security defense, normalization layer for unified output format
- index.md updated to 28 pages

## [2026-04-08] update | Two-topic wiki pages created (Prompt Builder + Context Compressor)
- File: concepts/prompt-builder-architecture.md
  - Source: agent/prompt_builder.py (40KB/959 lines)
  - Core content: Modular system prompt assembly, context file injection protection (10 threat patterns + 11 invisible Unicode), skill index cache + snapshot persistence, platform prompt adaptation, model-specific execution guidance
- File: concepts/context-compressor-architecture.md
  - Source: agent/context_compressor.py (30KB/696 lines)
  - Core content: Automatic context compression, structured summary template (Goal/Progress/Decisions/Files/Next Steps), iterative updates, tool output trimming, tool call pair integrity guarantee, failure cooldown
- index.md updated to 30 pages

## [2026-04-08] update | Final 2 topic wiki pages created (Model Tools + Gateway Session)
- File: concepts/model-tools-dispatch.md
  - Source: model_tools.py (22KB/577 lines, refactored from 2400 lines)
  - Core content: Tool orchestration and dispatch, three async bridging paths, dynamic schema adjustment (execute_code/browser_navigate), parameter type coercion, Agent-level tool interception, three-layer tool discovery mechanism
- File: concepts/gateway-session-management.md
  - Source: gateway/session.py (41KB/1081 lines)
  - Core content: Multi-platform session management, SessionSource unified abstraction, SessionKey construction rules, PII redaction (Discord exception), dynamic system prompt injection, dual storage strategy (SQLite+JSON), atomic save, session reset strategy
- index.md updated to 32 pages

## [2026-04-08] update | Multi-agent system wiki page created
- File: concepts/multi-agent-architecture.md
- Source: tools/delegate_tool.py (40KB/978 lines), batch_runner.py (54KB/1285 lines), tools/send_message_tool.py (39KB/952 lines)
- Core content: Hierarchical sub-agent delegation (single task / parallel up to 3), security sandbox (5 categories of forbidden tools + depth limit), credential inheritance and pool sharing, ACP heterogeneous Agent orchestration, batch processing engine, cross-platform message delivery
- index.md updated to 35 pages
## [2026-04-08] update | Three-topic wiki pages created (Prompt Caching + Smart Model Routing + Hook System)
- File: concepts/prompt-caching-optimization.md (updated)
  - Source: agent/prompt_caching.py (2KB/72 lines)
  - Core content: Anthropic system_and_3 caching strategy, 4-breakpoint sliding window, pure function design
- File: concepts/smart-model-routing.md
  - Source: agent/model_metadata.py (36KB/941 lines), agent/models_dev.py (25KB/781 lines), hermes_cli/model_switch.py (32KB/927 lines)
  - Core content: 10-level context length resolution chain, models.dev 4000+ model database, local server auto-detection (4 kinds), alias system, token estimation
- File: concepts/hook-system-architecture.md
  - Source: gateway/hooks.py (170 lines), hermes_cli/plugins.py (609 lines)
  - Core content: Gateway Hooks event-driven (8 events + wildcards), Plugin System three-tier sources (user/project/pip), PluginContext API (tool registration/message injection/CLI commands/hooks), cache-friendly context injection
- index.md updated to 37 pages
