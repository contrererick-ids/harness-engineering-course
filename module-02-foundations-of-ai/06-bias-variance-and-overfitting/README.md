# Bias, Variance and Overfitting

## Learning Objectives

- Decompose prediction error into bias, variance, and irreducible noise.
- Diagnose underfitting and overfitting with learning and validation curves.
- Apply remedies, and understand modern phenomena like double descent.

## Theory

### The Bias–Variance Decomposition

For squared error, with $y = f(x) + \epsilon$ and $\mathrm{Var}(\epsilon) = \sigma^2$:

$$
\mathbb E\left[(y - \hat f(x))^2\right] = \underbrace{\left(\mathbb E[\hat f(x)] - f(x)\right)^2}_{\text{Bias}^2} + \underbrace{\mathbb E\left[(\hat f(x) - \mathbb E[\hat f(x)])^2\right]}_{\text{Variance}} + \underbrace{\sigma^2}_{\text{Noise}}
$$

- **Bias:** error from wrong assumptions (model too simple). This is **underfitting**.
- **Variance:** sensitivity to the particular training sample (model too flexible). This is **overfitting**.

### Diagnosis

| Symptom | Diagnosis | Remedies |
|---|---|---|
| High train error, high val error | High bias | Bigger model, better features, train longer, less regularization |
| Low train error, much higher val error | High variance | More data, regularization, simpler model, early stopping, augmentation, ensembling |
| Both low, small gap | Good fit | Ship it (after testing) |

**Learning curves** (error vs. training set size) show whether more data will help: if the validation curve is still decreasing, collect more data.

### Regularization

- **L2 (weight decay)** and **L1** penalties.
- **Early stopping:** stop when validation loss stops improving.
- **Dropout**, **data augmentation**, **label smoothing** (Module 3).
- **Ensembling:** averaging reduces variance.

### Modern Twist: Double Descent

Classical theory predicts a U-shaped test error as capacity grows. Deep networks show **double descent** (Belkin et al., 2019; Nakkiran et al., 2019): test error peaks around the *interpolation threshold* (where the model can just fit the training data) and then **decreases again** as models grow far larger. This is part of why huge overparameterized models such as LLMs generalize well.

### Overfitting in the LLM Era

- **Memorization** of training data (privacy and copyright risks).
- **Overfitting to benchmarks:** models tuned to leaderboards rather than real use (Goodhart's law: *"When a measure becomes a target, it ceases to be a good measure."*).
- **Prompt overfitting:** a prompt tuned on 10 examples that fails on the 11th. You will guard against this with eval sets in Modules 7 and 16.

## Practice

### 🧪 Lab 1: Polynomial Regression and the U-Curve

```python
import numpy as np, matplotlib.pyplot as plt
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import PolynomialFeatures
from sklearn.linear_model import LinearRegression
from sklearn.metrics import mean_squared_error

rng = np.random.default_rng(0)
f = lambda x: np.sin(2 * np.pi * x)
Xtr = rng.uniform(0, 1, 30)[:, None]; ytr = f(Xtr).ravel() + rng.normal(0, 0.2, 30)
Xte = rng.uniform(0, 1, 500)[:, None]; yte = f(Xte).ravel() + rng.normal(0, 0.2, 500)
degrees, tr, te = range(1, 16), [], []
for d in degrees:
    m = make_pipeline(PolynomialFeatures(d), LinearRegression()).fit(Xtr, ytr)
    tr.append(mean_squared_error(ytr, m.predict(Xtr))); te.append(mean_squared_error(yte, m.predict(Xte)))
plt.plot(degrees, tr, label="train"); plt.plot(degrees, te, label="test"); plt.yscale("log"); plt.legend(); plt.show()
```

Then add Ridge regularization with several values of $\alpha$ at degree 15 and observe the effect.

### 🧪 Lab 2: Empirical Bias–Variance

Repeat Lab 1 by training 200 models of each degree on different random training sets. At fixed test points, estimate bias² and variance numerically, and plot both against degree.

### 🧪 Lab 3: Learning Curves

Use `sklearn.model_selection.learning_curve` with a decision tree (max_depth = 2, 5, None) on a dataset of your choice. Diagnose each.

### ✍️ Exercises

1. Your model has 2% training error and 25% validation error. List three actions in order of priority.
2. Explain Goodhart's law with an example from LLM benchmarks.

## Key Takeaways

- Error = bias² + variance + noise.
- Learning curves tell you whether to get more data or a better model.
- Overparameterized models can generalize (double descent), but memorization and benchmark overfitting are real risks.

## References

- Belkin, M. et al. (2019). *Reconciling modern machine learning practice and the bias-variance trade-off*. PNAS.
- Nakkiran, P. et al. (2019). *Deep Double Descent*. arXiv:1912.02292.
- Ng, A. *Machine Learning Yearning* (free), chapters on bias and variance.
