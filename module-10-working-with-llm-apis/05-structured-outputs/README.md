# Structured Outputs

## Learning Objectives

- Use native JSON mode and schema-constrained outputs in APIs.
- Integrate Pydantic (Python) and Zod (TypeScript) for typed results.
- Choose between structured outputs and tool calling for extraction.

## Theory

### Levels of Structure

| Level | Guarantee | How |
|---|---|---|
| Prompt-only | None | Instructions + examples (Module 7.05) |
| JSON mode | Valid JSON syntax | `response_format={"type": "json_object"}` (OpenAI-style) |
| **Schema-constrained** | Valid JSON **matching your schema** | Provider structured output features (constrained decoding) |
| Tool/function arguments | Arguments match the tool schema | Tool calling with strict schemas (Module 11) |

### Python with Pydantic (OpenAI-Compatible Helper)

```python
from pydantic import BaseModel
from openai import OpenAI

class Paper(BaseModel):
    title: str
    year: int
    authors: list[str]
    key_contribution: str

client = OpenAI(base_url="https://generativelanguage.googleapis.com/v1beta/openai/", api_key=GEMINI_API_KEY)
completion = client.beta.chat.completions.parse(
    model=GEMINI_MODEL,
    messages=[{"role": "user", "content": "Extract the paper details: 'Attention Is All You Need' by Vaswani et al., 2017, introduced the Transformer..."}],
    response_format=Paper,
)
paper = completion.choices[0].message.parsed   # a validated Paper instance
```

Compatibility layers may not support every schema feature, so validate anyway. Native SDKs offer equivalents (e.g., Gemini `response_schema`, Anthropic structured outputs via `output_config.format`, OpenAI `text.format` in the Responses API).

### TypeScript with Zod

```ts
import { z } from "zod";
const Paper = z.object({ title: z.string(), year: z.number().int(), authors: z.array(z.string()) });
const raw = JSON.parse(responseText);
const paper = Paper.parse(raw);   // throws if invalid
```

### Schema Design Tips

- Prefer **enums** over free text for categories.
- Use **nullable** fields for unknowns rather than inventing values.
- Add **descriptions** on fields; models read them.
- Keep the nesting shallow. Constrained decoding supports a subset of JSON Schema (check the limits).
- Include a `reasoning` or `evidence` field *before* the conclusion fields when the quality of the judgment matters.

## Practice

### 🧪 Lab 1: Invoice Extractor

Create 10 synthetic invoices (text). Extract `{vendor, date, currency (enum), line_items[{description, qty, unit_price}], total}` with schema-constrained output. Validate that `sum(qty * unit_price) == total` in code, and report the mismatches.

### 🧪 Lab 2: Compare Methods

Compare prompt-only, JSON mode, and schema-constrained output on 30 extractions with a small model. Measure the validity rate and field accuracy.

## Key Takeaways

- Use schema-constrained outputs for machine-consumed results.
- Validate in code anyway: schemas don't enforce business logic.
- Typed models (Pydantic/Zod) make LLM outputs safe to use in software.

## References

- Provider docs on structured outputs (OpenAI, Gemini, Anthropic).
- [Pydantic](https://docs.pydantic.dev/), [Zod](https://zod.dev/).
