# Long-Context Strategies

## Learning Objectives

- Decide between long-context prompting and retrieval.
- Apply prompting techniques that improve recall over long documents.
- Process documents that exceed the window.

## Theory

### Long Context vs. RAG

| | Stuff everything in context | Retrieve relevant chunks (RAG) |
|---|---|---|
| Setup | None | Index, chunking, embeddings |
| Best for | One or a few documents; holistic tasks (summaries, cross-references) | Large corpora; frequent queries; updates |
| Cost per query | High (all tokens, every time; mitigated by caching) | Low |
| Failure mode | Lost in the middle; distraction | Retrieval misses |

Hybrid: retrieve broadly, then let a long-context model reason over the generous retrieved set.

### Prompting Techniques for Long Documents

1. **Documents first, query last.** Placing the question at the end of a long prompt often improves quality significantly.
2. **Wrap each document** in tags with metadata:
   ```xml
   <documents>
     <document index="1"><source>annual_report_2024.pdf</source><content>…</content></document>
     <document index="2"><source>q3_earnings_call.txt</source><content>…</content></document>
   </documents>
   ```
3. **Quote first, then answer:** "First extract the quotes relevant to the question into `<quotes>` tags, then answer using only those quotes." This grounds the answer and exposes retrieval failures.
4. **Ask for citations** (document index + quote).
5. **Repeat key instructions** after very long inputs.

### Exceeding the Window

- **Map-reduce** summarization (Module 7.06).
- **Refine:** iterate over chunks while updating a running answer.
- **Hierarchical summaries:** chapter → section → paragraph.
- **Agentic reading:** let the model navigate with tools (`search_document`, `read_page(n)`), as coding agents do with large repositories (Module 15).

### Testing Effective Context

Use multi-needle and reasoning tests (RULER-style) on *your* documents before trusting a model's long-context performance.

## Practice

### 🧪 Lab 1: Quote-First Prompting

Take a 50-page document (e.g., a public technical standard or a long paper). Write 15 questions. Compare (a) a plain question, (b) question-last + XML tags, and (c) quote-first. Score accuracy and citation correctness.

### 🧪 Lab 2: Long Context vs. RAG Preview

For a corpus of 30 documents (~300k tokens), compare (a) a long-context model with as many documents as fit, and (b) simple BM25 retrieval of the top 5 chunks + a small model. Measure accuracy, latency, and cost. (You will do this rigorously in Module 12.)

## Key Takeaways

- Choose long context for holistic tasks over few documents, and RAG for large corpora.
- Put documents first, the query last, and ask for quotes and citations.
- Test effective context on your own data.

## References

- Anthropic, *Long context prompting tips*.
- Google, *Long context* (Gemini API docs).
- Li, Z. et al. (2024). *Retrieval Augmented Generation or Long-Context LLMs? A Comprehensive Study and Hybrid Approach*. arXiv:2407.16833.
