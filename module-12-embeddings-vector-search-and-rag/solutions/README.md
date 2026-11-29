# Module 12 — Solutions

## Reference Metric Implementations

```python
def recall_at_k(retrieved: list[str], relevant: set[str], k: int) -> float:
    return len(set(retrieved[:k]) & relevant) / len(relevant) if relevant else 0.0

def mrr(retrieved: list[str], relevant: set[str]) -> float:
    for i, doc in enumerate(retrieved, start=1):
        if doc in relevant:
            return 1 / i
    return 0.0

import math
def ndcg_at_k(retrieved: list[str], gains: dict[str, float], k: int) -> float:
    dcg = sum(gains.get(d, 0) / math.log2(i + 2) for i, d in enumerate(retrieved[:k]))
    ideal = sorted(gains.values(), reverse=True)[:k]
    idcg = sum(g / math.log2(i + 2) for i, g in enumerate(ideal))
    return dcg / idcg if idcg else 0.0
```

## Markdown Heading Chunker (Reference)

```python
import re
def markdown_heading_chunks(text: str, source: str, max_chars: int = 2000):
    chunks, path, buf = [], [], []
    def flush():
        body = "\n".join(buf).strip()
        if body:
            for i in range(0, len(body), max_chars):
                chunks.append({"source": source, "heading_path": " > ".join(path),
                               "text": body[i:i + max_chars]})
        buf.clear()
    for line in text.splitlines():
        m = re.match(r"^(#{1,6})\s+(.*)", line)
        if m:
            flush()
            level = len(m.group(1)); path[:] = path[:level - 1] + [m.group(2).strip()]
        else:
            buf.append(line)
    flush()
    return chunks
```

(The heading regex does not skip code blocks; a production version should ignore `#` lines inside fenced code.)

## Faithfulness Judge Rubric (Reference)

```text
You are evaluating whether an ANSWER is fully supported by the CONTEXT.
1. List every factual claim in the ANSWER.
2. For each claim, mark SUPPORTED (explicitly stated or directly implied by the CONTEXT) or UNSUPPORTED.
3. Output JSON: {"claims": [{"claim": str, "verdict": "SUPPORTED"|"UNSUPPORTED"}], "faithfulness": supported/total}
Do not use outside knowledge. An abstention ("I couldn't find this") has faithfulness 1.0.
<context>…</context>
<answer>…</answer>
```

## Typical Findings

- Heading-based chunks + contextual headers usually beat fixed-size chunks on course-style Markdown.
- Hybrid search helps most on questions containing exact technical terms (RMSNorm, GRPO, YaRN).
- Reranking improves MRR more than Recall@k at large k.
