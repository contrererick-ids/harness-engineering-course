# Training Data and Data Curation

## Learning Objectives

- Describe the sources and scale of LLM pretraining data.
- Explain the data pipeline: extraction, filtering, deduplication, decontamination, and mixing.
- Discuss synthetic data, licensing, and privacy concerns.

## Theory

### Sources

| Source | Examples | Notes |
|---|---|---|
| Web crawl | Common Crawl, FineWeb, DCLM | The bulk of tokens; very noisy |
| Code | GitHub (The Stack) | Improves reasoning; license filtering needed |
| Books and papers | Public-domain books, arXiv, PubMed | High quality; copyright concerns |
| Encyclopedic | Wikipedia | Small but high quality |
| Conversations / forums | Stack Exchange, Reddit | Q&A structure |
| Math | Specialized math web corpora | Boosts quantitative reasoning |
| Synthetic | LLM-generated textbooks, problems, rewrites | Increasingly important |

### The Data Pipeline

```
Raw crawl ─► Text extraction (HTML → text) ─► Language ID ─► Heuristic filters
         ─► Quality classifiers ─► Deduplication ─► PII removal ─► Toxicity/safety filtering
         ─► Benchmark decontamination ─► Domain mixing ─► Tokenization
```

1. **Heuristic filters:** document length, symbol ratios, repeated lines, "lorem ipsum", boilerplate (Gopher and C4 rules).
2. **Model-based quality filtering:** classifiers trained to recognize "educational" or reference-quality text. FineWeb-Edu used Llama-3-annotated labels to train a classifier, which markedly improved benchmark scores per token.
3. **Deduplication:** exact (hashing) and fuzzy (MinHash + LSH). Duplicates waste compute and increase memorization.
4. **Decontamination:** remove benchmark test items (n-gram overlap) to keep evaluations honest.
5. **Data mixing:** the proportions of web/code/math/books matter a lot and are tuned with small proxy models (e.g., DoReMi).

"Data quality beats data quantity" is a recurring finding (e.g., Microsoft's Phi series, trained heavily on curated and synthetic "textbook-quality" data).

### Synthetic Data

- Rephrasing web text into cleaner formats.
- Generating problems with verified solutions (math, code with tests).
- Distilling capabilities from stronger models (Module 17).

Risk: **model collapse** (Shumailov et al., 2024). Training recursively on purely generated data degrades diversity. Mixing in real data and filtering mitigates it.

### Legal and Ethical Issues

- **Copyright:** ongoing lawsuits and licensing deals (news publishers, book authors, stock media). See Module 22.
- **Consent and opt-outs:** `robots.txt`, AI crawler blocking.
- **Privacy:** personal data in crawls; PII scrubbing is imperfect.
- **Bias and representation:** web data overrepresents some languages, regions, and viewpoints.

## Practice

### 🧪 Lab 1: Explore FineWeb

```python
from datasets import load_dataset
ds = load_dataset("HuggingFaceFW/fineweb-edu", name="sample-10BT", split="train", streaming=True)
for i, row in enumerate(ds):
    print(row["score"], row["text"][:300].replace("\n", " "), "\n---")
    if i == 5: break
```

Inspect 20 documents with low and high educational scores. What distinguishes them?

### 🧪 Lab 2: Build a Mini Data Pipeline

On 10,000 documents from a raw Common Crawl-derived sample (e.g., `allenai/c4` `en.noblocklist` streaming):

1. Apply three heuristic filters of your choice.
2. Deduplicate with MinHash (`datasketch` library, Jaccard threshold 0.8).
3. Score quality with the FineWeb-Edu classifier (`HuggingFaceFW/fineweb-edu-classifier`).
4. Report how many documents survive each stage, with examples of rejected documents.

### ✍️ Exercises

1. Why does deduplication reduce memorization?
2. Describe how benchmark contamination can inflate reported scores, and one way to detect it.

## Key Takeaways

- Data curation is a primary driver of model quality.
- Filtering, dedup, decontamination, and mixing are engineering-intensive and decisive.
- Synthetic data is powerful but must be mixed and verified.

## References

- Penedo, G. et al. (2024). *The FineWeb Datasets*. arXiv:2406.17557.
- Li, J. et al. (2024). *DataComp-LM*. arXiv:2406.11794.
- Gunasekar, S. et al. (2023). *Textbooks Are All You Need*. arXiv:2306.11644.
- Shumailov, I. et al. (2024). *AI models collapse when trained on recursively generated data*. Nature.
