# Module 17 — Solutions

## 01 · Scenario Choices

1. **RAG** over the regulation documents with citations (facts that change; citations are needed).
2. **Prompting + few-shot with the schema** first; **fine-tune** a small model if the volume or latency demands it and the prompts get too long. RAG over the schema docs for large schemas.
3. **Fine-tune/distill a small model** and quantize it for on-device use (offline, low latency).
4. **Fine-tuning** on licensed or public-domain texts by the author (style is hard to prompt consistently); check the copyright implications.
5. **RAG with citations** to the guidelines + strict guardrails + human oversight. Fine-tuning alone cannot guarantee faithfulness to the current guidelines.

## 03 · LoRA Parameter Count

For a 32-layer model with $d = 4096$, LoRA $r = 16$ on q, k, v, o (each 4096×4096): per matrix $16\times(4096+4096) = 131{,}072$; per layer ×4 = 524,288; ×32 layers = **16.8M trainable parameters** (~0.2% of 8B).

## 06 · Distillation Loss (Reference)

```python
import torch.nn.functional as F
def distill_loss(student_logits, teacher_logits, labels, T=2.0, lam=0.5):
    hard = F.cross_entropy(student_logits, labels)
    soft = F.kl_div(F.log_softmax(student_logits / T, -1), F.softmax(teacher_logits / T, -1),
                    reduction="batchmean") * T * T
    return (1 - lam) * hard + lam * soft
```
