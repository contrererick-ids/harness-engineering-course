# Evaluation and Final Presentation

## Final Eval Report

Include:

1. **Datasets:** sizes, categories, provenance, splits.
2. **Results vs. the launch criteria** (table), with confidence intervals.
3. **Ablations:** at least 3 (e.g., without reranking, without memory, local vs. cloud models).
4. **Error analysis:** a failure taxonomy with examples and the fixes applied.
5. **Cost and latency:** per feature, in each mode.
6. **Security results:** red-team attacks, success rates before and after mitigations.
7. **Limitations and future work.**

## Final Presentation (5-Minute Video + Write-Up)

Structure:

1. **The problem** (30 s).
2. **The demo** (2 min): Q&A with citations, a tutoring exchange, a quiz with grading, a code review, and a screenshot explanation.
3. **Architecture and harness decisions** (1 min).
4. **Results:** evals, cost, safety (1 min).
5. **Lessons learned** (30 s).

## Self-Review Checklist (Before Requesting the Final Review)

- [ ] All launch criteria are met, or the deviations are explained.
- [ ] The repository runs from scratch following the README (tested on a clean machine or container).
- [ ] No secrets in the repository; `.env.example` provided.
- [ ] CI is green: tests + eval gate.
- [ ] Traces are available for the demo scenarios.
- [ ] System card and red-team report completed.
- [ ] Licenses of all models, datasets, and media assets documented.
- [ ] AI usage disclosed in the write-up.
