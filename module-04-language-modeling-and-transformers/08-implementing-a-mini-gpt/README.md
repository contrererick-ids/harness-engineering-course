# Implementing a Mini-GPT

## Learning Objectives

- Implement a complete decoder-only transformer in PyTorch.
- Train it efficiently on a free GPU and monitor training.
- Implement sampling with temperature, top-k, and top-p.

## Theory

### Plan

1. Data: tokenize the corpus into a long tensor of ids; split 90/10.
2. Batching: sample random windows of length `block_size + 1`; inputs = `[:-1]`, targets = `[1:]`.
3. Model: embedding → N × Block → RMSNorm → LM head (tied).
4. Training: AdamW, warmup + cosine schedule, gradient clipping, mixed precision.
5. Sampling: autoregressive generation with the KV cache (optional) and decoding strategies.

### Suggested Configuration (Fits a Free T4 or 6 GB+ GPU)

| Hyperparameter | Value |
|---|---|
| `n_layer` | 6 |
| `n_head` | 6 |
| `d_model` | 384 |
| `block_size` | 256 |
| `vocab_size` | 4,096 (your BPE) |
| batch size | 64 |
| LR | 3e-4 → 3e-5 (cosine), 200 warmup steps |
| Steps | 5,000 |
| Params | ~12M |

## Practice

### 🧪 Lab: Reference Skeleton

```python
import math, torch, torch.nn as nn, torch.nn.functional as F
from dataclasses import dataclass

@dataclass
class Config:
    vocab_size: int = 4096; block_size: int = 256
    n_layer: int = 6; n_head: int = 6; d_model: int = 384; dropout: float = 0.1

class RMSNorm(nn.Module):
    def __init__(self, d, eps=1e-6):
        super().__init__(); self.eps = eps; self.weight = nn.Parameter(torch.ones(d))
    def forward(self, x):
        return x * torch.rsqrt(x.pow(2).mean(-1, keepdim=True) + self.eps) * self.weight

class CausalSelfAttention(nn.Module):
    def __init__(self, c):
        super().__init__()
        self.n_head = c.n_head
        self.qkv = nn.Linear(c.d_model, 3 * c.d_model, bias=False)
        self.proj = nn.Linear(c.d_model, c.d_model, bias=False)
        self.dropout = c.dropout
    def forward(self, x):
        B, T, C = x.shape
        q, k, v = self.qkv(x).split(C, dim=2)
        q, k, v = (t.view(B, T, self.n_head, C // self.n_head).transpose(1, 2) for t in (q, k, v))
        # TODO: apply RoPE to q and k here (from subtopic 06)
        y = F.scaled_dot_product_attention(q, k, v, is_causal=True,
                                           dropout_p=self.dropout if self.training else 0.0)
        return self.proj(y.transpose(1, 2).contiguous().view(B, T, C))

class SwiGLU(nn.Module):
    def __init__(self, c):
        super().__init__(); h = int(8 * c.d_model / 3)
        self.w1 = nn.Linear(c.d_model, h, bias=False); self.w3 = nn.Linear(c.d_model, h, bias=False)
        self.w2 = nn.Linear(h, c.d_model, bias=False)
    def forward(self, x): return self.w2(F.silu(self.w1(x)) * self.w3(x))

class Block(nn.Module):
    def __init__(self, c):
        super().__init__()
        self.n1, self.attn, self.n2, self.mlp = RMSNorm(c.d_model), CausalSelfAttention(c), RMSNorm(c.d_model), SwiGLU(c)
    def forward(self, x):
        x = x + self.attn(self.n1(x)); return x + self.mlp(self.n2(x))

class GPT(nn.Module):
    def __init__(self, c):
        super().__init__(); self.c = c
        self.tok = nn.Embedding(c.vocab_size, c.d_model)
        self.blocks = nn.ModuleList([Block(c) for _ in range(c.n_layer)])
        self.norm = RMSNorm(c.d_model)
        self.head = nn.Linear(c.d_model, c.vocab_size, bias=False)
        self.head.weight = self.tok.weight                       # weight tying
        self.apply(lambda m: nn.init.normal_(m.weight, 0, 0.02) if isinstance(m, (nn.Linear, nn.Embedding)) else None)
    def forward(self, idx, targets=None):
        x = self.tok(idx)
        for b in self.blocks: x = b(x)
        logits = self.head(self.norm(x))
        loss = None if targets is None else F.cross_entropy(logits.view(-1, logits.size(-1)), targets.view(-1))
        return logits, loss

    @torch.no_grad()
    def generate(self, idx, max_new_tokens, temperature=1.0, top_k=None, top_p=None):
        for _ in range(max_new_tokens):
            logits, _ = self(idx[:, -self.c.block_size:])
            logits = logits[:, -1, :] / max(temperature, 1e-6)
            if top_k is not None:
                v, _ = torch.topk(logits, top_k); logits[logits < v[:, [-1]]] = -float("inf")
            probs = F.softmax(logits, dim=-1)
            if top_p is not None:
                sp, si = torch.sort(probs, descending=True)
                cum = sp.cumsum(-1); sp[(cum - sp) > top_p] = 0
                probs = torch.zeros_like(probs).scatter(-1, si, sp); probs /= probs.sum(-1, keepdim=True)
            idx = torch.cat([idx, torch.multinomial(probs, 1)], dim=1)
        return idx
```

**Tasks:**

1. Complete RoPE, the data loader, and the training loop (with evaluation every 250 steps).
2. Sanity checks: initial loss ≈ $\ln(4096) \approx 8.3$; overfit one batch.
3. Train, and log the loss curves.
4. Add a KV cache to `generate` and measure the speedup in tokens per second.
5. Write a 1-page report as part of the module assignment.

### 🧪 Stretch: Reproduce GPT-2 (124M)

Follow Karpathy's *Let's reproduce GPT-2 (124M)* using [`build-nanogpt`](https://github.com/karpathy/build-nanogpt) or `llm.c`. This needs rented GPUs (💰 Paid, about $10–20 on cloud providers). It is optional.

## Key Takeaways

- A GPT is only a few hundred lines of code; the magic is in scale, data, and training.
- Sanity checks and monitoring matter as much as the architecture.
- Decoding strategies change output quality dramatically (more in Module 5).

## References

- Karpathy, A. [nanoGPT](https://github.com/karpathy/nanoGPT) and *Let's build GPT* (YouTube).
- Eldan & Li (2023). *TinyStories: How Small Can Language Models Be and Still Speak Coherent English?* arXiv:2305.07759.
- Holtzman, A. et al. (2019). *The Curious Case of Neural Text Degeneration* (top-p sampling). arXiv:1904.09751.
