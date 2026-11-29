# Retrieval-Augmented Generation Pipeline

## Learning Objectives

- Build an end-to-end RAG system: ingestion, indexing, retrieval, and generation.
- Write grounded generation prompts with citations and abstention.
- Recognize RAG failure points.

## Theory

### Architecture

```
OFFLINE (indexing)                                  ONLINE (query time)
documents ─► parse ─► chunk ─► embed ─► vector DB    question ─► (rewrite) ─► embed ─► retrieve top-k
                                    └─► BM25 index                              ─► (rerank) ─► build prompt
                                                                                ─► LLM ─► answer + citations
```

### Grounded Generation Prompt

```xml
<instructions>
Answer the question using ONLY the sources below.
- Cite sources inline as [source_id] after each claim.
- If the sources do not contain the answer, reply: "I couldn't find this in the course materials."
- Do not use outside knowledge.
</instructions>

<sources>
<source id="m04-s04-c2" title="Attention Mechanism > Scaled Dot-Product Attention">…</source>
<source id="m05-s06-c1" title="Context Windows and KV Cache > The KV Cache">…</source>
</sources>

<question>{question}</question>
```

### Seven Failure Points (Barnett et al., 2024)

1. Missing content (the answer is not in the corpus).
2. Missed top-ranked documents (retrieval failure).
3. Not in context (dropped by truncation or consolidation).
4. Not extracted (the answer is in context, but the model misses it).
5. Wrong format.
6. Incorrect specificity.
7. Incomplete answers.

Diagnose each failure to determine whether it is a **retrieval** problem or a **generation** problem (subtopic 08).

### Frameworks (Optional)

LlamaIndex, LangChain, Haystack, and DSPy provide RAG components. **Build from scratch first** to understand every step, then adopt a framework if it saves time.

## Practice

### 🧪 Lab: Minimal RAG from Scratch (~150 Lines)

1. Ingest the course Markdown files (heading chunker from subtopic 04).
2. Embed them locally and store them in Chroma.
3. Retrieve the top-5, build the grounded prompt, and generate the answer with a free API or Ollama.
4. Return the answer + citations + retrieved chunks (for debugging).
5. Test it with 15 questions, including 3 unanswerable ones. Check the abstention behavior.

## Key Takeaways

- RAG = retrieve relevant chunks + generate a grounded, cited answer.
- Instruct the model to abstain when the sources are insufficient.
- Most RAG failures are retrieval failures, so instrument retrieval.

## References

- Lewis, P. et al. (2020). *Retrieval-Augmented Generation*. arXiv:2005.11401.
- Barnett, S. et al. (2024). *Seven Failure Points When Engineering a Retrieval Augmented Generation System*. arXiv:2401.05856.
