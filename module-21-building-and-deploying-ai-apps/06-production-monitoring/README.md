# Production Monitoring

## Learning Objectives

- Monitor quality, safety, cost, and performance in production.
- Collect and use user feedback and implicit signals.
- Run online evaluations and A/B tests, and close the loop into offline evals.

## Theory

### What to Monitor

| Category | Signals |
|---|---|
| Quality | Thumbs up/down, regenerate rate, copy rate, follow-up "that's wrong" messages, LLM-judge scores on samples |
| Safety | Guardrail triggers, flagged outputs, abuse reports, injection attempts |
| Performance | TTFT, total latency p50/p95/p99, error rates, timeouts |
| Cost | Tokens and $ per request/user/feature; cache hit rates |
| Drift | Changing query topics (embedding clusters), new failure types |

### Online Evaluation

- **Sampled LLM-judge evaluation** of production traces (faithfulness, policy).
- **A/B tests** for prompt/model changes with guardrail metrics (for example: ship only if the feedback doesn't drop, cost falls by 20%, and there is no safety regression).
- **Canary releases:** a small percentage of traffic first.

### The Flywheel

```
production traces ─► sample & review ─► failure taxonomy ─► new eval cases ─► fixes ─► offline evals ─► deploy ─► …
```

## Practice

### 🧪 Lab: Monitoring Dashboard

For your deployed app, build a dashboard (Langfuse/Phoenix, or Grafana/Streamlit on your logs) showing the daily requests, p95 latency, cost, feedback ratio, and guardrail triggers. Set an alert (email/Discord) for cost or error spikes. Run a weekly job that samples 20 production questions, judges them, and appends the failures to your eval set.

## Key Takeaways

- Monitor quality, safety, performance, cost, and drift together.
- Use feedback and sampled judging online; turn failures into offline eval cases.

## References

- Langfuse and Arize Phoenix docs (online evaluation, dashboards).
- Kohavi, Tang & Xu, *Trustworthy Online Controlled Experiments* (A/B testing).
