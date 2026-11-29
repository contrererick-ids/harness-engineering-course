# Probability and Statistics

## Learning Objectives

- Work with random variables, distributions, expectation, and variance.
- Apply conditional probability and Bayes' theorem.
- Derive maximum likelihood estimation and connect it to loss functions.
- Understand how LLMs model text as a probability distribution over tokens.

## Theory

### Random Variables and Distributions

A **random variable** $X$ maps outcomes to numbers.

- **Discrete:** probability mass function $P(X = x)$, with $\sum_x P(x) = 1$.
- **Continuous:** probability density $p(x)$, with $\int p(x)\,dx = 1$.

| Distribution | Use in AI |
|---|---|
| Bernoulli($p$) | Binary classification output |
| Categorical($\mathbf{p}$) | Next-token prediction over the vocabulary |
| Gaussian $\mathcal{N}(\mu, \sigma^2)$ | Weight initialization, noise in diffusion models, VAEs |
| Uniform | Random sampling, dropout masks |

Gaussian density:

$$
p(x) = \frac{1}{\sqrt{2\pi\sigma^2}}\exp\left(-\frac{(x-\mu)^2}{2\sigma^2}\right)
$$

### Expectation and Variance

$$
\mathbb{E}[X] = \sum_x x\,P(x), \qquad \mathrm{Var}(X) = \mathbb{E}[(X-\mathbb{E}[X])^2] = \mathbb{E}[X^2] - \mathbb{E}[X]^2
$$

Linearity, $\mathbb{E}[aX+bY] = a\mathbb{E}[X] + b\mathbb{E}[Y]$, always holds, even for dependent variables. Variance matters for initialization: Xavier and He initialization (Module 3) choose weight variances that keep activation variance stable across layers.

### Joint, Marginal, and Conditional Probability

$$
P(A \mid B) = \frac{P(A, B)}{P(B)}, \qquad P(A) = \sum_b P(A, B=b)
$$

**Chain rule of probability**, the foundation of autoregressive language models:

$$
P(w_1, \dots, w_T) = \prod_{t=1}^{T} P(w_t \mid w_1, \dots, w_{t-1})
$$

An LLM is a neural network that estimates $P(w_t \mid w_{<t})$. Generating text means sampling from this conditional distribution one token at a time.

### Bayes' Theorem

$$
P(H \mid D) = \frac{P(D \mid H)\,P(H)}{P(D)}
$$

- $P(H)$: **prior** belief.
- $P(D\mid H)$: **likelihood** of the data under the hypothesis.
- $P(H\mid D)$: **posterior** belief.

Bayes underlies spam filters (Naive Bayes, Module 2), uncertainty estimation, and the interpretation of regularization as a prior.

### Maximum Likelihood Estimation (MLE)

Given data $\mathcal{D} = \{x_i\}$ and a model $p_\theta$, choose $\theta$ to maximize the likelihood, or equivalently minimize the **negative log-likelihood**:

$$
\theta^* = \arg\max_\theta \prod_i p_\theta(x_i) = \arg\min_\theta -\sum_i \log p_\theta(x_i)
$$

Key connections:

- MLE with a Gaussian noise model gives **mean squared error**.
- MLE with a categorical model gives **cross-entropy loss**. This is how every LLM is pretrained.
- MAP estimation with a Gaussian prior gives **L2 regularization**.

### Sampling and the Law of Large Numbers

The sample mean converges to the expectation as $n \to \infty$. The **Central Limit Theorem** states that sums of many independent variables become approximately Gaussian. Monte Carlo estimation, used in RL policy gradients and diffusion, relies on these facts.

### Descriptive and Inferential Statistics

- Mean, median, standard deviation, percentiles (latency p50/p95 in Module 21).
- **Confidence intervals** and **bootstrap** resampling, essential when you compare two prompts or models on an eval set (Module 16). A 2% difference on 100 examples is usually noise.

## Practice

### 🧪 Lab 1: Bigram Language Model

```python
import numpy as np
from collections import Counter, defaultdict

text = open("some_text.txt").read().lower()  # any public-domain book from Project Gutenberg
chars = sorted(set(text)); idx = {c: i for i, c in enumerate(chars)}
counts = np.ones((len(chars), len(chars)))   # add-one (Laplace) smoothing
for a, b in zip(text, text[1:]):
    counts[idx[a], idx[b]] += 1
P = counts / counts.sum(axis=1, keepdims=True)   # P(next | current)

rng = np.random.default_rng(0)
c = "t"; out = [c]
for _ in range(200):
    c = chars[rng.choice(len(chars), p=P[idx[c]])]; out.append(c)
print("".join(out))

nll = -np.mean([np.log(P[idx[a], idx[b]]) for a, b in zip(text, text[1:])])
print("average NLL:", nll)
```

This is a real (tiny) language model. You will scale up the same idea in Module 4.

### 🧪 Lab 2: MLE for a Gaussian

Generate 1,000 samples from $\mathcal{N}(3, 2^2)$. Derive the MLE formulas for $\mu$ and $\sigma^2$ analytically, compute them, and verify that minimizing the NLL with `scipy.optimize.minimize` gives the same answer.

### 🧪 Lab 3: Bootstrap Confidence Interval

Model A scores 78/100 on an eval and model B scores 82/100. Use bootstrap resampling (10,000 resamples) to estimate a 95% confidence interval for the difference. Is B reliably better?

### ✍️ Exercises

1. A test detects a disease with 99% sensitivity and 95% specificity. Prevalence is 1%. What is $P(\text{disease}\mid\text{positive})$?
2. Show that minimizing MSE is equivalent to MLE under Gaussian noise.
3. Write the probability of the sentence "the cat sat" under an autoregressive model using the chain rule.

## Key Takeaways

- LLMs are conditional probability distributions over the next token.
- Minimizing cross-entropy loss is maximum likelihood estimation.
- Small eval sets produce noisy comparisons, so quantify uncertainty.

## References

- Blitzstein & Hwang, *Introduction to Probability* (free at [probabilitybook.net](https://projects.iq.harvard.edu/stat110)); Harvard Stat 110 lectures.
- Bishop, C. *Pattern Recognition and Machine Learning*, Chapters 1–2.
- Karpathy, A. *makemore* (YouTube series, "The spelled-out intro to language modeling").
