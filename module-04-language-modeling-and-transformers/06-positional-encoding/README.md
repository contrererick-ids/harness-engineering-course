# Positional Encoding

## Learning Objectives

- Explain why transformers need positional information.
- Derive sinusoidal encodings and Rotary Position Embeddings (RoPE).
- Compare absolute, relative, RoPE, and ALiBi schemes, including their behavior beyond the training length.

## Theory

### The Problem

Self-attention is **permutation-equivariant**: shuffling the input tokens shuffles the outputs the same way. Without positional information, "dog bites man" and "man bites dog" look identical.

### Sinusoidal Encoding (Vaswani et al., 2017)

$$PE_{(pos,2i)} = \sin\left(\frac{pos}{10000^{2i/d}}\right),\qquad PE_{(pos,2i+1)} = \cos\left(\frac{pos}{10000^{2i/d}}\right)$$

These vectors are added to the token embeddings. Each pair of dimensions is a clock with a different frequency, and $PE_{pos+k}$ is a linear (rotation) function of $PE_{pos}$.

### Learned Absolute Positions

A trainable table $P\in\mathbb R^{T_\text{max}\times d}$ (GPT-2, BERT). It is simple, but it cannot represent positions beyond $T_\text{max}$.

### Relative Position Approaches

What matters is often the distance $i - j$, not absolute positions. Examples: Shaw et al. (2018), T5 relative biases.

### Rotary Position Embedding (RoPE, Su et al., 2021)

RoPE **rotates** query and key vectors by an angle proportional to their position. For each 2D pair of dimensions with frequency $\theta_i = 10000^{-2i/d}$:

$$\begin{pmatrix}q'_{2i}\\ q'_{2i+1}\end{pmatrix} = \begin{pmatrix}\cos m\theta_i & -\sin m\theta_i\\ \sin m\theta_i & \cos m\theta_i\end{pmatrix}\begin{pmatrix}q_{2i}\\ q_{2i+1}\end{pmatrix}$$

Key property: the dot product of a query at position $m$ and a key at position $n$ depends only on $m - n$:

$$\langle R_m\mathbf q, R_n\mathbf k\rangle = \langle\mathbf q, R_{n-m}\mathbf k\rangle$$

So RoPE encodes **relative** position while being applied as an absolute transformation. It is used by Llama, Mistral, Qwen, Gemma, DeepSeek, and most modern open models.

### ALiBi (Press et al., 2021)

Add a linear penalty to the attention scores: $\text{score}_{ij} - m_h\cdot(i-j)$, with a different slope per head. No embeddings are needed, and it extrapolates better than learned positions.

### Context Extension

Models trained on 4k–8k tokens are extended to 128k+ by adjusting RoPE:

- **Position Interpolation** (Chen et al., 2023): scale positions down to fit the trained range.
- **NTK-aware scaling** and **YaRN** (Peng et al., 2023): scale frequencies non-uniformly.
- These are followed by short fine-tuning on long sequences.

"Supports 1M tokens" does not guarantee the model *uses* all of it well. You will test this with "needle in a haystack" evaluations in Module 8.

## Practice

### 🧪 Lab 1: Visualize Sinusoidal Encodings

Plot the $PE$ matrix (positions × dimensions) as a heatmap for $d = 128$, $T = 256$. Plot the dot product $PE_{pos}\cdot PE_{pos+k}$ as a function of $k$.

### 🧪 Lab 2: Implement RoPE

```python
import torch
def rope(x, base=10000.0):
    # x: (B, H, T, d), d even
    B, H, T, d = x.shape
    inv_freq = base ** (-torch.arange(0, d, 2, dtype=torch.float32) / d)   # (d/2,)
    angles = torch.arange(T, dtype=torch.float32)[:, None] * inv_freq[None]   # (T, d/2)
    cos, sin = angles.cos(), angles.sin()
    x1, x2 = x[..., 0::2], x[..., 1::2]
    out = torch.empty_like(x)
    out[..., 0::2] = x1 * cos - x2 * sin
    out[..., 1::2] = x1 * sin + x2 * cos
    return out
```

Verify numerically that $\langle\mathrm{rope}(q)_m, \mathrm{rope}(k)_n\rangle$ depends only on $m-n$ (rotate the same $q$ and $k$ at positions (3, 1) and (10, 8) and compare).

### 🧪 Lab 3: Extrapolation Experiment

Train two tiny GPTs (learned positions vs. RoPE) on sequences of length 128, then evaluate perplexity on lengths 128, 256, and 512. (Learned positions need a fallback for unseen positions, e.g., clamping.) Plot and discuss.

### ✍️ Exercises

1. Prove that a 2D rotation matrix satisfies $R_m^\top R_n = R_{n-m}$.
2. Why does adding (rather than concatenating) positional encodings to token embeddings still work?

## Key Takeaways

- Attention is order-blind; positions must be injected.
- RoPE rotates Q/K so attention depends on relative distance. It is the modern standard.
- Context extension tricks scale RoPE, but effective long-context use must be tested.

## References

- Su, J. et al. (2021). *RoFormer: Enhanced Transformer with Rotary Position Embedding*. arXiv:2104.09864.
- Press, Smith & Lewis (2021). *Train Short, Test Long: ALiBi*. arXiv:2108.12409.
- Peng, B. et al. (2023). *YaRN: Efficient Context Window Extension*. arXiv:2309.00071.
- EleutherAI blog: *Rotary Embeddings: A Relative Revolution*.
