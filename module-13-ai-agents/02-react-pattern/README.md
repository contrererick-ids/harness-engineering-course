# ReAct Pattern

## Learning Objectives

- Explain the ReAct (Reason + Act) paradigm.
- Implement ReAct with text-based parsing and with native tool calling.
- Analyze ReAct traces to debug agent behavior.

## Theory

### ReAct (Yao et al., 2022)

The model alternates **Thought → Action → Observation**:

```
Question: What is the population of the capital of the country where the Transformer paper's first author works?
Thought 1: I need the first author of "Attention Is All You Need".
Action 1: search["Attention Is All You Need first author"]
Observation 1: Ashish Vaswani …
Thought 2: Now I need where he works …
…
Thought n: I have the answer.
Action n: finish[…]
```

Reasoning traces help the model **plan and track progress**; actions **ground** the reasoning in real information, which reduces hallucination compared with CoT alone, while reasoning improves action selection compared with acting alone.

### ReAct Today

Modern APIs implement ReAct natively: the model produces reasoning (visible text or internal thinking) plus **structured tool calls**, and observations return as tool results. With interleaved thinking, reasoning models think between tool calls.

### Typical Failure Modes

- **Loops:** repeating the same action. Detect repeats and nudge, or stop.
- **Premature finish:** answering before verifying.
- **Tool misuse:** wrong arguments. Improve the tool descriptions (Module 11.02).
- **Drift:** forgetting the original goal in long traces. Restate the goal and keep a to-do list.

## Practice

### 🧪 Lab 1: Text-Based ReAct

Implement ReAct with a prompt format (`Thought:`, `Action: tool[input]`, `Observation:`) and regex parsing, using a Wikipedia search tool (`wikipedia` Python package) and a calculator. Run it on 10 multi-hop questions (e.g., from HotpotQA).

### 🧪 Lab 2: Native Tool Calling ReAct

Reimplement it with native tool calling. Compare the parsing errors, accuracy, and token usage.

### 🧪 Lab 3: Trace Analysis

Log the full traces of 10 runs. Classify each failure (loop, premature finish, tool misuse, drift, hallucination) and fix the top cause.

## Key Takeaways

- ReAct interleaves reasoning and acting; each grounds the other.
- Native tool calling is the modern, robust implementation.
- Read traces: they are your primary debugging tool.

## References

- Yao, S. et al. (2022). *ReAct*. arXiv:2210.03629.
- Yang, Z. et al. (2018). *HotpotQA*. arXiv:1809.09600.
