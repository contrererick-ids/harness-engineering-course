# Context Window Management

## Learning Objectives

- Identify everything that consumes the context window.
- Count tokens and budget the window across components.
- Order and structure context for the best results.

## Theory

### What Fills the Window

```
┌──────────────────────── Context window ────────────────────────┐
│ System prompt (identity, rules, tool definitions)              │
│ Long-term memories / user profile                              │
│ Retrieved documents (RAG)                                      │
│ Conversation history (user + assistant turns)                  │
│ Tool calls and tool results                                    │
│ Current user message                                           │
│ ── reserved for output (+ thinking tokens) ──                  │
└────────────────────────────────────────────────────────────────┘
```

Context is a **finite, shared resource**. Every irrelevant token costs money and latency and dilutes the model's attention.

### Principles (the "Right Context" Mindset)

1. **Smallest set of high-signal tokens** that maximizes the chance of the desired outcome.
2. **Relevance over volume:** more context is not always better (context rot, distraction by irrelevant passages; Shi et al., 2023).
3. **Stable first, volatile last:** put cacheable, unchanging content (system prompt, tools, documents) at the beginning to enable prompt caching, and dynamic content at the end.
4. **Structure with tags/headings** so the model can locate information.
5. **Reserve output space:** `max_tokens` + thinking budget must fit.

### Token Counting

```python
import tiktoken                     # approximate for non-OpenAI models
enc = tiktoken.get_encoding("o200k_base")
n = len(enc.encode(text))
```

For exact counts, use the provider's token-counting endpoint or the model's own tokenizer (Hugging Face `AutoTokenizer`). Different models tokenize differently; budget with a safety margin of about 10%.

### Budget Example (128k Window)

| Component | Budget |
|---|---|
| System prompt + tools | 4k |
| Memories | 1k |
| Retrieved documents | 40k |
| History | 60k |
| Current message | 4k |
| Output + thinking | 16k |
| Safety margin | 3k |

### Overflow Strategies

- **Truncate** the oldest turns (simple; loses information).
- **Summarize** old turns (subtopic 06).
- **Retrieve** relevant past turns instead of keeping all of them (memory, subtopic 03).
- **Offload** large tool outputs to files and keep only references (common in agents).

## Practice

### 🧪 Lab 1: Context Inspector

Write a function that takes a list of chat messages and prints a breakdown of tokens per role and per component, as a bar chart. Run it on an exported long conversation (most assistants allow exporting chats).

### 🧪 Lab 2: Distraction Test

Ask 10 factual questions about a 2-page document. Then add 5, 20, and 50 pages of *irrelevant* text before the document. Plot accuracy against the amount of irrelevant context.

## Key Takeaways

- The context window holds everything the model knows about the task.
- Budget it deliberately: high signal, stable content first, output reserved.
- More context can hurt; curate it.

## References

- Anthropic (2025). *Effective context engineering for AI agents*.
- Shi, F. et al. (2023). *Large Language Models Can Be Easily Distracted by Irrelevant Context*. arXiv:2302.00093.
