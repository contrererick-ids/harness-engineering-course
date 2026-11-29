# Projects, Custom GPTs and Gems

## Learning Objectives

- Compare Claude Projects, ChatGPT Projects and custom GPTs, and Gemini Gems.
- Build a reusable assistant with instructions, knowledge, and capabilities.
- Share and maintain custom assistants.

## Theory

### Comparison

| Feature | Claude Projects | ChatGPT Projects | Custom GPTs | Gemini Gems |
|---|---|---|---|---|
| Purpose | Workspace + knowledge + instructions | Workspace with files and memory | Shareable custom assistant | Custom assistant |
| Instructions | ✓ | ✓ | ✓ | ✓ |
| Knowledge files | ✓ (RAG when large) | ✓ | ✓ | ✓ (Drive files) |
| Actions / tools | Via connectors/MCP and Skills | Via apps/connectors | Actions (OpenAPI), apps | Google ecosystem extensions |
| Sharing | Team/organization plans | Some sharing | GPT Store / link | Sharing links |

(Feature matrices change; verify them in each help center.)

### Designing a Custom Assistant

1. **Name and purpose:** one sentence.
2. **Instructions:** use your system prompt skills (Module 7.03): identity, goals, scope, rules, style, output format.
3. **Conversation starters:** 3–4 example prompts that show what it can do.
4. **Knowledge:** curated, clean, deduplicated files (Module 8.05).
5. **Capabilities:** web search, code execution, image generation, connectors.
6. **Test set:** 10–20 prompts, including edge cases and misuse.

### Custom GPT Actions (Concept)

Actions let a GPT call external APIs described by an **OpenAPI schema**: a precursor to tool use (Module 11) and MCP. Example use: a GPT that queries a weather API or your own backend.

### Maintenance

- Version your instructions in Git (Module 7.07).
- Update the knowledge files when sources change.
- Re-run the test set after every change.

## Practice

### 🧪 Lab 1: Build the Course Tutor Three Ways

Create a course tutor as a Claude Project, a Gemini Gem, and (if your plan allows) a ChatGPT Project or GPT, using the same instructions and knowledge files. Run your 10-prompt test set on each and compare the results.

### 🧪 Lab 2: Interview Coach Gem/GPT

Create an assistant that runs mock technical interviews (algorithms + system design) at a configurable difficulty level, gives feedback with a scoring rubric, and tracks topics to review. Use it for one 30-minute session.

## Key Takeaways

- Custom assistants package instructions, knowledge, and capabilities for reuse.
- Treat them like products: purpose, tests, versioning, maintenance.

## References

- Claude Help Center: *Projects*.
- OpenAI Help: *Creating a GPT*, *GPT Actions*.
- Gemini Help: *Gems*.
