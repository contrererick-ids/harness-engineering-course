# Benchmarks and Leaderboards

## Learning Objectives

- Describe the major LLM benchmarks and what they measure.
- Interpret leaderboards (LMArena, Artificial Analysis, Open LLM Leaderboard-style sites) critically.
- Recognize contamination, saturation, and Goodhart effects.

## Theory

### Common Benchmarks

| Area | Benchmarks (examples) | Measures |
|---|---|---|
| Knowledge | MMLU, MMLU-Pro | Multiple-choice academic knowledge |
| Hard reasoning | GPQA Diamond, Humanity's Last Exam | Expert-level questions |
| Math | GSM8K (saturated), MATH, AIME, FrontierMath | Problem solving |
| Coding | HumanEval (saturated), LiveCodeBench, **SWE-bench Verified**, Terminal-Bench | Code generation and real repository issue fixing |
| Agents / tools | τ-bench, OSWorld, BrowseComp, GAIA | Multi-step tool use, computer use, browsing |
| Long context | RULER, LongBench, MRCR | Retrieval and reasoning over long inputs |
| Instruction following | IFEval | Verifiable formatting constraints |
| Abstract reasoning | ARC-AGI | Novel pattern induction |
| Human preference | **LMArena** (formerly Chatbot Arena) | Elo/Bradley–Terry scores from blind pairwise votes |
| Multimodal | MMMU, ChartQA | Visual reasoning |

### Reading Benchmarks Critically

1. **Saturation:** once top models score 90%+, a benchmark stops discriminating.
2. **Contamination:** test items leak into training data (Module 5.02).
3. **Goodhart's law:** labs optimize for headline benchmarks.
4. **Setup differences:** few-shot vs. zero-shot, thinking on/off, pass@1 vs. pass@k, tool access, scaffolding. Self-reported numbers are not always comparable.
5. **Preference ≠ correctness:** arena votes reward style, length, and formatting (style control helps but does not remove it).
6. **Your task ≠ the benchmark.** The only benchmark that truly matters is **your own eval set** (Module 16).

### Useful Aggregators

- **LMArena:** crowd preferences by category (coding, hard prompts, vision, text-to-image).
- **Artificial Analysis:** an intelligence index + speed + price + latency.
- **Epoch AI Benchmarking Hub**, **Scale SEAL leaderboards**, **Vellum**, **SWE-bench leaderboard**.
- **Hugging Face leaderboards** for open models.

## Practice

### 🧪 Lab 1: Benchmark Deep Dive

Pick one benchmark (e.g., SWE-bench Verified or GPQA). Read its paper and answer: How was it built? What are three example items? What does a score of 50% mean in practice? What are its known weaknesses?

### 🧪 Lab 2: Leaderboard Comparison

Pick five models and collect their rankings on LMArena (overall and coding) and on Artificial Analysis. Plot quality vs. price. Which model is on the **Pareto frontier** for your needs?

### 🧪 Lab 3: Run a Mini-Benchmark

Write 20 multiple-choice questions on Module 1–5 topics (with an answer key). Evaluate three models through free APIs or chat. Compute accuracy with bootstrap confidence intervals (Module 1.04). Are the differences significant?

## Key Takeaways

- Benchmarks are useful signals, not truths.
- Check setup, contamination, and saturation before trusting a number.
- Build your own evals for the decisions that matter.

## References

- Chiang, W.-L. et al. (2024). *Chatbot Arena: An Open Platform for Evaluating LLMs by Human Preference*. arXiv:2403.04132.
- Jimenez, C. E. et al. (2023). *SWE-bench*. arXiv:2310.06770.
- Rein, D. et al. (2023). *GPQA*. arXiv:2311.12022.
- Phan, L. et al. (2025). *Humanity's Last Exam*. arXiv:2501.14249.
