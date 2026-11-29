# API Fundamentals and Authentication

## Learning Objectives

- Describe the request/response cycle of an LLM API.
- Make raw HTTP requests with `curl` and Python `requests`/`httpx`.
- Manage API keys securely across environments.

## Theory

### The Request/Response Cycle

```
Your code ──HTTPS POST──► https://api.provider.com/v1/<chat endpoint>
   headers: auth key, content-type, (version)
   body:    model, messages, max_tokens, parameters, tools…
◄── 200 OK JSON: content, stop reason, usage (input/output tokens)
◄── or 4xx/5xx JSON error
```

LLM APIs are **stateless**: you send the full conversation each time.

### Common API Shapes

| Shape | Endpoint (example) | Used by |
|---|---|---|
| OpenAI Chat Completions | `POST /v1/chat/completions` | OpenAI and the de facto standard for many providers ("OpenAI-compatible"): Groq, OpenRouter, Together, Ollama, vLLM, Gemini's compatibility layer |
| OpenAI Responses API | `POST /v1/responses` | OpenAI's newer API with built-in tools and state |
| Anthropic Messages | `POST /v1/messages` | Claude |
| Gemini `generateContent` | `POST /v1beta/models/{model}:generateContent` | Google Gemini |

### Authentication

- **API keys** in headers: `Authorization: Bearer <key>` (OpenAI-style), `x-api-key: <key>` (Anthropic), `x-goog-api-key: <key>` (Gemini).
- **Cloud IAM** (AWS Bedrock, Google Vertex AI, Azure): short-lived credentials instead of static keys.
- Keys are scoped to a project/workspace. Create separate keys per app and environment, and **rotate** them.

### Secrets Hygiene

```bash
# .env (git-ignored)
GEMINI_API_KEY=...
GROQ_API_KEY=...
```

```python
from dotenv import load_dotenv; import os
load_dotenv()
key = os.environ["GEMINI_API_KEY"]   # fail fast if missing
```

Rules:

1. Never hard-code keys or commit `.env`. Commit a `.env.example` file with empty values.
2. Never expose keys in **frontend** code: route calls through your backend (Module 21).
3. Set **spending limits** and usage alerts in provider consoles.
4. If a key leaks: revoke it immediately, then investigate.

## Practice

### 🧪 Lab 1: Raw HTTP with `curl`

Call an OpenAI-compatible endpoint (Groq free tier) and Gemini directly:

```bash
curl https://api.groq.com/openai/v1/chat/completions \
  -H "Authorization: Bearer $GROQ_API_KEY" -H "Content-Type: application/json" \
  -d '{"model": "<GROQ_MODEL_ID>", "messages": [{"role": "user", "content": "Explain HTTP in one sentence."}]}'
```

Inspect the full JSON response and identify: content, finish/stop reason, and token usage.

### 🧪 Lab 2: Raw HTTP in Python

Reproduce Lab 1 with `httpx`, including a timeout and error handling for non-200 responses. Print the latency and tokens per second.

### ✍️ Exercise

Explain why calling an LLM API directly from a browser-based JavaScript app with your API key is a security problem, and describe the correct architecture.

## Key Takeaways

- LLM APIs are stateless HTTPS JSON endpoints; you resend the context every time.
- The OpenAI-compatible shape is a common denominator across many providers.
- Keys belong in environment variables on servers, never in code, commits, or browsers.

## References

- OWASP *Secrets Management Cheat Sheet*.
- Provider API references (authentication sections).
