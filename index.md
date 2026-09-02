# Wiki Index

> Content catalog. Every wiki page listed by type with one-line summary.
> Read this first to find relevant pages for any query.
> Last updated: 2026-06-19 | Total pages: 87

## Entities

- [[aiagent-class]] — Core conversation loop class, manages LLM interactions and tool calls
- [[memorystore-class]] — Memory system core class, manages MEMORY.md and USER.md

## Concepts

- [[agent-loop-and-prompt-assembly]] — Agent loop, system prompt construction, platform prompts, execution guidance
  - [[system-prompt-construction-details]] — Layer-by-layer system prompt assembly, platform-specific guidance, context file injection
- [[auxiliary-client-architecture]] — Auxiliary LLM client router, multi-provider resolution chain + adapter pattern + auto-fallback
  - [[auxiliary-client-core-components]] — Adapter layer, central router, auto-detection, client caching, payment fallback
- [[browser-tool-architecture]] — Multi-backend browser automation, accessibility tree + three-layer security
  - [[browser-tool-details]] — Core components, security design, toolset, lifecycle management, design advantages
- [[cli-architecture]] — CLI architecture, slash commands, hermes dump
- [[code-execution-sandbox]] — execute_code sandbox, 7 tool restrictions + UDS/File RPC two communication modes
- [[configuration-and-profiles]] — Multi-Profile architecture, fully isolated agent instances
  - [[managed-scope]] — IT-pushed, user-immutable config layer for fleet deployments
  - [[profile-management]] — Profile directory structure, activation flow, CLI commands, subsystem interactions
- [[context-compressor-architecture]] — Automatic context compression v3, three-phase preprocessing + structured summary
  - [[context-compressor-context-management]] — Session lifecycle, persistence/watermarks, config, OpenClaw comparison
  - [[context-compressor-core-components]] — All 10 numbered components: token budget, tool pruning, summary generation, integrity
- [[context-references]] — @file/@folder/@diff/@url/@git reference system, security sandbox + injection volume limits
- [[credential-pool-and-isolation]] — Multi-key auto-rotation, 4 pool selection strategies, Profile isolation
- [[cron-scheduling]] — Built-in scheduler, natural language scheduling, multi-platform delivery
  - [[cron-scheduling-implementation]] — Cron tool, scheduler internals, task data structure, delivery targets
- [[fuzzy-matching-engine]] — 8-strategy chain fuzzy matching, from exact to similarity matching
  - [[fuzzy-matching-engine-strategies]] — All 8 strategy implementations with code and use-case descriptions
- [[gateway-session-management]] — Gateway session management, multi-platform session isolation + PII desensitization + reset strategy
  - [[gateway-multiplex]] — Multi-profile single-process gateway, HTTP-inbound routing, credential isolation
  - [[gateway-session-interruption-handling]] — New message handling during agent execution, interrupt propagation
- [[hook-system-architecture]] — Dual Hook system (Gateway Hooks + Plugin System), event-driven + tool registration + context injection
  - [[hook-system-gateway-hooks]] — HookRegistry, event emission, boot-md hook, directory structure
  - [[hook-system-plugins]] — PluginContext API, PluginManager, lifecycle hooks, shell hooks, dashboard plugins
- [[interrupt-and-fault-tolerance]] — Interrupt propagation, structured error classification, Fallback model chain
  - [[fault-tolerance-mechanisms]] — Recovery strategies for API errors, network disconnections, credential expiration
  - [[gateway-auto-resume]] — Auto-resume after Gateway restart, pending tool call detection
  - [[interrupt-mechanism]] — User interrupt handling, cancellation tokens, cooperative cancellation
- [[large-tool-result-handling]] — Three-layer overflow protection (in-tool truncation/single result persistence/round aggregation budget)
  - [[large-tool-result-handling-context-protection]] — Preflight compression, 413 error handling, Surrogate cleanup
- [[mcp-and-plugins]] — MCP integration, plugin hook system, OAuth support
  - [[mcp-and-plugins-implementation]] — MCPServerTask class, MCP OAuth, Plugin base class, Memory plugin
- [[memory-system-architecture]] — Three-layer architecture (MemoryStore/MemoryManager/MemoryProvider), frozen snapshot pattern
  - [[memory-agent-integration-and-lifecycle]] — Agent runtime integration, full session lifecycle, design highlights, FAQ
  - [[memory-orchestration-and-plugins]] — MemoryManager routing, lifecycle hooks, MemoryProvider ABC, 8 plugins
  - [[memory-store-layer]] — Dual-file storage, frozen snapshots, atomic writes, security scanning, configuration
- [[messaging-gateway-architecture]] — 18+ platform unified gateway, platform adapter plugin-based, proxy mode
  - [[messaging-gateway-operations]] — systemd/launchd service, auto-restart, Gateway proxy mode
  - [[messaging-gateway-platforms]] — Platform support table, BasePlatform adapter, plugin registry, platform-specific features
  - [[systemd-user-crashloop-journal-flood]] — Crash-looping user unit floods journal → systemctl status timeout; diagnosis + fix
