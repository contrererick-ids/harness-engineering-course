# Prompt Chaining

## Learning Objectives

- Decompose complex tasks into sequential and parallel prompt steps.
- Pass information between steps with structured intermediate outputs.
- Apply common chain patterns: pipeline, map-reduce, router, evaluator-optimizer.

## Theory

### Why Chain?

One giant prompt that asks for everything at once tends to drop requirements. Chaining:

- Gives each step **full attention** on one sub-task.
- Makes intermediate outputs **inspectable and testable**.
- Lets you use **different models** per step (cheap for simple steps, strong for hard ones).
- Isolates **failures** and allows retries per step.

Cost: more calls and latency, and errors can propagate between steps.

### Patterns (cf. Anthropic, *Building Effective Agents*, 2024)

```
1. Pipeline:          A ──► B ──► C
2. Map-reduce:        doc ─┬─► summarize(chunk1) ─┐
                           ├─► summarize(chunk2) ─┼─► combine
                           └─► summarize(chunk3) ─┘
3. Router:            input ──► classify ──┬─► prompt for type X
                                           └─► prompt for type Y
4. Gate / validator:  A ──► check(A) ──pass──► B   (fail → retry or stop)
5. Evaluator-optimizer: generate ──► critique ──► revise ──► (loop until good)
6. Parallel voting:   same prompt × N ──► aggregate (vote / merge)
```

### Design Guidelines

1. Each step has **one clear objective** and a **defined output format** (preferably structured).
2. Pass forward **only what the next step needs**.
3. Add **validation gates** between steps (schema checks, programmatic tests).
4. Log every step's input/output for debugging.
5. Prefer **code** for deterministic steps (parsing, math, filtering). Use the LLM only where judgment is needed.

### Chains vs. Agents

In a chain, **you** (the code) decide the control flow. In an agent, **the model** decides the next step dynamically (Module 13). Prefer chains when the workflow is predictable: they are cheaper, faster, and easier to test.

## Practice

### 🧪 Lab 1: Research Summary Pipeline

Build a chain in Python (free API):

1. Input: a long article (> 10k tokens).
2. Map: summarize each chunk into bullet points (JSON).
3. Reduce: merge them into an outline.
4. Write: produce a 500-word summary from the outline.
5. Verify: check each claim in the summary against the source chunks and flag unsupported ones.

Compare the result with a single-prompt summary on faithfulness (count unsupported claims).

### 🧪 Lab 2: Router

Build a support-message router that classifies messages as {bug, billing, how-to, other}, each with a specialized prompt. Measure routing accuracy on 30 labeled messages.

### 🧪 Lab 3: Evaluator-Optimizer

Generate a regular expression for a spec (e.g., "valid ISO-8601 dates"), test it with code against 30 cases, feed the failures back, and loop up to 5 times. Report the number of iterations needed.

## Key Takeaways

- Break complex work into focused steps with structured handoffs.
- Use code for deterministic logic and gates between steps.
- Prefer chains to agents when the flow is predictable.

## References

- Anthropic (2024). *Building Effective Agents* (workflow patterns).
- Wu, T. et al. (2022). *AI Chains: Transparent and Controllable Human-AI Interaction by Chaining LLM Prompts*. CHI.
