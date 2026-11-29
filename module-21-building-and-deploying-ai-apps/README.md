# Module 21: Building and Deploying AI Applications

**Estimated effort:** 15 hours · **Prerequisites:** Modules 10–16

## Overview

A demo in a notebook is not a product. This module teaches you to architect, build, deploy, and operate AI applications: reference architectures, backend services with streaming and background jobs, frontends designed for AI interactions, deployment on free/low-cost platforms, cost and latency optimization (including model routing), and production monitoring with feedback loops.

## Learning Objectives

- Design AI application architectures with clear separation of concerns.
- Build backend APIs for LLM features: streaming, auth, rate limiting, queues.
- Build frontends with streaming UIs, citations, feedback, and error states.
- Containerize and deploy to free/low-cost hosting with secure secrets.
- Optimize cost and latency with caching, routing, and batching.
- Monitor quality, cost, and safety in production, and close the feedback loop.

## Contents

| # | Subtopic | Type |
|---|---|---|
| 01 | [AI Application Architecture](01-ai-application-architecture/) | 📖 |
| 02 | [Backend Integration](02-backend-integration/) | 🧪 |
| 03 | [Frontend for AI Applications](03-frontend-for-ai-applications/) | 🧪 |
| 04 | [Deployment](04-deployment/) | 🧪 |
| 05 | [Cost and Performance Optimization](05-cost-and-performance-optimization/) | 📖 🧪 |
| 06 | [Production Monitoring](06-production-monitoring/) | 📖 🧪 |

## 🛠️ Module Assignment: Deploy "Ask the Course"

Turn your Module 12 RAG system into a deployed web application in `submissions/module-21-building-and-deploying-ai-apps/`:

1. Backend: FastAPI (or Node/Go) with `/ask` (SSE streaming), `/feedback`, and `/health`; rate limiting; input validation; structured logging; secrets via environment variables.
2. Frontend: Next.js, SvelteKit, or plain HTML/JS with a streaming answer, citation chips, thumbs up/down, a copy button, and graceful error states.
3. Model routing: a small/cheap model for easy questions, escalating to a stronger model; a response cache for repeated questions.
4. Docker + docker-compose for local development; deployment on a free/low-cost platform (e.g., Render, Fly.io, Railway, Hugging Face Spaces, Google Cloud Run free tier). The vector index is bundled or hosted.
5. Monitoring: traces (Langfuse/Phoenix), a dashboard of cost/latency/feedback, and a weekly eval run on sampled production questions.
6. A README with an architecture diagram, a cost estimate per 1,000 questions, and a runbook (how to roll back a prompt or model change).

## Solutions

See [solutions/](solutions/).
