# Similarity Metrics

## Learning Objectives

- Compare cosine similarity, dot product, and Euclidean distance.
- Explain approximate nearest neighbor (ANN) algorithms: HNSW, IVF, product quantization.
- Understand recall/latency/memory trade-offs in vector search.

## Theory

### Metrics

$$\cos(\mathbf a,\mathbf b) = \frac{\mathbf a\cdot\mathbf b}{\|\mathbf a\|\|\mathbf b\|},\qquad \text{dot}(\mathbf a,\mathbf b) = \mathbf a\cdot\mathbf b,\qquad L_2(\mathbf a,\mathbf b) = \|\mathbf a-\mathbf b\|$$

For **normalized** vectors, all three give the same ranking ($\|\mathbf a-\mathbf b\|^2 = 2 - 2\cos$; Module 1). Use the metric the embedding model was trained with (usually cosine).

### Exact vs. Approximate Search

Exact k-NN is $O(Nd)$ per query, fine up to ~100k vectors. Beyond that, use **ANN** indexes:

| Index | Idea | Trade-offs |
|---|---|---|
| **HNSW** | Multi-layer navigable small-world graph; greedy search from coarse to fine layers | Excellent recall/latency; high memory; the most common default |
| **IVF** | Cluster vectors (k-means) and search only the nearest `nprobe` clusters | Lower memory; tune `nlist`/`nprobe` |
| **PQ (product quantization)** | Compress vectors into codes | Large memory savings; some recall loss |
| **Binary/scalar quantization** | 1-bit or int8 vectors + rescoring | Very cheap; a rescoring step restores quality |
| DiskANN | SSD-resident graph | Billion-scale |

Key parameters (HNSW): `M` (graph degree), `ef_construction`, and `ef_search`. Higher means better recall but slower search.

### Measuring ANN Quality

**Recall@k vs. exact search**: the fraction of the true top-k that the ANN index returns. Plot recall against queries per second.

## Practice

### 🧪 Lab 1: Metric Equivalence

Verify numerically that cosine, dot, and L2 rankings coincide for normalized vectors and differ for unnormalized ones.

### 🧪 Lab 2: FAISS Benchmark

With 100k random (or real) 384-dimensional embeddings, compare `IndexFlatIP` (exact), `IndexHNSWFlat`, and `IndexIVFFlat`, plus `IndexIVFPQ`. Plot recall@10 vs. QPS and report the memory use.

```python
import faiss, numpy as np
d, n = 384, 100_000
X = np.random.randn(n, d).astype("float32"); faiss.normalize_L2(X)
exact = faiss.IndexFlatIP(d); exact.add(X)
hnsw = faiss.IndexHNSWFlat(d, 32, faiss.METRIC_INNER_PRODUCT); hnsw.add(X)
```

## Key Takeaways

- Normalize embeddings; then cosine ≡ dot ≡ L2 ranking.
- ANN indexes (HNSW, IVF, PQ) trade a little recall for big speed and memory gains.
- Benchmark recall vs. latency for your scale.

## References

- Malkov & Yashunin (2016). *Efficient and robust approximate nearest neighbor search using HNSW graphs*. arXiv:1603.09320.
- Jégou, Douze & Schmid (2011). *Product Quantization for Nearest Neighbor Search*. IEEE TPAMI.
- [FAISS wiki](https://github.com/facebookresearch/faiss/wiki); [ann-benchmarks.com](https://ann-benchmarks.com/).
