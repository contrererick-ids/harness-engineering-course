# Learning Paradigms

## Learning Objectives

- Distinguish supervised, unsupervised, self-supervised, semi-supervised, and reinforcement learning.
- Identify which paradigms are used at each stage of LLM training.
- Frame real problems in the appropriate paradigm.

## Theory

### Supervised Learning

Learn $f: X \to Y$ from labeled pairs $\{(x_i, y_i)\}$.

- **Regression:** continuous $y$ (price, temperature).
- **Classification:** discrete $y$ (spam/not spam, digit 0–9).

The bottleneck is the cost of labels.

### Unsupervised Learning

Find structure in unlabeled $\{x_i\}$:

- **Clustering:** k-means, DBSCAN, hierarchical clustering.
- **Dimensionality reduction:** PCA, t-SNE, UMAP.
- **Density estimation:** Gaussian mixtures, generative models.

### Self-Supervised Learning

Create labels **from the data itself** by hiding part of the input and predicting it:

| Task | Model | Objective |
|---|---|---|
| Next-token prediction | GPT family | Predict $w_t$ from $w_{<t}$ |
| Masked language modeling | BERT | Predict masked tokens from both sides |
| Contrastive learning | CLIP, SimCLR | Pull matching pairs together, push others apart |
| Denoising | Diffusion models | Predict the noise added to an image |

Self-supervision unlocked internet-scale training. **LLM pretraining is self-supervised.**

### Semi-Supervised and Weak Supervision

Combine a small labeled set with a large unlabeled set (pseudo-labeling, consistency regularization). Weak supervision uses noisy heuristic labels. Today, **LLMs are often used to generate labels** (synthetic data), a modern form of weak supervision.

### Reinforcement Learning (RL)

An **agent** interacts with an **environment**: it observes a state $s_t$, takes an action $a_t$, and receives a reward $r_t$. The goal is a policy $\pi(a\mid s)$ that maximizes the expected return:

$$
J(\pi) = \mathbb{E}_\pi\left[\sum_{t=0}^{\infty}\gamma^t r_t\right]
$$

Key concepts: exploration vs. exploitation, value functions $V(s)$, $Q(s,a)$, and policy gradients. RL is used in **RLHF** and in training **reasoning models** with verifiable rewards (Module 5).

### Paradigms in the LLM Lifecycle

```
Pretraining ──────────► Supervised fine-tuning ──────► Preference/RL training
(self-supervised,        (supervised, curated           (RLHF, DPO, RL with
 trillions of tokens)     instruction–response pairs)    verifiable rewards)
```

### Other Settings Worth Knowing

- **Transfer learning:** reuse a model trained on one task for another.
- **Few-shot / in-context learning:** adapt from examples in the prompt, without weight updates (Module 7).
- **Online / continual learning:** learn from a stream; risk of catastrophic forgetting.
- **Active learning:** the model chooses which examples to label next.

## Practice

### 🧪 Lab 1: Clustering Customer Data

Generate data with `make_blobs` and also load the Mall Customers dataset from Kaggle. Apply k-means for $k = 2..10$, plot the elbow curve and silhouette scores, and visualize the clusters. Then cluster the same data with DBSCAN and compare.

### 🧪 Lab 2: Q-Learning on FrozenLake

```python
import gymnasium as gym, numpy as np
env = gym.make("FrozenLake-v1", is_slippery=False)
Q = np.zeros((env.observation_space.n, env.action_space.n))
alpha, gamma, eps = 0.8, 0.95, 1.0
for ep in range(2000):
    s, _ = env.reset(); done = False
    while not done:
        a = env.action_space.sample() if np.random.rand() < eps else Q[s].argmax()
        s2, r, term, trunc, _ = env.step(a); done = term or trunc
        Q[s, a] += alpha * (r + gamma * Q[s2].max() * (not term) - Q[s, a])
        s = s2
    eps = max(0.01, eps * 0.995)
print(Q.argmax(axis=1).reshape(4, 4))
```

Explain the update rule term by term. Then set `is_slippery=True` and observe what changes.

### ✍️ Exercise: Frame the Problem

Identify the paradigm(s) for:

1. Grouping support tickets by topic with no labels.
2. Predicting house prices.
3. Teaching a robot to walk in simulation.
4. Training a model to fill in missing words in Wikipedia.
5. Tuning a chatbot so that humans prefer its answers.

## Key Takeaways

- Self-supervised learning made web-scale pretraining possible.
- Modern LLMs combine self-supervised, supervised, and reinforcement learning.
- Choose the paradigm by what signal you have: labels, structure, or rewards.

## References

- Sutton & Barto, *Reinforcement Learning: An Introduction* (2nd ed., free PDF), Chapters 1, 3, 6.
- Géron, A. *Hands-On Machine Learning with Scikit-Learn, Keras & TensorFlow*, Chapters 1, 9.
- LeCun, Y. & Misra, I. (2021). *Self-supervised learning: The dark matter of intelligence* (Meta AI blog).
