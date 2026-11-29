# Chunking Strategies

## Learning Objectives

- Explain why chunking matters for retrieval quality.
- Implement fixed-size, recursive, structure-aware, and semantic chunking.
- Enrich chunks with metadata and context.

## Theory

### Why Chunk?

Embedding a whole document blurs many topics into one vector, and passing whole documents wastes context. Chunks should be **small enough to be specific** and **large enough to be self-contained**.

### Strategies

| Strategy | How | Pros / cons |
|---|---|---|
| Fixed-size (tokens/characters) + overlap | e.g., 500 tokens, 50 overlap | Simple; can split mid-sentence or mid-idea |
| Recursive character splitting | Split on paragraphs → sentences → words until the size fits | Good default |
| **Structure-aware** | Split on Markdown headings, HTML sections, code functions/classes, PDF sections | Preserves meaning; best for docs and code |
| Semantic | Split where the embedding similarity between adjacent sentences drops | Topic-coherent; more expensive |
| Parent–child (small-to-big) | Retrieve small chunks, return their larger parent section | Precise retrieval + rich context |
| Late chunking / contextual embeddings | Embed with the whole-document context, then pool per chunk | Better for pronouns and references |

### Metadata and Context Enrichment

Attach to each chunk: source, title, **heading path** (`Module 4 > Attention > Multi-Head Attention`), page, date, and permissions. **Contextual retrieval** (Anthropic, 2024) prepends a short LLM-generated description of how the chunk fits into the whole document before embedding it, which reduced retrieval failures substantially in Anthropic's experiments.

### Sizing Guidelines

- Typical: 200–800 tokens, 10–20% overlap; tune with evals (subtopic 08).
- Q&A over dense technical text: smaller chunks.
- Summarization-style questions: larger chunks or parent retrieval.
- Code: chunk by function/class with the file path and signature.

## Practice

### 🧪 Lab 1: Chunker Library

Implement `fixed_chunks`, `recursive_chunks`, and `markdown_heading_chunks` (preserving the heading path). Run them on 5 course READMEs and inspect the boundaries.

### 🧪 Lab 2: Chunk Size Experiment

With 30 questions about the course, compare chunk sizes of 200/500/1,000 tokens and heading-based chunks on Recall@5 (using the metrics from subtopic 08).

### 🧪 Lab 3: Contextual Chunk Headers

Prepend `"[Module X > Subtopic Y > Section Z]"` and a one-sentence LLM-generated summary to each chunk. Measure the change in recall.

## Key Takeaways

- Chunking quality often matters more than the embedding model choice.
- Use structure-aware chunking with rich metadata.
- Contextualizing chunks before embedding boosts retrieval.

## References

- Anthropic (2024). *Introducing Contextual Retrieval*.
- Günther, M. et al. (2024). *Late Chunking*. arXiv:2409.04701.
- LangChain/LlamaIndex text splitter docs.
