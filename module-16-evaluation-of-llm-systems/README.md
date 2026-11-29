# Module 16: Evaluation of LLM Systems

**Estimated effort:** 12 hours · **Prerequisites:** Modules 2.05, 7.09, 12.08, 14.06

## Overview

"You can't improve what you can't measure." Evaluations ("evals") are the backbone of serious AI engineering: they tell you whether a prompt change helped, which model to use, whether a harness change broke something, and when a system is ready to ship. This module covers the evaluation mindset, dataset construction, metrics, LLM-as-a-judge, frameworks, and continuous regression testing.

## Learning Objectives

- Explain why evals are central to LLM development, and design an evaluation strategy.
- Build representative, versioned evaluation datasets, including from production traces.
- Select metrics: deterministic, statistical, model-based, and human.
- Build and calibrate LLM judges, and mitigate their biases.
- Use eval frameworks (promptfoo, Inspect, DeepEval, Ragas, OpenAI Evals, Langfuse/Braintrust).
- Run evals in CI to prevent regressions.

## Contents

| # | Subtopic | Type |
|---|---|---|
| 01 | [Why Evals Matter](01-why-evals-matter/) | 📖 |
| 02 | [Evaluation Datasets](02-evaluation-datasets/) | 📖 🧪 |
| 03 | [Evaluation Metrics](03-evaluation-metrics/) | 📖 🧪 |
| 04 | [LLM-as-a-Judge](04-llm-as-a-judge/) | 📖 🧪 |
| 05 | [Evaluation Frameworks](05-evaluation-frameworks/) | 📖 🧪 |
| 06 | [Regression Testing for Prompts](06-regression-testing-for-prompts/) | 📖 🧪 |

## 🛠️ Module Assignment: Eval Suite for Your RAG or Agent

For your Module 12 RAG system **or** your Module 14 agent, in `submissions/module-16-evaluation-of-llm-systems/`:

1. A versioned dataset (≥ 80 cases) with categories, difficulty, and provenance (hand-written / synthetic / from traces).
2. At least 5 metrics, including 2 deterministic, 1 LLM-judge (with a rubric), and 1 cost/latency metric.
3. Judge calibration against ≥ 40 human labels (agreement + Cohen's κ), with bias checks (position, verbosity).
4. An eval run comparing ≥ 3 system variants, with confidence intervals and an error analysis.
5. A **GitHub Actions** workflow that runs a fast eval subset on every PR touching prompts or harness code and fails on a significant regression.
6. An "eval report" README with the results and recommendations.

## Recommended Resources

- Anthropic, *Create strong empirical evaluations* (docs) and *Demystifying evals for AI agents* (engineering blog).
- Husain, H. *Your AI Product Needs Evals* and *A Field Guide to Rapidly Improving AI Products* (hamel.dev).
- Zheng, L. et al. (2023). *Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena*. arXiv:2306.05685.
- UK AISI *Inspect* framework documentation.

## Solutions

See [solutions/](solutions/).
