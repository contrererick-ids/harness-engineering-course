# Mixture of Experts

## Learning Objectives

- Explain sparse Mixture-of-Experts (MoE) layers and token routing.
- Distinguish total parameters from active parameters.
- Describe load balancing, expert parallelism, and the trade-offs of MoE.

## Theory

### Dense vs. Sparse

In a dense transformer, every token uses every parameter. In an **MoE** transformer, the MLP in each (or some) layers is replaced by $E$ expert MLPs plus a **router**, and each token is processed by only the top-$k$ experts:

$$\mathbf y = \sum_{i\in\text{TopK}(\mathbf g)} g_i(\mathbf x)\,\mathrm{Expert}_i(\mathbf x),\qquad \mathbf g = \mathrm{softmax}(W_r\mathbf x)$$

### Total vs. Active Parameters

| Model (examples) | Total params | Active per token | Experts |
|---|---|---|---|
| Mixtral 8x7B | 47B | ~13B | 8, top-2 |
| DeepSeek-V3 | 671B | ~37B | 256 routed + 1 shared, top-8 |
| Qwen3-235B-A22B | 235B | 22B | 128, top-8 |

MoE gives the **knowledge capacity** of a large model at the **compute cost** of a smaller one. But **all experts must sit in memory**, so MoE saves FLOPs, not VRAM. This matters when you run open MoE models locally (Module 18).

### Load Balancing

Without constraints, the router collapses onto a few experts. Solutions:

- An **auxiliary loss** that encourages uniform expert usage (Switch Transformer).
- **Capacity factors** that cap the tokens per expert (overflow tokens skip the layer).
- **Auxiliary-loss-free balancing** with per-expert bias terms (DeepSeek-V3).
- **Shared experts** that every token uses, plus fine-grained routed experts (DeepSeekMoE).

### Do Experts Specialize?

Experts tend to specialize in **token types and syntax** (punctuation, code tokens, particular languages) more than in human-interpretable "topics".

### Trade-offs

| Pros | Cons |
|---|---|
| Better quality per FLOP | High memory footprint |
| Faster training to a target loss | Communication overhead (all-to-all) |
| Fast inference at scale | Training instability; harder fine-tuning |

## Practice

### 🧪 Lab 1: Implement an MoE Layer

```python
import torch, torch.nn as nn, torch.nn.functional as F
class MoE(nn.Module):
    def __init__(self, d, n_experts=8, k=2, hidden=4):
        super().__init__(); self.k = k
        self.router = nn.Linear(d, n_experts, bias=False)
        self.experts = nn.ModuleList([nn.Sequential(nn.Linear(d, hidden*d), nn.GELU(), nn.Linear(hidden*d, d))
                                      for _ in range(n_experts)])
    def forward(self, x):                              # x: (N, d) flattened tokens
        logits = self.router(x)
        weights, idx = logits.topk(self.k, dim=-1)
        weights = weights.softmax(-1)
        out = torch.zeros_like(x)
        for e, expert in enumerate(self.experts):
            mask = (idx == e)                          # (N, k)
            rows = mask.any(-1).nonzero(as_tuple=True)[0]
            if rows.numel():
                w = (weights * mask).sum(-1)[rows, None]
                out[rows] += w * expert(x[rows])
        probs = logits.softmax(-1)
        load = F.one_hot(idx[:, 0], len(self.experts)).float().mean(0)
        aux_loss = len(self.experts) * (probs.mean(0) * load).sum()   # Switch-style balance loss
        return out, aux_loss
```

Swap the MLP of your Mini-GPT for this layer (same active compute as the dense model). Train both and compare the loss at equal FLOPs. Plot the expert utilization with and without the auxiliary loss.

### ✍️ Exercises

1. A model has 64 experts of 200M parameters each (top-2) plus 5B shared parameters. What are the total and active parameter counts?
2. Why does MoE reduce FLOPs but not VRAM requirements?

## Key Takeaways

- MoE routes each token to a few experts: big capacity, small active compute.
- Load balancing is essential.
- Memory, not compute, is the constraint when hosting MoE models.

## References

- Shazeer, N. et al. (2017). *Outrageously Large Neural Networks: The Sparsely-Gated Mixture-of-Experts Layer*. arXiv:1701.06538.
- Fedus, Zoph & Shazeer (2021). *Switch Transformers*. arXiv:2101.03961.
- Jiang, A. Q. et al. (2024). *Mixtral of Experts*. arXiv:2401.04088.
- DeepSeek-AI (2024). *DeepSeek-V3 Technical Report*. arXiv:2412.19437.
