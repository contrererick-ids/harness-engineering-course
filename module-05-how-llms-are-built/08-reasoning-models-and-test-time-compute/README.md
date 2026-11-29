# Reasoning Models and Test-Time Compute

## Learning Objectives

- Explain chain-of-thought and why "thinking" tokens improve accuracy.
- Describe how reasoning models are trained with reinforcement learning on verifiable rewards.
- Understand test-time compute scaling and its trade-offs.
- Decide when to use reasoning models vs. standard models.

## Theory

### Chain of Thought (CoT)

Wei et al. (2022) showed that prompting models to show intermediate steps ("Let's think step by step") dramatically improves multi-step reasoning. Why it works:

- Each generated token gets one forward pass of computation. **More tokens = more serial computation** on hard problems.
- Intermediate results are written into the context, where later steps can attend to them (a scratchpad).

### Test-Time Compute Scaling

Accuracy can be improved by spending more compute at **inference**, not just in training:

| Method | Idea |
|---|---|
| Longer CoT | Think more before answering |
| Self-consistency | Sample $n$ reasoning paths and take a majority vote (Wang et al., 2022) |
| Best-of-N + verifier | Generate N candidates and score them with a reward model or tests |
| Tree search | Explore and backtrack over reasoning steps (Tree of Thoughts, MCTS) |

OpenAI's o1 (2024) showed accuracy scaling smoothly with both training RL compute and test-time thinking compute.

### Training Reasoning Models

**DeepSeek-R1** (2025) published a recipe:

1. Start from a strong base model.
2. **RL with verifiable rewards (RLVR):** math problems with checkable answers and code with tests; reward = correctness (+ format).
3. Algorithm: **GRPO**. For each prompt, sample a group of $G$ responses, compute the advantage relative to the group mean, and update with a PPO-style clipped objective and a KL penalty. No value network is needed:
   $$A_i = \frac{r_i - \mathrm{mean}(r_{1..G})}{\mathrm{std}(r_{1..G})}$$
4. Emergent behaviors: longer reasoning, self-verification, and "aha moments" of backtracking.
5. Then SFT on cleaned reasoning traces, more RL, and **distillation** into smaller models.

### Using Reasoning Models

Most providers now offer "thinking" or "extended thinking" modes, or dedicated reasoning models, often with a **reasoning effort / thinking budget** parameter.

| Use reasoning when | Use standard models when |
|---|---|
| Math, logic, complex coding, planning | Simple lookup, rewriting, classification |
| Multi-constraint problems | Latency-sensitive chat |
| Agentic tasks with many steps | High-volume, cost-sensitive pipelines |

Prompting differs: give **goals and constraints** rather than micromanaging steps, and avoid forcing "think step by step" on models that already reason internally (Module 7).

### Caveats

- **Cost and latency:** thinking tokens are billed and can be thousands per request.
- **Faithfulness:** the visible reasoning may not reflect the model's actual computation (Turpin et al., 2023; Anthropic, 2025, *Reasoning models don't always say what they think*).
- **Overthinking:** extra reasoning can hurt simple tasks.
- Providers may summarize or hide raw reasoning.

## Practice

### 🧪 Lab 1: CoT vs. Direct

Take 30 grade-school math problems from GSM8K. Using a free-tier non-reasoning model, compare (a) direct answer, (b) "think step by step", and (c) self-consistency with 5 samples. Report accuracy and token usage.

### 🧪 Lab 2: Reasoning Model Comparison

Using the free tiers available to you (e.g., a reasoning/thinking mode in Claude, ChatGPT, Gemini, or an open reasoning model distilled from R1 via Ollama), solve 5 hard logic puzzles. Record correctness, response time, and how the reasoning looked. When did reasoning help? When was it unnecessary?

### 🧪 Lab 3: GRPO on a Toy Task (Stretch)

Use TRL's `GRPOTrainer` with `Qwen2.5-0.5B-Instruct` on a small arithmetic dataset with a correctness reward function. Plot the reward and the average completion length over training (Colab; ~1 hour).

### ✍️ Exercises

1. Compute the GRPO advantages for a group with rewards $(1, 0, 0, 1, 1, 0, 0, 0)$.
2. Why are math and code ideal domains for RL with verifiable rewards?

## Key Takeaways

- Reasoning = spending more tokens (compute) at inference on hard problems.
- RL with verifiable rewards (e.g., GRPO) trains models to reason effectively.
- Reasoning models cost more and are slower; use them where they pay off.

## References

- Wei, J. et al. (2022). *Chain-of-Thought Prompting Elicits Reasoning in Large Language Models*. arXiv:2201.11903.
- Wang, X. et al. (2022). *Self-Consistency Improves Chain of Thought Reasoning*. arXiv:2203.11171.
- Snell, C. et al. (2024). *Scaling LLM Test-Time Compute Optimally*. arXiv:2408.03314.
- DeepSeek-AI (2025). *DeepSeek-R1*. arXiv:2501.12948.
- Shao, Z. et al. (2024). *DeepSeekMath* (GRPO). arXiv:2402.03300.
