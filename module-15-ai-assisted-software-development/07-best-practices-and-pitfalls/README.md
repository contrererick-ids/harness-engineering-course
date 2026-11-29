# Best Practices and Pitfalls

## Learning Objectives

- Adopt professional habits for AI-assisted development.
- Recognize productivity, quality, security, and learning pitfalls.
- Keep developing your own skills while using AI heavily.

## Theory

### Best Practices

1. **You own the code.** AI writes; you understand, review, and take responsibility.
2. **Give context:** CLAUDE.md/AGENTS.md, specs, examples of good code in the repository, and the exact error output.
3. **Small, verifiable steps:** one task per session; commit often; keep the diffs reviewable.
4. **Verification loops:** tests, linters, type checkers, and screenshots for UI work.
5. **Plan before big changes;** clear the context between unrelated tasks.
6. **Course-correct early:** interrupt as soon as the agent heads the wrong way.
7. **Use version control as your safety net:** branches, checkpoints, and easy reverts.
8. **Secure by default:** sandboxing, no secrets in prompts, dependency verification.
9. **Measure your real productivity:** a randomized controlled trial by METR (2025) found that experienced open-source developers were *slower* with AI tools on their own mature repositories, despite believing they were faster. Gains depend on the task, the tool, and your skill at using it.

### Pitfalls

| Pitfall | Mitigation |
|---|---|
| Accepting code you don't understand | Ask for explanations; rewrite critical parts yourself |
| Giant AI-generated PRs | Split work; cap the PR size |
| Hallucinated APIs/packages | Verify imports and docs; lockfiles; dependency review |
| Security regressions | Security review checklist; SAST tools; secrets scanning |
| Skill atrophy | Deliberate practice without AI (see below) |
| Context drift in long sessions | `/clear`, `/compact`, progress notes |
| Over-reliance on one vendor | Keep workflows tool-agnostic (AGENTS.md, MCP, specs) |
| License and IP issues | Follow your organization's policy; check for verbatim copies |

### Learning While Using AI (Important for Students)

Research suggests that using AI to *produce answers* can reduce learning, while using it as a *tutor* can enhance it (e.g., Bastani et al., 2024, on high school math with GPT-4). Strategies:

- **Attempt first, then compare** with the AI's solution.
- Ask for **hints and explanations**, not full solutions, when learning.
- **Explain the AI's code back** in your own words.
- Do regular **"no-AI" practice sessions** (algorithms, debugging).
- Use AI to **quiz you**.

## Practice

### 🧪 Lab: Personal Productivity Experiment

For two weeks, log your tasks: estimated time without AI, actual time with AI, quality issues found later, and what you learned. Analyze the data: where did AI help most, and where did it slow you down?

### ✍️ Exercise

Write your personal "AI coding rules" (≤ 15 rules) and add them to your global `~/.claude/CLAUDE.md` or equivalent.

## Key Takeaways

- Professional AI-assisted development = context + small steps + verification + ownership.
- Measure your real productivity; perceived speedups can mislead.
- Protect your learning: use AI as a tutor, and practice without it.

## References

- METR (2025). *Measuring the Impact of Early-2025 AI on Experienced Open-Source Developer Productivity*. arXiv:2507.09089.
- Bastani, H. et al. (2024). *Generative AI Can Harm Learning*. SSRN.
- Anthropic, *Claude Code best practices*.
