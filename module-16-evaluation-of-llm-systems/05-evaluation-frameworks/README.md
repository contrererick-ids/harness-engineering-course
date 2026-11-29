# Evaluation Frameworks

## Learning Objectives

- Survey popular evaluation frameworks and platforms.
- Run the same eval in two frameworks.
- Choose a framework that fits your stack.

## Theory

| Framework | Style | Best for |
|---|---|---|
| **promptfoo** | YAML config + CLI; many providers; assertions; red teaming | Prompt/model comparisons, CI |
| **Inspect** (UK AISI) | Python; tasks, solvers, scorers; agent and sandbox support | Rigorous evals, agents, safety evals |
| **DeepEval** | Pytest-style LLM tests; many built-in metrics | Python teams that like unit-test ergonomics |
| **Ragas** | RAG-specific metrics | Retrieval and grounding |
| **OpenAI Evals / Evals API** | Registry and hosted evals | OpenAI-centric stacks |
| **lm-evaluation-harness** (EleutherAI) | Academic benchmarks for models | Comparing open models |
| **Langfuse / Braintrust / LangSmith / Phoenix** | Datasets + experiments + tracing UIs | Team workflows, production feedback |
| **DSPy** | Programs + metrics + optimizers | *Optimizing* prompts against a metric |

### Inspect Example

```python
from inspect_ai import Task, task
from inspect_ai.dataset import json_dataset
from inspect_ai.scorer import model_graded_qa
from inspect_ai.solver import generate, system_message

@task
def course_qa():
    return Task(
        dataset=json_dataset("course_qa.jsonl"),     # fields: input, target
        solver=[system_message("Answer using course knowledge; be concise."), generate()],
        scorer=model_graded_qa(),
    )
# Run: inspect eval course_qa.py --model ollama/qwen2.5:7b   (or another provider/model)
```

## Practice

### 🧪 Lab: Same Eval, Two Frameworks

Implement your module assignment's core eval in **promptfoo** and in **Inspect** (or DeepEval). Compare the setup time, flexibility, reporting, and CI friendliness. Choose one and justify it.

## Key Takeaways

- Frameworks speed up evals but don't replace dataset design and error analysis.
- promptfoo is great for prompt/model matrices; Inspect for rigorous and agentic evals.

## References

- [promptfoo docs](https://www.promptfoo.dev/docs/intro/); [Inspect docs](https://inspect.aisi.org.uk/); [DeepEval docs](https://deepeval.com/docs/getting-started); [lm-evaluation-harness](https://github.com/EleutherAI/lm-evaluation-harness).
