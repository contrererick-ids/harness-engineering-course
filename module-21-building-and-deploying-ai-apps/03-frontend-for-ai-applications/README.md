# Frontend for AI Applications

## Learning Objectives

- Build streaming chat UIs.
- Apply UX patterns specific to AI: citations, uncertainty, feedback, stop/regenerate, and error states.
- Design for trust and transparency.

## Theory

### AI UX Patterns

| Pattern | Why |
|---|---|
| Streaming text with a typing indicator | Perceived speed |
| **Stop** and **regenerate** buttons | User control |
| **Citations** with previews | Trust and verification |
| Feedback (👍/👎 + optional comment) | Quality signal for evals |
| Clear error and rate-limit messages | Graceful failure |
| "AI-generated" disclosure and limitations notice | Honesty; regulatory compliance |
| Suggested prompts / empty-state examples | Discoverability |
| Editable/copyable outputs; Markdown + code rendering | Usability |
| Show the agent's progress (steps, tools) for long tasks | Transparency |

### Streaming Client (Vanilla JS)

```js
async function ask(question, onToken, onCitations) {
  const res = await fetch("/ask", { method: "POST", headers: { "Content-Type": "application/json" },
                                    body: JSON.stringify({ question }) });
  const reader = res.body.getReader(); const decoder = new TextDecoder(); let buf = "";
  while (true) {
    const { value, done } = await reader.read(); if (done) break;
    buf += decoder.decode(value, { stream: true });
    const events = buf.split("\n\n"); buf = events.pop();
    for (const e of events) {
      const data = JSON.parse(e.replace(/^data: /, ""));
      if (data.type === "token") onToken(data.text);
      if (data.type === "citations") onCitations(data.items);
    }
  }
}
```

(`EventSource` only supports GET; use `fetch` streaming for POST bodies.) Frameworks like the **Vercel AI SDK** (`useChat`) handle this in React/Next.js. Sanitize the rendered Markdown (to prevent XSS from model output).

## Practice

### 🧪 Lab: Build the Assignment Frontend

Implement the UI with streaming, citation chips (with hover previews), stop, regenerate, feedback, Markdown rendering (sanitized), and error states. Test it with slow and failing backends (simulate them).

## Key Takeaways

- AI UIs need streaming, control, citations, feedback, and honest disclosures.
- Treat model output as untrusted HTML: sanitize it.

## References

- Google PAIR *People + AI Guidebook*.
- Vercel AI SDK documentation.
- Microsoft *HAX Toolkit* (Guidelines for Human-AI Interaction).
