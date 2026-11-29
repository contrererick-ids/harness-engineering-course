# Advanced RAG Patterns

## Learning Objectives

- Apply query transformation: rewriting, decomposition, HyDE, multi-query.
- Understand GraphRAG and knowledge graph–enhanced retrieval.
- Build agentic RAG, where the model decides what and when to retrieve.
- Handle multimodal and structured data sources.

## Theory

### Query Transformation

| Technique | Idea |
|---|---|
| **Query rewriting** | Turn conversational follow-ups ("and what about its memory cost?") into standalone queries |
| **Multi-query** | Generate several paraphrases, retrieve for each, fuse the results |
| **Decomposition** | Split multi-hop questions into sub-questions |
| **HyDE** | Generate a hypothetical answer and embed *it* to retrieve similar real passages (Gao et al., 2022) |
| **Step-back** | Retrieve for a more general question too |

### Routing and Metadata Filters

An LLM extracts filters from the query ("papers after 2023 about RoPE" → `year >= 2023`, topic = RoPE) or routes it to the right index (docs vs. code vs. SQL).

### GraphRAG

Build a **knowledge graph** (entities + relationships) from the corpus with an LLM, cluster it into communities, and summarize the communities. This helps with **global** questions ("What are the main themes across all documents?") that chunk retrieval answers poorly (Edge et al., 2024, Microsoft GraphRAG). It is costly to build; LightRAG and similar projects are lighter alternatives.

### Agentic RAG

Give the model retrieval **tools** (`search_docs`, `read_document`, `search_web`) and let it iterate: search, read, reflect, search again, then answer. This approach is used by deep research agents and coding agents, which often use `grep`/`glob` over files instead of vector search, and it works remarkably well for code. It is more flexible, but slower and more expensive.

Related: **Self-RAG** (the model decides when to retrieve and critiques its own output), **Corrective RAG** (evaluate retrieval quality and fall back to web search).

### Structured Data

- **Text-to-SQL:** the LLM writes SQL over a schema (provide the schema, examples, and read-only credentials).
- **Tables in documents:** extract them into structured form; consider converting them to Markdown.

### Multimodal RAG

Retrieve images, PDF page screenshots (e.g., ColPali-style visual document retrieval), or charts, and pass them to a vision-language model.

### RAG vs. Long Context vs. Fine-Tuning

| Need | Approach |
|---|---|
| Up-to-date or private facts, citations | RAG |
| A few documents, holistic reasoning | Long context (+ caching) |
| Style, format, specialized behavior | Fine-tuning (Module 17) |
| All of the above | Combine them |

## Practice

### 🧪 Lab 1: Conversational Query Rewriting

Add a rewriting step to your RAG system for multi-turn chat. Test 10 follow-up questions that depend on earlier turns.

### 🧪 Lab 2: Agentic RAG vs. Pipeline RAG

Expose your retriever as a tool (or as your MCP server from Module 11) and let an agent answer 15 multi-hop questions (e.g., "Which optimizer introduced in Module 3 is used to train the models discussed in Module 5, and why?"). Compare accuracy, tool calls, and cost with the fixed pipeline.

### 🧪 Lab 3: HyDE

Implement HyDE and measure Recall@5 on short or vague queries compared with direct embedding.

## Key Takeaways

- Transform queries before retrieving; route and filter with metadata.
- GraphRAG helps global questions; agentic RAG handles multi-hop exploration.
- Choose between RAG, long context, and fine-tuning by need, or combine them.

## References

- Gao, L. et al. (2022). *Precise Zero-Shot Dense Retrieval without Relevance Labels* (HyDE). arXiv:2212.10496.
- Edge, D. et al. (2024). *From Local to Global: A Graph RAG Approach to Query-Focused Summarization*. arXiv:2404.16130.
- Asai, A. et al. (2023). *Self-RAG*. arXiv:2310.11511.
- Faysse, M. et al. (2024). *ColPali*. arXiv:2407.01449.