- [[model-tools-dispatch]] — Tool orchestration and dispatch, async bridging + dynamic schema adjustment + parameter type coercion
  - [[model-tools-dispatch-core-components]] — Async bridging, tool discovery, definition retrieval, argument coercion, dispatch
- [[multi-agent-architecture]] — 4 runtime mechanisms (delegate_task/MoA/Background Review/send_message)
  - [[delegate-task]] — Subagent delegation, isolation model, credential pool sharing, ACP orchestration
  - [[mixture-of-agents-and-background-review]] — Multi-model collaborative reasoning, background experience extraction
  - [[multi-agent-communication-and-infra]] — Inter-agent communication, iteration budget, configuration
- [[parallel-tool-execution]] — Intelligent concurrency safety detection, three-layer classification + path conflict detection
- [[prompt-builder-architecture]] — System prompt modular assembly, injection protection + skill caching + model-specific guidance
  - [[prompt-builder-details]] — Injection protection code, context file discovery, skill caching, platform hints, model guidance
- [[prompt-caching-optimization]] — Frozen snapshot protects prefix cache, 75% cost savings
- [[provider-transport-architecture]] — Provider Transport ABC, unified abstraction for Anthropic/Chat Completions/Responses API/Bedrock
- [[security-defense-system]] — Multi-layer defense system + dangerous command approval system
  - [[command-approval-and-defense]] — Layer 5: terminal command detection, dangerous command approval (3 modes), rollback
  - [[skills-guard-threat-detection]] — Layer 1: threat pattern library (100+ regex), invisible Unicode, structural checks
  - [[trust-memory-context-scanning]] — Layers 2-4: trust level policy, memory scanning, context file injection scanning
- [[session-search-and-sessiondb]] — Cross-session recall with FTS5 search + LLM summarization, orphan deletion strategy
- [[skills-and-memory-interaction]] — Complementary relationship and decision tree between Skills and Memory
- [[skills-system-architecture]] — Progressive disclosure architecture, skill discovery, conditional activation, key management
  - [[skills-system-architecture-core]] — Core components, discovery flow, conditional activation, platform filtering, plugin namespaces
  - [[skills-system-architecture-lifecycle]] — Secret management, auto review, curator, /reload-skills, pinned skills
- [[skin-engine]] — YAML-driven skin/theme system
- [[smart-model-routing]] — Intelligent model routing, 10-level context length resolution chain + local server auto-detection
  - [[smart-model-routing-architecture]] — Resolution chain, local server detection, endpoint metadata, cache, models.dev
  - [[smart-model-routing-providers]] — Provider integrations, configuration, OpenRouter routing, 7 new providers
- [[terminal-backends]] — 7 terminal backends (including Vercel Sandbox), unified spawn-per-call execution model
- [[tool-registry-architecture]] — Central tool registration system, declarative registration + centralized dispatch
  - [[tool-registry-deep-dive]] — Auto-discovery code, 5 core operations, query helpers, design strengths
- [[toolsets-system]] — Tool grouping system, recursive parsing, 14+ platform toolsets
  - [[toolsets-system-details]] — Toolset definitions, recursive resolution, plugin extensions, enable/disable
- [[trajectory-and-data-generation]] — Trajectory saving, batch runner, RL training environment
- [[voice-mode-architecture]] — Push-to-talk voice interaction, STT (3 Providers) + TTS (5 Providers)
- [[web-tools-architecture]] — Multi-backend search/extraction/crawling, four backends, Firecrawl dual-path
  - [[web-tools-llm-processing]] — LLM content processing engine, chunked processing, security design, standardization
- [[worktree-isolation]] — Git Worktree parallel isolation mode

## Comparisons

- [[memory-vs-skills]] — Memory System vs Skills System: purpose, storage, update frequency, token cost, security
- [[delegate-task-vs-batch-runner]] — Delegate Task vs Batch Runner: execution model, isolation, use cases
- [[browser-backends]] — Browser Backend Comparison: Local, Cloud, CDP, Camofox

## Changelog

- [[2026-06-19-update]] — Managed Scope, Gateway Multiplex, Raft Platform, xAI TTS enhancements, Kanban auto-subscribe
- [[2026-06-13-update]] — Wiki upgrade to latest llm-wiki skill spec (SCHEMA, splitting, confidence, directories)
- [[2026-04-29-update]] — v2026.4.23: platform adapter plugin-based, Curator, MiniMax OAuth, Vercel Sandbox
- [[2026-04-18-update]] — Transport ABC refactor, Shell Hooks, Delegate Orchestrator, xAI STT
- [[2026-04-17-update]] — v0.10.0: compression v3, Bedrock/Gemini/Ollama, Tool Gateway, Dashboard plugin
- [[2026-04-10-update]] — Context Engine plugin-based, watch_patterns, WeChat, xAI
- [[2026-04-09-update]] — Structured error classification, unified execution layer, three-layer overflow
