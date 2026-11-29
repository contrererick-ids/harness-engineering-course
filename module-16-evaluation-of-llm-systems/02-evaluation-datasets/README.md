# Evaluation Datasets

## Learning Objectives

- Build eval datasets from real data, expert input, and synthetic generation.
- Ensure coverage, difficulty balance, and freedom from leakage.
- Version and maintain datasets over time.

## Theory

### Sources

| Source | Pros | Cons |
|---|---|---|
| Production logs / traces | Realistic distribution | Privacy (needs anonymization and consent); may lack edge cases |
| Expert-written | High quality, targeted | Expensive, limited volume |
| Synthetic (LLM-generated) | Scalable, covers edge cases | Can be unrealistic, easy, or biased toward the generator model |
| Public benchmarks | Free, comparable | Contamination; may not match your task |

**Synthetic generation done well:** define **dimensions** (e.g., user persona × task type × difficulty × language) and generate combinations; then *review* and *edit* the results manually. Generate inputs with an LLM, but ground-truth labels should be verified.

### Dataset Schema (JSONL)

```json
{"id": "rag-031", "input": "Why does attention divide by sqrt(d_k)?", "expected": "To keep the dot-product variance ~1 so softmax doesn't saturate...", "relevant_sources": ["module-04/04-attention-mechanism"], "category": "conceptual", "difficulty": "medium", "provenance": "hand-written", "created": "2026-11-29"}
```

### Quality Principles

- **Coverage:** every important category, plus edge and adversarial cases.
- **Balance:** don't let easy cases dominate the scores; report results per category.
- **Unambiguous expectations:** a reference answer or rubric that a human would agree with.
- **No leakage:** never use eval cases as few-shot examples or as tuning data.
- **Splits:** a dev set for iteration, a held-out test set for final decisions.
- **Size:** start with 30–100 and grow. For statistical confidence, remember that with $n$ = 100, a 95% CI on an accuracy near 80% is about ±8 points.
- **Versioning:** keep the datasets in Git (or a dataset tool) with a changelog; never silently edit the cases.

## Practice

### 🧪 Lab 1: Dimension-Based Synthetic Generation

Define 3–4 dimensions for your system, generate 60 inputs with an LLM across the combinations, review them all, keep the best 40, and add 40 hand-written or trace-derived cases.

### 🧪 Lab 2: Sample Size

Simulate a system with 80% true accuracy. For $n$ ∈ {20, 50, 100, 500}, compute the 95% CI width with bootstrap. Plot it and decide the minimum $n$ needed to detect a 5-point improvement.

## Key Takeaways

- Mix real, expert, and reviewed synthetic data; cover the categories deliberately.
- Keep dev/test splits, prevent leakage, and version everything.
- Size the dataset for the differences you need to detect.

## References

- Anthropic docs: *Develop test cases*.
- Shankar, S. et al. (2024). *Who Validates the Validators?* arXiv:2404.12272.
