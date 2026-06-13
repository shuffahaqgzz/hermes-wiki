# Hermes Agent Architecture Wiki

<p align="center">
  <img src="https://img.shields.io/badge/Wiki-Hermes_Agent-blue?style=for-the-badge&logo=markdown" alt="Wiki" height="28">
  <img src="https://img.shields.io/badge/Source-hermes--agent-green?style=for-the-badge&logo=github" alt="Source" height="28">
  <img src="https://img.shields.io/badge/Knowledge_Base-37_pages-orange?style=for-the-badge&logo=obsidian" alt="Knowledge Base" height="28">
  <img src="https://img.shields.io/badge/Version-v2026.4.23-purple?style=for-the-badge" alt="Version" height="28">
  <img src="https://img.shields.io/badge/Verified-Source_Code-brightgreen?style=for-the-badge" alt="Verified" height="28">
  <img src="https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge" alt="License" height="28">
</p>

> Based on in-depth architecture documentation from Nous Research [Hermes Agent](https://github.com/NousResearch/hermes-agent) source code.
> All pages are **line-by-line source code verified** to ensure accuracy and timeliness.


---

## Directory Structure
### Core Architecture

- [agent-loop-and-prompt-assembly](concepts/agent-loop-and-prompt-assembly.md): Agent loop, system prompt construction, platform prompts, execution guidance
- [tool-registry-architecture](concepts/tool-registry-architecture.md): Central tool registration system, declarative registration + centralized dispatch
- [model-tools-dispatch](concepts/model-tools-dispatch.md): Tool orchestration and dispatch, async bridging + dynamic schema adjustment + parameter type coercion
- [toolsets-system](concepts/toolsets-system.md): Tool grouping system, recursive parsing, 14+ platform toolsets
- [prompt-builder-architecture](concepts/prompt-builder-architecture.md): System prompt modular assembly, injection protection + skill caching + model-specific guidance
- [auxiliary-client-architecture](concepts/auxiliary-client-architecture.md): Auxiliary LLM client router, multi-provider resolution chain + auto-fallback
- [provider-transport-architecture](concepts/provider-transport-architecture.md): Provider Transport ABC, unified abstraction for Anthropic/Chat Completions/Responses API/Bedrock data paths

### Memory & Sessions

- [memory-system-architecture](concepts/memory-system-architecture.md): Three-layer architecture (MemoryStore/MemoryManager/MemoryProvider), frozen snapshot pattern
- [session-search-and-sessiondb](concepts/session-search-and-sessiondb.md): Cross-session recall with FTS5 search + LLM summarization, orphan deletion strategy
- [context-compressor-architecture](concepts/context-compressor-architecture.md): Automatic context compression v3, three-phase preprocessing (MD5 dedup/Smart Collapse/parameter truncation) + structured summary + OpenClaw comparison
- [skills-and-memory-interaction](concepts/skills-and-memory-interaction.md): Complementary relationship and decision tree between Skills and Memory
- [skills-system-architecture](concepts/skills-system-architecture.md): Progressive disclosure architecture, skill discovery, conditional activation, key management, plugin namespace skills, Curator background maintenance

### Tools & Capabilities

- [browser-tool-architecture](concepts/browser-tool-architecture.md): Multi-backend browser automation, accessibility tree + three-layer security
- [web-tools-architecture](concepts/web-tools-architecture.md): Multi-backend search/extraction/crawling, LLM intelligent content compression
- [code-execution-sandbox](concepts/code-execution-sandbox.md): execute_code sandbox, 7 tool restrictions + UDS/File RPC two communication modes
- [voice-mode-architecture](concepts/voice-mode-architecture.md): Push-to-talk voice interaction, STT (3 Providers) + TTS (5 Providers, including Gemini/xAI TTS)
- [context-references](concepts/context-references.md): @file/@folder/@diff/@url/@git reference system, security sandbox + injection volume limits
- [fuzzy-matching-engine](concepts/fuzzy-matching-engine.md): 8-strategy chain fuzzy matching, from exact to similarity matching
- [large-tool-result-handling](concepts/large-tool-result-handling.md): Three-layer overflow protection (in-tool truncation/single result persistence/round aggregation budget)

### Performance & Optimization

- [parallel-tool-execution](concepts/parallel-tool-execution.md): Intelligent concurrency safety detection, three-layer classification + path conflict detection
- [prompt-caching-optimization](concepts/prompt-caching-optimization.md): Frozen snapshot protects prefix cache, 75% cost savings
- [smart-model-routing](concepts/smart-model-routing.md): Intelligent model routing, short messages use cheap models, AWS Bedrock/Gemini OAuth/Ollama Cloud/Tool Gateway

### Security & Reliability

- [security-defense-system](concepts/security-defense-system.md): Multi-layer defense system + dangerous command approval system (manual/smart/off three modes)
- [interrupt-and-fault-tolerance](concepts/interrupt-and-fault-tolerance.md): Interrupt propagation, structured error classification (error_classifier), Fallback model chain
- [credential-pool-and-isolation](concepts/credential-pool-and-isolation.md): Multi-key auto-rotation, 4 pool selection strategies, Profile isolation

### Multi-Agent

- [multi-agent-architecture](concepts/multi-agent-architecture.md): 4 runtime mechanisms (delegate_task/MoA/Background Review/send_message)
- [configuration-and-profiles](concepts/configuration-and-profiles.md): Multi-Profile architecture, fully isolated agent instances (second multi-agent solution)

### Platform & Extensions

- [cli-architecture](concepts/cli-architecture.md): CLI architecture, slash commands, hermes dump
- [terminal-backends](concepts/terminal-backends.md): 7 terminal backends (including Vercel Sandbox), unified spawn-per-call execution model
- [messaging-gateway-architecture](concepts/messaging-gateway-architecture.md): 18+ platform unified gateway (including IRC/Tencent Yuanbao/WeChat/QQ Bot), platform adapter plugin-based (PlatformRegistry), proxy mode, channel_prompts, role permissions
- [gateway-session-management](concepts/gateway-session-management.md): Gateway session management, multi-platform session isolation + PII desensitization + reset strategy
- [hook-system-architecture](concepts/hook-system-architecture.md): Dual Hook system (Gateway Hooks + Plugin System), register_command/dispatch_tool, Dashboard plugin
- [mcp-and-plugins](concepts/mcp-and-plugins.md): MCP integration, plugin hook system, OAuth support
- [skin-engine](concepts/skin-engine.md): YAML-driven skin/theme system
- [worktree-isolation](concepts/worktree-isolation.md): Git Worktree parallel isolation mode
- [cron-scheduling](concepts/cron-scheduling.md): Built-in scheduler, natural language scheduling, multi-platform delivery
- [trajectory-and-data-generation](concepts/trajectory-and-data-generation.md): Trajectory saving, batch runner, RL training environment

### Changelog

- [2026-04-09-update](changelog/2026-04-09-update.md): 59 commits, structured error classification, unified execution layer, three-layer overflow protection, BlueBubbles, etc.
- [2026-04-10-update](changelog/2026-04-10-update.md): 293 commits, Context Engine plugin-based, watch_patterns, WeChat, xAI, Discord/Slack enhancements
- [2026-04-17-update](changelog/2026-04-17-update.md): 641 commits (v0.10.0), compression v3, Bedrock/Gemini/Ollama new Providers, Tool Gateway, plugin namespace skills, DingTalk QR auth, Dashboard plugin
- [2026-04-18-update](changelog/2026-04-18-update.md): 410 commits post-v0.10.0, Transport ABC refactor, Shell Hooks, Delegate Orchestrator, Step Plan/AI Gateway/xAI STT/KittenTTS, WeCom QR, Subagent observability
- [2026-04-29-update](changelog/2026-04-29-update.md): 182 commits (v2026.4.23), platform adapter plugin-based (PlatformRegistry + IRC reference implementation), Curator background skill maintenance, MiniMax OAuth, Vercel Sandbox, Tencent Yuanbao, `on_session_switch`, `/reload-skills`

---

## Statistics

- **Concept pages**: 37
- **Changelog**: 5
- **Source code coverage**: Key modules line-by-line verified
- **Tracked version**: v2026.4.23
- **Last updated**: 2026-04-29


## Usage

- **GitHub online browsing**: Click directory links above
- **Obsidian local knowledge base**: 
  ```bash
  git clone https://github.com/cclank/Hermes-Wiki.git ~/Hermes-Wiki
  ```
- **Use with Hermes Agent**: Set `skills.config.wiki.path: ~/Hermes-Wiki` in config.yaml


---

*This documentation is generated based on Hermes Agent source code analysis.*
