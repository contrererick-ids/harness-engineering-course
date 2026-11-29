# Optimization Fundamentals

## Learning Objectives

- Formulate learning as an optimization problem.
- Implement gradient descent and understand learning rates and convergence.
- Distinguish convex and non-convex optimization and explain why deep learning works anyway.
- Understand stochastic and mini-batch gradient descent.

## Theory

### Learning as Optimization

Training a model means solving:

$$
\theta^* = \arg\min_\theta \; \mathcal{L}(\theta) = \frac{1}{N}\sum_{i=1}^{N}\ell(f_\theta(x_i), y_i) + \lambda R(\theta)
$$

where $\ell$ is a per-example loss (MSE, cross-entropy) and $R$ is an optional regularizer.

### Gradient Descent

$$
\theta_{t+1} = \theta_t - \eta\,\nabla_\theta\mathcal{L}(\theta_t)
$$

The **learning rate** $\eta$ is the most important hyperparameter:

| $\eta$ | Behavior |
|---|---|
| Too small | Slow convergence, may stall |
| Good | Steady decrease |
| Too large | Oscillation or divergence (loss → NaN) |

For a quadratic $f(x) = \frac{a}{2}x^2$, gradient descent converges iff $0 < \eta < 2/a$. In many dimensions, the largest Hessian eigenvalue $\lambda_{\max}$ sets the limit: $\eta < 2/\lambda_{\max}$. The ratio $\kappa = \lambda_{\max}/\lambda_{\min}$ (the **condition number**) determines how slow convergence is: elongated "ravines" make plain gradient descent zig-zag.

### Convexity

A function is **convex** if $f(\alpha x + (1-\alpha)y) \le \alpha f(x) + (1-\alpha)f(y)$. For convex functions, **every local minimum is global**. Linear regression and logistic regression are convex. Neural networks are **not**.

Why deep learning works despite non-convexity:

- In high dimensions, most critical points are **saddle points**, not bad local minima, and SGD noise helps escape them.
- Overparameterized networks have many good minima connected by low-loss paths.
- **Flat minima** (found more often by SGD) tend to generalize better than sharp ones.

### Stochastic and Mini-Batch Gradient Descent

Computing the gradient over all $N$ examples is expensive. Instead, estimate it from a random mini-batch $\mathcal{B}$:

$$
\nabla\mathcal{L} \approx \frac{1}{|\mathcal{B}|}\sum_{i\in\mathcal{B}}\nabla\ell_i
$$

- **SGD** ($|\mathcal{B}| = 1$): noisy but cheap.
- **Mini-batch** (32–4096+): the standard. It exploits GPU parallelism.
- The gradient noise acts as implicit regularization.

An **epoch** is one full pass over the dataset. LLM pretraining often uses fewer than one or two epochs over enormous datasets.

### Momentum and Adaptive Methods (Preview)

$$
\mathbf{v}_{t+1} = \beta\mathbf{v}_t + \nabla\mathcal{L}(\theta_t), \qquad \theta_{t+1} = \theta_t - \eta\mathbf{v}_{t+1}
$$

Momentum accumulates velocity in consistent directions and damps oscillations. Adam combines momentum with per-parameter adaptive learning rates. It is the default optimizer for transformers (covered in depth in Module 3).

### Learning Rate Schedules

LLM training typically uses **linear warmup** followed by **cosine decay**:

$$
\eta_t = \eta_{\min} + \tfrac{1}{2}(\eta_{\max} - \eta_{\min})\left(1 + \cos\frac{\pi t}{T}\right)
$$

Warmup avoids instability while Adam's statistics are still unreliable at the start of training.

### Constrained Optimization (Brief)

**Lagrange multipliers** solve $\min f(x)$ subject to $g(x) = 0$ by finding stationary points of $\mathcal{L}(x,\lambda) = f(x) + \lambda g(x)$. They appear in SVM derivations and in the KL-constrained formulation of RLHF/DPO (Module 5).

## Practice

### 🧪 Lab 1: Gradient Descent on Rosenbrock

$$
f(x,y) = (1-x)^2 + 100(y - x^2)^2, \quad \text{minimum at } (1,1)
$$

```python
import numpy as np, matplotlib.pyplot as plt

f = lambda p: (1 - p[0])**2 + 100 * (p[1] - p[0]**2)**2
grad = lambda p: np.array([-2*(1 - p[0]) - 400*p[0]*(p[1] - p[0]**2), 200*(p[1] - p[0]**2)])

def gd(lr, steps=5000, momentum=0.0):
    p, v, path = np.array([-1.5, 2.0]), np.zeros(2), []
    for _ in range(steps):
        v = momentum * v + grad(p); p = p - lr * v; path.append(p.copy())
        if not np.isfinite(p).all(): break
    return np.array(path)

X, Y = np.meshgrid(np.linspace(-2, 2, 400), np.linspace(-1, 3, 400))
plt.contour(X, Y, (1 - X)**2 + 100*(Y - X**2)**2, levels=np.logspace(-1, 3, 20))
for lr, m in [(1e-4, 0), (1e-3, 0), (1e-4, 0.9)]:
    path = gd(lr, momentum=m); plt.plot(path[:, 0], path[:, 1], label=f"lr={lr}, m={m}")
plt.legend(); plt.show()
```

Report the final loss for each setting and explain the differences.

### 🧪 Lab 2: Linear Regression Three Ways

On `sklearn.datasets.make_regression(n_samples=1000, n_features=5, noise=10)`:

1. Closed form: $\mathbf{w} = (X^\top X)^{-1}X^\top\mathbf{y}$ (use `np.linalg.solve`).
2. Full-batch gradient descent.
3. Mini-batch SGD with batch sizes 1, 32, and 256.

Plot the loss against the number of examples seen. Compare wall-clock time and final error.

### ✍️ Exercises

1. For $f(x) = 3x^2$, what is the largest learning rate for which gradient descent converges?
2. Is $f(x) = \max(0, x)$ convex? Is $f(x) = \sin x$?
3. Why does doubling the batch size often allow (roughly) increasing the learning rate?

## Key Takeaways

- Training = minimizing a loss with gradient-based updates.
- The learning rate controls stability. Curvature (Hessian eigenvalues) sets its limits.
- Mini-batch SGD with momentum/Adam + warmup + decay is the standard recipe.

## References

- Boyd & Vandenberghe, *Convex Optimization* (free PDF), Chapters 1–3, 9.
- Goh, G. (2017). *Why Momentum Really Works*. Distill.
- Ruder, S. (2016). *An Overview of Gradient Descent Optimization Algorithms*. arXiv:1609.04747.
