# Artifacts and Canvas

## Learning Objectives

- Explain what Artifacts (Claude) and Canvas (ChatGPT, Gemini) are and when they appear.
- Create documents, code, diagrams, and interactive apps in a side panel.
- Iterate on artifacts with targeted edit requests, and share or publish them.

## Theory

### What They Are

A **side panel** that holds substantial, self-contained content separately from the chat:

| Content type | Examples |
|---|---|
| Documents | Reports, essays, READMEs (Markdown) |
| Code | Scripts, components, snippets |
| Web pages / apps | HTML + CSS + JS, React components, small games, dashboards, calculators |
| Diagrams | Mermaid flowcharts, SVG graphics |

**Claude Artifacts** render code into live, interactive apps. Features evolve and may include publishing/sharing links, remixing other people's artifacts, and **AI-powered apps**, which are artifacts that call Claude themselves, so the app can use AI at runtime. **ChatGPT Canvas** and **Gemini Canvas** offer editable documents and code with inline editing, previews, and sharing.

### When to Use Them

- Content longer than a few paragraphs that you will **edit iteratively**.
- Code that you want to **see running** (UI prototypes, visualizations).
- Deliverables you will **export** or share.

### Iteration Techniques

1. Start with a clear spec: purpose, users, features, and style constraints.
2. Request **targeted changes**: "Change only the color scheme to dark mode; keep everything else."
3. Select a passage (in Canvas, or by quoting it in Claude) and ask for a local edit.
4. Ask for **versions** and compare them; revert when needed.
5. When an artifact grows complex, **move it to a real repository** and continue with a coding agent (Module 15).

### Limitations

- Sandboxed: limited or no access to external APIs, storage, or arbitrary libraries (each product whitelists some CDNs/libraries).
- Not a production deployment platform.
- Long artifacts can be truncated or partially rewritten; check the diffs.

## Practice

### 🧪 Lab 1: Learning Tool Artifact

Prompt (Claude):

> Create an interactive single-page React app that visualizes scaled dot-product attention. The user types a short sentence; the app tokenizes by whitespace, assigns random 4-dimensional Q/K/V vectors (with a "regenerate" button), and shows the attention matrix as a heatmap with a causal-mask toggle and a temperature slider. Include an explanation panel.

Iterate at least five times (features, bug fixes, styling). Save the final code to your submission.

### 🧪 Lab 2: Canvas Writing

In ChatGPT or Gemini Canvas, draft a 1-page explanation of RoPE. Use inline editing to (a) simplify one paragraph, (b) add a code example, and (c) adjust the reading level. Compare the experience with Claude Artifacts.

### 🧪 Lab 3: Diagram

Ask for a Mermaid sequence diagram of the RLHF pipeline (Module 5). Fix any errors.

## Key Takeaways

- Artifacts and Canvas turn chat output into editable, runnable deliverables.
- Iterate with precise, scoped change requests.
- Graduate complex artifacts to real projects.

## References

- Claude Help Center: *What are artifacts and how do I use them?*
- OpenAI Help: *Canvas*.
- Gemini Help: *Canvas in Gemini Apps*.
