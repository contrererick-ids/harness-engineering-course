# Prompt Caching

## Learning Objectives

- Explain how prompt (prefix) caching works.
- Structure prompts to maximize cache hits.
- Verify caching through usage fields.

## Theory

### How It Works

When consecutive requests share an identical **prefix** (system prompt, tool definitions, long documents, early conversation turns), the provider reuses the computed KV cache (Module 5.06) instead of recomputing it. You pay a reduced price for cached input tokens, and latency drops.

Provider approaches (verify the current details):

| Provider | Mechanism |
|---|---|
| Anthropic | Cache breakpoints (`cache_control`) on content blocks, or automatic caching; cache writes may cost extra; cache reads are heavily discounted; TTL of minutes (longer TTL available) |
| OpenAI | Automatic caching for prompts above a minimum length |
| Google Gemini | Implicit caching on recent models + explicit cached-content objects with a TTL |
| Local (llama.cpp, vLLM) | Prefix caching in the server |

### The Golden Rule: Stable Prefix

Caching is a **byte-exact prefix match**. Any change early in the prompt invalidates everything after it.

```
[tools] → [system prompt] → [static documents] → [conversation history] → [new user message]
 ◄──────────────── stable, cacheable ────────────────────►   ◄──── changes every turn ────►
```

Common silent cache-busters:

- Timestamps or request IDs in the system prompt.
- Non-deterministic JSON serialization (unsorted keys) of tool definitions.
- Reordering documents or tools between calls.
- Editing earlier messages in the history.

### 💰 Anthropic Example

```python
import anthropic
client = anthropic.Anthropic()
LONG_DOC = open("handbook.md").read()
response = client.messages.create(
    model="claude-opus-5-5", max_tokens=16000,
    system=[
        {"type": "text", "text": "You answer questions about the handbook."},
        {"type": "text", "text": LONG_DOC, "cache_control": {"type": "ephemeral"}},
    ],
    messages=[{"role": "user", "content": "What is the vacation policy?"}],
)
print(response.usage)   # check cache_creation_input_tokens / cache_read_input_tokens
```

Run it twice within the cache TTL: the second call should report cached reads. If the cache reads stay at zero, look for a silent invalidator.

## Practice

### 🧪 Lab 1: Observe Implicit Caching (Free)

Using the Gemini free tier, send 5 requests sharing a long (> minimum length) static prefix with different final questions. Inspect the usage metadata for cached-token counts. Then add a timestamp to the start of the prompt and observe the hits disappear.

### 🧪 Lab 2: Local Prefix Caching

With `llama.cpp` server or Ollama (Module 18), measure TTFT for a 4k-token prompt with a fixed prefix on the first and second requests.

### ✍️ Exercise

Reorder this prompt for maximum caching: `[current date] [user question] [system rules] [tool definitions] [company handbook]`.

## Key Takeaways

- Caching rewards stable prefixes: static content first, dynamic content last.
- Verify hits through usage fields; hunt down silent invalidators.
- Caching is often the single largest cost and latency win.

## References

- Anthropic *Prompt caching*; OpenAI *Prompt caching*; Gemini *Context caching* docs.
