# Reading Research Papers

## Learning Objectives

- Apply the three-pass method to read papers efficiently.
- Evaluate claims critically (baselines, ablations, statistics, contamination).
- Use AI tools to accelerate, not replace, paper reading.

## Theory

### The Three-Pass Method (Keshav, 2007)

1. **Pass 1 (5–10 min):** title, abstract, introduction, section headings, figures, conclusion. Decide whether to continue.
2. **Pass 2 (≈1 h):** read carefully, skipping the proofs; understand the figures and tables; note the key references.
3. **Pass 3 (hours):** re-derive or re-implement; challenge every assumption.

### Critical Questions

- What problem is solved, and why does it matter?
- What is the core idea, in one sentence?
- Are the baselines strong and fairly tuned? Are there ablations?
- Are the improvements significant (variance, seeds, confidence intervals)?
- Possible contamination or cherry-picking?
- Is the code or data released? Is it reproducible?
- What are the limitations (stated and unstated)?

### AI-Assisted Reading

Use Claude/NotebookLM/alphaXiv to explain notation, summarize related work, or generate a quiz, **after** your first pass. Verify the explanations against the paper itself.

### Where to Find Papers

arXiv (cs.CL, cs.LG, cs.AI), Hugging Face Papers (daily trending), Semantic Scholar, conference proceedings (NeurIPS, ICML, ICLR, ACL, EMNLP), and lab blogs (Anthropic, OpenAI, Google DeepMind, Meta AI, Transformer Circuits).

## Practice

### 🧪 Lab

Apply the three-pass method to two papers from this course (suggestion: *LoRA* and *ReAct*). For one of them, reproduce a small experiment (you already did this in Modules 13 and 17, so connect it to the paper's claims). Write the summaries using the critical questions.

## Key Takeaways

- Three passes: skim, understand, then reconstruct.
- Read critically: baselines, ablations, statistics, reproducibility.

## References

- Keshav, S. (2007). *How to Read a Paper*. ACM SIGCOMM CCR.
- Hugging Face Papers ([huggingface.co/papers](https://huggingface.co/papers)).
