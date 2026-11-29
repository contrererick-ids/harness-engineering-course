# Streaming

## Learning Objectives

- Explain server-sent events (SSE) and why streaming improves UX.
- Stream responses in Python and TypeScript.
- Handle partial output, cancellation, and usage accounting in streams.

## Theory

### Why Stream?

Without streaming, the user waits for the entire response. With streaming, the first tokens appear after the **time to first token (TTFT)**, usually under a second or two. Perceived latency drops dramatically. Streaming also avoids HTTP timeouts on very long outputs.

### Server-Sent Events

The server keeps the HTTP connection open and sends events:

```
data: {"choices":[{"delta":{"content":"Hel"}}]}
data: {"choices":[{"delta":{"content":"lo"}}]}
data: [DONE]
```

Anthropic's stream uses typed events (`message_start`, `content_block_delta`, `message_stop`, …); Gemini uses `streamGenerateContent`. SDKs abstract these differences.

### Python (OpenAI-Compatible)

```python
from openai import OpenAI
client = OpenAI(base_url="http://localhost:11434/v1", api_key="ollama")
stream = client.chat.completions.create(
    model="qwen2.5:7b", stream=True,
    messages=[{"role": "user", "content": "Write a haiku about gradients."}],
)
for chunk in stream:
    delta = chunk.choices[0].delta.content if chunk.choices else None
    if delta:
        print(delta, end="", flush=True)
```

### 💰 Python (Anthropic SDK)

```python
import anthropic
client = anthropic.Anthropic()
with client.messages.stream(
    model="claude-opus-5-5", max_tokens=64000,
    messages=[{"role": "user", "content": "Explain RoPE with an analogy."}],
) as stream:
    for text in stream.text_stream:
        print(text, end="", flush=True)
    final = stream.get_final_message()
print("\n", final.usage)
```

### TypeScript (OpenAI-Compatible, Node 18+)

```ts
import OpenAI from "openai";
const client = new OpenAI({ baseURL: "https://api.groq.com/openai/v1", apiKey: process.env.GROQ_API_KEY });
const stream = await client.chat.completions.create({
  model: process.env.GROQ_MODEL!, stream: true,
  messages: [{ role: "user", content: "List 5 uses of embeddings." }],
});
for await (const chunk of stream) process.stdout.write(chunk.choices[0]?.delta?.content ?? "");
```

### Practical Concerns

- **Usage stats** often arrive in the final event (OpenAI-style APIs need `stream_options={"include_usage": True}`).
- **Cancellation:** close the stream when the user stops generation, which saves tokens.
- **Partial structured output:** don't parse JSON until the stream completes, or use incremental parsers.
- **Web UIs:** forward the stream from your backend to the browser over SSE or WebSockets (Module 21).

## Practice

### 🧪 Lab 1: Measure TTFT

Measure TTFT and total time for 10 requests, streaming vs. non-streaming, on two providers. Plot the results.

### 🧪 Lab 2: Streaming Web Demo

Build a minimal FastAPI endpoint that streams tokens to a browser page via SSE (`StreamingResponse` with `text/event-stream`). Add a Stop button that aborts the request.

## Key Takeaways

- Streaming cuts perceived latency and avoids timeouts on long outputs.
- SDKs hide SSE details; collect usage from the final events.
- Support cancellation and avoid parsing partial JSON.

## References

- MDN: *Using server-sent events*.
- Provider streaming docs (Anthropic, OpenAI, Gemini).
