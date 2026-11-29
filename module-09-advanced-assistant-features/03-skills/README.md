# Skills

## Learning Objectives

- Explain what Agent Skills are and how progressive disclosure works.
- Use built-in skills in Claude (e.g., document creation for Word, Excel, PowerPoint, PDF).
- Author, test, and share a custom skill with `SKILL.md`, scripts, and resources.
- Compare skills with custom instructions, projects, MCP, and sub-agents.

## Theory

### What Is a Skill?

An **Agent Skill** is a folder that packages expertise for a task: instructions, scripts, templates, and reference material. Claude loads it **only when relevant**. Anthropic introduced Agent Skills in October 2025 for the Claude apps, Claude Code, the Claude Agent SDK, and the API, and published the format as an open specification so other agent tools can adopt it.

```
pdf-report-skill/
├── SKILL.md            ← required: YAML front matter + instructions
├── reference.md        ← optional: detailed docs, loaded only if needed
├── templates/
│   └── report.html
└── scripts/
    └── build_report.py ← optional: code the agent can execute
```

### `SKILL.md` Format

```markdown
---
name: study-flashcards
description: Converts lecture notes or course READMEs into Anki-compatible flashcards (CSV). Use when the user asks for flashcards, spaced-repetition cards, or exam review cards from notes or documents.
---

# Study Flashcards

## When to use
The user provides notes, a README, or a document and wants review cards.

## Procedure
1. Identify the key concepts, section by section.
2. Write 1 card per concept; prefer "why/how" questions over definitions.
3. Validate the cards with `scripts/validate_cards.py` (checks for duplicates and length).
4. Output a CSV with the columns: question, answer, tags.

## Quality rules
- Answers ≤ 40 words.
- Never invent facts that are not in the source.
- Tag each card with the module/section name.

## Examples
See `examples.md` for good and bad cards.
```

The **`name`** and **`description`** are the most important lines: the agent reads only these at first and uses the description to decide when to load the skill. Write the description to say **what it does and when to use it**, including the trigger phrases.

### Progressive Disclosure

1. **Level 1 (always loaded):** the name + description of every installed skill. A few dozen tokens each.
2. **Level 2 (when triggered):** the full `SKILL.md` body.
3. **Level 3 (as needed):** extra files (references, templates) and scripts that the agent reads or executes.

Many skills can be installed without bloating the context, which is the context engineering principle from Module 8 in practice.

### Skills vs. Other Mechanisms

| Mechanism | Best for |
|---|---|
| Custom instructions | Preferences that apply to every chat |
| Project instructions/knowledge | Context for one body of work |
| **Skills** | Reusable *procedures* and expertise, loaded on demand, portable across apps |
| MCP servers / connectors | Access to external **tools and data** (Module 11) |
| Sub-agents | Delegating a task to a separate context (Module 13) |

Skills and MCP complement each other: MCP gives the agent *capabilities* (e.g., query your database); a skill teaches it *how* to do a task well (e.g., your team's reporting procedure using that database).

### Using Skills in Claude

- **Built-in skills** (Anthropic-provided) power features like creating and editing `.docx`, `.xlsx`, `.pptx`, and `.pdf` files. They require code execution to be enabled.
- **Custom skills:** upload a zipped skill folder in the app's settings (capabilities/skills section), or place it in `~/.claude/skills/` or `.claude/skills/` for Claude Code. Organizations can provision skills to everyone.
- **Plugins** (Claude Code) bundle skills, commands, sub-agents, hooks, and MCP servers into installable packages from marketplaces (Module 15).

### Security

Skills can include executable code. **Only install skills from trusted sources**, and read every file first, as you would with any software dependency. A malicious skill can instruct the agent to exfiltrate data.

### Authoring Best Practices

1. **Concise `SKILL.md`:** the agent is smart. Include what it *wouldn't* know (your conventions, gotchas, exact commands).
2. **Specific description** with triggers.
3. **Push details into reference files** and point to them from `SKILL.md`.
4. **Use scripts for deterministic steps** (validation, conversions). They are more reliable than having the model regenerate code each time.
5. **Include examples** of good output.
6. **Test with real tasks** and iterate: observe where the agent goes wrong and update the skill.
7. Anthropic provides a **skill-creator** skill that helps you author and evaluate new skills interactively.

## Practice

### 🧪 Lab 1: Use Built-In Skills

With Claude Pro (code execution enabled): (a) ask for a 5-slide PowerPoint presentation summarizing Module 5, (b) an Excel workbook with a study schedule and formulas, (c) a Word document of your Module 6 decision guide. Inspect the files for quality.

### 🧪 Lab 2: Author Your First Skill (Assignment Part 1)

Create the `study-flashcards` skill above (or your own idea), with:

- `SKILL.md` with a precise description.
- `scripts/validate_cards.py` that checks the CSV format, duplicates, and answer length.
- `examples.md` with good and bad cards.

Zip the folder, upload it to Claude, and test it with three different notes files. Then install the same folder in Claude Code (`.claude/skills/`) and test it there.

### 🧪 Lab 3: Trigger Tests

Write 10 prompts: 5 that *should* trigger your skill and 5 that *should not*. Measure the trigger accuracy and refine the description.

### ✍️ Exercise

Read two skills from Anthropic's public skills repository ([github.com/anthropics/skills](https://github.com/anthropics/skills)). Identify how they use progressive disclosure and scripts.

## Key Takeaways

- Skills = folders of instructions + resources + scripts, loaded on demand through progressive disclosure.
- The description decides when a skill is used; write it carefully.
- Treat third-party skills as code: review them before installing.

## References

- Anthropic (2025). *Introducing Agent Skills* and *Equipping agents for the real world with Agent Skills* (engineering blog).
- Claude Docs: *Agent Skills overview* and *Skill authoring best practices*.
- [Agent Skills specification](https://agentskills.io/) and [anthropics/skills](https://github.com/anthropics/skills) repository.
