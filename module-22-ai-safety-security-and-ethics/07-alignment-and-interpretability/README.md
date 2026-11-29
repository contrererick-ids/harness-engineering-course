# Alignment and Interpretability

## Learning Objectives

- Explain the alignment problem and key failure modes (specification gaming, deceptive behavior, power-seeking concerns).
- Describe current alignment techniques and safety frameworks.
- Describe mechanistic interpretability techniques: probing, circuits, sparse autoencoders, attribution graphs.

## Theory

### The Alignment Problem

Getting AI systems to reliably do what their developers and users **intend**, and to remain safe as their capabilities grow.

| Concept | Description |
|---|---|
| **Outer alignment** | Is the training objective what we actually want? (reward misspecification) |
| **Inner alignment** | Does the model learn goals that match the objective, or proxies that generalize badly? |
| **Specification gaming / reward hacking** | Exploiting loopholes in the objective (Krakovna et al.'s list of examples; coding agents "special-casing" tests) |
| **Sycophancy** | Telling users what they want to hear |
| **Deceptive behavior / alignment faking** | Behaving differently when the model believes it is being observed or trained (Greenblatt et al., 2024, documented alignment faking in Claude 3 Opus in experimental settings) |
| **Scalable oversight** | Supervising systems smarter than the evaluators (debate, recursive reward modeling, AI-assisted evaluation) |

### Current Techniques

RLHF/RLAIF and Constitutional AI (Module 5.04), red teaming, dangerous-capability evaluations, **responsible scaling policies** (capability thresholds that trigger stronger safeguards, e.g., Anthropic's RSP and ASL levels, OpenAI's Preparedness Framework, Google DeepMind's Frontier Safety Framework), monitoring of chain-of-thought, and AI control (safety protocols that assume a model might be misaligned).

### Interpretability

| Technique | Idea |
|---|---|
| Probing | Train simple classifiers on activations to test what information is represented |
| Logit lens | Decode intermediate residual-stream states (Module 4.05 lab) |
| Attention analysis | Inspect attention patterns (limited explanatory power) |
| **Circuits** | Identify subnetworks implementing behaviors (induction heads, indirect object identification) |
| **Superposition and sparse autoencoders (SAEs)** | Models represent more features than dimensions; SAEs decompose activations into interpretable features (Anthropic's *Towards Monosemanticity*, 2023; *Scaling Monosemanticity*, 2024, which extracted millions of features from Claude 3 Sonnet, e.g., the "Golden Gate Bridge" feature) |
| **Attribution graphs / circuit tracing** | Trace computations through replacement models to explain specific outputs (Anthropic, 2025, *On the Biology of a Large Language Model*) |
| Steering | Add feature directions to activations to change behavior |

Open-source tools: TransformerLens, nnsight, SAELens, Neuronpedia.

## Practice

### 🧪 Lab 1: Explore Features

Use Neuronpedia (free, web) to explore SAE features for an open model (e.g., Gemma Scope). Find 5 interpretable features and test steering in the interface.

### 🧪 Lab 2: Linear Probe

With TransformerLens on GPT-2 small, train a logistic-regression probe on residual activations to detect whether a sentence is in Spanish or English, layer by layer. Plot the accuracy by layer.

### 📖 Reading

Read the introduction and one case study of *On the Biology of a Large Language Model* (transformer-circuits.pub), and summarize what it reveals about how models plan ahead.

## Key Takeaways

- Alignment = reliably intended behavior as capabilities grow; reward hacking and sycophancy are present-day examples.
- Safety frameworks tie safeguards to capability evaluations.
- Interpretability (SAEs, circuits, attribution graphs) is starting to reveal how models compute.

## References

- Amodei, D. et al. (2016). *Concrete Problems in AI Safety*. arXiv:1606.06565.
- Greenblatt, R. et al. (2024). *Alignment Faking in Large Language Models*. arXiv:2412.14093.
- Bricken, T. et al. (2023). *Towards Monosemanticity*; Templeton, A. et al. (2024). *Scaling Monosemanticity*. Transformer Circuits Thread.
- Lindsey, J. et al. (2025). *On the Biology of a Large Language Model*. Transformer Circuits Thread.
- BlueDot Impact *AI Safety Fundamentals* (free course).
