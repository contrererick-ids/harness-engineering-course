# RAG Evaluation

## Learning Objectives

- Build a RAG evaluation dataset.
- Measure retrieval quality (Recall@k, MRR, nDCG) and generation quality (faithfulness, relevance, correctness).
- Use frameworks like Ragas and LLM judges responsibly.

## Theory

### Evaluate the Two Halves Separately

```
question ─► RETRIEVAL ─► chunks ─► GENERATION ─► answer
             │                        │
     Recall@k, MRR, nDCG        Faithfulness, answer relevance, correctness, citation accuracy
```

If the retrieval misses, no prompt will fix the answer.

### Dataset

For each item: `question`, `reference_answer`, `relevant_chunk_ids` (or source documents), and a `category` (factual, multi-hop, unanswerable, comparison). Sources:

- Hand-written (best quality).
- **Synthetic:** an LLM generates questions from sampled chunks (which gives the ground-truth chunk for free). Filter and edit them manually; synthetic questions tend to be easier and to reuse the chunk's wording.
- Real user queries (production logs).

### Metrics

| Metric | Measures |
|---|---|
| **Recall@k** | Fraction of the relevant chunks found in the top-k |
| **MRR** | $\frac{1}{|Q|}\sum\frac{1}{\text{rank of first relevant}}$ |
| **nDCG@k** | Graded relevance with position discount |
| **Faithfulness / groundedness** | Are all claims in the answer supported by the retrieved context? |
| **Answer relevance** | Does the answer address the question? |
| **Answer correctness** | Does it match the reference answer? |
| **Citation accuracy** | Do the cited sources support the claims they are attached to? |
| **Abstention accuracy** | Does it refuse on unanswerable questions, and answer the answerable ones? |

Faithfulness and correctness usually require **LLM-as-a-judge** (Module 16). Calibrate judges against your own labels on a sample.

### Tools

Ragas, DeepEval, TruLens, promptfoo, Arize Phoenix, Langfuse. They are convenient, but understand what each metric computes.

## Practice

### 🧪 Lab 1: Build the Eval Set (Assignment Part 5)

Create 50 questions (30 hand-written, 20 synthetic and then edited) covering every category, including 8 unanswerable ones.

### 🧪 Lab 2: Evaluation Harness

Implement Recall@5, MRR, and an LLM-judged faithfulness and correctness score (with a written rubric). Run it on 3 configurations of your system and produce a comparison table with confidence intervals (bootstrap).

### 🧪 Lab 3: Judge Calibration

Label 30 answers yourself for faithfulness (yes/no), compare them with the LLM judge, and compute the agreement (accuracy and Cohen's κ).

## Key Takeaways

- Evaluate retrieval and generation separately.
- Build a mixed dataset with unanswerable questions.
- Calibrate LLM judges against human labels.

## References

- Es, S. et al. (2023). *RAGAS: Automated Evaluation of Retrieval Augmented Generation*. arXiv:2309.15217.
- Saad-Falcon, J. et al. (2023). *ARES*. arXiv:2311.09476.
- [Ragas documentation](https://docs.ragas.io/).
