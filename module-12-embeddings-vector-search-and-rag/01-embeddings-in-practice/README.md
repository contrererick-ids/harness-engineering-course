# Embeddings in Practice

## Learning Objectives

- Generate sentence/document embeddings with local models and APIs.
- Choose an embedding model (quality, dimensions, languages, cost, context length).
- Apply embeddings to search, clustering, classification, and deduplication.

## Theory

### From Word Vectors to Text Embeddings

Embedding models (usually encoder transformers trained contrastively on query–passage pairs) map a text to a fixed vector, $f(\text{text})\in\mathbb R^d$, such that semantically similar texts are close (Module 4.03).

### Choosing a Model

| Criterion | Notes |
|---|---|
| Quality | Check MTEB/MMTEB retrieval scores, **and test on your data** |
| Languages | Multilingual models for Spanish + English content |
| Dimensions | 384–3,072; more = more storage, sometimes better quality |
| Max input length | 512 to 8k+ tokens |
| Matryoshka support | Truncate vectors to fewer dimensions with small quality loss |
| Asymmetric prefixes | Some models need `query:` / `passage:` (or task) prefixes |
| Cost/privacy | Local (free, private) vs. API (managed) |

**Free/local options (examples):** `sentence-transformers/all-MiniLM-L6-v2` (fast, English), `BAAI/bge-m3` and `intfloat/multilingual-e5-*` (multilingual), `nomic-embed-text` and other embedding models via Ollama. **API options:** Gemini embeddings (free tier), OpenAI, Cohere, Voyage AI, Mistral.

### Using Embeddings

```python
from sentence_transformers import SentenceTransformer
model = SentenceTransformer("intfloat/multilingual-e5-small")
docs = ["passage: El descenso de gradiente minimiza la pérdida.",
        "passage: Transformers use self-attention.",
        "passage: Pizza is an Italian dish."]
q = ["query: How do neural networks learn?"]
D = model.encode(docs, normalize_embeddings=True)
Q = model.encode(q, normalize_embeddings=True)
print(Q @ D.T)    # cosine similarities (vectors are normalized)
```

### Applications Beyond RAG

- **Semantic search** and **recommendations**.
- **Clustering** and topic discovery (k-means/HDBSCAN on embeddings).
- **Classification** with a linear head, or k-NN on embeddings.
- **Deduplication** (near-duplicate detection).
- **Dynamic few-shot example selection** (Module 7.02).
- **Anomaly detection.**

## Practice

### 🧪 Lab 1: Multilingual Search

Embed 200 sentences (100 Spanish, 100 English, with parallel pairs) with two models. For each Spanish sentence, check whether its English translation is the nearest neighbor (accuracy@1).

### 🧪 Lab 2: Embeddings vs. TF-IDF Classification

Revisit AG News (Modules 4 and 7). Train logistic regression on embeddings and compare it with your TF-IDF, fine-tuned BERT, and zero-shot LLM results. Build a combined results table.

### 🧪 Lab 3: Topic Discovery

Embed all subtopic READMEs of this course, cluster them, and label the clusters with an LLM. Do the clusters match the modules?

## Key Takeaways

- Embedding models turn text into vectors where distance ≈ meaning.
- Pick models by language, quality on *your* data, size, and cost.
- Embeddings power search, clustering, classification, deduplication, and few-shot selection.

## References

- Reimers & Gurevych (2019). *Sentence-BERT*. arXiv:1908.10084.
- Muennighoff, N. et al. (2022). *MTEB: Massive Text Embedding Benchmark*. arXiv:2210.07316.
- Kusupati, A. et al. (2022). *Matryoshka Representation Learning*. arXiv:2205.13147.
