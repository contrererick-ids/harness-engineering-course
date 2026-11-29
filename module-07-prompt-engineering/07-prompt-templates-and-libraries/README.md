# Prompt Templates and Libraries

## Learning Objectives

- Build parameterized prompt templates.
- Organize and version a personal or team prompt library.
- Know common tools for prompt management.

## Theory

### Templates

Separate the **fixed structure** of a prompt from its **variable inputs**:

```python
from string import Template
SUMMARY = Template("""<role>You are a technical editor.</role>
<task>Summarize the document for $audience in at most $max_words words.</task>
<document>
$document
</document>""")
prompt = SUMMARY.substitute(audience="first-year students", max_words=150, document=text)
```

Jinja2 adds loops and conditionals (e.g., rendering a variable list of few-shot examples). Many chat templates for open models are Jinja2 too.

### Prompts as Code

Treat prompts like source code:

- Store them in **files** (`prompts/review_v3.md`), not buried in strings.
- **Version** them with Git, and record the model and parameters they were tested with.
- **Review** prompt changes in PRs.
- **Test** them against eval sets (subtopic 09) in CI.
- Separate **metadata** (YAML front matter: name, version, model, temperature, owner, changelog).

```markdown
---
name: code_review_bugs
version: 3
model: <provider/model-id>
temperature: 0.2
inputs: [diff, language]
changelog: "v3: added few-shot example for off-by-one errors"
---
<instructions>…</instructions>
```

### Personal Prompt Library

Keep reusable prompts for your recurring tasks: explaining concepts, code review, writing commit messages, studying, summarizing papers, and creating flashcards. Consumer apps offer built-in ways to save them (Projects, custom GPTs, Gems, Claude Skills; Module 9).

### Tools

- **Prompt management / observability:** Langfuse (open source), PromptLayer, LangSmith, Braintrust, Humanloop-style platforms.
- **Prompt generators/improvers:** Anthropic Console prompt generator and improver, OpenAI playground optimizer, Google AI Studio.
- **Frameworks:** DSPy (Module 16 preview: programs that *optimize* prompts automatically), LangChain prompt templates.

## Practice

### 🧪 Lab 1: Build Your Library

Create `submissions/module-07-prompt-engineering/library/` with at least 8 templates (with front matter) for your real tasks as a student. Include a small Python loader that renders a template by name with variables.

### 🧪 Lab 2: Generator vs. Hand-Written

Write a prompt by hand for a task, then generate one with a prompt generator tool (e.g., the Anthropic Console's generator, if accessible, or ask an assistant to "write an expert prompt for…"). Compare both on 10 test inputs.

## Key Takeaways

- Templates separate structure from data.
- Prompts are code: store, version, review, and test them.
- A personal prompt library compounds your productivity.

## References

- [Jinja2 documentation](https://jinja.palletsprojects.com/).
- [Langfuse prompt management](https://langfuse.com/docs/prompts).
- Khattab, O. et al. (2023). *DSPy: Compiling Declarative Language Model Calls into Self-Improving Pipelines*. arXiv:2310.03714.
