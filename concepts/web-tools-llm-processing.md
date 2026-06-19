---
title: Web Tools — LLM Processing, Security & Configuration
created: 2026-04-08
updated: 2026-06-13
type: concept
tags: [tool, toolset, architecture, llm, security]
sources: [tools/web_tools.py]
confidence: high
---

# Web Tools — LLM Processing, Security & Configuration

Part of [[web-tools-architecture]].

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

### Advantages of LLM Processing

Without LLM processing, the Agent receives raw HTML/markdown full text (potentially hundreds of thousands of characters). With LLM processing:
- **Context savings**: 10-50x compression
- **Information density improvement**: Only key facts and data are retained
- **Format unification**: All pages become structured Markdown summaries
- **Graceful degradation**: Falls back to truncated raw content when LLM fails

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

## See Also

- [[web-tools-architecture]] — Overview of Web Tools architecture
- [[auxiliary-client-architecture]] — LLM content processing calls `async_call_llm(task="web_extract")`
- [[tool-registry-architecture]] — web_search/web_extract register through registry
- [[browser-tool-architecture]] — Documentation recommends using web_tools first for simple information retrieval
- [[context-compressor-architecture]] — Similar LLM compression philosophy applied to different scenarios
