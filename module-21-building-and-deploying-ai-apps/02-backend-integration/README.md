# Backend Integration

## Learning Objectives

- Build a FastAPI backend with streaming LLM responses.
- Add authentication, rate limiting, validation, and background jobs.
- Persist conversations and feedback.

## Practice

### 🧪 Lab: FastAPI Streaming Backend

```python
# app/main.py
import json, time
from fastapi import FastAPI, Request, HTTPException
from fastapi.responses import StreamingResponse
from pydantic import BaseModel, Field
from openai import AsyncOpenAI
import os

app = FastAPI()
llm = AsyncOpenAI(base_url=os.environ["LLM_BASE_URL"], api_key=os.environ.get("LLM_API_KEY", "x"))
MODEL = os.environ["LLM_MODEL"]

class AskIn(BaseModel):
    question: str = Field(min_length=3, max_length=2000)

BUCKET: dict[str, list[float]] = {}
def rate_limit(ip: str, limit=20, window=60):
    now = time.time(); hits = [t for t in BUCKET.get(ip, []) if now - t < window]
    if len(hits) >= limit: raise HTTPException(429, "Too many requests")
    BUCKET[ip] = hits + [now]

@app.post("/ask")
async def ask(body: AskIn, request: Request):
    rate_limit(request.client.host)
    chunks = retrieve(body.question)                       # from your Module 12 code
    messages = build_grounded_prompt(body.question, chunks)
    async def events():
        yield f"data: {json.dumps({'type': 'citations', 'items': [c['id'] for c in chunks]})}\n\n"
        stream = await llm.chat.completions.create(model=MODEL, messages=messages, stream=True)
        async for part in stream:
            delta = part.choices[0].delta.content if part.choices else None
            if delta:
                yield f"data: {json.dumps({'type': 'token', 'text': delta})}\n\n"
        yield f"data: {json.dumps({'type': 'done'})}\n\n"
    return StreamingResponse(events(), media_type="text/event-stream")

@app.get("/health")
def health(): return {"ok": True}
```

Extend it with:

1. A `/feedback` endpoint storing `{answer_id, rating, comment}` in SQLite/Postgres.
2. A persistent rate limiter (Redis) instead of in-memory state.
3. API-key or OAuth authentication for non-public deployments.
4. A background job endpoint for slow tasks (e.g., re-indexing) with status polling.
5. Tests with `httpx.AsyncClient` and a mocked LLM.

## Key Takeaways

- Stream with SSE; validate inputs; rate-limit; persist feedback.
- Keep the LLM calls behind your own backend, never in the browser.

## References

- FastAPI docs: *StreamingResponse*, *Background tasks*, *Security*.
- MDN: *Server-sent events*.
