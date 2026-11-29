# Structured Output Prompting

## Learning Objectives

- Prompt for JSON, XML, CSV, and Markdown outputs reliably.
- Validate outputs against schemas and handle failures.
- Know when to use native structured-output features instead of prompting.

## Theory

### Why Structure?

Software consumes LLM output. Free text breaks parsers; structured output turns an LLM into a **function** with a typed return value.

### Prompt-Level Techniques

1. **Specify the schema explicitly**, with types, allowed values, and an example.
2. **Show an example output.**
3. **Prefill** (where the API supports assistant prefill) the assistant response with `{` to force JSON.
4. **Ask for only the JSON**, with no prose or code fences, or extract it from a known tag.
5. **Use enums** for categorical fields and explicit `null` for missing values.
6. **Keep the reasoning outside the JSON**, or add a `reasoning` field *before* the answer fields so the model "thinks" first.

```text
Extract the following fields from the job posting. Return ONLY valid JSON matching this schema:
{
  "title": string,
  "company": string,
  "location": string | null,
  "remote": "yes" | "no" | "hybrid" | "unknown",
  "salary_min_usd": number | null,
  "skills": string[]   // max 10, lowercase
}
```

### Native Structured Outputs

Most major APIs offer **JSON mode** (guarantees valid JSON) and **schema-constrained outputs** (guarantee conformance to a JSON Schema via constrained decoding; Module 5.05). Many also accept tool/function definitions whose arguments must match a schema (Module 11). **Prefer native features in production**, and keep prompt techniques for UIs and models without them.

### Validation and Repair

Always validate, even with native features (business rules go beyond the schema):

```python
from pydantic import BaseModel, Field, ValidationError
from typing import Literal

class Job(BaseModel):
    title: str
    company: str
    location: str | None
    remote: Literal["yes", "no", "hybrid", "unknown"]
    salary_min_usd: float | None = Field(default=None, ge=0)
    skills: list[str] = Field(max_length=10)

def parse(raw: str) -> Job:
    try:
        return Job.model_validate_json(raw)
    except ValidationError as e:
        # Repair strategy: send the error back to the model once, then fail loudly
        raise
```

**Repair loop:** on failure, send the validation error back to the model ("Your output failed validation: … Return corrected JSON."). Retry a bounded number of times.

### Other Formats

- **Markdown tables** for humans.
- **XML** for nested text with mixed content.
- **CSV** for spreadsheets (watch out for commas inside values).
- **YAML** is human-friendly but error-prone (indentation).

## Practice

### 🧪 Lab 1: Extraction Pipeline

Collect 20 real job postings (copy text from public job boards). Extract them into the `Job` schema with (a) prompt-only JSON and (b) native structured output (e.g., Gemini's `response_schema` on the free tier). Measure the parse success rate and field-level accuracy against your manual labels.

### 🧪 Lab 2: Repair Loop

Implement the validation + repair loop with at most 2 retries. Deliberately use a small local model (Module 18 preview: `ollama run qwen2.5:1.5b`) to trigger failures, and measure how many repairs succeed.

### ✍️ Exercise

Design a JSON Schema for the output of the module assignment's code review assistant: findings with file, line, severity (enum), category, description, and suggested fix.

## Key Takeaways

- Specify schemas, show examples, and keep prose out of the payload.
- Use native structured outputs in production, but still validate business rules.
- Implement bounded repair loops.

## References

- [JSON Schema](https://json-schema.org/) and [Pydantic](https://docs.pydantic.dev/).
- Provider docs: Anthropic *Structured outputs* / tool use; OpenAI *Structured Outputs*; Gemini *Structured output*.
- Willard & Louf (2023). *Efficient Guided Generation for LLMs* (Outlines). arXiv:2307.09702.
