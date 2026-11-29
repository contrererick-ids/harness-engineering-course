# Tool Schema Design

## Learning Objectives

- Write tool names, descriptions, and parameters that models use correctly.
- Design tool granularity and outputs for agent efficiency.
- Apply strict schemas and safe defaults.

## Theory

### Tools Are a Prompt

The model chooses and uses tools based **only** on their names, descriptions, and schemas. Tool definitions are one of the most influential parts of an agent's context. Write them for a smart new colleague (Module 7.01).

### Principles (cf. Anthropic, *Writing effective tools for agents*, 2025)

1. **Clear, distinct names** with namespacing: `github_create_issue`, `github_search_issues`. Avoid overlapping tools.
2. **Descriptions explain what, when, and how:** purpose, when to use (and not use) it, parameter semantics, return format, and side effects.
3. **Unambiguous parameters:** `user_id` (not `user`), with formats (`ISO 8601 date`), enums, and examples.
4. **Fewer, higher-level tools beat many thin wrappers.** `schedule_meeting(attendees, duration, window)` is better than `list_calendars` + `get_free_busy` + `create_event` when that is the common workflow.
5. **Token-efficient outputs:** return only what's useful; support pagination, filtering, and `response_format: "concise" | "detailed"`; truncate large outputs with guidance ("Showing 20 of 340 results; refine your query").
6. **Meaningful identifiers:** return names or slugs alongside opaque IDs so the model can reason about them.
7. **Actionable errors:** `"Date '2026-13-01' is invalid; use YYYY-MM-DD"` beats `"400 Bad Request"`.
8. **Strict schemas:** `additionalProperties: false`, `required` fields, and strict mode where supported. They prevent malformed arguments.
9. **Mark side effects:** distinguish read-only tools from destructive ones (and require confirmation for the latter).

### Bad vs. Good

**Bad:**
```json
{"name": "search", "description": "Searches.", "parameters": {"type": "object", "properties": {"q": {"type": "string"}}}}
```

**Good:**
```json
{
  "name": "course_search",
  "description": "Full-text search over the Harness Engineering course READMEs. Use to find which module/subtopic covers a concept. Returns up to `limit` results with module, subtopic, title, and a 200-character snippet, ordered by relevance. Does not search submissions.",
  "parameters": {
    "type": "object",
    "properties": {
      "query": {"type": "string", "description": "Keywords or a natural language question, e.g. 'rotary position embeddings'"},
      "limit": {"type": "integer", "minimum": 1, "maximum": 20, "default": 5}
    },
    "required": ["query"],
    "additionalProperties": false
  }
}
```

### Evaluating Tools

Build realistic tasks, run an agent with your tools, and analyze the transcripts: Which tools were misused? Which calls were redundant? Where did the agent get confused? Then refine the descriptions. Models can also help improve tool descriptions from transcripts.

## Practice

### 🧪 Lab 1: Description Ablation

Give a model 6 tools with minimal descriptions, then with detailed descriptions. On 20 tasks, measure the correct tool selection and argument validity.

### 🧪 Lab 2: Output Design

Build a `search_files` tool that returns (a) full file contents, and (b) concise results with paths + line snippets + pagination. Compare the tokens consumed and the task success rate on 10 code-search tasks over a repository.

### ✍️ Exercise

Redesign this toolset for a todo app: `get_all_todos()`, `get_todo(id)`, `update_todo(id, data)`, `delete(id)`, `add(text)`.

## Key Takeaways

- Tool definitions are prompts: name, describe, and type them carefully.
- Prefer fewer, workflow-level tools with concise, paginated outputs.
- Use strict schemas, actionable errors, and explicit side-effect labels.

## References

- Anthropic (2025). *Writing effective tools for agents — with agents* (engineering blog).
- Anthropic, *Tool use best practices* (docs).
