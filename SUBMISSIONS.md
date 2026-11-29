# Submitting Assignments

All graded work (🛠️ **Assignment**) is submitted through **pull requests**, the same way you would contribute to a professional codebase.

## Workflow

1. Update your local `main`:
   ```bash
   git checkout main && git pull
   ```
2. Create a branch for the assignment:
   ```bash
   git checkout -b submission/module-07-prompt-engineering
   ```
3. Put your work in `submissions/module-XX-<name>/`. Use subfolders when an assignment has several parts:
   ```
   submissions/module-07-prompt-engineering/
   ├── README.md          ← Required: summary, how to run, reflections
   ├── prompts/
   └── src/
   ```
4. Commit with clear messages ([Conventional Commits](https://www.conventionalcommits.org/) are recommended):
   ```bash
   git commit -m "feat(module-07): add prompt chaining pipeline"
   ```
5. Push and open a pull request into `main`, using the template that appears automatically.
6. Ask Claude (your instructor) to review the PR. You will get inline comments and a summary that covers correctness, depth of understanding, and suggested improvements.
7. Address the feedback with new commits on the same branch, then merge once the review is approved.

## Submission README Template

Every submission folder must include a `README.md` with:

```markdown
# Module XX — <Assignment Name>

## Summary
What you built or answered, in 3–5 sentences.

## How to Run
Exact commands, environment variables (names only), and dependencies.

## Results
Outputs, screenshots, metrics, or answers.

## Reflection
- What did you learn?
- What was hard?
- What would you do differently?

## AI Usage Disclosure
Which AI tools you used, and for what.
```

## Rules

- **No secrets.** Use `.env` and commit only a `.env.example` file.
- **No large files.** Do not commit model weights, datasets over 10 MB, or virtual environments. Use `.gitignore` and link to the source instead.
- **Reproducibility.** Pin dependencies (`requirements.txt`, `package.json`, `go.mod`).
