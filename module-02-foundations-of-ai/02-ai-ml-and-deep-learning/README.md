# AI, Machine Learning and Deep Learning

## Learning Objectives

- Define AI, ML, DL, generative AI, and foundation models precisely.
- Describe the generic structure of a machine learning system.
- Explain representation learning and why depth matters.

## Theory

### Nested Definitions

```
┌─────────────────────────── Artificial Intelligence ───────────────────────────┐
│  Systems that perform tasks requiring "intelligence" (search, rules, learning) │
│  ┌──────────────────────── Machine Learning ────────────────────────┐          │
│  │  Systems that improve at a task from data/experience              │          │
│  │  ┌───────────────────── Deep Learning ──────────────────┐        │          │
│  │  │  ML with multi-layer neural networks                  │        │          │
│  │  │  ┌──────────── Generative AI / Foundation Models ──┐  │        │          │
│  │  │  │  Large models that generate content and adapt   │  │        │          │
│  │  │  │  to many tasks (LLMs, diffusion models)          │  │        │          │
│  │  │  └──────────────────────────────────────────────────┘  │        │          │
│  │  └───────────────────────────────────────────────────────┘        │          │
│  └────────────────────────────────────────────────────────────────────┘          │
└────────────────────────────────────────────────────────────────────────────────┘
```

**Tom Mitchell's definition (1997):** *A program learns from experience E with respect to task T and performance measure P if its performance on T, measured by P, improves with E.*

### Traditional Programming vs. Machine Learning

| | Traditional programming | Machine learning |
|---|---|---|
| Input | Rules + data | Data + desired outputs |
| Output | Answers | Rules (a model) |
| Good when | Logic is known and stable | Patterns are complex, fuzzy, or change over time |

### Anatomy of an ML System

1. **Data:** features $X$, labels $y$.
2. **Model family (hypothesis space):** e.g., linear functions, trees, neural networks.
3. **Loss function:** measures how wrong predictions are.
4. **Optimizer:** searches the hypothesis space to minimize the loss.
5. **Evaluation:** measures generalization on unseen data.

### Representation Learning

Classical ML relied on **feature engineering**: humans designed inputs (edge detectors, word counts). Deep learning learns **hierarchical representations** automatically:

- In vision: pixels → edges → textures → parts → objects.
- In language: tokens → syntax → semantics → world knowledge.

Depth lets networks compose simple functions into complex ones with far fewer parameters than shallow networks would need for the same function.

### Foundation Models

The term (Bommasani et al., 2021) describes models that are:

1. Trained on broad data at scale, usually with **self-supervision**.
2. Adaptable to many downstream tasks through prompting, fine-tuning, or tools.

Properties: **emergence** (capabilities not explicitly trained) and **homogenization** (one model underlies many applications, so its flaws propagate everywhere).

### Discriminative vs. Generative Models

- **Discriminative:** model $p(y\mid x)$, e.g., classifiers.
- **Generative:** model $p(x)$ or $p(x\mid c)$ and can sample new data, e.g., LLMs, diffusion models.

## Practice

### ✍️ Exercise: Classify the System

For each, state whether it is ML or not. If it is, identify T, P, and E:

1. A spam filter that updates as users mark emails.
2. A tax calculator.
3. A chess engine using minimax with a hand-written evaluation function.
4. A chess engine trained by self-play.
5. A chatbot built on an LLM.

### 🧪 Lab: Rules vs. Learning

Write a rule-based classifier for sentiment ("positive" if the text contains words from a positive word list). Then train `sklearn` logistic regression on TF-IDF features using a sentiment dataset (e.g., `datasets.load_dataset("imdb")` via Hugging Face). Compare accuracy and inspect 10 errors from each. What patterns does each approach miss?

## Key Takeaways

- ML learns rules from data; DL learns representations too.
- Foundation models are general-purpose and adapted downstream.
- Generative models learn the data distribution itself.

## References

- Mitchell, T. (1997). *Machine Learning*, Chapter 1.
- Bommasani, R. et al. (2021). *On the Opportunities and Risks of Foundation Models*. arXiv:2108.07258.
- LeCun, Bengio & Hinton (2015). *Deep learning*. Nature 521.
