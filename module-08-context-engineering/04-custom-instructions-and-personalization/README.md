# Custom Instructions and Personalization

## Learning Objectives

- Configure custom instructions, profile preferences, and memory in Claude, ChatGPT, and Gemini.
- Write effective personal instructions.
- Manage privacy settings related to personalization.

## Theory

### Where Personalization Lives

| Product | Features (names vary over time) |
|---|---|
| Claude | Profile preferences (personal instructions), styles, memory across chats, project instructions |
| ChatGPT | Custom instructions / personalization, memory (saved memories + chat history reference), personalities |
| Gemini | Saved info / personal context, Gems, memory from past chats |

These are injected into the context (usually the system prompt) on each conversation. They count against the window.

### Writing Good Personal Instructions

Include:

- **Who you are:** "Software engineering student (intermediate–advanced in Python, Go, TypeScript, C, Java)."
- **How you want answers:** "Lead with the answer, then the explanation. Use code examples. Mention trade-offs."
- **Language rules:** "Reply in Spanish unless I write in English; keep technical terms in English."
- **Learning preferences:** "When I'm studying, ask me a follow-up question to check my understanding."
- **What to avoid:** phrased positively when possible ("Be concise; skip introductions and summaries").

Avoid stuffing everything in: every instruction applies to *every* chat. Put task-specific instructions in Projects instead (subtopic 05).

### Styles

Some assistants let you define reusable writing styles (e.g., "Concise", "Explanatory", or custom styles learned from samples of your writing). Use them to switch modes quickly.

### Privacy Controls

Check and decide on: memory on/off, "use my chats to improve models" settings, temporary/incognito chats (no memory, no history), and memory review/deletion.

## Practice

### 🧪 Lab 1: Configure Your Assistants

Write your personal instructions (≤ 200 words) and configure them in Claude and at least one other assistant. Ask the same 5 questions before and after, and document the differences.

### 🧪 Lab 2: Memory Audit

Enable memory in one assistant for a week of studying. Then review what it remembered: what is useful, what is wrong, and what you would not want stored. Clean it up.

### ✍️ Exercise

Write two styles: "Exam prep" (quizzing, Socratic) and "Code reviewer" (strict, structured). Test each on a sample request.

## Key Takeaways

- Personal instructions are a system prompt that applies to every chat, so keep them short and general.
- Use projects and styles for task-specific context.
- Review memory and privacy settings regularly.

## References

- Claude Help Center: *Personal preferences*, *Styles*, *Memory*.
- OpenAI Help: *Custom instructions* and *Memory FAQ*.
- Gemini Help: *Saved info* and *Personal context*.
