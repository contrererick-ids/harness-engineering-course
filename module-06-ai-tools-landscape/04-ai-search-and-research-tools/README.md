# AI Search and Research Tools

## Learning Objectives

- Use AI search engines and deep research modes effectively.
- Use NotebookLM-style source-grounded tools for studying.
- Use AI tools for academic literature discovery.
- Verify AI-generated research outputs systematically.

## Theory

### Categories

| Category | Examples | Best for |
|---|---|---|
| AI answer engines | Perplexity, ChatGPT search, Gemini/Google AI Mode, Claude web search | Quick factual answers with citations |
| Deep research agents | Deep Research modes in ChatGPT, Gemini, Claude (Research), Perplexity | Multi-source reports (minutes of autonomous browsing) |
| Source-grounded notebooks | **Google NotebookLM** | Studying *your* documents: summaries, Q&A, audio overviews, flashcards |
| Academic discovery | Semantic Scholar, Elicit, Consensus, Connected Papers, ResearchRabbit, scite | Finding and mapping papers |
| Paper reading | alphaXiv, Hugging Face Papers, AI PDF readers | Understanding papers |

### How AI Search Works

1. Rewrite the query into search queries.
2. Retrieve web pages.
3. Read and extract relevant passages.
4. Generate an answer conditioned on those passages, with citations.

This is **RAG over the web** (Module 12). Failure modes: low-quality sources, citations that don't support the claim ("citation hallucination"), outdated pages, and over-summarization.

### Deep Research

The agent plans, searches iteratively, reads dozens of sources, and writes a long report. Strengths: breadth and speed. Weaknesses: it can confidently synthesize weak sources, miss paywalled literature, and blend facts.

### Verification Protocol (the SIFT method, adapted)

1. **Stop:** don't accept the answer at face value.
2. **Investigate the source:** open every important citation. Does it actually say that?
3. **Find better coverage:** cross-check with an independent primary source.
4. **Trace claims** to the original (paper, documentation, dataset).

## Practice

### 🧪 Lab 1: NotebookLM Study Kit

Upload the transformer paper, *The Illustrated Transformer* (as a PDF or URL), and your Module 4 notes to NotebookLM. Generate a study guide, an audio overview, and 20 flashcards. Evaluate their accuracy against your own understanding.

### 🧪 Lab 2: Deep Research Audit

Run the same research question in two deep research tools available to you: *"What are the main techniques for extending LLM context windows, and what are their trade-offs?"* For 10 random claims in each report, verify the citation. Compute the share of claims fully supported, partially supported, and unsupported.

### 🧪 Lab 3: Literature Map

Use Semantic Scholar + Connected Papers (or ResearchRabbit) to build a map of 15 key papers on "retrieval-augmented generation" starting from Lewis et al. (2020). Export a bibliography.

## Key Takeaways

- AI search is web RAG: fast, but only as good as its sources and citations.
- Deep research saves hours but needs claim-by-claim verification.
- NotebookLM-style tools are excellent for studying your own materials.

## References

- Caulfield, M. *SIFT: The Four Moves* (hapgood.us).
- NotebookLM Help Center.
- Semantic Scholar API and documentation.
