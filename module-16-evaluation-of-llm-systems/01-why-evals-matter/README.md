# Why Evals Matter

## Learning Objectives

- Explain the role of evals across the AI product lifecycle.
- Distinguish model evals, system evals, offline vs. online evals, and capability vs. regression evals.
- Adopt an error-analysis-first evaluation workflow.

## Theory

### Without Evals

Teams "vibe check" a few examples, ship, and discover regressions from users. Prompt tweaks fix one case and break three others. Model upgrades become risky guesses.

### Types of Evals

| Type | Question | Example |
|---|---|---|
| **Model eval (benchmarks)** | How capable is the model in general? | MMLU, SWE-bench (Module 6.05) |
| **System/product eval** | Does *our system* do *our task* well? | Your RAG accuracy on course questions |
| **Offline** | Before deployment, on a fixed dataset | CI eval suite |
| **Online** | In production, with real users | Thumbs up/down, A/B tests, task completion |
| **Capability** | Can it do new hard things? | New feature eval |
| **Regression** | Did we break what worked? | Golden set in CI |
| **Safety/red-team** | Does it fail dangerously? | Injection and jailbreak sets (Module 22) |

### The Evaluation Workflow

```
1. Look at data: read 50–100 real traces/outputs
2. Error analysis: write notes per trace, then cluster them into failure categories (open → axial coding)
3. Prioritize failure modes by frequency × impact
4. Build evals for the top failure modes (deterministic checks first; LLM judges where needed)
5. Fix → measure → keep/revert
6. Repeat, adding new failures from production to the dataset
```

**Looking at your data** is the highest-ROI activity in AI engineering, and the most skipped.

### Evals for Agents

Agent evals grade the **outcome** (was the task solved? check the environment state, e.g., do the tests pass?) and sometimes the **trajectory** (efficiency, safety violations, unnecessary steps). Agents are non-deterministic, so run multiple trials and report pass@k or pass^k (the probability that *all* k trials succeed, which matters for reliability).

## Practice

### 🧪 Lab: Error Analysis

Collect 50 outputs from one of your systems (RAG, agent, code-review pipeline). For each, write a one-line note of what went wrong (or "OK"). Cluster the notes into 4–8 failure categories and count them. This taxonomy drives your Module assignment.

## Key Takeaways

- Evals turn opinions into measurements and enable safe iteration.
- Start with error analysis on real data; build evals for the failure modes that matter.
- Agent evals check outcomes over multiple trials.

## References

- Husain, H. & Shankar, S. *AI Evals for Engineers and PMs* (course materials and blog posts).
- Anthropic (2026). *Demystifying evals for AI agents* (engineering blog).
- Yao, S. et al. (2024). *τ-bench* (pass^k reliability metric). arXiv:2406.12045.
