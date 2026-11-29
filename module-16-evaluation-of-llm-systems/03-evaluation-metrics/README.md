# Evaluation Metrics

## Learning Objectives

- Choose metrics that align with the user value of your system.
- Implement deterministic, statistical, and model-based metrics.
- Report results with uncertainty and per-segment breakdowns.

## Theory

### Metric Families

| Family | Examples | Use |
|---|---|---|
| **Deterministic checks** | Exact match, regex, JSON schema validity, length limits, contains/not-contains, unit tests pass, SQL executes | Prefer whenever possible: cheap and reliable |
| **Reference-based similarity** | BLEU, ROUGE, chrF, BERTScore, embedding cosine | Translation/summarization trends; weak proxies for quality |
| **Task metrics** | Accuracy, F1, Recall@k, MRR, pass@k | Classification, retrieval, code |
| **Model-based** | LLM-judge scores/rubrics, pairwise preferences, faithfulness | Open-ended quality |
| **Human** | Expert ratings, user feedback, A/B outcomes | Ground truth for calibration |
| **Operational** | Latency (p50/p95), TTFT, cost per task, tokens, error rate | Always track them alongside quality |
| **Safety** | Refusal correctness, injection resistance, policy violations | Module 22 |

### pass@k for Code

$$\text{pass@}k = \mathbb E\left[1 - \frac{\binom{n-c}{k}}{\binom{n}{k}}\right]$$

with $n$ samples per problem, of which $c$ are correct (unbiased estimator; Chen et al., 2021).

### Aggregation and Reporting

- Report **per category**, not just overall.
- Include **confidence intervals** (bootstrap) and **paired comparisons** on the same items.
- Track the **cost/latency vs. quality** trade-off (Pareto plots).
- Define a **launch bar** in advance (e.g., ≥ 90% on critical cases, 0 safety failures, p95 latency < 4 s).

## Practice

### 🧪 Lab 1: Metric Library

Implement `exact_match`, `json_valid(schema)`, `contains_all(keywords)`, `rouge_l`, `embedding_similarity`, and `pass_at_k`. Unit-test each one.

### 🧪 Lab 2: Metric Validity

On 30 summaries, compute ROUGE-L and your own 1–5 human quality ratings. Compute the Spearman correlation. What does it tell you about ROUGE as a quality metric?

## Key Takeaways

- Use deterministic checks wherever possible; use judges for the rest.
- Report per segment, with confidence intervals and operational metrics.
- Set launch criteria before you look at the results.

## References

- Chen, M. et al. (2021). *Evaluating Large Language Models Trained on Code* (pass@k). arXiv:2107.03374.
- Zhang, T. et al. (2019). *BERTScore*. arXiv:1904.09675.
