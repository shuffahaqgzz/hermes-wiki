# Wiki Index

> Table of contents. Each wiki page listed by type with one-line summary.
> Read this file first before querying to find relevant pages.
> Last updated: 2026-04-08 | Total pages: 33

## Entities

- [[aiagent-class]] — Core conversation loop class, manages LLM interactions and tool calls
- [[memorystore-class]] — Memory system core class, manages MEMORY.md and USER.md

## Concepts

### Core Architecture
- [[tool-registry-architecture]] — Central tool registration system, declarative registration + centralized dispatch, circular import safe
- [[auxiliary-client-architecture]] — Auxiliary LLM client router, multi-provider resolution chain + adapter pattern + auto-fallback
- [[browser-tool-architecture]] — Multi-backend browser automation, accessibility tree text representation + three-layer security + concurrent isolation
- [[web-tools-architecture]] — Multi-backend search/extraction/crawling, LLM intelligent content compression (chunked + synthesis), four-layer security
- [[skills-system-architecture]] — Progressive disclosure architecture, skill discovery, conditional activation, key management
- [[memory-system-architecture]] — Frozen snapshot pattern, atomic writes, security scanning
- [[agent-loop-and-prompt-assembly]] — Agent loop, system prompt construction, platform prompts, execution guidance
- [[skills-and-memory-interaction]] — Complementary relationship and decision tree between Skills and Memory
- [[toolsets-system]] — Tool grouping system, recursive parsing, 14+ platform toolsets
- [[session-search-and-sessiondb]] — Cross-session recall with FTS5 search + LLM summarization

### Performance & Optimization
- [[parallel-tool-execution]] — Intelligent concurrency safety detection, three-layer classification + path conflict detection
- [[prompt-caching-optimization]] — Anthropic system_and_3 caching strategy, 75% cost savings
- [[fuzzy-matching-engine]] — 8-strategy chain fuzzy matching, from exact to similarity matching
- [[smart-model-routing]] — Intelligent model routing, 10-level context length resolution chain + local server auto-detection
- [[large-tool-result-handling]] — Large result file-ization, pre-flight compression, Surrogate cleanup

### Security & Reliability
- [[security-defense-system]] — 5-layer defense system, 100+ threat pattern detection
- [[interrupt-and-fault-tolerance]] — Interrupt propagation, credential pool rotation, Fallback model chain
- [[credential-pool-and-isolation]] — Multi-key auto-rotation, Profile isolation
- [[multi-agent-architecture]] — Multi-agent system, sub-agent delegation + batch processing + cross-platform communication

### Platform & Extensions
- [[cli-architecture]] — CLI architecture, slash command completion, Skin engine
- [[configuration-and-profiles]] — Layered configuration, Profile isolation, auto-migration
- [[hook-system-architecture]] — Hook system (Gateway Hooks + Plugin System), event-driven + tool registration + context injection
- [[mcp-and-plugins]] — MCP integration, plugin hook system, OAuth support
- [[terminal-backends]] — 6 terminal backends, environment abstraction, persistent Shell
- [[cron-scheduling]] — Built-in scheduler, natural language scheduling, multi-platform delivery
- [[trajectory-and-data-generation]] — Trajectory saving, batch runner, RL training environment
- [[prompt-builder-architecture]] — System prompt modular assembly, injection protection + skill caching + model-specific guidance
- [[context-compressor-architecture]] — Automatic context compression, structured summary + iterative updates + tool pair integrity guarantee
- [[model-tools-dispatch]] — Tool orchestration and dispatch, async bridging + dynamic schema adjustment + parameter type coercion
- [[gateway-session-management]] — Gateway session management, multi-platform session isolation + PII desensitization + reset strategy
- [[messaging-gateway-architecture]] — Messaging gateway architecture, platform adapters, DM pairing

