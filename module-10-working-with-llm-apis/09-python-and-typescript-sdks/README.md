# Python and TypeScript SDKs

## Learning Objectives

- Use official SDKs idiomatically (sync/async clients, typed responses, helpers).
- Structure an LLM integration layer in an application.
- Test LLM code with mocks and recorded fixtures.

## Theory

### Official SDKs

| Provider | Python | TypeScript |
|---|---|---|
| Anthropic | `anthropic` | `@anthropic-ai/sdk` |
| OpenAI (and compatible endpoints) | `openai` | `openai` |
| Google Gemini | `google-genai` | `@google/genai` |
| Ollama | `ollama` (or the OpenAI SDK) | `ollama` (or the OpenAI SDK) |

SDK benefits: typed request/response objects, built-in retries and timeouts, streaming helpers, structured-output parsing helpers, pagination, and error classes. **Use SDK types and helpers instead of reimplementing them.**

### Typed Error Handling

Catch specific exceptions first (e.g., rate limit, not found, API status, connection error) rather than one broad class, so you can distinguish retryable from fatal failures.

### Async for Throughput

```python
import asyncio
from openai import AsyncOpenAI
client = AsyncOpenAI(base_url="http://localhost:11434/v1", api_key="ollama")
sem = asyncio.Semaphore(4)

async def summarize(text: str) -> str:
    async with sem:
        r = await client.chat.completions.create(model="qwen2.5:7b",
                messages=[{"role": "user", "content": f"Summarize in one sentence:\n{text}"}])
        return r.choices[0].message.content

async def main(docs):
    return await asyncio.gather(*(summarize(d) for d in docs))
```

### Architecture: An LLM Gateway Layer

```
app code ──► llm/ (your module)
              ├── client.py      ← provider adapters, retries, timeouts
              ├── prompts/       ← versioned templates
              ├── schemas.py     ← Pydantic/Zod output models
              ├── usage.py       ← token/cost logging
              └── tests/         ← mocked + recorded tests
```

Keep provider-specific code at the edges so you can swap models (or use a library like LiteLLM, or the Vercel AI SDK in TypeScript).

### Testing LLM Code

1. **Unit tests with mocks:** mock the SDK client and test your parsing and logic deterministically.
2. **Recorded fixtures:** record real responses once (VCR.py / Polly.js) and replay them in CI.
3. **Eval tests:** run real models on a small eval set nightly or before releases (Module 16).

## Practice

### 🧪 Lab 1: Same App, Two Languages

Implement the same "summarize a URL" CLI in Python (async) and TypeScript (Node), with streaming output, structured metadata (title, 3 key points, reading time) validated with Pydantic/Zod, and retries.

### 🧪 Lab 2: Mocked Tests

Write pytest (or Vitest) tests for your module assignment's `extract()` helper, covering: valid JSON, invalid-then-repaired JSON, persistent failure, and a 429 followed by success.

## Key Takeaways

- Use official SDKs: typed objects, retries, streaming, and parsing helpers.
- Isolate LLM access behind your own gateway module.
- Test deterministically with mocks; evaluate quality with evals.

## References

- SDK repositories: `anthropics/anthropic-sdk-python`, `anthropics/anthropic-sdk-typescript`, `openai/openai-python`, `openai/openai-node`, `googleapis/python-genai`.
- [Vercel AI SDK](https://sdk.vercel.ai/) and [LiteLLM](https://docs.litellm.ai/).
