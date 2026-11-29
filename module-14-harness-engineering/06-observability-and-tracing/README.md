# Observability and Tracing

## Learning Objectives

- Instrument LLM applications and agents with traces, metrics, and logs.
- Use OpenTelemetry GenAI conventions and LLM observability platforms.
- Debug agent behavior from traces and build dashboards.

## Theory

### Why Observability?

Agents are non-deterministic and multi-step. When something goes wrong, you need to see **exactly** what the model saw, what it decided, which tools ran, with what arguments and results, how long each step took, and what it cost.

### Traces and Spans

```
trace: task "fix failing test" (total 94 s, 41k tokens, $0.12)
├── span: llm.call #1 (2.1 s, in 3.2k / out 180)
├── span: tool.grep "def parse_date" (0.05 s)
├── span: tool.read_file src/dates.py (0.01 s)
├── span: llm.call #2 (3.4 s, in 5.9k / out 420)
├── span: tool.edit_file src/dates.py (permission: allowed)
├── span: tool.run_command "pytest -q" (12.3 s, exit=1)
└── …
```

**OpenTelemetry** has **GenAI semantic conventions** (attributes such as `gen_ai.request.model`, `gen_ai.usage.input_tokens`, `gen_ai.usage.output_tokens`) for standard instrumentation. Many tools auto-instrument SDKs (OpenLLMetry, OpenInference).

### What to Record

| Category | Fields |
|---|---|
| LLM calls | Model, parameters, prompt (or a hash, for privacy), output, stop reason, tokens (in/out/cached/reasoning), latency, TTFT, cost, errors |
| Tool calls | Name, arguments, result size and preview, duration, exit code, permission decision |
| Session | Task, user/tenant, harness version, prompt version, outcome (success/failure), user feedback |
| Guardrails | Triggers, decisions |

**Privacy:** traces can contain sensitive data. Redact secrets and PII, control access, and set retention periods.

### Platforms

Open source / self-hostable: **Langfuse**, **Arize Phoenix**, OpenLLMetry → any OTel backend (Jaeger, Grafana Tempo). Managed: LangSmith, Braintrust, Weights & Biases Weave, Helicone, Datadog LLM Observability. Provider consoles also show usage and logs.

### Metrics and Dashboards

Success rate per task type, steps per task, tokens and cost per task, p50/p95 latency, tool error rates, guardrail trigger rates, and user ratings. **Alert** on regressions.

### From Traces to Improvements

Traces feed evaluation (Module 16): sample failing traces → categorize failures → fix the harness (tools, prompts, context) → add the cases to the eval set → verify.

## Practice

### 🧪 Lab 1: Instrument `minicode`

Add tracing with Langfuse (self-host with Docker or use the free cloud tier) or Phoenix (`pip install arize-phoenix`, runs locally). Each LLM and tool call becomes a span with token, cost, and latency attributes.

### 🧪 Lab 2: Failure Analysis from Traces

Run the 10 tasks and open the traces for every failure. Write a failure taxonomy with counts, and implement fixes for the top two categories. Show the before/after metrics.

## Key Takeaways

- Trace every LLM and tool call with tokens, latency, cost, and decisions.
- Use OpenTelemetry GenAI conventions and an LLM observability platform.
- Turn traces into failure taxonomies, fixes, and eval cases.

## References

- OpenTelemetry: *Semantic conventions for generative AI systems*.
- [Langfuse docs](https://langfuse.com/docs); [Arize Phoenix docs](https://docs.arize.com/phoenix).
- Shankar, S. et al. (2024). *Who Validates the Validators?* (on error analysis and evaluation workflows).
