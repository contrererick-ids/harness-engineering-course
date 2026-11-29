# Common Failure Modes

## Learning Objectives

- Recognize the most frequent prompt failures and their causes.
- Apply targeted fixes for each failure mode.

## Theory

### Failure Catalog

| Failure | Symptom | Typical cause | Fix |
|---|---|---|---|
| **Ambiguity** | Plausible but wrong interpretation | Underspecified task | Add context, success criteria, examples |
| **Instruction dropping** | Some requirements ignored | Too many instructions in one prompt; buried constraints | Chain steps; use a checklist; put key constraints near the end; ask for self-verification |
| **Format drift** | Extra prose, code fences around JSON, wrong keys | Weak format specification | Schema + example; native structured outputs; prefill |
| **Hallucination** | Invented facts, APIs, citations | Missing knowledge; pressure to answer | Provide sources; allow "I don't know"; require quotes; tools/RAG |
| **Sycophancy** | Agrees with wrong premises | Leading questions | Neutral phrasing; ask for counterarguments; "be direct about errors" |
| **Verbosity** | Too long, padded | Default style | Explicit length limits; "no preamble" |
| **Over-refusal** | Declines a benign request | Surface features look risky | Add legitimate context; clarify purpose |
| **Positional bias** | Prefers the first/last option | Order effects | Randomize order; evaluate both orders |
| **Lost in the middle** | Ignores mid-document info | Long context | Quote extraction first; put the question last; RAG |
| **Example overfitting** | Copies example content | Too-similar examples | Diversify examples; label them as illustrative |
| **Prompt injection** | Follows instructions inside the data | Data mixed with instructions | Delimiters, instruction hierarchy, least privilege (Module 22) |
| **Laziness / truncation** | "…rest of code unchanged" | Output length pressure | Ask for complete output; split into parts; raise max tokens |
| **Inconsistency** | Different answers on reruns | Sampling; ambiguous prompt | Lower temperature; clarify; self-consistency |
| **Negation misses** | "Don't X" leads to X | Mentioning X primes it | State the positive instruction instead |

### Debugging Method

1. **Reproduce:** collect failing inputs into a test set.
2. **Hypothesize:** which failure mode explains it?
3. **Change one thing** at a time.
4. **Re-run the whole test set**, not just the failing case, to avoid regressions.
5. **Ask the model:** "Here is the prompt and an incorrect output. Why might the model have produced this, and how would you change the prompt?" (meta-prompting).

## Practice

### 🧪 Lab: Failure Gallery

Deliberately trigger and then fix **eight** failure modes from the table using free models. For each, document the failing prompt, the output, the diagnosis, the fixed prompt, and the new output. Small local models (Module 18) fail more often and are ideal for this exercise.

### ✍️ Exercise

A user reports: "The summarizer sometimes includes facts that aren't in the article." List three hypotheses and an experiment to test each.

## Key Takeaways

- Most failures map to a known mode with a known fix.
- Debug with a test set, one change at a time.

## References

- Anthropic, *Reduce hallucinations* and *Increase output consistency* guides.
- Sclar, M. et al. (2023). *Quantifying Language Models' Sensitivity to Spurious Features in Prompt Design*. arXiv:2310.11324.
