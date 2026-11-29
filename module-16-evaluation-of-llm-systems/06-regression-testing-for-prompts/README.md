# Regression Testing for Prompts

## Learning Objectives

- Integrate evals into CI/CD to catch regressions.
- Decide statistically whether a change is a real regression.
- Manage model upgrades safely.

## Theory

### Evals in CI

```
PR changes prompts/, tools/, or harness code
   └─► CI: run the fast eval subset (≈ 50 cases, cheap model or cached)
        ├─► compare with the baseline from main
        ├─► fail if the critical cases fail or the score drops beyond the threshold
        └─► post a summary comment on the PR
Nightly: the full eval suite, multiple trials, cost/latency report
```

### Deciding "Is It a Regression?"

- Use **paired** comparisons on the same cases.
- Apply a threshold that accounts for noise: run the baseline twice to measure run-to-run variance; flag drops beyond ~2× that variance, or use a bootstrap CI on the paired difference.
- **Critical cases** (safety, key user journeys) must always pass: zero tolerance.

### Model Upgrades

When a provider releases a new model or deprecates an old one:

1. Run the full suite on both models.
2. Compare quality, cost, latency, and **behavior changes** (format, verbosity, refusals).
3. Adjust prompts that relied on old quirks.
4. Roll out gradually (canary), and monitor the online metrics.

### Example GitHub Actions Workflow

```yaml
name: prompt-evals
on:
  pull_request:
    paths: ["prompts/**", "src/llm/**", "evals/**"]
jobs:
  eval:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with: { python-version: "3.12" }
      - run: pip install -r requirements.txt
      - run: python evals/run.py --subset fast --baseline evals/baseline.json --max-drop 0.03
        env:
          GEMINI_API_KEY: ${{ secrets.GEMINI_API_KEY }}
```

## Practice

### 🧪 Lab: CI Eval Gate

Implement `evals/run.py` with `--subset`, `--baseline`, and `--max-drop`, plus the workflow above, in your submission repository. Open a PR that intentionally degrades a prompt, and confirm that CI fails with a readable summary.

## Key Takeaways

- Run fast evals on every relevant PR and full evals nightly.
- Account for noise with paired comparisons and variance-aware thresholds.
- Treat model upgrades as releases: evaluate, adapt, canary.

## References

- GitHub Actions documentation.
- promptfoo docs: *CI/CD integration*.
