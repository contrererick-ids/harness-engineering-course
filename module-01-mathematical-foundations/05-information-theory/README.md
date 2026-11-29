# Information Theory

## Learning Objectives

- Define information content, entropy, cross-entropy, and KL divergence.
- Explain why cross-entropy is the standard classification and language modeling loss.
- Compute perplexity and interpret it.
- Implement numerically stable softmax and log-softmax.

## Theory

### Information Content

Claude Shannon (1948) defined the **information** (surprise) of an event with probability $p$ as:

$$
I(x) = -\log_2 p(x) \quad \text{(bits)}
$$

Rare events carry more information. With natural logs, the unit is **nats**.

### Entropy

**Entropy** is the expected surprise, or the average uncertainty of a distribution:

$$
H(P) = -\sum_x P(x)\log P(x)
$$

- A fair coin: $H = 1$ bit. A biased coin with $p=0.99$: $H \approx 0.08$ bits.
- The uniform distribution over $V$ outcomes has the maximum entropy: $\log V$.
- Entropy is the theoretical lower bound for lossless compression (bits per symbol).

### Cross-Entropy

The expected surprise when the true distribution is $P$ but you use model $Q$:

$$
H(P, Q) = -\sum_x P(x)\log Q(x)
$$

For classification with a one-hot target ($P(y)=1$ for the correct class $y$), this reduces to:

$$
\mathcal{L} = -\log Q(y)
$$

That is the **cross-entropy loss**: the negative log probability the model assigns to the correct answer. LLM pretraining minimizes the average cross-entropy over trillions of next-token predictions.

### KL Divergence

$$
D_{KL}(P\,\|\,Q) = \sum_x P(x)\log\frac{P(x)}{Q(x)} = H(P, Q) - H(P)
$$

- $D_{KL} \ge 0$, with equality iff $P = Q$ (Gibbs' inequality).
- It is **not symmetric**: $D_{KL}(P\|Q) \ne D_{KL}(Q\|P)$.
- Since $H(P)$ is fixed by the data, minimizing cross-entropy is equivalent to minimizing KL divergence to the data distribution.

Where KL appears in AI:

| Use | Role |
|---|---|
| RLHF / PPO (Module 5) | Penalty that keeps the fine-tuned model close to the reference model |
| Knowledge distillation (Module 17) | Match the student's distribution to the teacher's |
| VAEs and diffusion (Module 19) | Regularize latent distributions |

### Perplexity

$$
\mathrm{PPL} = \exp\left(-\frac{1}{T}\sum_{t=1}^{T}\log Q(w_t\mid w_{<t})\right) = e^{\text{average cross-entropy}}
$$

Interpretation: the model is as uncertain as if it were choosing uniformly among PPL options at each step. Lower is better. A model with PPL 10 is roughly "choosing among 10 equally likely tokens".

### Softmax and Numerical Stability

Neural networks output **logits** $z_i$. Softmax converts them to probabilities:

$$
\mathrm{softmax}(\mathbf{z})_i = \frac{e^{z_i}}{\sum_j e^{z_j}}
$$

Computing $e^{1000}$ overflows. Since softmax is invariant to adding a constant, subtract the maximum first:

$$
\mathrm{softmax}(\mathbf{z})_i = \frac{e^{z_i - \max(\mathbf{z})}}{\sum_j e^{z_j - \max(\mathbf{z})}}
$$

Similarly, compute $\log\mathrm{softmax}$ with the **log-sum-exp** trick:

$$
\log\mathrm{softmax}(\mathbf{z})_i = z_i - \left(m + \log\sum_j e^{z_j - m}\right), \quad m = \max(\mathbf{z})
$$

**Temperature** $T$ rescales logits before softmax: $\mathrm{softmax}(\mathbf{z}/T)$. $T<1$ sharpens (more deterministic), $T>1$ flattens (more random). This is the same "temperature" you will set in LLM APIs.

### Mutual Information

$$
I(X;Y) = H(X) - H(X\mid Y)
$$

It measures how much knowing $Y$ reduces uncertainty about $X$, and is used in feature selection and representation learning objectives (e.g., contrastive learning).

## Practice

### 🧪 Lab 1: Stable Softmax and Cross-Entropy

```python
import numpy as np

def softmax(z, T=1.0):
    z = np.asarray(z, dtype=float) / T
    z = z - z.max(axis=-1, keepdims=True)
    e = np.exp(z); return e / e.sum(axis=-1, keepdims=True)

def log_softmax(z):
    m = z.max(axis=-1, keepdims=True)
    return z - (m + np.log(np.exp(z - m).sum(axis=-1, keepdims=True)))

def cross_entropy(logits, target):
    return -log_softmax(logits)[target]

z = np.array([1000.0, 1001.0, 1002.0])
print(softmax(z))                  # works; naive version returns nan
print(cross_entropy(z, 2))
for T in [0.2, 1.0, 5.0]:
    print(T, softmax(np.array([2.0, 1.0, 0.1]), T))
```

### 🧪 Lab 2: Entropy of Language

Using the bigram model from subtopic 04, compute:

1. The unigram character entropy of your text (bits/char).
2. The conditional entropy $H(X_{t}\mid X_{t-1})$ from the bigram model.
3. The perplexity of the bigram model on a held-out 10% of the text.

Explain why conditioning on more context lowers entropy. This is the core reason longer context windows help.

### ✍️ Exercises

1. Compute $H$ for $P = (0.5, 0.25, 0.25)$ in bits.
2. For $P = (0.5, 0.5)$ and $Q = (0.9, 0.1)$, compute $D_{KL}(P\|Q)$ and $D_{KL}(Q\|P)$.
3. A model has average cross-entropy 2.3 nats/token on a test set. What is its perplexity?
4. Prove that softmax is invariant to adding a constant to all logits.

## Key Takeaways

- Cross-entropy loss = the negative log probability of the correct answer.
- Minimizing cross-entropy = minimizing KL divergence from the data = maximum likelihood.
- Perplexity is exponentiated cross-entropy, the standard LM metric.
- Always use stable softmax/log-sum-exp.

## References

- Shannon, C. (1948). *A Mathematical Theory of Communication*.
- Cover & Thomas, *Elements of Information Theory*, Chapter 2.
- Olah, C. *Visual Information Theory* ([colah.github.io](https://colah.github.io/posts/2015-09-Visual-Information/)).
