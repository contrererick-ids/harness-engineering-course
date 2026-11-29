# Hybrid Search and Reranking

## Learning Objectives

- Combine lexical (BM25) and semantic retrieval.
- Fuse rankings with Reciprocal Rank Fusion (RRF).
- Rerank candidates with cross-encoders or LLMs.

## Theory

### Why Hybrid?

| | Lexical (BM25) | Semantic (embeddings) |
|---|---|---|
| Strengths | Exact terms, names, codes, rare words ("RMSNorm", "error 0x80070005") | Paraphrases, synonyms, cross-lingual |
| Weaknesses | Vocabulary mismatch | Exact identifiers, rare jargon |

Combining both is a robust default.

### BM25

$$\text{BM25}(q,d) = \sum_{t\in q}\text{IDF}(t)\cdot\frac{f(t,d)(k_1+1)}{f(t,d) + k_1\left(1 - b + b\frac{|d|}{\text{avgdl}}\right)}$$

Typical $k_1\in[1.2, 2.0]$, $b = 0.75$.

### Reciprocal Rank Fusion

$$\text{RRF}(d) = \sum_{r\in\text{rankers}}\frac{1}{k + \text{rank}_r(d)},\qquad k\approx60$$

It is score-free (no normalization needed) and robust.

### Reranking

Two-stage retrieval: retrieve ~50–100 candidates quickly, then **rerank** them precisely.

- **Bi-encoder** (embeddings): query and document are encoded separately. Fast, less precise.
- **Cross-encoder** (e.g., `BAAI/bge-reranker-v2-m3`, `cross-encoder/ms-marco-MiniLM-L-6-v2`): the query and document are processed **together** by a transformer, giving much more precise relevance at a higher cost per pair.
- **LLM rerankers:** prompt an LLM to score or sort the candidates.
- **API rerankers:** Cohere Rerank, Voyage, Jina.

## Practice

### 🧪 Lab 1: Hybrid + RRF

```python
from rank_bm25 import BM25Okapi
bm25 = BM25Okapi([c.lower().split() for c in chunks])
def rrf(rankings, k=60):
    scores = {}
    for ranking in rankings:
        for rank, doc_id in enumerate(ranking):
            scores[doc_id] = scores.get(doc_id, 0) + 1 / (k + rank + 1)
    return sorted(scores, key=scores.get, reverse=True)
```

Compare BM25-only, dense-only, and hybrid on your 50-question eval set (Recall@5, MRR).

### 🧪 Lab 2: Add a Cross-Encoder

```python
from sentence_transformers import CrossEncoder
reranker = CrossEncoder("cross-encoder/ms-marco-MiniLM-L-6-v2")
scores = reranker.predict([(query, chunks[i]) for i in candidate_ids])
```

Retrieve 50 hybrid candidates → rerank → top-5. Measure the quality gain and the added latency.

## Key Takeaways

- Hybrid search (BM25 + embeddings + RRF) beats either alone on most corpora.
- Rerank a broad candidate set with a cross-encoder for precision.
- Measure every stage's contribution.

## References

- Robertson & Zaragoza (2009). *The Probabilistic Relevance Framework: BM25 and Beyond*.
- Cormack, Clarke & Büttcher (2009). *Reciprocal Rank Fusion Outperforms Condorcet and Individual Rank Learning Methods*.
- Nogueira & Cho (2019). *Passage Re-ranking with BERT*. arXiv:1901.04085.
