# What Is a Harness

## Learning Objectives

- Define the harness and distinguish it from the model.
- Explain, with evidence, why harness design drives agent performance.
- Describe the harness engineer's role and the core design trade-offs.

## Theory

### Definition

> **Harness:** all the software and configuration around a model that turns its raw capability into reliable task completion: the agent loop, tools and their implementations, context assembly and management, instructions, memory, permissions and sandboxing, guardrails, error handling, evaluation hooks, and the user interface.

```
            ┌──────────────────────── HARNESS ────────────────────────┐
 user ◄───► │ UI / API ─ instructions ─ context manager ─ memory      │
            │      │                                                   │
            │   agent loop ◄──► MODEL (weights)                        │
            │      │                                                   │
            │ tool router ─ permissions ─ sandbox ─ guardrails ─ logs  │
            └──────────┬───────────────────────────────────────────────┘
                       ▼
             environment (files, shell, browser, APIs, databases)
```

### Why the Harness Matters

- **Same model, different results:** benchmark scores on agentic tasks (e.g., SWE-bench) vary widely between harnesses running the same model. Scaffolding choices such as tool interfaces, context management, and verification loops can be worth as much as a model generation (Yang et al., 2024, *SWE-agent*, coined "agent-computer interfaces").
- **Models are trained with harnesses:** frontier labs train models with RL inside specific harnesses (terminals, editors, browsers), and the models perform best in harnesses that resemble that training environment.
- **Reliability comes from systems, not prompts:** permissions, verification, and recovery make an agent trustworthy enough to use.

### The Harness Engineer's Mindset

1. **Think from the model's point of view.** What does it see? Is the information sufficient, ordered, and unambiguous? Could a smart new colleague complete the task with only that context and those tools?
2. **Design the environment, not just the prompt.** Tools, file layouts, test commands, and feedback loops are levers.
3. **Make success verifiable.** Give the agent ways to check its work (tests, linters, screenshots, validators).
4. **Constrain the blast radius.** Assume the model will sometimes be wrong or manipulated.
5. **Measure everything.** Traces and evals drive iteration.
6. **Keep it simple until data says otherwise.** Add complexity (multi-agent, planners) only when it is measurably better.
7. **Expect models to improve.** Avoid over-engineered scaffolding that compensates for weaknesses newer models no longer have ("the bitter lesson" applied to harnesses).

### Core Trade-Offs

| Dimension | Trade-off |
|---|---|
| Autonomy vs. control | More autonomy = more throughput and more risk |
| Context richness vs. focus | More context = more information and more distraction/cost |
| Generality vs. specialization | General tools (bash) vs. specialized tools (structured APIs) |
| Latency vs. quality | Reasoning, verification, and multi-agent setups improve quality but slow things down |
| Cost vs. reliability | Retries, judges, and redundancy cost tokens |

## Practice

### ✍️ Exercise: Harness Teardown

Pick one agentic product you can use (Claude Code, a ChatGPT/Claude research mode, Cursor, GitHub Copilot agent, Gemini CLI). From its documentation and your own use, map its components onto the diagram above: loop, tools, context management, memory, permissions, sandbox, guardrails, UI. Write a one-page teardown.

### 📖 Reading

Read *SWE-agent* Sections 1–3 and Anthropic's *Effective context engineering for AI agents*. Summarize three harness design ideas you will apply.

## Key Takeaways

- The harness is everything around the model, and it often decides success.
- Harness engineering = designing the model's environment, context, tools, and safety.
- Make success verifiable, limit the blast radius, measure, and keep it simple.

## References

- Yang, J. et al. (2024). *SWE-agent: Agent-Computer Interfaces Enable Automated Software Engineering*. arXiv:2405.15793.
- Anthropic (2025). *Effective context engineering for AI agents*.
- OpenAI (2025). *A practical guide to building agents*.
