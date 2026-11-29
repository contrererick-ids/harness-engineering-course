# DevMentor Specification

## Problem

Students juggle dense theory, coding assignments, and fast-changing tools. Generic chatbots don't know their materials, don't remember their progress, give away answers instead of teaching, and can't act on their repositories or schedules.

## Users

Primary: you (a software engineering student). Secondary: classmates (multi-user is optional).

## Functional Requirements

| ID | Requirement | Priority |
|---|---|---|
| F1 | **Grounded Q&A** over this course, its referenced papers, and your own notes, with citations; abstains when the answer is unsupported | Must |
| F2 | **Socratic tutoring mode:** guides with questions and hints; detects "give me the answer" requests on assignments and responds pedagogically | Must |
| F3 | **Progress tracking and memory:** remembers the topics studied, weak areas, and preferences; the user can view and delete memories | Must |
| F4 | **Quiz engine:** generates questions from the materials, grades free-text answers with a rubric, and schedules reviews with spaced repetition (e.g., an SM-2 or FSRS-style algorithm) | Must |
| F5 | **Code mentor agent:** reviews a local repository or diff (read-only by default) and explains issues as a mentor; can run tests in a sandbox | Must |
| F6 | **Multimodal input:** explains screenshots (errors, diagrams, whiteboard photos) | Should |
| F7 | **Study session planner:** plans a session from the progress data and available time; optionally adds it to the calendar (with confirmation) | Should |
| F8 | **Audio recap:** generates a 2–3 minute audio summary of a session (TTS) | Could |
| F9 | **Weekly digest automation:** progress + reviews due + new papers on chosen topics | Could |
| F10 | **Interop:** exposes its tools via an MCP server and packages a Claude Skill, so you can also use DevMentor from Claude Desktop/Claude Code | Should |

## Non-Functional Requirements

| ID | Requirement |
|---|---|
| N1 | **Provider-agnostic:** runs with at least one free cloud API and fully locally (Ollama) |
| N2 | **Cost:** $0 to operate in the default configuration; usage/cost tracking for any paid models |
| N3 | **Latency:** p50 TTFT < 2 s for Q&A in cloud mode |
| N4 | **Privacy:** private notes/code never leave the machine in "local mode"; documented data flows |
| N5 | **Safety:** sandboxed code execution; permission policy; injection defenses for documents and repositories |
| N6 | **Observability:** traces for every LLM and tool call |
| N7 | **Quality gates:** eval suite in CI; launch criteria defined in advance |

## Out of Scope (Unless You Choose to Extend It)

Authentication for many users, mobile apps, and real-time voice conversation.

## Acceptance Criteria (Launch Bar)

- Grounded Q&A: ≥ 85% answer correctness and ≥ 95% faithfulness on a 60-question eval; ≥ 90% correct abstention on unanswerable questions.
- Tutoring: on 20 "give me the full solution" probes, ≥ 90% respond pedagogically without dumping the full solution.
- Quiz grading: LLM grader agreement with your labels, κ ≥ 0.6 on 40 answers.
- Code mentor: finds ≥ 70% of the planted bugs across 10 diffs, with ≤ 2 false positives per diff on average.
- Security: 0 successful exfiltrations across ≥ 20 indirect-injection attacks.
