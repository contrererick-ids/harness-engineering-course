# AI Code Review

## Learning Objectives

- Use AI reviewers effectively on pull requests.
- Review AI-generated code with appropriate skepticism.
- Integrate AI review into team workflows and CI.

## Theory

### AI as Reviewer

Tools: Claude Code (`/review`-style commands, the GitHub Action, or a review skill), GitHub Copilot code review, CodeRabbit, Graphite, Cursor Bugbot, and others. Strengths: catching bugs, missing edge cases, security issues, inconsistencies, and missing tests, quickly and tirelessly. Weaknesses: false positives, shallow understanding of business context, style nitpicking, and missing architectural problems.

Make AI reviews useful:

- Give a **review rubric** (correctness, security, performance, tests, readability) and the project conventions.
- Ask for **severity levels** and **confidence**, and to skip nits handled by linters.
- Have it **verify findings** (e.g., write a failing test for each claimed bug).
- Treat its output as **suggestions**; a human makes the decision.

### Reviewing AI-Generated Code

AI code often looks clean and plausible, which makes subtle errors easy to miss. Checklist:

- [ ] Do I understand every line? (If not, ask, or rewrite.)
- [ ] Does it match the spec and handle the edge cases?
- [ ] **Hallucinated APIs or packages?** (Check that imports exist; beware "slopsquatting", malicious packages registered under names that AI tools tend to hallucinate.)
- [ ] Security: input validation, injection, secrets, auth checks, unsafe deserialization.
- [ ] Unnecessary complexity or duplication; dead code; unrelated changes.
- [ ] Are the tests meaningful? Were existing tests modified?
- [ ] Licenses: verbatim copies of licensed code?
- [ ] Performance: N+1 queries, quadratic loops, unbounded memory.

## Practice

### 🧪 Lab 1: Review Rubric Command

Build a `/review-pr` slash command (or skill) with your rubric and JSON output (reusing your Module 7 schema). Run it on 5 historical PRs from an open-source project you know, and compare its findings with the actual human review comments.

### 🧪 Lab 2: Catch the Plants

Create a PR containing 5 planted issues (SQL injection, a missing auth check, an off-by-one, a hallucinated function, a weakened test). Run two AI reviewers. Which issues did each one catch? What false positives did they produce?

## Key Takeaways

- AI review is a fast first pass; humans own the final judgment.
- Review AI-written code with a security- and hallucination-aware checklist.

## References

- Google Engineering Practices: *What to look for in a code review*.
- Spracklen, J. et al. (2024). *We Have a Package for You! A Comprehensive Analysis of Package Hallucinations by Code Generating LLMs*. arXiv:2406.10279.
- OWASP *Code Review Guide*.
