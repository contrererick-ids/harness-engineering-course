# Memory Systems

## Learning Objectives

- Distinguish working, short-term, long-term, episodic, semantic, and procedural memory in LLM systems.
- Design memory write, retrieval, update, and deletion policies.
- Understand architectures like MemGPT/Letta and file-based agent memory.

## Theory

### LLMs Are Stateless

Each API call starts from scratch. "Memory" is whatever the **harness** puts back into the context.

### Memory Types

| Type | Analogy | Implementation |
|---|---|---|
| Working memory | What's on your desk | The current context window |
| Short-term | Today's conversation | Message history (truncated or summarized) |
| Long-term semantic | Facts you know | Extracted facts/profile in a DB or vector store |
| Episodic | Memories of events | Stored past conversations or summaries, retrieved by similarity |
| Procedural | Skills, habits | Instructions, learned rules, skill files (Module 9) |

### The Memory Lifecycle

1. **Write:** what is worth remembering? (stable preferences, facts, decisions, corrections)
2. **Store:** key-value store, SQL, vector DB, Markdown files.
3. **Retrieve:** by recency, relevance (embeddings), importance, or explicit lookup.
4. **Update / consolidate:** merge duplicates and resolve contradictions ("moved from Mexico City to Guadalajara").
5. **Forget:** expire stale memories, honor user deletion requests.

Generative Agents (Park et al., 2023) scored memories by **recency × importance × relevance** and periodically "reflected" to create higher-level insights.

### Architectures

- **Profile injection:** a short user profile in the system prompt (used by consumer memory features).
- **Retrieval memory:** embed past messages and facts; retrieve the top-k for each turn.
- **MemGPT / Letta:** the LLM manages its own memory through tools (`core_memory_append`, `archival_memory_search`), like an OS paging data between RAM (context) and disk.
- **File-based memory for agents:** agents write notes to files (`NOTES.md`, `CLAUDE.md`, to-do lists) and re-read them. Simple, transparent, and effective (Module 14/15).
- Libraries: Mem0, Letta, LangGraph memory stores, Zep.

### Risks

- **Privacy:** memories can contain sensitive data. Provide visibility and deletion.
- **Memory poisoning:** injected content saved as a "fact" (Module 22).
- **Stale or wrong memories** compounding errors.
- **Over-personalization:** the assistant becomes an echo chamber.

## Practice

### 🧪 Lab 1: Fact Extractor

Prompt a model to extract durable user facts from a conversation into JSON:

```json
[{"fact": "prefers Go for backend work", "category": "preference", "confidence": 0.9, "source_turn": 4}]
```

Test it on 5 conversations. Measure precision (no trivial or ephemeral facts) and recall.

### 🧪 Lab 2: Retrieval Memory

Store 200 synthetic past "memories" with embeddings (a free embedding API or `sentence-transformers`). For 20 new user messages, retrieve the top-3 memories with (a) relevance only and (b) a recency × importance × relevance score. Judge which works better.

### 🧪 Lab 3: Contradiction Handling

Implement an update step: when a new fact contradicts an old one, the model decides whether to replace, merge, or keep both. Test it on 10 crafted contradictions.

## Key Takeaways

- Memory is a harness feature: write, store, retrieve, update, forget.
- Combine a small profile with retrieval for scale.
- Give users transparency and control; guard against poisoning.

## References

- Park, J. S. et al. (2023). *Generative Agents: Interactive Simulacra of Human Behavior*. arXiv:2304.03442.
- Packer, C. et al. (2023). *MemGPT*. arXiv:2310.08560.
- Zhang, Z. et al. (2024). *A Survey on the Memory Mechanism of Large Language Model based Agents*. arXiv:2404.13501.
