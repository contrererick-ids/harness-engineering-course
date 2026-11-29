# Module 21 — Solutions

## 05 · Semantic Cache (Reference)

```python
import numpy as np
class SemanticCache:
    def __init__(self, embed, threshold=0.92):
        self.embed, self.threshold, self.keys, self.values = embed, threshold, [], []
    def get(self, query: str):
        if not self.keys: return None
        q = self.embed(query); sims = np.array(self.keys) @ q
        i = int(sims.argmax())
        return self.values[i] if sims[i] >= self.threshold else None
    def put(self, query: str, answer: str):
        self.keys.append(self.embed(query)); self.values.append(answer)
```

Tune the threshold on pairs of questions labeled same-answer / different-answer. Too low a threshold returns wrong answers for similar-looking but different questions ("What is LoRA's rank?" vs. "What is LoRA's alpha?").

## 01 · Example ADR Decisions

- Streaming: SSE over `fetch` (simple, works through proxies, one-directional is enough).
- Vector DB: bundle a LanceDB/Chroma index in the image for a small corpus (no extra service); move it to Qdrant Cloud/pgvector when the corpus or the write rate grows.
- Routing: a cheap model by default; escalate when retrieval confidence is low or the question is classified as "multi-hop/complex"; validated on the eval set.
