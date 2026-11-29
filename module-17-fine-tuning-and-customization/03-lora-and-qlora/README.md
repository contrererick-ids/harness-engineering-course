# LoRA and QLoRA

## Learning Objectives

- Derive LoRA and compute its parameter savings.
- Explain QLoRA: 4-bit NF4 quantization, double quantization, paged optimizers.
- Choose LoRA hyperparameters (rank, alpha, target modules).

## Theory

### LoRA (Hu et al., 2021)

Freeze the pretrained weight $W_0\in\mathbb R^{d\times k}$ and learn a low-rank update:

$$W = W_0 + \Delta W = W_0 + \frac{\alpha}{r}BA,\qquad B\in\mathbb R^{d\times r},\; A\in\mathbb R^{r\times k},\; r\ll\min(d,k)$$

- Initialize $A$ randomly and $B = 0$, so $\Delta W = 0$ at the start.
- Trainable parameters per matrix: $r(d+k)$ instead of $dk$. For $d = k = 4096$, $r = 16$: 131k vs. 16.8M (**0.78%**; Module 1.02).
- The intuition: weight updates during adaptation have low **intrinsic rank**.
- At inference, merge $BA$ into $W_0$ (no extra latency), or keep several adapters and swap them per task.

### Hyperparameters

| Parameter | Typical | Effect |
|---|---|---|
| `r` (rank) | 8–64 | Capacity of the update |
| `lora_alpha` | r to 2r | Scaling of the update |
| `target_modules` | All linear layers (`q,k,v,o,gate,up,down`) | More modules = better quality, more memory |
| `lora_dropout` | 0–0.1 | Regularization |
| Learning rate | 1e-4 to 2e-4 | Higher than full fine-tuning |

Variants: DoRA (weight-decomposed), rsLoRA (rank-stabilized scaling), LoRA+.

### QLoRA (Dettmers et al., 2023)

Fine-tune with the **base model quantized to 4 bits** while the LoRA adapters train in 16-bit:

1. **NF4 (4-bit NormalFloat):** quantization levels that are optimal for normally distributed weights.
2. **Double quantization:** quantize the quantization constants too.
3. **Paged optimizers:** move optimizer states to CPU RAM on memory spikes.

Result: fine-tuning a 7B model fits in ~6–10 GB of VRAM (a free T4 has 16 GB), with quality close to 16-bit LoRA.

Memory estimate for QLoRA on 7B: 4-bit weights ≈ 3.5–4 GB + adapters and optimizer states (small) + activations (depends on the sequence length and batch size; reduced with gradient checkpointing).

## Practice

### 🧪 Lab 1: LoRA from Scratch

```python
import torch, torch.nn as nn, math
class LoRALinear(nn.Module):
    def __init__(self, base: nn.Linear, r=8, alpha=16):
        super().__init__()
        self.base = base; self.base.weight.requires_grad_(False)
        self.A = nn.Parameter(torch.randn(r, base.in_features) / math.sqrt(base.in_features))
        self.B = nn.Parameter(torch.zeros(base.out_features, r))
        self.scale = alpha / r
    def forward(self, x):
        return self.base(x) + (x @ self.A.T @ self.B.T) * self.scale
```

Wrap the attention projections of your Module 4 Mini-GPT with `LoRALinear`, fine-tune it on a new text style, and compare the trainable parameter count and results with full fine-tuning.

### 🧪 Lab 2: PEFT Rank Sweep

With Hugging Face PEFT on a 0.5B–1.5B model, sweep $r \in \{4, 16, 64\}$ and target modules {attention only, all linear}. Report the task score, the trainable parameters, and the VRAM use.

## Key Takeaways

- LoRA learns a low-rank update: <1% of the parameters, mergeable, swappable.
- QLoRA quantizes the frozen base to 4 bits, which enables 7B fine-tuning on a free GPU.
- Target all linear layers and tune the rank with evals.

## References

- Hu, E. et al. (2021). *LoRA*. arXiv:2106.09685.
- Dettmers, T. et al. (2023). *QLoRA*. arXiv:2305.14314.
- Liu, S.-Y. et al. (2024). *DoRA*. arXiv:2402.09353.
- Raschka, S. *Practical Tips for Finetuning LLMs Using LoRA* (blog).
