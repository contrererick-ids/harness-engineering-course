# Reliability and Hallucinations

## Learning Objectives

- Build systems that detect, reduce, and communicate uncertainty.
- Apply verification techniques: grounding checks, self-consistency, tool verification.

## Theory

(See Module 5.10 for the causes.) System-level reliability techniques:

| Technique | How |
|---|---|
| Grounding | RAG with mandatory citations; reject answers without support |
| Claim verification | Extract claims → check each against the sources (an LLM judge or NLI model) |
| Self-consistency / sampling divergence | Sample several answers; low agreement → flag uncertainty (SelfCheckGPT) |
| Tool verification | Compute with code; check APIs against the docs; run tests |
| Abstention | Train/prompt the model to say "I don't know"; reward abstention in evals |
| Calibrated UX | Show the confidence and sources; recommend verification for high-stakes uses |
| Human review | Required for high-impact decisions |

**Semantic entropy** (Farquhar et al., 2024, Nature) clusters sampled answers by meaning; high entropy predicts confabulation.

## Practice

### 🧪 Lab: Hallucination Detector

For 30 questions (half outside the corpus), implement two detectors on your RAG system: (a) a claim-level faithfulness check against the retrieved context, and (b) a sampling-consistency score (5 samples). Report the AUROC of each detector at predicting incorrect answers.

## Key Takeaways

- Reliability is engineered: grounding, verification, abstention, calibrated UX, human review.

## References

- Manakul, P. et al. (2023). *SelfCheckGPT*. arXiv:2303.08896.
- Farquhar, S. et al. (2024). *Detecting hallucinations in large language models using semantic entropy*. Nature.
