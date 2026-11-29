# Transformer Architecture

## Learning Objectives

- Describe every component of a transformer block and its role.
- Trace tensor shapes through a full forward pass.
- Count the parameters and FLOPs of a transformer.
- Explain the "residual stream" view of transformers.

## Theory

### The Decoder-Only Transformer (GPT-Style)

```
tokens ──► Token Embedding (+ positions) ──► x  (B, T, d)
                                              │
            ┌─────────────── × N layers ──────┤
            │   x = x + Attention(Norm(x))    │   ← mix information ACROSS tokens
            │   x = x + MLP(Norm(x))          │   ← process each token independently
            └─────────────────────────────────┤
                                              ▼
                     Final Norm ──► Linear (unembedding, d → |V|) ──► logits (B, T, |V|)
```

### Components

1. **Token embedding** $E\in\mathbb R^{|V|\times d}$.
2. **Positional information** (subtopic 06).
3. **Multi-head causal self-attention:** the only place tokens exchange information.
4. **Feed-forward network (MLP):** applied to each position independently:
   - Classic: $\mathrm{FFN}(x) = W_2\,\mathrm{GELU}(W_1x)$ with hidden size $4d$.
   - Modern (SwiGLU): $\mathrm{FFN}(x) = W_2(\mathrm{SiLU}(W_1x)\odot W_3x)$ with hidden size $\approx\frac83 d$.
   - MLPs hold much of the model's **factual knowledge** (they act like key–value memories; Geva et al., 2021).
5. **Residual connections:** $x \leftarrow x + f(x)$.
6. **Normalization:** Pre-LN with LayerNorm/RMSNorm.
7. **Unembedding (LM head):** projects back to vocabulary logits, often **tied** to the embedding matrix ($W_\text{out} = E^\top$).

### The Residual Stream

Anthropic's interpretability work frames the transformer as a **residual stream**: a $d$-dimensional channel that each layer *reads from* and *writes to* additively. Attention heads move information between positions; MLPs transform information within a position. This view is central to mechanistic interpretability (Module 22).

### Shapes Through One Layer

| Step | Shape |
|---|---|
| Input ids | `(B, T)` |
| Embeddings | `(B, T, d)` |
| Q, K, V projections → split heads | `(B, h, T, d/h)` |
| Attention scores | `(B, h, T, T)` |
| Attention output → merge heads | `(B, T, d)` |
| MLP hidden | `(B, T, 4d)` |
| Logits | `(B, T, |V|)` |

### Parameter Count

Per layer (ignoring biases and norms): attention $4d^2$ + MLP $8d^2$ (classic $4d$ hidden) $= 12d^2$.

$$N_\text{params}\approx 12\,n_\text{layers}\,d^2 + |V|d$$

Example (GPT-2 small): $d = 768$, 12 layers, $|V| = 50{,}257$: $12\cdot12\cdot768^2 \approx 85\text{M} + 38.6\text{M}$ embeddings ≈ **124M**.

### FLOPs per Token

Forward pass ≈ $2N$ FLOPs per token (one multiply + one add per parameter), plus attention, which adds $\approx 2\,n_\text{layers}\,T\,d$. Training ≈ $6N$ FLOPs per token.

### Training Objective

$$\mathcal L = -\frac1T\sum_{t=1}^T\log p_\theta(x_{t+1}\mid x_{\le t})$$

Shift the targets one position left, compute cross-entropy over all positions, and average.

### Key Design Choices in Modern LLMs (Summary)

| Choice | Original (2017) | Typical modern LLM |
|---|---|---|
| Architecture | Encoder-decoder | Decoder-only |
| Norm | Post-LN, LayerNorm | Pre-LN, RMSNorm |
| Activation | ReLU | SwiGLU |
| Positions | Sinusoidal | RoPE |
| Attention | MHA | GQA/MLA + FlashAttention |
| Biases | Yes | Usually removed |
| Sparsity | Dense | Often Mixture-of-Experts (Module 5) |

## Practice

### 🧪 Lab 1: Read a Real Implementation

Read [nanoGPT's `model.py`](https://github.com/karpathy/nanoGPT/blob/master/model.py) (about 300 lines). Annotate every tensor shape in the `forward` methods, and draw the block diagram by hand.

### 🧪 Lab 2: Inspect a Pretrained Model

```python
from transformers import AutoModelForCausalLM
m = AutoModelForCausalLM.from_pretrained("gpt2")
print(m)
print(sum(p.numel() for p in m.parameters()) / 1e6, "M params")
```

Verify the 124M figure using the formula. Repeat for a modern small model (e.g., `Qwen/Qwen2.5-0.5B` or `HuggingFaceTB/SmolLM2-360M`) and identify RMSNorm, SwiGLU, GQA, and RoPE in its config.

### 🧪 Lab 3: Logit Lens

Apply the final norm and unembedding to the residual stream after *each* layer of GPT-2 for the prompt "The Eiffel Tower is located in the city of". Plot the probability of " Paris" by layer. At which layer does the model "know" the answer?

### ✍️ Exercises

1. Compute the parameter count of a model with $d = 4096$, 32 layers, $|V| = 128{,}000$, using a SwiGLU MLP with hidden size 14,336 and standard MHA. (Hint: SwiGLU has three matrices.)
2. Estimate the training FLOPs for that model on 15 trillion tokens.
3. Why can tokens only exchange information through attention?

## Key Takeaways

- A transformer block = attention (across tokens) + MLP (per token), each wrapped in norm + residual.
- Parameters ≈ $12Ld^2$; training ≈ $6N$ FLOPs per token.
- Modern LLMs are refined decoder-only transformers.

## References

- Alammar, J. *The Illustrated Transformer* and *The Illustrated GPT-2*.
- Elhage, N. et al. (2021). *A Mathematical Framework for Transformer Circuits*. Anthropic.
- Geva, M. et al. (2021). *Transformer Feed-Forward Layers Are Key-Value Memories*. arXiv:2012.14913.
- Phuong & Hutter (2022). *Formal Algorithms for Transformers*. arXiv:2207.09238.
