# Module 16 — Solutions

## 03 · `pass_at_k` (Reference)

```python
from math import comb
def pass_at_k(n: int, c: int, k: int) -> float:
    """Unbiased pass@k for n samples with c correct (Chen et al., 2021)."""
    if n - c < k:
        return 1.0
    return 1.0 - comb(n - c, k) / comb(n, k)
```

## 04 · Cohen's κ (Reference)

```python
def cohens_kappa(a: list[str], b: list[str]) -> float:
    labels = set(a) | set(b); n = len(a)
    po = sum(x == y for x, y in zip(a, b)) / n
    pe = sum((a.count(l) / n) * (b.count(l) / n) for l in labels)
    return (po - pe) / (1 - pe) if pe != 1 else 1.0
```

## 02 · Sample Size (Expected Result)

At $p = 0.8$, the 95% CI half-width ≈ $1.96\sqrt{p(1-p)/n}$: $n$ = 20 → ±17.5 pts; 50 → ±11; 100 → ±7.8; 500 → ±3.5. Detecting a 5-point improvement between two *independent* runs needs several hundred cases. **Paired** comparisons on the same items reduce the required $n$ substantially, because per-item difficulty cancels out.

## 03 · ROUGE Validity (Typical Finding)

The correlation between ROUGE-L and human quality ratings for abstractive summaries is usually weak to moderate, so ROUGE is a poor sole quality metric for LLM outputs. Use it at most as a trend signal, next to judges and human review.
