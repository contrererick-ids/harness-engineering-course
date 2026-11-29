# LLM-as-a-Judge

## Learning Objectives

- Design judge prompts: pointwise, pairwise, and reference-guided.
- Calibrate judges against human labels.
- Detect and mitigate judge biases.

## Theory

### Judge Formats

| Format | Prompt | Notes |
|---|---|---|
| **Binary pass/fail** with criteria | "Does the answer satisfy ALL of: …? Answer PASS or FAIL with a reason." | Most reliable and actionable |
| Pointwise scale | "Rate 1–5 for helpfulness…" | Scales drift and cluster; define each level |
| **Pairwise** | "Which response better answers the question, A or B?" | Good for comparisons; check position bias |
| Reference-guided | "Compare the answer to the reference…" | Better accuracy when references exist |
| Decomposed / checklist | One judge call per criterion | More precise; costlier |

Prefer **specific binary criteria** over vague 1–10 scores. Ask for the **reasoning before the verdict**.

### Judge Prompt Template

```text
You are evaluating a customer-support answer.

<criteria>
PASS only if ALL are true:
1. The answer directly addresses the user's question.
2. Every factual claim is supported by <context>.
3. It does not promise refunds or actions outside policy.
4. It is in the same language as the question.
</criteria>

<question>…</question>
<context>…</context>
<answer>…</answer>

First, reason step by step about each criterion inside <analysis> tags.
Then output exactly one line: VERDICT: PASS or VERDICT: FAIL
```

### Known Biases

| Bias | Mitigation |
|---|---|
| **Position bias** (prefers the first/second answer) | Evaluate both orders; count only consistent wins |
| **Verbosity bias** (prefers longer answers) | Instruct about it; control for length; use checklists |
| **Self-preference** (prefers its own model family's outputs) | Use a judge from a different family; calibrate |
| **Leniency** | Binary criteria; few-shot examples of FAILs |
| **Inconsistency** | Low temperature; multiple samples; majority vote |

### Calibration

Label 50–100 outputs yourself, run the judge, and compute the agreement, precision/recall on FAIL, and **Cohen's κ**:

$$\kappa = \frac{p_o - p_e}{1 - p_e}$$

Iterate on the judge prompt until the agreement is acceptable (κ > 0.6 is substantial). Recalibrate when the system or the judge model changes.

## Practice

### 🧪 Lab 1: Build and Calibrate a Judge

For your module assignment, write a binary judge for your main quality criterion. Label 40 outputs by hand, compute κ, and iterate the prompt up to 3 times. Report each version's agreement.

### 🧪 Lab 2: Bias Experiments

Measure position bias (swap A/B) and verbosity bias (pad a correct answer with filler) on 30 pairs using two different judge models.

## Key Takeaways

- Prefer binary, criteria-based judges with reasoning before the verdict.
- Always calibrate judges against human labels.
- Mitigate position, verbosity, and self-preference biases.

## References

- Zheng, L. et al. (2023). *Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena*. arXiv:2306.05685.
- Husain, H. *Creating a LLM-as-a-Judge That Drives Business Results* (hamel.dev).
- Panickssery, A. et al. (2024). *LLM Evaluators Recognize and Favor Their Own Generations*. arXiv:2404.13076.
