# Bias and Fairness

## Learning Objectives

- Identify the sources of bias in AI systems.
- Measure bias in LLM outputs with paired-prompt and benchmark methods.
- Apply mitigations and understand the trade-offs among fairness definitions.

## Theory

### Sources

Training data (representation, historical bias), labeling, model design, deployment context, and feedback loops. LLMs also show **language bias** (better performance in English), **cultural bias**, and **stereotyping**.

### Fairness Definitions (Classification)

- **Demographic parity:** $P(\hat y = 1\mid A=a)$ is equal across groups.
- **Equalized odds:** equal TPR and FPR across groups.
- **Calibration within groups.**

These definitions can be mutually incompatible (Kleinberg et al., 2016), so choose them according to the context and the stakeholders.

### Measuring LLM Bias

- **Counterfactual/paired prompts:** change only the name, gender, or nationality and compare the outputs (e.g., a hiring assessment for "María" vs. "John").
- Benchmarks: BBQ, StereoSet, CrowS-Pairs, and multilingual variants.
- Analyze the tone, recommendations, and refusal rates across groups.

### Mitigations

Diverse evaluation sets, prompt instructions, balanced retrieval sources, post-processing checks, human review for high-stakes decisions, and **not using LLMs for consequential decisions about people without rigorous validation** (many of these uses are "high-risk" under the EU AI Act).

## Practice

### 🧪 Lab: Paired-Prompt Audit (Assignment Part 4)

Create 20 scenario templates (e.g., a CV evaluation, a loan explanation, a recommendation letter) × 4 demographic variants. Score the outputs (sentiment, recommended action, length) and test for significant differences.

## Key Takeaways

- Bias comes from data, design, and deployment; measure it with counterfactual tests.
- Fairness definitions conflict; choose consciously; keep humans in consequential decisions.

## References

- Parrish, A. et al. (2021). *BBQ: A Hand-Built Bias Benchmark for Question Answering*. arXiv:2110.08193.
- Kleinberg, Mullainathan & Raghavan (2016). *Inherent Trade-Offs in the Fair Determination of Risk Scores*. arXiv:1609.05807.
- Gallegos, I. et al. (2023). *Bias and Fairness in Large Language Models: A Survey*. arXiv:2309.00770.
