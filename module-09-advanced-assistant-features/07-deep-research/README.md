# Deep Research

## Learning Objectives

- Run deep research tasks effectively in Claude, ChatGPT, Gemini, and Perplexity.
- Write research briefs that produce focused, useful reports.
- Verify and refine deep research output.

## Theory

### What Deep Research Does

An agent that **plans** a research strategy, runs **many searches**, **reads** dozens to hundreds of sources, and **synthesizes** a cited report. It takes minutes, not seconds. It is web RAG + agentic iteration (Modules 12–13).

### Writing a Research Brief

```markdown
## Question
What are the trade-offs between LoRA, QLoRA, and full fine-tuning for 7B models on a single consumer GPU?

## Scope
- Focus on 2023–2026 sources; peer-reviewed papers and official docs first.
- Include memory requirements, training speed, and quality on standard benchmarks.
- Exclude: cloud pricing comparisons.

## Output
- A 1,500-word report with an executive summary, a comparison table, and recommendations for a 6–8 GB GPU.
- Cite every quantitative claim with a link.
- List open questions and conflicting evidence separately.
```

### Verification

Apply the protocol from Module 6.04: sample the claims, open the citations, and check primary sources. Deep research reports **sound** authoritative even when their sources are weak.

### When Not to Use It

Simple factual questions (use normal search), topics requiring paywalled or proprietary data, and anything where a single authoritative source exists (read it directly).

## Practice

### 🧪 Lab: Research Brief → Report → Audit

Write a research brief on a topic you will need later in this course (e.g., "Best free tools for running LLMs locally on Windows with an NVIDIA laptop GPU"). Run it in two deep research tools. Audit 10 claims from each and summarize their differences in a comparison table.

## Key Takeaways

- Deep research automates breadth; you supply scope and verification.
- Good briefs specify the question, scope, source quality, and output format.

## References

- OpenAI: *Introducing deep research* (2025).
- Google: *Gemini Deep Research* overview.
- Anthropic: *Claude Research* overview.
