# Module 7 — Solutions

> Attempt each exercise before reading this file. Prompt answers have many valid versions; these are reference examples.

## 01 · Flashcard Template (All Eight Components)

```xml
<task>Create study flashcards from the lecture notes below.</task>
<context>I'm a software engineering student preparing for an exam in {{COURSE}}. Flashcards will be imported into Anki, so consistency matters.</context>
<notes>
{{NOTES}}
</notes>
<constraints>
- 15–25 cards. One concept per card.
- Questions must test understanding (why/how), not just definitions; at most 30% definition cards.
- Only use information present in the notes.
</constraints>
<example>
Q: Why does scaled dot-product attention divide by √d_k?
A: Dot products of d_k-dimensional vectors have variance ~d_k; scaling keeps softmax out of saturation, so gradients don't vanish.
</example>
<audience>A second-year student; precise terminology, concise answers (≤ 40 words).</audience>
<output_format>CSV with two columns, "question","answer"; no header row; quote every field.</output_format>
<success_criteria>Every card is answerable from the notes alone, and the set covers every section heading of the notes.</success_criteria>
```

## 02 · Few-Shot Meeting Notes (Sketch)

Three examples: (1) a note with an explicit owner and date; (2) a note with an owner but no deadline → `"deadline": null`; (3) a note with multiple actions in one sentence → split into separate items. Use a consistent output format, for example a JSON array of `{owner, task, deadline}`.

## 03 · Published System Prompts

Typical sections: identity, knowledge cutoff/date, capabilities and tools, safety policies, formatting rules, handling of uncertainty, and refusal style. Reusable techniques: explaining the reasons behind rules, examples of edge cases, explicit formatting guidance per context, and instructions for when tools should or should not be used.

## 05 · JSON Schema for Code Review

```json
{
  "type": "object",
  "required": ["summary", "findings"],
  "properties": {
    "summary": {"type": "string", "maxLength": 600},
    "findings": {
      "type": "array",
      "items": {
        "type": "object",
        "required": ["file", "line", "severity", "category", "description"],
        "properties": {
          "file": {"type": "string"},
          "line": {"type": "integer", "minimum": 1},
          "severity": {"enum": ["critical", "high", "medium", "low", "nit"]},
          "category": {"enum": ["bug", "security", "performance", "readability", "testing", "other"]},
          "description": {"type": "string"},
          "suggested_fix": {"type": ["string", "null"]}
        },
        "additionalProperties": false
      }
    }
  },
  "additionalProperties": false
}
```

## 08 · Summarizer Hallucination Hypotheses

1. **The model fills gaps from prior knowledge.** Test: summarize fictional articles about invented entities and check for real-world "facts" that leak in.
2. **Long articles cause lost-in-the-middle errors and confabulation.** Test: compare the unsupported-claim rate by article length, and with a quote-extraction-first chain.
3. **The prompt pressures completeness** (e.g., "include the key statistics" when there are none). Test: ablate that instruction and measure the change on articles without statistics.

## 09 · Success Criteria Examples

**(a) Commit message generator:** follows the Conventional Commits regex `^(feat|fix|docs|refactor|test|chore|perf|ci)(\(.+\))?: .{1,72}$` in 100% of cases; the type matches a human label in ≥ 90%; the body mentions every modified module. Test cases: a single-file typo fix; a feature across 3 files; a dependency bump; a refactor with no behavior change; a diff mixing a fix and a feature (expected: suggest splitting the commit).

**(b) ES→EN technical translator:** code blocks, identifiers, and URLs are preserved byte-for-byte (programmatic check); glossary terms are translated consistently (e.g., "despliegue" → "deployment"); an LLM-judge adequacy score ≥ 4/5; no added or omitted sentences (sentence-count tolerance ±1). Test cases: Markdown with code blocks; text with false friends ("actualmente", "librería"); a table; mixed Spanish/English (Spanglish) text; a CLI help text with flags.
