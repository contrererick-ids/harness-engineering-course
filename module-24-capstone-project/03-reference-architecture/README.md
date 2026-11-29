# Reference Architecture

You are free to design your own; this is a sensible starting point.

```
                         ┌───────────────────────── DevMentor ─────────────────────────┐
  Web UI (streaming,     │  API (FastAPI)                                               │
  citations, quizzes) ──►│   ├─ /ask  /tutor  /quiz  /review  /plan  /feedback  (SSE)   │
  Claude Desktop/Code ──►│   └─ MCP server (tools + resources + prompts)                │
                         │                                                              │
                         │  Orchestrator                                                │
                         │   ├─ Router: intent → {qa, tutor, quiz, code_mentor, plan}   │
                         │   ├─ Tutor policy (system prompt + assignment detector)      │
                         │   ├─ Code-mentor agent (sandboxed tools, sub-agent explore)  │
                         │   └─ Planner (progress + calendar tool w/ confirmation)      │
                         │                                                              │
                         │  Context & memory: profile, progress DB (SQLite),            │
                         │   episodic summaries, compaction                             │
                         │  Retrieval: chunker → embeddings (local) → vector DB + BM25  │
                         │   → RRF → reranker                                           │
                         │  Model gateway: providers (free cloud / Ollama), routing,    │
                         │   retries, fallbacks, caching, budgets, usage logging        │
                         │  Guardrails: input / tool / tool-result / output             │
                         │  Sandbox: Docker runner for tests (no network)               │
                         │  Observability: OpenTelemetry → Langfuse / Phoenix           │
                         └──────────────────────────────────────────────────────────────┘
  Offline jobs: ingestion, weekly digest (cron), nightly full evals
```

## Suggested Stack (All Free)

| Layer | Choice |
|---|---|
| Language | Python 3.12 (backend), TypeScript or HTML/JS (frontend) |
| Models | Free cloud tier (e.g., Gemini) + Ollama (a 7–8B instruct model, a coder model, an embedding model) |
| Retrieval | `sentence-transformers` or Ollama embeddings, Chroma/LanceDB/Qdrant, `rank_bm25`, a cross-encoder reranker |
| Storage | SQLite (progress, memory, feedback) |
| Agent | Your own harness from Modules 13–14 (or a framework, if you justify it) |
| Evals | promptfoo or Inspect + custom Python |
| Observability | Langfuse (self-hosted) or Arize Phoenix |
| Media | Whisper (faster-whisper), Piper/Kokoro TTS, a VLM via a free API or Ollama |
| Deployment | Docker; Hugging Face Spaces / Render / Fly.io / Cloud Run |

## Key Design Questions to Answer in Your ADRs

1. How does the router decide the intent, and how is it evaluated?
2. How does the tutor detect assignment-solution requests without being annoying?
3. Which memories are written automatically vs. by explicit user action?
4. What exactly can the code-mentor agent do, and what requires confirmation?
5. How do you prevent an injected instruction in a paper or a repository file from triggering a tool call?
6. What runs locally vs. in the cloud in each mode, and why?
