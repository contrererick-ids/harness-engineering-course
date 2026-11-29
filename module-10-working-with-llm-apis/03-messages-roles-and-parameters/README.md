# Messages, Roles and Parameters

## Learning Objectives

- Build multi-turn conversations correctly.
- Use system prompts, stop conditions, and output limits.
- Tune sampling parameters, and know where providers restrict them.

## Theory

### Multi-Turn Conversations

```python
messages = [
    {"role": "system", "content": "You are a Socratic tutor."},      # OpenAI-style; Anthropic uses a top-level `system`
    {"role": "user", "content": "What is overfitting?"},
    {"role": "assistant", "content": "Before I answer: what happens when a model memorizes its training data?"},
    {"role": "user", "content": "It fails on new data?"},
]
```

Rules:

- **Append** each assistant reply to the history before the next user turn.
- Roles generally alternate user/assistant (some APIs merge or reject consecutive same-role messages).
- Content can be a string or a list of **content blocks** (text, image, document, tool calls/results).

### Key Parameters

| Parameter | Effect | Notes |
|---|---|---|
| `model` | Which model | Pin versions in production |
| `max_tokens` / `max_output_tokens` | Hard cap on output length | Hitting it gives a `length`/`max_tokens` stop reason and truncated output |
| `temperature`, `top_p`, `top_k` | Sampling randomness (Module 5.05) | **Some newer and reasoning models restrict or reject these.** Check the model docs |
| `stop` / `stop_sequences` | Strings that end generation | |
| `reasoning effort` / thinking settings | How much the model thinks | Names differ per provider (`reasoning_effort`, `thinking`, `effort`) |
| `seed` | Best-effort reproducibility | Not guaranteed |
| `n` | Number of completions | OpenAI-style APIs |
| `response_format` / structured output config | JSON / schema | Subtopic 05 |
| `tools`, `tool_choice` | Function calling | Module 11 |

### Stop Reasons

Always check **why** generation stopped: `stop`/`end_turn` (natural end), `length`/`max_tokens` (truncated, so raise the limit or continue), `tool_calls`/`tool_use` (the model wants to call a tool), `content_filter`/`refusal` (blocked by safety systems). Production code must handle each case.

### Multimodal Input

Images and PDFs are passed as content blocks (base64 or URL/file references). Format details vary by provider.

## Practice

### 🧪 Lab 1: Terminal Chat

Write a 40-line terminal chat app that keeps history, supports `/system <text>` to change the system prompt and `/reset`, and prints the token usage after each reply.

### 🧪 Lab 2: Parameter Sweep

For a creative prompt and a factual prompt, sweep temperature over {0, 0.5, 1.0, 1.5} (on a model that accepts it, e.g., a local Ollama model). Generate 5 outputs each and measure diversity (distinct-2) and correctness.

### 🧪 Lab 3: Handle Truncation

Set `max_tokens=50` on a long-answer request. Detect the truncation stop reason and implement automatic continuation ("continue exactly where you left off") until it finishes.

## Key Takeaways

- Conversations are lists of role-tagged messages you resend each turn.
- `max_tokens`, stop reasons, and sampling parameters must be handled deliberately.
- Parameter support varies by model, so read the docs.

## References

- Anthropic *Messages API* reference; OpenAI *Chat Completions* and *Responses* references; Gemini *generateContent* reference.
