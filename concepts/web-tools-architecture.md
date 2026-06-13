---
title: Web Tools Search/Extraction Architecture
created: 2026-04-08
updated: 2026-04-08
type: concept
tags: [tool, toolset, architecture, component]
sources: [tools/web_tools.py]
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

```python
def _get_firecrawl_client():
    """Priority:
    1. Direct Firecrawl config (api_key + api_url)
    2. Nous managed Gateway (nous_user_token + gateway_origin)
    """
    # Client caching — reuse same instance when config hasn't changed
    if _firecrawl_client is not None and _firecrawl_client_config == client_config:
        return _firecrawl_client
```

**Advantage**: Nous subscribers don't need to purchase Firecrawl separately; they get shared access through the tool-gateway.

## Core Components

### 1. web_search_tool — Web Search

```python
def web_search_tool(query: str, limit: int = 5) -> str:
    """
    Backend routing:
    - parallel → _parallel_search() [supports agentic/fast/one-shot modes]
    - exa → _exa_search() [supports highlights extraction]
    - tavily → _tavily_request("search")
    - firecrawl → client.search()
    """
```

Returns unified format: `{"success": true, "data": {"web": [{"title", "url", "description", "position"}]}}`

### 2. web_extract_tool — URL Content Extraction

```python
async def web_extract_tool(
    urls: List[str],
    format: str = "markdown",      # markdown or html
    use_llm_processing: bool = True,
    model: Optional[str] = None,
    min_length: int = 5000         # minimum length to trigger LLM processing
) -> str:
```

**Core flow**:
1. Security checks (key injection + SSRF + website policy)
2. Backend extraction (Firecrawl scrape / Exa get_contents / Parallel extract / Tavily extract)
3. LLM intelligent compression (`process_content_with_llm`)
4. Output trimming (only keep url/title/content/error)

### 3. web_crawl_tool — Website Crawling

```python
async def web_crawl_tool(
    url: str,
    instructions: str = None,    # extraction instructions (Tavily only)
    depth: str = "basic",        # basic or advanced
    use_llm_processing: bool = True
) -> str:
```

Currently only Firecrawl and Tavily support crawl. Parallel has no crawl API.

## LLM Content Processing Engine

This is the most innovative part of Web Tools — using LLM to automatically compress web page content.

### Processing Strategy

```python
def process_content_with_llm(content, url, title, model, min_length):
    """
    Content tiered processing:
    < 5000 chars → skip processing, return raw content directly
    5000 ~ 500K chars → single LLM summarization
    500K ~ 2M chars → chunked processing + synthesis
    > 2M chars → reject processing
    """
```

### Chunked Processing

```python
async def _process_large_content_chunked(content, chunk_size=100K):
    # 1. Split content into 100K char chunks
    # 2. Summarize each chunk in parallel (asyncio.gather)
    # 3. Synthesize all chunk summaries into a unified summary
    # 4. Hard limit: final output ≤ 5000 chars
```

**Design highlights**:
- Each chunk uses a **dedicated prompt** ("this is a section of a large document, don't write introduction or conclusion")
- All chunks are processed in parallel, no serial waiting
- Synthesis step **removes redundancy** and integrates into a coherent summary
- If synthesis fails, **falls back to concatenating all chunk summaries**

### Compression Ratio

Typical compression ratio: 10-50x (raw content → LLM summary)

```
Raw: 50,000 chars → Processed: 2,000 chars (4%)
Raw: 200,000 chars → Processed: 4,500 chars (2.25%)
```

## Security Design

### Four-Layer Protection

| Layer | Protection | Implementation |
|---|---|---|
| **URL Key Injection** | Block API Keys embedded in URLs | `_PREFIX_RE` detection |
| **SSRF Protection** | Block access to private addresses | `is_safe_url()` |
| **Website Policy** | Blacklisted domain blocking | `check_website_access()` |
| **Redirect Check** | Block redirects to internal addresses | Check `sourceURL` after extraction |

### Base64 Image Cleanup

```python
def clean_base64_images(text: str) -> str:
    """Remove base64 encoded images, replace with [BASE64_IMAGE_REMOVED]"""
    # Prevent large base64 data from consuming context window space
```

## Standardization Layer

Different backends return different data formats. Web Tools unifies output through **standardization functions**:

```python
_extract_web_search_results(response)    # Firecrawl multi-format extraction
_normalize_tavily_search_results(raw)    # Tavily → standard format
_normalize_tavily_documents(raw)         # Tavily extract/crawl → standard format
_to_plain_object(value)                  # SDK object → Python dict
_normalize_result_list(values)           # Mixed SDK/list → dict list
```

**Advantage**: The Agent always receives uniformly formatted data without needing to parse differently based on backend type.

## Debug Mode

```bash
export WEB_TOOLS_DEBUG=true
```

When enabled, automatically logs:
- All tool calls and parameters
- Raw API responses
- LLM compression metrics (raw size/processed size/compression ratio)
- Final processed results

Logs saved to: `~/.hermes/logs/web_tools_debug_UUID.json`

## Design Advantages

### Comparison with Direct API Calls

| Dimension | Direct API Calls | Web Tools |
|---|---|---|
| Backend switching | Requires code changes | One-click switch in config.yaml |
| Content compression | Manual handling | Automatic LLM summarization |
| Large content handling | Easy to exceed context | Chunked + synthesis |
| Security protection | Must implement yourself | SSRF + injection + policy three-layer protection |
| Format unification | Each API has different format | Unified output format |
| Debugging | Requires manual printing | Built-in Debug mode |

### Advantages of LLM Processing

Without LLM processing, the Agent receives raw HTML/markdown full text (potentially hundreds of thousands of characters). With LLM processing:
- **Context savings**: 10-50x compression
- **Information density improvement**: Only key facts and data are retained
- **Format unification**: All pages become structured Markdown summaries
- **Graceful degradation**: Falls back to truncated raw content when LLM fails

## Configuration and Operations

### Choose Backend

```yaml
# config.yaml
web:
  backend: firecrawl  # or exa, parallel, tavily
```

### Environment Variables

```bash
# Firecrawl direct mode
export FIRECRAWL_API_KEY=fc-xxx
export FIRECRAWL_API_URL=https://your-self-hosted.com  # optional

# Exa
export EXA_API_KEY=exa-xxx

# Parallel
export PARALLEL_API_KEY=par-xxx

# Tavily
export TAVILY_API_KEY=tav-xxx

# LLM processing configuration
export AUXILIARY_WEB_EXTRACT_MODEL=google/gemini-3-flash-preview
```

### Disable LLM Processing

```python
# Quick extraction, no compression needed
content = await web_extract_tool(["https://example.com"], use_llm_processing=False)
```

## Relationships with Other Systems

- [[auxiliary-client-architecture]] — LLM content processing calls `async_call_llm(task="web_extract")`
- [[tool-registry-architecture]] — web_search/web_extract register through registry
- [[browser-tool-architecture]] — Documentation recommends using web_tools first for simple information retrieval
- [[context-compressor-architecture]] — Similar LLM compression philosophy applied to different scenarios
