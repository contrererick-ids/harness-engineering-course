# Knowledge Distillation

## Learning Objectives

- Explain classical (logit) distillation and sequence-level distillation.
- Distill a large model's capability into a small model for a task.
- Understand distillation in modern LLM development (reasoning distillation).

## Theory

### Classical Distillation (Hinton et al., 2015)

Train the student to match the teacher's **soft** output distribution at temperature $T$:

$$\mathcal L = (1-\lambda)\,\mathcal L_{CE}(y, p_s) + \lambda\,T^2\,D_{KL}\left(\mathrm{softmax}(z_t/T)\,\|\,\mathrm{softmax}(z_s/T)\right)$$

Soft labels carry "dark knowledge": the relative probabilities of wrong answers reveal similarity structure. This requires access to the teacher's logits (open models, or APIs exposing logprobs).

### Sequence-Level Distillation

Generate outputs with the teacher and fine-tune the student on them with SFT (Kim & Rush, 2016). It works with closed teachers (respecting their terms of service). This is how many small instruction and reasoning models are produced. DeepSeek-R1, for example, distilled its reasoning traces into small Qwen and Llama models that strongly outperformed their originals on math benchmarks.

### On-Policy Distillation

The student generates; the teacher scores or corrects the student's own outputs (e.g., per-token KL to the teacher on student samples). It reduces the train/test mismatch of pure imitation (Agarwal et al., 2023, *GKD*).

### When to Distill

High-volume narrow tasks where a large model is accurate but too slow or expensive; on-device or private deployment.

## Practice

### 🧪 Lab 1: Logit Distillation (Classification)

Distill a fine-tuned `bert-base` sentiment classifier (the teacher) into a 2-layer tiny BERT or a BiLSTM (the student) on SST-2. Compare the student trained on hard labels only with the distilled student. Sweep $T \in \{1, 2, 4\}$.

### 🧪 Lab 2: Sequence-Level Distillation

Use a large model (free API or large local model) to generate 1,000 high-quality outputs for your assignment task. Fine-tune a 0.5B student on them and compare it with a student trained only on human data.

## Key Takeaways

- Distillation transfers capability from big teachers to small students.
- Logit distillation needs the teacher's probabilities; sequence-level distillation needs only its outputs.
- Respect the model providers' terms when distilling from their outputs.

## References

- Hinton, Vinyals & Dean (2015). *Distilling the Knowledge in a Neural Network*. arXiv:1503.02531.
- Kim & Rush (2016). *Sequence-Level Knowledge Distillation*. arXiv:1606.07947.
- Agarwal, R. et al. (2023). *On-Policy Distillation of Language Models* (GKD). arXiv:2306.13649.
- DeepSeek-AI (2025). *DeepSeek-R1* (distillation section).
