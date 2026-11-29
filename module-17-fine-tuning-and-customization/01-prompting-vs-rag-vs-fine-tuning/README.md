# Prompting vs. RAG vs. Fine-Tuning

## Learning Objectives

- Apply a decision framework for choosing an adaptation technique.
- Explain what fine-tuning can and cannot teach a model.

## Theory

### Decision Table

| Goal | Best approach |
|---|---|
| Add or update **facts/knowledge**; need citations | **RAG** |
| Specific **format, style, tone, persona** | Prompting first; **fine-tuning** if prompts are long, brittle, or expensive |
| **Narrow task at high volume** with low latency/cost | **Fine-tune a small model** (or distill) |
| New **behavior/skill** hard to describe (domain-specific reasoning patterns) | Fine-tuning (SFT, then preferences/RL) |
| Data **privacy / offline** | Fine-tuned local open model |
| Rapidly changing requirements | Prompting (fastest iteration) |

### The Escalation Ladder

```
1. Prompt engineering (+ few-shot) ──► 2. RAG / tools ──► 3. Fine-tuning ──► 4. Continued pretraining
     minutes, cheap                       days                weeks              expensive
```

Climb only when the evals show that the lower rung is insufficient.

### What Fine-Tuning Does Well / Poorly

- ✅ Format consistency, style, domain-specific jargon use, shorter prompts, cheaper inference with small models.
- ⚠️ New factual knowledge: possible but inefficient and hallucination-prone (Module 5.03); RAG is usually better.
- ❌ Fixing a broken retrieval pipeline or a bad task definition.

### Hosted vs. Open Fine-Tuning

Some providers offer hosted fine-tuning APIs for some of their models (💰). Open-weight fine-tuning gives you full control and can be done for free on Colab/Kaggle for small models.

## Practice

### ✍️ Exercise

For each scenario, choose the approach and justify it: (1) a chatbot that answers questions about your university's regulations; (2) a model that writes SQL for your company's schema in a fixed style; (3) a mobile app that classifies receipts offline; (4) an assistant that writes like your favorite author; (5) a medical triage assistant that must cite guidelines.

## Key Takeaways

- RAG for knowledge, prompting for fast iteration, fine-tuning for behavior/format/efficiency.
- Escalate only when evals justify it.

## References

- Ovadia, O. et al. (2023). *Fine-Tuning or Retrieval? Comparing Knowledge Injection in LLMs*. arXiv:2312.05934.
- OpenAI / Anthropic / Google docs on when to fine-tune.
