# Pretraining and Scaling Laws

## Learning Objectives

- Describe the pretraining process and its infrastructure.
- State the Kaplan and Chinchilla scaling laws and compute compute-optimal model/data sizes.
- Explain distributed training strategies at a high level.

## Theory

### Pretraining

Pretraining minimizes next-token cross-entropy on a massive corpus. The result is a **base model**: a powerful text predictor with broad knowledge, but not an assistant. Prompted with "What is the capital of France?", it may continue with more quiz questions instead of answering.

Typical modern scale: models from 1B to over 1T parameters, trained on **10–40+ trillion tokens**, using thousands to tens of thousands of GPUs for weeks to months.

### Scaling Laws

**Kaplan et al. (2020)** found that the loss follows power laws in parameters $N$, data $D$, and compute $C$:

$$L(N) \approx \left(\frac{N_c}{N}\right)^{\alpha_N},\qquad L(D)\approx\left(\frac{D_c}{D}\right)^{\alpha_D}$$

Performance improves smoothly and predictably over many orders of magnitude.

**Chinchilla (Hoffmann et al., 2022)** refitted the laws with the parametric form:

$$L(N, D) = E + \frac{A}{N^\alpha} + \frac{B}{D^\beta}$$

Under a fixed budget $C\approx 6ND$, the optimum scales $N$ and $D$ **equally**, giving the rule of thumb of **≈ 20 tokens per parameter**. GPT-3 (175B params, 300B tokens) was heavily undertrained by this standard. Chinchilla (70B, 1.4T tokens) beat the 280B-parameter Gopher with the same compute.

### Beyond Chinchilla: Inference-Aware Training

Chinchilla optimizes *training* compute. But a model is trained once and served billions of times, so labs now **overtrain** smaller models far past 20 tokens/parameter (e.g., Llama 3 8B on 15T tokens ≈ 1,875 tokens/param) to get cheaper inference at a given quality.

### Emergence (and Its Debate)

Some abilities appear suddenly at scale (Wei et al., 2022). Schaeffer et al. (2023) argued that many "emergent" jumps are artifacts of discontinuous metrics (e.g., exact match). The practical lesson: **capabilities improve with scale, but measurement choices shape what you see.**

### Distributed Training (Overview)

| Strategy | What is split | Notes |
|---|---|---|
| Data parallel (DDP) | Batches | Each GPU holds a full model copy |
| ZeRO / FSDP | Optimizer state, gradients, parameters | Sharding saves memory |
| Tensor parallel | Individual matrices | Needs fast interconnect (NVLink) |
| Pipeline parallel | Layers | Micro-batches to fill the pipeline |
| Expert parallel | MoE experts | Module 5.07 |

Additional ingredients: BF16/FP8 mixed precision, gradient checkpointing, fault tolerance (hardware fails constantly at scale), and careful handling of loss spikes.

### Mid-Training and Annealing

Near the end of pretraining, labs often **anneal** the learning rate on high-quality data (math, code, curated text) and extend the context length. The boundary between "pretraining" and "post-training" has blurred.

## Practice

### 🧪 Lab 1: Mini Scaling Law

Using your Mini-GPT from Module 4, train five model sizes (e.g., 0.5M, 1M, 2M, 4M, 8M parameters) on the same data for a fixed number of tokens. Plot the final validation loss against parameters on a log-log scale and fit a power law. Report the exponent.

### 🧪 Lab 2: Chinchilla Calculator

Write a function `optimal(C)` that returns $N_\text{opt}$ and $D_\text{opt}$ using $C = 6ND$ and $D = 20N$. Compute the results for $C = 10^{21}, 10^{23}, 10^{25}$ FLOPs.

### 🧪 Lab 3: Base vs. Chat

Compare a base model and its instruct version (e.g., `Qwen2.5-0.5B` vs. `Qwen2.5-0.5B-Instruct`) on five prompts. Document how each responds.

### ✍️ Exercises

1. A lab has $10^{24}$ FLOPs. What is the Chinchilla-optimal model size and token count?
2. At 40% hardware utilization on GPUs delivering $10^{15}$ BF16 FLOP/s each, how many GPU-days does that budget take?
3. Why would a lab deliberately train a model "past" Chinchilla-optimal?

## Key Takeaways

- Loss scales predictably with parameters, data, and compute.
- Chinchilla: ~20 tokens/parameter for compute-optimal training; production models overtrain for cheaper inference.
- Pretraining produces a base model, not an assistant.

## References

- Kaplan, J. et al. (2020). *Scaling Laws for Neural Language Models*. arXiv:2001.08361.
- Hoffmann, J. et al. (2022). *Training Compute-Optimal Large Language Models*. arXiv:2203.15556.
- Schaeffer, Miranda & Koyejo (2023). *Are Emergent Abilities of Large Language Models a Mirage?* arXiv:2304.15004.
- Meta (2024). *The Llama 3 Herd of Models*. arXiv:2407.21783.
