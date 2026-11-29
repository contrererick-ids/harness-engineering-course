# Tokens and Cost Management

## Learning Objectives

- Count tokens before and after requests.
- Build cost models and dashboards for LLM usage.
- Apply cost-reduction techniques without hurting quality.

## Theory

### Measuring Usage

Every response reports usage (input tokens, output tokens, and often cached and reasoning tokens). **Log it on every call** along with the model, latency, and a feature tag.

Pre-request counting: provider token-counting endpoints (exact), or local tokenizers (approximate across providers).

### Cost Model

$$\text{cost} = \sum_\text{calls}\left(\frac{t_\text{in,uncached}}{10^6}P_\text{in} + \frac{t_\text{cache read}}{10^6}P_\text{cache} + \frac{t_\text{out}}{10^6}P_\text{out}\right)$$

Track the **cost per successful task**, not per call: retries, failures, and multi-step agents multiply calls.

### Cost-Reduction Levers (Roughly in Order)

1. **Prompt caching** for repeated prefixes (subtopic 07).
2. **Trim context:** remove unused instructions, deduplicate documents, retrieve less (Module 8).
3. **Limit output:** ask for concise formats; set `max_tokens`; avoid unnecessary reasoning.
4. **Right-size the model:** use the cheapest model that passes your eval; route easy requests to small models.
5. **Tune reasoning effort** on reasoning models.
6. **Batch APIs** for offline jobs (~50% discount).
7. **Response caching** in your app for identical requests.
8. **Local models** for high-volume, low-risk tasks.

Always validate cost changes against an **eval set**, because a cheaper pipeline that fails more costs more in the end.

## Practice

### 🧪 Lab 1: Usage Logger

Wrap your client so each call appends `{timestamp, provider, model, input_tokens, output_tokens, cached_tokens, latency_ms, cost_usd, tag}` to `usage.jsonl`. Build a pandas report by tag and model.

### 🧪 Lab 2: Optimize a Pipeline

Take your Module 7 code-review pipeline. Measure its baseline cost (using a price table for a paid model, even if you run it on free tiers). Apply three levers, and show the cost reduction and the eval score before and after.

## Key Takeaways

- Log usage on every call; optimize cost per successful task.
- Caching, trimming, right-sizing, and batching are the big levers.
- Never optimize cost without an eval.

## References

- Provider pricing and token-counting docs.
- Artificial Analysis for price/performance comparisons.
