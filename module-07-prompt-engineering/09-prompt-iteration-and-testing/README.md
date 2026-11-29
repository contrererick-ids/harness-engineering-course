# Prompt Iteration and Testing

## Learning Objectives

- Build a test set and define metrics for a prompt.
- Iterate on prompts using measurable results.
- Automate prompt testing with scripts and tools.

## Theory

### The Prompt Development Loop

```
Define success criteria ─► Build test set ─► Write v1 prompt ─► Run & score
        ▲                                                          │
        └──────────── analyze failures ◄── change ONE thing ◄──────┘
```

### Success Criteria

Make them **specific and measurable**:

- ❌ "Good summaries."
- ✅ "≥ 95% of summaries contain no unsupported claims (judged against the source); ≤ 120 words; all of the article's named decisions mentioned."

### Building a Test Set

- **20–50 cases** to start; grow it over time.
- Include **typical**, **edge**, and **adversarial** cases.
- Include **real** inputs whenever possible.
- Store the expected outputs, or grading criteria, with each case.
- Keep a **held-out** subset so you don't overfit the prompt.

### Grading Methods

| Method | When |
|---|---|
| Exact match / regex | Classification, extraction |
| Programmatic checks | JSON validity, length, unit tests for code |
| Similarity metrics | Overlap with references (limited) |
| LLM-as-judge with a rubric | Open-ended quality (Module 16) |
| Human review | Final validation; calibrating LLM judges |

### Tools

- A plain **Python script + CSV/JSONL**: simple and powerful.
- **promptfoo** (open source, config-driven, CLI): compare prompts × models × test cases.
- Langfuse/LangSmith/Braintrust datasets and experiments.
- Provider consoles (Anthropic Console evaluation tool, OpenAI Evals).

### Example `promptfoo` Configuration

```yaml
# promptfooconfig.yaml
prompts:
  - file://prompts/summarize_v1.txt
  - file://prompts/summarize_v2.txt
providers:
  - id: google:gemini-<free-tier-model>
  - id: ollama:chat:qwen2.5:7b
tests:
  - vars: { article: file://data/article1.txt }
    assert:
      - type: javascript
        value: output.split(/\s+/).length <= 120
      - type: llm-rubric
        value: "Contains no claims that are not supported by the article."
```

```bash
npx promptfoo@latest eval && npx promptfoo@latest view
```

## Practice

### 🧪 Lab 1: Your First Eval Harness

Write `eval.py` that loads `tests.jsonl`, renders a prompt template, calls a model, grades with a function per test, and prints a summary table (pass rate by category). Use it on the Module assignment.

### 🧪 Lab 2: promptfoo Comparison

Compare two prompt versions across two models (one free API, one local) on 20 test cases with at least three assertion types. Include the HTML report screenshot in your submission.

### ✍️ Exercise

Write measurable success criteria and five test cases for: (a) a commit message generator, (b) a translator from Spanish to English for technical documentation.

## Key Takeaways

- Without a test set, you are guessing.
- Define measurable criteria, change one thing at a time, and re-run everything.
- Automate early: prompts deserve CI too.

## References

- [promptfoo documentation](https://www.promptfoo.dev/docs/intro/).
- Anthropic, *Define success criteria* and *Develop test cases*.
- Shankar, S. et al. (2024). *Who Validates the Validators?* arXiv:2404.12272.
