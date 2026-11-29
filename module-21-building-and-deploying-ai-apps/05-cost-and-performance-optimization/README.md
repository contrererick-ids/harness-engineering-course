# Cost and Performance Optimization

## Learning Objectives

- Measure and optimize latency (TTFT, total time) and cost per request.
- Implement model routing/cascades, semantic caching, and batching.
- Make data-driven trade-offs with evals.

## Theory

### Latency Levers

| Lever | Effect |
|---|---|
| Streaming | Lower perceived latency |
| Smaller/faster models for simple steps | Lower TTFT and total time |
| Prompt caching | Lower TTFT on long prefixes |
| Shorter prompts and outputs | Faster prefill and decode |
| Parallel calls (retrieval + classification concurrently) | Shorter critical path |
| Lower reasoning effort where acceptable | Fewer thinking tokens |
| Regional endpoints / provider choice | Network latency |

### Cost Levers (Recap of Module 10.06, at App Level)

- **Routing / cascades:** try a cheap model, and escalate if a confidence check fails (FrugalGPT; Chen et al., 2023). Or classify the difficulty up front.
- **Response caching:** exact-match cache; **semantic cache** (embedding similarity above a threshold returns a stored answer; tune it carefully to avoid wrong hits).
- **Batching** offline work.
- **Budgets** per user or tenant; alerts.

### Example: Simple Cascade

```python
def answer(q):
    draft = call(model="small", prompt=grounded(q), want_confidence=True)
    if draft.confidence >= 0.8 and draft.has_citations:
        return draft
    return call(model="large", prompt=grounded(q))
```

Validate on your eval set: the cascade should keep quality within tolerance while cutting cost.

## Practice

### 🧪 Lab: Optimize "Ask the Course"

Measure the baseline p50/p95 latency and the cost per 1,000 questions (using provider prices, even if you use free tiers). Implement routing + exact and semantic caching + prompt caching. Report the new metrics and the eval scores.

## Key Takeaways

- Stream, route, cache, and trim: then verify the quality with evals.
- Track the cost and latency per request as first-class product metrics.

## References

- Chen, L., Zaharia, M. & Zou, J. (2023). *FrugalGPT*. arXiv:2305.05176.
- Ong, I. et al. (2024). *RouteLLM*. arXiv:2406.18665.
- GPTCache / semantic caching docs.
