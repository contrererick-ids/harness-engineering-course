# AI-Assisted Testing and Debugging

## Learning Objectives

- Generate meaningful tests (unit, property-based, integration, E2E) with AI.
- Debug systematically with AI: reproduce, hypothesize, instrument, fix, verify.
- Avoid the classic AI testing traps.

## Theory

### Test Generation

AI is excellent at enumerating edge cases and writing boilerplate test code. Ask for:

- **Behavior-focused tests** derived from the spec, not from the implementation (otherwise the tests encode the bugs).
- **Edge cases:** empty inputs, unicode, boundaries, concurrency, error paths.
- **Property-based tests** (Hypothesis/fast-check): "for all valid inputs, decode(encode(x)) == x".
- **E2E tests** with Playwright for web flows.

Traps:

1. **Tautological tests** that assert whatever the code currently does.
2. **Over-mocking**, so the tests pass while real integrations fail.
3. **Tests modified to pass:** agents sometimes "fix" tests instead of the code. Forbid it explicitly and review the test diffs.
4. **Coverage theater:** high coverage with weak assertions. Use mutation testing (mutmut, Stryker) to check the assertion quality.

### Debugging Loop

```
1. Reproduce: minimal failing case (a test)
2. Gather evidence: stack traces, logs, inputs, recent diffs (git bisect)
3. Hypothesize: ask the AI for ranked hypotheses with the evidence for each
4. Instrument: add logging/assertions to test the top hypothesis
5. Fix the root cause, not the symptom
6. Verify: the failing test now passes; the full suite passes; add a regression test
```

Give the agent the **full error output**, the relevant code, and what you expected vs. what happened. For performance issues, give it profiler output. Ask "what else could cause this?" to avoid premature fixation.

## Practice

### 🧪 Lab 1: Mutation-Tested AI Tests

Have an agent write tests for a module of your Module 12 project. Run mutation testing (`mutmut` for Python). Iterate with the agent until the mutation score exceeds 80%. Report the before/after numbers.

### 🧪 Lab 2: Bug Hunt

Plant three subtle bugs (off-by-one, a race condition, wrong unicode handling) in a copy of a project. Debug each one with Claude Code using the loop above, *without* telling it where the bugs are. Record how many steps each took.

### 🧪 Lab 3: Property-Based Tests

Write Hypothesis property tests (AI-assisted) for your BPE tokenizer from Module 4 (`decode(encode(s)) == s` for arbitrary unicode strings).

## Key Takeaways

- Generate tests from specs, check them with mutation testing, and never let agents weaken tests silently.
- Debug with evidence and ranked hypotheses; fix root causes; add regression tests.

## References

- Hypothesis documentation; Playwright documentation; mutmut / Stryker.
- Zeller, A. *Why Programs Fail* (systematic debugging).
