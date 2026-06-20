---
title: Web Tools Search/Extraction Architecture
created: 2026-04-08
updated: 2026-06-13
type: concept
tags: [tool, toolset, architecture, component]
sources: [tools/web_tools.py]
confidence: medium
---

# Web Tools — Search/Extraction Architecture

## Overview

Web Tools is located at `tools/web_tools.py` (88KB/2099 lines) and provides **multi-backend web search/extraction/crawling** capabilities. It supports 4 backend providers, all exposing the same `web_search`, `web_extract`, `web_crawl` tool interfaces to the Agent.

Core philosophy: **Content retrieval takes priority over browser automation** — simple information retrieval uses web_search/web_extract (faster, cheaper), and browser tools are only used when interaction is needed.

## Architectural Principles

### Four Major Backends

| Backend | Search | Extract | Crawl | Auth |
|---|---|---|---|---|
| **Firecrawl** | ✅ | ✅ | ✅ | API Key or Nous Gateway |
| **Exa** | ✅ | ✅ | ❌ | EXA_API_KEY |
| **Parallel** | ✅ | ✅ | ❌ | PARALLEL_API_KEY |
| **Tavily** | ✅ | ✅ | ✅ | TAVILY_API_KEY |

### Backend Selection Chain

```python
def _get_backend():
    """Resolution priority:
    1. config.yaml web.backend (explicit: parallel/firecrawl/tavily/exa)
    2. FIRECRAWL_API_KEY / FIRECRAWL_API_URL / tool-gateway
    3. PARALLEL_API_KEY
    4. TAVILY_API_KEY
    5. EXA_API_KEY
    6. Default: firecrawl (backward compatible)
    """
```

### Firecrawl Dual-Path Architecture

Firecrawl is the default backend and supports two connection modes:

| Mode | Path | Target Users |
|---|---|---|
| **Direct mode** | `FIRECRAWL_API_KEY` / `FIRECRAWL_API_URL` | All users |
| **Managed Gateway** | Nous-managed tool-gateway | Nous subscribers |

**Advantage**: Nous subscribers don't need to purchase Firecrawl separately; they get shared access through the tool-gateway.

## Core Components

### 1. web_search_tool — Web Search

Returns unified format: `{"success": true, "data": {"web": [{"title", "url", "description", "position"}]}}`

Backend routing:
- parallel → `_parallel_search()` (supports agentic/fast/one-shot modes)
- exa → `_exa_search()` (supports highlights extraction)
- tavily → `_tavily_request("search")`
- firecrawl → `client.search()`

### 2. web_extract_tool — URL Content Extraction

Extracts content from URLs with optional LLM compression. Supports markdown and HTML output formats. Core flow:
1. Security checks (key injection + SSRF + website policy)
2. Backend extraction (Firecrawl / Exa / Parallel / Tavily)
3. LLM intelligent compression (`process_content_with_llm`)
4. Output trimming (only keep url/title/content/error)

### 3. web_crawl_tool — Website Crawling

Currently only Firecrawl and Tavily support crawl. Parallel has no crawl API.

## See Also

- [[web-tools-llm-processing]] — LLM content processing, security, standardization, and configuration details
- [[auxiliary-client-architecture]] — LLM content processing calls `async_call_llm(task="web_extract")`
- [[tool-registry-architecture]] — web_search/web_extract register through registry
- [[browser-tool-architecture]] — Documentation recommends using web_tools first for simple information retrieval
- [[context-compressor-architecture]] — Similar LLM compression philosophy applied to different scenarios
