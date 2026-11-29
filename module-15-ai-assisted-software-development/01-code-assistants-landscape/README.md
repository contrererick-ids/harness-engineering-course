# Code Assistants Landscape

## Learning Objectives

- Classify AI coding tools by interaction model.
- Identify free and student-friendly options.
- Choose a tool for different development tasks.

## Theory

### Interaction Models

| Category | Examples | Interaction |
|---|---|---|
| **Inline completion** | GitHub Copilot, Codeium/Windsurf, Supermaven, JetBrains AI, Tabnine | Ghost text as you type |
| **IDE chat + edits** | Copilot Chat, Continue (open source), JetBrains AI Assistant, Cline, Roo Code | Ask questions, apply diffs |
| **AI-native IDEs** | Cursor, Windsurf, Zed, Kiro, Google Antigravity | Deep codebase context, multi-file agent mode |
| **Terminal agents** | **Claude Code**, OpenAI Codex CLI, Gemini CLI, Aider, OpenCode, Amp | Agent works in your repository via shell and file tools |
| **Cloud/background agents** | Claude Code on the web, Codex cloud, Copilot coding agent, Jules, Devin | Assign a task or issue; the agent works in a VM and opens a PR |
| **App builders** | Claude Artifacts, v0, Bolt, Lovable, Replit Agent, Firebase Studio | Prompt → running app |

### Student and Free Options (Verify Current Terms)

- **GitHub Copilot**: free tier, plus free Pro access for verified students (GitHub Education).
- **Claude Code**: included with Claude Pro/Max (your plan), with usage limits.
- **Gemini CLI**: free tier with a personal Google account (generous daily limits at the time of writing).
- **Codex CLI**: included with ChatGPT paid plans (and usable with API keys).
- **Open-source agents** (Aider, Continue, Cline, OpenCode) with free APIs or local models (Ollama).

### Choosing

| Task | Tool type |
|---|---|
| Typing boilerplate | Inline completion |
| Understanding unfamiliar code | IDE chat or terminal agent |
| Multi-file feature, refactor, migration | Terminal agent / AI IDE agent mode |
| Well-specified issues while you do other work | Background agents → PR review |
| Quick UI prototype | App builders / Artifacts |

## Practice

### ✍️ Exercise

Install GitHub Copilot (apply for the student benefit) and one open-source assistant (Continue or Cline with a free API or Ollama) in VS Code. Use each for one hour on real coursework, and note three strengths and three weaknesses of each.

## Key Takeaways

- Tools range from autocomplete to autonomous PR-opening agents.
- Match the tool's autonomy to the task's scope and risk.
- Strong free and student options exist; you already have Claude Code via Claude Pro.

## References

- GitHub Education: *GitHub Copilot for students*.
- Tool documentation for each product listed.
