---
title: Fuzzy Matching Engine — Strategy Details
created: 2026-04-07
updated: 2026-06-13
type: concept
tags: [architecture, tool, reliability, fuzzy-matching]
sources: [hermes-agent source code analysis 2026-04-07]
confidence: high

---

Part of [[fuzzy-matching-engine]].

# Fuzzy Matching Engine — Strategy Details

## Strategy Chain

```python
strategies = [
    ("exact", _strategy_exact),
    ("line_trimmed", _strategy_line_trimmed),
    ("whitespace_normalized", _strategy_whitespace_normalized),
    ("indentation_flexible", _strategy_indentation_flexible),
    ("escape_normalized", _strategy_escape_normalized),
    ("trimmed_boundary", _strategy_trimmed_boundary),
    ("block_anchor", _strategy_block_anchor),
    ("context_aware", _strategy_context_aware),
]

for strategy_name, strategy_fn in strategies:
    matches = strategy_fn(content, old_string)
    if matches:
        if len(matches) > 1 and not replace_all:
            return content, 0, f"Found {len(matches)} matches, please provide more context"
        new_content = _apply_replacements(content, matches, new_string)
        return new_content, len(matches), None

return content, 0, "No match found"
```

## Strategy 1: Exact Match

```python
def _strategy_exact(content, pattern):
    matches = []
    start = 0
    while True:
        pos = content.find(pattern, start)
        if pos == -1:
            break
        matches.append((pos, pos + len(pattern)))
        start = pos + 1
    return matches
```

**Use case:** LLM-generated text exactly matches original.

## Strategy 2: Line Trimmed

```python
def _strategy_line_trimmed(content, pattern):
    pattern_lines = [line.strip() for line in pattern.split('\n')]
    pattern_normalized = '\n'.join(pattern_lines)
    content_lines = content.split('\n')
    content_normalized_lines = [line.strip() for line in content_lines]
    return _find_normalized_matches(...)
```

**Use case:** LLM-generated text has extra spaces at line start/end.

## Strategy 3: Whitespace Normalized

```python
def _strategy_whitespace_normalized(content, pattern):
    def normalize(s):
        return re.sub(r'[ \t]+', ' ', s)
    pattern_normalized = normalize(pattern)
    content_normalized = normalize(content)
    return _map_normalized_positions(content, content_normalized, matches)
```

**Use case:** LLM-generated text has inconsistent space count.

## Strategy 4: Indentation Flexible

```python
def _strategy_indentation_flexible(content, pattern):
    content_stripped_lines = [line.lstrip() for line in content.split('\n')]
    pattern_lines = [line.lstrip() for line in pattern.split('\n')]
    return _find_normalized_matches(...)
```

**Use case:** LLM-generated text has different indentation levels.

## Strategy 5: Escape Normalized

```python
def _strategy_escape_normalized(content, pattern):
    def unescape(s):
        return s.replace('\\n', '\n').replace('\\t', '\t').replace('\\r', '\r')
    pattern_unescaped = unescape(pattern)
    if pattern_unescaped == pattern:
        return []  # No escape sequences, skip
    return _strategy_exact(content, pattern_unescaped)
```

**Use case:** LLM-generated text contains literal escape sequences.

## Strategy 6: Trimmed Boundary

```python
def _strategy_trimmed_boundary(content, pattern):
    pattern_lines = pattern.split('\n')
    pattern_lines[0] = pattern_lines[0].strip()
    if len(pattern_lines) > 1:
        pattern_lines[-1] = pattern_lines[-1].strip()
    # Sliding window match in content
    for i in range(len(content_lines) - pattern_line_count + 1):
        block_lines = content_lines[i:i + pattern_line_count]
        check_lines = block_lines.copy()
        check_lines[0] = check_lines[0].strip()
        if len(check_lines) > 1:
            check_lines[-1] = check_lines[-1].strip()
        if '\n'.join(check_lines) == modified_pattern:
            matches.append(...)
```

**Use case:** Only first/last lines have whitespace differences.

## Strategy 7: Block Anchor

```python
def _strategy_block_anchor(content, pattern):
    norm_pattern = _unicode_normalize(pattern)
    norm_content = _unicode_normalize(content)
    pattern_lines = norm_pattern.split('\n')
    first_line = pattern_lines[0].strip()
    last_line = pattern_lines[-1].strip()
    for i in range(len(norm_content_lines) - pattern_line_count + 1):
        if (norm_content_lines[i].strip() == first_line and
            norm_content_lines[i + pattern_line_count - 1].strip() == last_line):
            content_middle = '\n'.join(norm_content_lines[i+1:i+pattern_line_count-1])
            pattern_middle = '\n'.join(pattern_lines[1:-1])
            similarity = SequenceMatcher(None, content_middle, pattern_middle).ratio()
            threshold = 0.10 if candidate_count == 1 else 0.30
            if similarity >= threshold:
                matches.append(...)
```

**Use case:** First/last lines match, middle content has subtle differences.

## Strategy 8: Context Aware

```python
def _strategy_context_aware(content, pattern):
    pattern_lines = pattern.split('\n')
    content_lines = content.split('\n')
    for i in range(len(content_lines) - pattern_line_count + 1):
        block_lines = content_lines[i:i + pattern_line_count]
        high_similarity_count = 0
        for p_line, c_line in zip(pattern_lines, block_lines):
            sim = SequenceMatcher(None, p_line.strip(), c_line.strip()).ratio()
            if sim >= 0.80:
                high_similarity_count += 1
        if high_similarity_count >= len(pattern_lines) * 0.5:
            matches.append(...)
```

**Use case:** Overall content has 50%+ similar lines.

## Unicode Normalization

```python
UNICODE_MAP = {
    "\u201c": '"', "\u201d": '"',  # Smart double quotes
    "\u2018": "'", "\u2019": "'",  # Smart single quotes
    "\u2014": "--", "\u2013": "-",  # Em/en dashes
    "\u2026": "...", "\u00a0": " ",  # Ellipsis and non-breaking space
}

def _unicode_normalize(text: str) -> str:
    for char, repl in UNICODE_MAP.items():
        text = text.replace(char, repl)
    return text
```

## See Also

- [[fuzzy-matching-engine]] — Overview of the 8-strategy chain design
- [[model-tools-dispatch]] — Tool orchestration calling fuzzy matching
- [[tool-registry-architecture]] — Tool registration system
