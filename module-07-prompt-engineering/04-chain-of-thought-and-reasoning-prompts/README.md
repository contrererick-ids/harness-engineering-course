# Chain-of-Thought and Reasoning Prompts

## Learning Objectives

- Elicit step-by-step reasoning in non-reasoning models.
- Separate reasoning from the final answer for downstream parsing.
- Prompt reasoning models effectively (goals over procedures, effort controls).
- Apply self-consistency, self-critique, and decomposition techniques.

## Theory

### Techniques for Standard Models

| Technique | Prompt pattern |
|---|---|
| Zero-shot CoT | "Think through this step by step before answering." (Kojima et al., 2022) |
| Few-shot CoT | Examples that include worked reasoning |
| Structured CoT | "First list the constraints. Then evaluate each option against them. Finally choose." |
| Separated reasoning | "Reason inside `<thinking>` tags, then give only the final answer inside `<answer>` tags." |
| Self-consistency | Sample N times at $T>0$ and take the majority vote |
| Least-to-most | "First break the problem into sub-problems; then solve them in order." |
| Step-back prompting | "First state the general principle that applies, then apply it." |
| Self-critique / reflection | "Review your answer for errors and fix any you find." |

Separating reasoning lets your code parse `<answer>` and discard (or log) the reasoning.

### Prompting Reasoning Models

Reasoning models (thinking modes) already perform internal CoT. Guidance from providers:

- Give **high-level goals, constraints, and success criteria**; avoid dictating each step.
- Don't add "think step by step"; it is redundant.
- Use **effort / thinking-budget** parameters instead of verbal pressure.
- Provide all relevant context up front; ask for verification ("check your answer against the constraints").
- Few-shot examples are sometimes less helpful, or even harmful, for reasoning models. Test them.

### When CoT Hurts

- Simple tasks: it adds latency and cost and can introduce errors ("overthinking").
- Some perception/intuition-style tasks (Liu et al., 2024, *Mind Your Step*).
- When the reasoning is shown to end users who expect concise answers.

### Faithfulness Reminder

Visible reasoning may not reflect the model's true decision process (Module 5.08). Do not treat it as proof of correctness. Verify the final answers.

## Practice

### 🧪 Lab 1: Reasoning Ladder

Choose 20 multi-step problems (logic puzzles, word problems, scheduling with constraints). Compare on a free non-reasoning model: direct answer → zero-shot CoT → structured CoT → self-consistency (5 samples) → a reasoning model. Measure accuracy, tokens, and latency, and plot accuracy vs. cost.

### 🧪 Lab 2: Parseable Reasoning

Write a prompt that forces `<thinking>`/`<answer>` separation. Write a Python parser that extracts the answer, with a fallback if the tags are missing. Test it on 20 calls and report the parse failure rate.

### 🧪 Lab 3: Self-Critique Loop

For 10 coding problems, compare a single-pass solution with generate → critique ("list bugs and edge cases") → revise. Evaluate with unit tests.

## Key Takeaways

- CoT gives models more computation and a scratchpad; separate it from the answer for parsing.
- For reasoning models, describe goals and constraints and tune effort parameters.
- Self-consistency and critique loops trade cost for accuracy.

## References

- Kojima, T. et al. (2022). *Large Language Models are Zero-Shot Reasoners*. arXiv:2205.11916.
- Zhou, D. et al. (2022). *Least-to-Most Prompting*. arXiv:2205.10625.
- Zheng, H. S. et al. (2023). *Take a Step Back*. arXiv:2310.06117.
- Anthropic, *Extended thinking tips*; OpenAI, *Reasoning best practices*.
