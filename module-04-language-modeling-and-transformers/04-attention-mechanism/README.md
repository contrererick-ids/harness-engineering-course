# Attention Mechanism

## Learning Objectives

- Derive scaled dot-product attention and explain each term.
- Implement causal masking for autoregressive models.
- Explain multi-head attention and its computational cost.
- Describe efficient variants: MQA, GQA, FlashAttention, sliding window.

## Theory

### Intuition: Soft Dictionary Lookup

Each token produces three vectors:

- **Query** $\mathbf q$: "what am I looking for?"
- **Key** $\mathbf k$: "what do I contain?"
- **Value** $\mathbf v$: "what do I pass on if selected?"

Each token's output is a **weighted average of all values**, with weights given by how well its query matches each key.

### Scaled Dot-Product Attention

For a sequence $X\in\mathbb R^{T\times d}$:

$$Q = XW_Q,\quad K = XW_K,\quad V = XW_V$$

$$\mathrm{Attention}(Q,K,V) = \mathrm{softmax}\left(\frac{QK^\top}{\sqrt{d_k}} + M\right)V$$

- $QK^\top\in\mathbb R^{T\times T}$: all pairwise similarity scores.
- $\sqrt{d_k}$ scaling: if $q$ and $k$ have unit-variance components, $q\cdot k$ has variance $d_k$. Without scaling, softmax saturates into a near one-hot distribution with vanishing gradients.
- $M$: mask ($0$ = allowed, $-\infty$ = blocked).
- Each row of the softmax sums to 1 and gives one token's attention distribution.

### Causal (Autoregressive) Masking

A language model must not see future tokens during training:

$$M_{ij} = \begin{cases}0 & j\le i\\ -\infty & j > i\end{cases}$$

```
        k1  k2  k3  k4
q1   [  ✓   ✗   ✗   ✗ ]
q2   [  ✓   ✓   ✗   ✗ ]
q3   [  ✓   ✓   ✓   ✗ ]
q4   [  ✓   ✓   ✓   ✓ ]
```

This lets one forward pass train on **all $T$ next-token predictions in parallel**, the key efficiency advantage over RNNs.

### Multi-Head Attention

Run $h$ attention operations in parallel on lower-dimensional projections ($d_k = d/h$), then concatenate:

$$\mathrm{MHA}(X) = \mathrm{Concat}(\text{head}_1,\dots,\text{head}_h)W_O, \quad \text{head}_i = \mathrm{Attention}(XW_Q^i, XW_K^i, XW_V^i)$$

Different heads learn different relations: previous token, syntactic dependencies, coreference, and **induction heads** that copy patterns, a mechanism behind in-context learning (Olsson et al., 2022).

Parameters: $4d^2$ (for $W_Q, W_K, W_V, W_O$), independent of $h$.

### Complexity

| | Time | Memory |
|---|---|---|
| Self-attention | $O(T^2 d)$ | $O(T^2)$ for the score matrix |
| Feed-forward | $O(Td^2)$ | $O(Td)$ |

The **quadratic cost in $T$** is why long context is expensive.

### Efficient Attention Variants

- **KV cache** (inference): store past keys and values so each new token computes only one new row (Module 5).
- **Multi-Query Attention (MQA):** all heads share one K and V, which shrinks the KV cache by a factor of $h$.
- **Grouped-Query Attention (GQA):** groups of query heads share K/V. This is a quality/efficiency middle ground used by Llama 2 70B and later, Mistral, and others.
- **Multi-head Latent Attention (MLA)** (DeepSeek-V2/V3): compresses K/V into a low-rank latent.
- **FlashAttention** (Dao et al., 2022): an *exact* attention computed in tiles in fast on-chip SRAM. It never materializes the $T\times T$ matrix and is 2–4× faster with far less memory.
- **Sliding-window / sparse attention:** each token attends to a local window (Mistral 7B, Longformer).

### Self-Attention vs. Cross-Attention

- **Self-attention:** Q, K, and V all come from the same sequence.
- **Cross-attention:** Q comes from one sequence (e.g., the decoder) and K, V from another (the encoder output, or image features). It is used in translation models and text-to-image diffusion (Module 19).

## Practice

### 🧪 Lab 1: Attention from Scratch

```python
import torch, torch.nn.functional as F, math
def attention(q, k, v, causal=True):
    # q, k, v: (B, H, T, d_k)
    scores = q @ k.transpose(-2, -1) / math.sqrt(q.size(-1))
    if causal:
        T = q.size(-2)
        mask = torch.triu(torch.ones(T, T, dtype=torch.bool, device=q.device), diagonal=1)
        scores = scores.masked_fill(mask, float("-inf"))
    w = scores.softmax(dim=-1)
    return w @ v, w

B, H, T, dk = 2, 4, 8, 16
q, k, v = (torch.randn(B, H, T, dk) for _ in range(3))
out, w = attention(q, k, v)
ref = F.scaled_dot_product_attention(q, k, v, is_causal=True)
print(torch.allclose(out, ref, atol=1e-5))
```

### 🧪 Lab 2: The Scaling Factor

For $d_k \in \{16, 64, 256, 1024\}$, sample random $q$ and $k$ and plot the softmax entropy of the attention rows with and without $\sqrt{d_k}$ scaling. Explain the result.

### 🧪 Lab 3: Visualize Real Attention

Use `bertviz` with `gpt2` or `bert-base-uncased` on "The animal didn't cross the street because it was too tired." Find a head where "it" attends strongly to "animal".

### 🧪 Lab 4: Cost of Long Context

Measure the time and peak memory of `F.scaled_dot_product_attention` for $T \in \{512, 1024, 2048, 4096, 8192\}$ on GPU (Colab is fine). Fit the growth curve.

### ✍️ Exercises

1. For $T = 4$, write the attention mask matrix and compute $\mathrm{softmax}$ for row 2 given raw scores $(1, 2, 5, 3)$.
2. With $d = 4096$, 32 query heads, and 8 KV heads (GQA), by what factor is the KV cache reduced compared with standard MHA?
3. Why does attention without positional information treat its input as a *set*?

## Key Takeaways

- Attention = softmax(similarity of queries and keys) × values.
- Causal masking enables parallel training on all next-token predictions.
- Multiple heads capture different relations; cost is quadratic in sequence length.
- GQA, FlashAttention, and the KV cache make modern LLMs practical.

## References

- Vaswani, A. et al. (2017). *Attention Is All You Need*.
- Dao, T. et al. (2022). *FlashAttention*. arXiv:2205.14135.
- Ainslie, J. et al. (2023). *GQA*. arXiv:2305.13245.
- Olsson, C. et al. (2022). *In-context Learning and Induction Heads*. Transformer Circuits Thread.
