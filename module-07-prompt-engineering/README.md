# Module 7: Prompt Engineering

**Estimated effort:** 15 hours · **Prerequisites:** Module 6 (Module 5 recommended)

## Overview

A prompt is a program written in natural language, executed by a probabilistic interpreter. This module teaches you to write prompts that are clear, robust, and testable: from the anatomy of a good prompt to few-shot design, system prompts, reasoning, structured outputs, chaining, reusable templates, failure modes, and systematic iteration with evals. These techniques work across Claude, ChatGPT, Gemini, and open models.

## Learning Objectives

- Structure prompts with clear task, context, constraints, examples, and output format.
- Choose between zero-shot and few-shot prompting and design effective examples.
- Write system prompts that define roles, rules, and behavior.
- Elicit and control reasoning in standard and reasoning models.
- Obtain reliable structured outputs (JSON, XML, Markdown tables).
- Decompose complex tasks into prompt chains.
- Build a versioned prompt library with templates.
- Diagnose and fix common failure modes.
- Iterate on prompts using test sets and metrics instead of intuition.

## Contents

| # | Subtopic | Type |
|---|---|---|
| 01 | [Anatomy of a Prompt](01-anatomy-of-a-prompt/) | 📖 🧪 |
| 02 | [Zero-Shot and Few-Shot Prompting](02-zero-shot-and-few-shot-prompting/) | 📖 🧪 |
| 03 | [Roles and System Prompts](03-roles-and-system-prompts/) | 📖 🧪 |
| 04 | [Chain-of-Thought and Reasoning Prompts](04-chain-of-thought-and-reasoning-prompts/) | 📖 🧪 |
| 05 | [Structured Output Prompting](05-structured-output-prompting/) | 📖 🧪 |
| 06 | [Prompt Chaining](06-prompt-chaining/) | 📖 🧪 |
| 07 | [Prompt Templates and Libraries](07-prompt-templates-and-libraries/) | 📖 🧪 |
| 08 | [Common Failure Modes](08-common-failure-modes/) | 📖 🧪 |
| 09 | [Prompt Iteration and Testing](09-prompt-iteration-and-testing/) | 📖 🧪 |

## 🛠️ Module Assignment: Code Review Assistant Prompt Pipeline

Build a prompt pipeline in `submissions/module-07-prompt-engineering/` that reviews a Git diff and produces structured feedback:

1. **Chain:** (a) summarize the change, (b) find bugs and risks, (c) suggest improvements, (d) produce a final JSON report with severity levels.
2. A **system prompt** defining the reviewer's role, standards, and tone.
3. **Few-shot examples** for the bug-finding step.
4. Output validated against a **JSON Schema**.
5. A **test set** of 15 diffs (with planted bugs) and an evaluation script measuring bug recall, false-positive rate, and schema validity.
6. Evidence of iteration: at least **three prompt versions** with metrics for each, stored in a `prompts/` folder with version history.
7. Run it with at least two different models (free APIs or local), and compare.

You may run steps manually in a chat UI for prototyping, but the final version must run from a script using a free API (Gemini, Groq, OpenRouter) or a local model (Ollama).

## Recommended Resources

- Anthropic, [Prompt engineering overview](https://docs.claude.com/en/docs/build-with-claude/prompt-engineering/overview) and the interactive prompt engineering tutorial.
- OpenAI, *Prompt engineering guide* and model-specific prompting guides.
- Google, *Prompting strategies* for Gemini and the *Prompt Engineering* whitepaper (Lee Boonstra, 2024).
- Schulhoff, S. et al. (2024). *The Prompt Report: A Systematic Survey of Prompting Techniques*. arXiv:2406.06608.

## Solutions

See [solutions/](solutions/).
