# Harness Engineering: Mastering Artificial Intelligence

> A theory-to-practice course on how modern AI works and how to get the most out of it: mathematics, deep learning, large language models, prompt and context engineering, APIs, agents, harnesses, local models, generative media, and production AI systems.

## About This Course

In this course, **harness engineering** means everything you build *around* a model so that it does useful work reliably: system prompts, context, tools, memory, agent loops, guardrails, evaluations, and the workflows that connect them. This repository uses the term in a broad sense. It covers the theory you need to reason about these systems and the hands-on skills you need to use free and paid AI tools at a professional level.

| Item | Value |
|---|---|
| Audience | Software engineering students and developers who already know how to program |
| Prerequisites | Intermediate programming (Python required; JavaScript/TypeScript recommended), Git |
| Balance | ~30% theory, ~70% practice |
| Dedication | ~10 hours per unit of study; each module lists its estimated effort |
| Total effort | ~385 hours (about 39 blocks of 10 hours) |
| Budget | Designed to work with **free tiers** and local models. Paid tools are optional and always marked as such |

## How the Repository Is Organized

```
harness-engineering-course/
├── README.md                     ← You are here
├── SUBMISSIONS.md                ← How to submit assignments through pull requests
├── GLOSSARY.md                   ← Course-wide glossary
├── module-XX-<name>/
│   ├── README.md                 ← Module overview, objectives, effort, module assignment
│   ├── 01-<subtopic>/README.md   ← Theory + activities for each subtopic
│   ├── ...
│   └── solutions/README.md       ← Reference solutions (attempt the work first!)
└── submissions/                  ← Your work goes here (one folder per module)
```

Each subtopic `README.md` follows the same structure:

1. **Learning Objectives**: what you will be able to do.
2. **Theory**: concepts, math, and diagrams.
3. **Practice**: guided exercises, labs, and tasks.
4. **Key Takeaways**: a short summary.
5. **References**: papers, official documentation, and further reading.

Activity labels used throughout the course:

| Label | Meaning |
|---|---|
| 📖 **Reading** | Material to study |
| 🧪 **Lab** | Guided, hands-on exercise |
| ✍️ **Exercise** | Short problem to solve on your own |
| 🛠️ **Assignment** | Graded deliverable submitted via pull request |
| ❓ **Quiz** | Self-check questions (answers in `solutions/`) |
| 💰 **Paid** | Requires a paid plan or paid API credits (always optional) |

## Course Map

| # | Module | Effort |
|---|---|---|
| 0 | [Course Orientation](module-00-course-orientation/) | 6 h |
| 1 | [Mathematical Foundations for AI](module-01-mathematical-foundations/) | 20 h |
| 2 | [Foundations of Artificial Intelligence](module-02-foundations-of-ai/) | 15 h |
| 3 | [Neural Networks and Deep Learning](module-03-neural-networks-and-deep-learning/) | 25 h |
| 4 | [Language Modeling and the Transformer](module-04-language-modeling-and-transformers/) | 25 h |
| 5 | [How Large Language Models Are Built](module-05-how-llms-are-built/) | 20 h |
| 6 | [The AI Tools Landscape](module-06-ai-tools-landscape/) | 8 h |
| 7 | [Prompt Engineering](module-07-prompt-engineering/) | 15 h |
| 8 | [Context Engineering](module-08-context-engineering/) | 10 h |
| 9 | [Advanced Assistant Features](module-09-advanced-assistant-features/) | 12 h |
| 10 | [Working with LLM APIs](module-10-working-with-llm-apis/) | 15 h |
| 11 | [Tool Use and Integrations](module-11-tool-use-and-integrations/) | 15 h |
| 12 | [Embeddings, Vector Search and RAG](module-12-embeddings-vector-search-and-rag/) | 18 h |
| 13 | [AI Agents](module-13-ai-agents/) | 18 h |
| 14 | [Harness Engineering](module-14-harness-engineering/) | 18 h |
| 15 | [AI-Assisted Software Development](module-15-ai-assisted-software-development/) | 15 h |
| 16 | [Evaluation of LLM Systems](module-16-evaluation-of-llm-systems/) | 12 h |
| 17 | [Fine-Tuning and Model Customization](module-17-fine-tuning-and-customization/) | 15 h |
| 18 | [Local and Open-Weight Models](module-18-local-and-open-weight-models/) | 12 h |
| 19 | [Generative Media](module-19-generative-media/) | 15 h |
| 20 | [Automation and Productivity](module-20-automation-and-productivity/) | 8 h |
| 21 | [Building and Deploying AI Applications](module-21-building-and-deploying-ai-apps/) | 15 h |
| 22 | [AI Safety, Security and Ethics](module-22-ai-safety-security-and-ethics/) | 10 h |
| 23 | [Careers and Continuous Learning](module-23-careers-and-continuous-learning/) | 4 h |
| 24 | [Capstone Project: DevMentor](module-24-capstone-project/) | 40 h |

## Learning Path

```
Module 0 ─► Foundations (1–5) ─► Using AI (6–9) ─► Building with AI (10–16)
                                                         │
             Capstone (24) ◄── Professional (21–23) ◄── Specialization (17–20)
```

- **Theory track (Modules 1–5):** builds the mental models. Do them in order.
- **Practitioner track (Modules 6–9):** you can start these in parallel with Modules 1–5 if you want early wins.
- **Builder track (Modules 10–16):** requires Python and the API setup from Module 10.
- **Specialization (Modules 17–20)** and **Professional (Modules 21–23)** tracks can be taken in any order.
- **Capstone (Module 24):** integrates everything. Start planning it once you finish Module 13.

## Ground Rules

1. **Attempt before you look.** Solutions exist so you can check your work, not replace it.
2. **Verify volatile facts.** AI products change monthly. Model names, prices, limits, and feature availability in this course were accurate when written; always confirm them in official documentation.
3. **Protect secrets.** Never commit API keys. Use `.env` files (already ignored by `.gitignore`).
4. **Use AI to learn AI, but stay in charge.** You may use assistants for every assignment unless an exercise says otherwise. You must understand and be able to explain everything you submit.

## Getting Started

Start with [Module 0: Course Orientation](module-00-course-orientation/), then read [SUBMISSIONS.md](SUBMISSIONS.md).
