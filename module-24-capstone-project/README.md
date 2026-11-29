# Module 24: Capstone Project, DevMentor

**Estimated effort:** 40 hours · **Prerequisites:** Modules 7–16 (17–22 strongly recommended)

## DevMentor: A Multimodal Agentic Study Assistant

**DevMentor** is a personal AI mentor for software engineering students. It knows your course materials and your code, tutors you Socratically, reviews your work, quizzes you with spaced repetition, explains diagrams and screenshots, generates audio summaries, and acts on your behalf through tools, all inside a harness you designed and evaluated.

The capstone integrates every major topic of the course:

| Course topic | Where it appears in DevMentor |
|---|---|
| Math & transformers (1–5) | Model selection rationale; the explanations of the theory it teaches you |
| Prompt & context engineering (7–8) | Tutor system prompt; memory; compaction |
| Assistant features & skills (9) | DevMentor ships as a Claude Skill + MCP server for use inside Claude, too |
| APIs (10) | Provider-agnostic model gateway |
| Tools & MCP (11) | Course, code, quiz, and calendar tools; its own MCP server |
| RAG (12) | Course + papers + your notes knowledge base with citations |
| Agents (13) | Planning a study session; a code-review agent; sub-agents |
| Harness engineering (14) | Sandbox, permissions, guardrails, tracing, recovery |
| AI-assisted development (15) | Built with Claude Code, spec-driven |
| Evals (16) | Eval suite + CI gate |
| Fine-tuning (17) | *Optional:* a small fine-tuned quiz/feedback model |
| Local models (18) | Fully local mode for private data |
| Generative media (19) | Audio summaries (TTS), diagram/screenshot understanding (VLM) |
| Automation (20) | Weekly study digest |
| Deployment (21) | Web app deployed with monitoring |
| Safety & ethics (22) | Threat model, red team, system card |
| Careers (23) | It becomes your flagship portfolio project |

## Contents

| # | Section |
|---|---|
| 01 | [DevMentor Specification](01-devmentor-specification/) |
| 02 | [Milestones](02-milestones/) |
| 03 | [Reference Architecture](03-reference-architecture/) |
| 04 | [Evaluation and Final Presentation](04-evaluation-and-final-presentation/) |

## Deliverables

All in `submissions/module-24-capstone-project/` (or a separate public repository linked from there), delivered as **one PR per milestone** for review.

1. `SPEC.md`, `ARCHITECTURE.md` (with ADRs), `AGENTS.md`/`CLAUDE.md`.
2. Source code with tests, Docker setup, and CI (tests + eval gate).
3. An eval suite and an eval report.
4. A red-team report and a system card.
5. A deployed demo (or a recorded demo if deployment isn't possible) + a 5-minute video.
6. A final write-up (blog-post style) for your portfolio.

## Solutions

See [solutions/](solutions/) for a reference architecture walkthrough and a review checklist. There is no single correct implementation.
