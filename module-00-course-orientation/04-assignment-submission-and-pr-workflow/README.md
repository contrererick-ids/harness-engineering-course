# Assignment Submission and Pull Request Workflow

## Learning Objectives

- Submit work using feature branches and pull requests.
- Write descriptions and commit messages that make review effective.
- Respond to code review feedback professionally.

## Theory

### Why Pull Requests?

Pull requests (PRs) are the unit of collaboration in professional software teams. They provide:

- **Traceability:** every change has a description and a history.
- **Review:** another person (here, your instructor) checks correctness and design.
- **Discussion:** feedback lives next to the code it refers to.

Learning to work in small, well-described PRs is a career skill. It is also how you will collaborate with **AI coding agents** in Module 15, which open PRs and respond to review comments.

### Anatomy of a Good PR

| Element | Good practice |
|---|---|
| Title | `feat(module-07): prompt chaining pipeline` |
| Scope | One assignment per PR |
| Description | What, why, how to run, what to focus the review on |
| Size | Small enough to review in about 15 minutes |
| Commits | Logical steps with meaningful messages |

### Responding to Review

- Reply to every comment, either with a fix ("Fixed in abc123") or a reasoned disagreement.
- Do not force-push over reviewed commits; add new commits so the review history stays readable.
- Treat review as learning, not judgment.

## Practice

### 🧪 Lab: Your First PR

1. Follow the workflow in [SUBMISSIONS.md](../../SUBMISSIONS.md).
2. Create the Module 0 assignment (see the [module README](../README.md)).
3. Open the PR and ask your instructor to review it.
4. Apply at least one round of feedback.

### ✍️ Exercise: Commit Message Practice

Rewrite these commit messages using Conventional Commits:

1. `stuff`
2. `fixed bug in rag thing`
3. `added files for module 3 + changed readme + fixed typo`

## Key Takeaways

- One assignment = one branch = one PR.
- Clear descriptions make reviews faster and better.
- Feedback is iterative; respond with commits, not rewrites.

## References

- [About pull requests — GitHub Docs](https://docs.github.com/pull-requests)
- [Conventional Commits](https://www.conventionalcommits.org/)
- [Google Engineering Practices: Code Review](https://google.github.io/eng-practices/review/)
