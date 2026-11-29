# Module 6 — Solutions

> Answers depend on current products; these are reference answers for the stable parts.

## 01 · Providers Quiz

1. **Open-weight** releases only the trained parameters (often under a restrictive license). **Open-source** (in the OSI sense) also releases training code, data (or data recipes), and permissive terms, so others can reproduce and modify the model.
2. Aliases can point to new model versions with different behavior, pricing, or output format, which silently breaks prompts, parsers, and evals. Pinning makes behavior reproducible, so you can upgrade deliberately after re-running evals.
3. Hosted inference providers (Groq, Together, Fireworks, OpenRouter, Hugging Face Inference), free notebooks (Colab/Kaggle), or cloud platforms (Bedrock/Vertex).

## 02 · Cost Estimation

- Monthly tokens: input $= 10{,}000\times3{,}000 = 30$M; output $= 10{,}000\times500 = 5$M.
- Model A ($3/$15): $30\times3 + 5\times15 = 90 + 75 =$ **$165/month**.
- Model B ($0.10/$0.40): $30\times0.10 + 5\times0.40 = 3 + 2 =$ **$5/month**.
- Model A with caching: uncached input $6\text{M}\times\$3 = \$18$; cached $24\text{M}\times\$0.30 = \$7.20$; output $75. Total ≈ **$100.20/month** (ignoring cache-write surcharges, which some providers apply).
