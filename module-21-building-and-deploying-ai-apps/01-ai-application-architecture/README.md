# AI Application Architecture

## Learning Objectives

- Describe reference architectures for LLM-powered applications.
- Separate concerns: UI, API, orchestration, model gateway, retrieval, storage, observability.
- Choose between synchronous, streaming, and asynchronous processing.

## Theory

### Reference Architecture

```
┌────────┐   HTTPS/SSE   ┌──────────────┐     ┌─────────────────┐     ┌──────────────────┐
│Frontend│ ────────────► │  API backend │ ──► │ Orchestration   │ ──► │ LLM gateway      │──► providers / local
└────────┘               │ auth, limits │     │ chains / agents │     │ routing, retries,│
                         └──────┬───────┘     └───────┬─────────┘     │ caching, budgets │
                                │                     │               └──────────────────┘
                     ┌──────────▼───────┐   ┌─────────▼─────────┐
                     │ App DB (users,   │   │ Retrieval (vector │
                     │ chats, feedback) │   │ DB + BM25 + docs) │
                     └──────────────────┘   └───────────────────┘
                     Observability (traces, metrics, logs) across all layers · Job queue for async work
```

### Processing Modes

| Mode | Use | Implementation |
|---|---|---|
| Synchronous | Short calls (< 5 s) | Plain request/response |
| **Streaming** | Chat, long answers | SSE/WebSockets |
| Asynchronous jobs | Long tasks (reports, agents, batch) | A queue (Redis + Celery/RQ/BullMQ, cloud queues) + status polling or webhooks |

### Key Design Decisions

- **Stateless API + stored conversations** (DB), with the context rebuilt per request.
- **Model gateway** (your own module or LiteLLM proxy): a single place for keys, routing, fallbacks, caching, budgets, and logging.
- **Prompt and config versioning**, deployable independently of code (feature flags).
- **Multi-tenancy and authorization** enforced in retrieval and tools, never by the prompt.
- **Privacy:** data retention, PII handling, provider data policies.

## Practice

### ✍️ Exercise

Draw the architecture for your assignment, and write an ADR (Module 6.06) for three decisions: the streaming transport, the vector DB hosting, and the model routing strategy.

## Key Takeaways

- Separate UI, API, orchestration, model gateway, retrieval, and observability.
- Stream for chat; queue long jobs; enforce authorization outside the model.

## References

- Huyen, C. (2025). *AI Engineering* (O'Reilly), chapter on AI application architecture.
- a16z (2023). *Emerging Architectures for LLM Applications*.
