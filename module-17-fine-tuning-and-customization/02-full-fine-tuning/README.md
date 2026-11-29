# Full Fine-Tuning

## Learning Objectives

- Explain full fine-tuning and its compute and memory requirements.
- Understand catastrophic forgetting and mitigation strategies.
- Run a small full fine-tune.

## Theory

### What It Is

Update **all** parameters on task data with the same training loop as pretraining (usually SFT loss with response-only masking). Typical hyperparameters: a learning rate of 1e-5 to 5e-5 (much smaller than pretraining), 1–3 epochs, warmup + cosine decay, AdamW.

### Memory Cost

With AdamW in mixed precision, training needs about **16 bytes/parameter** (Module 3.04) plus activations: a 7B model needs ~112 GB+ (multiple GPUs, ZeRO/FSDP). Full fine-tuning on a laptop is realistic only for models under ~0.5B parameters.

### Catastrophic Forgetting

Training on a narrow task can degrade general abilities. Mitigations:

- Lower learning rates and fewer epochs.
- **Mix general data** into the training set ("replay").
- Parameter-efficient methods (LoRA forgets less; Biderman et al., 2024: *LoRA Learns Less and Forgets Less*).
- Evaluate general capabilities before and after.

### Overfitting Signals

Validation loss rising while training loss falls; memorized outputs; degraded diversity. Use early stopping and held-out evals.

## Practice

### 🧪 Lab: Full Fine-Tune a Tiny Model

Fully fine-tune `HuggingFaceTB/SmolLM2-135M-Instruct` (or a similar tiny model) on 2k examples of a narrow format task on Colab. Track the training/validation loss. Measure the task accuracy, plus 10 general prompts before and after, to observe forgetting.

## Key Takeaways

- Full fine-tuning updates every weight: powerful but memory-hungry.
- Watch for forgetting and overfitting; mix in general data and evaluate broadly.

## References

- Biderman, D. et al. (2024). *LoRA Learns Less and Forgets Less*. arXiv:2405.09673.
- Luo, Y. et al. (2023). *An Empirical Study of Catastrophic Forgetting in LLMs During Continual Fine-tuning*. arXiv:2308.08747.
