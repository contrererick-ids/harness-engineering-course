# Matrix Decompositions and Eigenvalues

## Learning Objectives

- Compute and interpret eigenvalues and eigenvectors.
- Understand eigendecomposition and Singular Value Decomposition (SVD).
- Apply PCA and low-rank approximation to real data.

## Theory

### Eigenvalues and Eigenvectors

A non-zero vector $\mathbf{v}$ is an **eigenvector** of a square matrix $A$ if:

$$
A\mathbf{v} = \lambda \mathbf{v}
$$

$A$ only *scales* $\mathbf{v}$ by the **eigenvalue** $\lambda$. You find eigenvalues by solving the characteristic equation:

$$
\det(A - \lambda I) = 0
$$

Why it matters in AI:

- **Stability of training.** In RNNs, repeatedly multiplying by $W$ makes signals explode if the largest $|\lambda| > 1$ and vanish if it is $< 1$ (Module 3).
- **Curvature.** Eigenvalues of the Hessian describe how curved the loss is in each direction (subtopic 06).
- **Graph algorithms.** PageRank is an eigenvector problem.

### Eigendecomposition

If $A$ has $n$ linearly independent eigenvectors:

$$
A = Q \Lambda Q^{-1}
$$

For a **symmetric** matrix ($A = A^\top$), such as a covariance matrix, the eigenvectors are orthogonal and the eigenvalues are real: $A = Q\Lambda Q^\top$ (the spectral theorem).

### Singular Value Decomposition (SVD)

Every matrix $A \in \mathbb{R}^{m \times n}$, square or not, can be factored as:

$$
A = U \Sigma V^\top
$$

- $U \in \mathbb{R}^{m\times m}$, $V \in \mathbb{R}^{n \times n}$: orthogonal (rotations/reflections).
- $\Sigma$: diagonal with non-negative **singular values** $\sigma_1 \ge \sigma_2 \ge \dots \ge 0$.

Geometrically: **rotate → scale along axes → rotate**.

### Low-Rank Approximation (Eckart–Young Theorem)

Keeping only the top $r$ singular values gives the best rank-$r$ approximation:

$$
A_r = \sum_{i=1}^{r} \sigma_i \mathbf{u}_i \mathbf{v}_i^\top, \qquad \|A - A_r\|_F = \sqrt{\textstyle\sum_{i>r}\sigma_i^2}
$$

Applications:

- **Compression:** store $r(m+n)$ numbers instead of $mn$.
- **LoRA** (Module 17): weight *updates* during fine-tuning tend to have low intrinsic rank.
- **Latent Semantic Analysis:** an early ancestor of embeddings that applied SVD to word–document matrices.

### Principal Component Analysis (PCA)

PCA finds the orthogonal directions of maximum variance:

1. Center the data: $X_c = X - \bar{X}$.
2. Covariance: $C = \frac{1}{n-1} X_c^\top X_c$.
3. Eigen-decompose $C$ (or SVD of $X_c$). The eigenvectors are the principal components, and the eigenvalues are the variance explained.
4. Project: $Z = X_c V_r$.

PCA is widely used to **visualize embeddings** in 2D/3D.

## Practice

### 🧪 Lab 1: Eigen-Intuition

```python
import numpy as np
A = np.array([[2.0, 1.0], [1.0, 2.0]])
vals, vecs = np.linalg.eig(A)
print(vals)          # [3., 1.]
print(vecs)          # columns are eigenvectors
v = vecs[:, 0]
print(A @ v, vals[0] * v)   # equal

# Power iteration: repeated multiplication converges to the dominant eigenvector
x = np.random.randn(2)
for _ in range(50):
    x = A @ x; x /= np.linalg.norm(x)
print(x)
```

### 🧪 Lab 2: Image Compression with SVD

```python
import numpy as np, matplotlib.pyplot as plt
from sklearn.datasets import load_sample_image
img = load_sample_image("china.jpg").mean(axis=2)  # grayscale (427, 640)
U, S, Vt = np.linalg.svd(img, full_matrices=False)
fig, axes = plt.subplots(1, 4, figsize=(16, 4))
for ax, r in zip(axes, [5, 20, 50, 200]):
    approx = (U[:, :r] * S[:r]) @ Vt[:r]
    ax.imshow(approx, cmap="gray"); ax.set_title(f"rank {r}"); ax.axis("off")
plt.show()
```

Compute the compression ratio for each rank and the share of energy kept: $\sum_{i\le r}\sigma_i^2 / \sum_i \sigma_i^2$.

### 🧪 Lab 3: PCA on Digits

Use `sklearn.datasets.load_digits()` and implement PCA **from scratch** with `np.linalg.svd`. Plot the 2D projection colored by digit, and compare it with `sklearn.decomposition.PCA`.

### ✍️ Exercises

1. Find the eigenvalues of $\begin{pmatrix}4 & 1\\ 2 & 3\end{pmatrix}$ by hand.
2. A weight matrix is $4096 \times 4096$. How many parameters does a rank-16 factorization $BA$ have? What fraction of the original is that?
3. Why are the eigenvalues of a covariance matrix always non-negative?

## Key Takeaways

- Eigenvectors are directions a matrix only stretches.
- SVD works for any matrix and gives optimal low-rank approximations.
- Low rank → compression → efficient fine-tuning (LoRA).

## References

- Deisenroth et al., *Mathematics for Machine Learning*, Chapter 4.
- Strang, G. *Linear Algebra and Learning from Data* (2019).
- Hu, E. et al. (2021). *LoRA: Low-Rank Adaptation of Large Language Models*. arXiv:2106.09685.
