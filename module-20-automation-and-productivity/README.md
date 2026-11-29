# Module 20: Automation and Productivity

**Estimated effort:** 8 hours · **Prerequisites:** Modules 7, 10, 11

## Overview

AI pays off most when it is woven into recurring work. This module covers no-code/low-code automation platforms (n8n, Zapier, Make), practical AI workflows for studying and software engineering, scripted automations with LLM APIs and scheduled jobs, and document processing pipelines (OCR, extraction, classification).

## Learning Objectives

- Build AI-powered automations in n8n (self-hosted, free) and understand the alternatives.
- Redesign personal workflows (studying, email, research, coding) with AI.
- Write robust scripted automations with scheduling, idempotency, and logging.
- Build document processing pipelines for PDFs, scans, and forms.

## Contents

| # | Subtopic | Type |
|---|---|---|
| 01 | [No-Code Automation Platforms](01-no-code-automation-platforms/) | 📖 🧪 |
| 02 | [AI in Daily Workflows](02-ai-in-daily-workflows/) | 📖 🧪 |
| 03 | [Scripted Automations with LLMs](03-scripted-automations-with-llms/) | 🧪 |
| 04 | [Document Processing](04-document-processing/) | 📖 🧪 |

## 🛠️ Module Assignment: Your Weekly AI Assistant

In `submissions/module-20-automation-and-productivity/`, build **two** automations that you actually use for at least two weeks:

1. An **n8n workflow** (export the JSON) that, for example, every Monday collects new arXiv papers on a chosen topic (RSS/API), summarizes the top 5 with an LLM (free API or Ollama), and sends you a digest (email/Telegram/Discord).
2. A **scripted automation** (Python + GitHub Actions cron or Windows Task Scheduler) that processes documents (e.g., lecture PDFs → structured notes + flashcards from your Module 9 skill) idempotently, with logging.
3. A report: the time saved (estimated), the failures encountered, and the improvements made after two weeks.

## Solutions

See [solutions/](solutions/).
