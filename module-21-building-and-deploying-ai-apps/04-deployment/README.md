# Deployment

## Learning Objectives

- Containerize AI applications.
- Deploy to free/low-cost platforms with secure secrets management.
- Use CI/CD with eval gates.

## Theory

### Platform Options (Free Tiers Change; Verify)

| Platform | Good for |
|---|---|
| Hugging Face Spaces | Demos (Gradio/Streamlit/Docker); free CPU tier |
| Render, Railway, Fly.io | Web services + databases; free or low-cost tiers |
| Google Cloud Run | Containers that scale to zero; free monthly quota |
| Vercel / Netlify / Cloudflare Pages | Frontends + serverless functions |
| Supabase / Neon | Postgres (+ pgvector) with free tiers |
| Qdrant Cloud / Pinecone | Managed vector DBs with free tiers |

GPU inference in production is expensive; for this course, use API models (free tiers) or small CPU models in production, and keep large local models for development.

### Dockerfile

```dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
ENV PORT=8080
CMD ["sh", "-c", "uvicorn app.main:app --host 0.0.0.0 --port ${PORT}"]
```

### Production Checklist

- [ ] Secrets in the platform's secret store, not in the image or the repository.
- [ ] HTTPS only; CORS restricted to your frontend's origin.
- [ ] Rate limits and spending caps (provider dashboard + app-level budgets).
- [ ] Health checks; graceful shutdown; timeouts.
- [ ] Logs without secrets/PII; tracing enabled.
- [ ] CI: tests + eval gate (Module 16.06) before deploying.
- [ ] Rollback plan for code, prompts, and model versions.
- [ ] Privacy notice and terms; abuse reporting.

## Practice

### 🧪 Lab: Ship It

Containerize your backend and frontend, run them locally with docker-compose, and deploy them to one free platform. Add a GitHub Actions workflow: tests → eval gate → deploy on merge to `main`. Document the URL and the rollback steps.

## Key Takeaways

- Containers + managed platforms make deployment simple; secrets and limits make it safe.
- Gate deployments on tests and evals; always have a rollback plan.

## References

- Docker docs; documentation of your chosen platform; GitHub Actions deployment guides.
