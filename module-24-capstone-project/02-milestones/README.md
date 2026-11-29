# Milestones

Each milestone ends with a **pull request** for review. Suggested effort: ~40 hours in total.

| # | Milestone | Effort | Contents | Done when |
|---|---|---|---|---|
| M0 | Spec & design | 4 h | `SPEC.md` refined, `ARCHITECTURE.md`, ADRs, eval plan with launch criteria, threat model draft | Reviewed and approved |
| M1 | Skeleton & gateway | 4 h | Repository, CI, Docker, model gateway (cloud + Ollama), tracing, `AGENTS.md`/`CLAUDE.md` | A "hello" request is traced end to end with both backends |
| M2 | Knowledge base | 6 h | Ingestion (course, papers, notes), hybrid retrieval + reranking, grounded answers with citations, retrieval evals | Q&A launch criteria met on the dev set |
| M3 | Tutor & memory | 5 h | Socratic tutor system prompt, mode switching, long-term memory with user controls, compaction | Tutoring probes pass; memory recall test passes |
| M4 | Quiz engine | 5 h | Question generation, rubric grading, spaced repetition scheduler, judge calibration | κ ≥ 0.6; scheduler unit tests pass |
| M5 | Code mentor agent | 6 h | Read-only repository tools, sandboxed test runner, permission policy, mentor-style review output | Planted-bug eval meets the target |
| M6 | Multimodal & extras | 4 h | Screenshot explanation, session planner (calendar with confirmation), audio recap, weekly digest, MCP server + Skill | Each feature has at least 5 eval cases |
| M7 | Hardening & launch | 6 h | Red team + mitigations, system card, deployment + monitoring, final eval report, demo video, write-up | All launch criteria met (or deviations documented) |

## Working Method

- Use **Claude Code** (or another agent) with spec-driven development (Module 15.04): spec → tests → implementation.
- Keep a `PROGRESS.md` updated at each session (Module 13.04).
- Every feature ships with eval cases. CI blocks regressions.
- Record notable agent successes and failures for your final write-up.
