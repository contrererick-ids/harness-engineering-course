# Linear Algebra: Vectors, Matrices and Tensors

## Learning Objectives

- Represent data as vectors, matrices, and tensors.
- Compute dot products, norms, matrix products, and interpret them geometrically.
- Understand broadcasting and tensor shapes as used in deep learning frameworks.

## Theory

### Scalars, Vectors, Matrices, Tensors

| Object | Notation | Shape | AI example |
|---|---|---|---|
| Scalar | $a$ | `()` | Loss value, learning rate |
| Vector | $\mathbf{x} \in \mathbb{R}^n$ | `(n,)` | Word embedding, one data sample |
| Matrix | $W \in \mathbb{R}^{m \times n}$ | `(m, n)` | Weights of a linear layer |
| Tensor | $\mathcal{T} \in \mathbb{R}^{b \times s \times d}$ | `(b, s, d)` | A batch of token sequences: batch × sequence × embedding |

### The Dot Product

$$
\mathbf{a} \cdot \mathbf{b} = \sum_{i=1}^{n} a_i b_i = \|\mathbf{a}\| \|\mathbf{b}\| \cos\theta
$$

The dot product measures **alignment**. It is the core operation behind:

- **Neurons**: $z = \mathbf{w} \cdot \mathbf{x} + b$.
- **Attention scores**: $q \cdot k$ (Module 4).
- **Semantic search**: cosine similarity between embeddings (Module 12).

**Cosine similarity** normalizes out magnitude:

$$
\cos(\mathbf{a}, \mathbf{b}) = \frac{\mathbf{a} \cdot \mathbf{b}}{\|\mathbf{a}\|\|\mathbf{b}\|} \in [-1, 1]
$$

### Norms

$$
\|\mathbf{x}\|_1 = \sum_i |x_i|, \qquad \|\mathbf{x}\|_2 = \sqrt{\sum_i x_i^2}, \qquad \|\mathbf{x}\|_\infty = \max_i |x_i|
$$

L1 and L2 norms appear as **regularizers** (Module 3) and in **gradient clipping**.

### Matrix Multiplication

For $A \in \mathbb{R}^{m \times k}$ and $B \in \mathbb{R}^{k \times n}$:

$$
(AB)_{ij} = \sum_{l=1}^{k} A_{il} B_{lj}
$$

Interpretations:

1. **Row × column dot products.** Each output entry is a dot product.
2. **Linear transformation.** $W\mathbf{x}$ maps $\mathbf{x}$ from $\mathbb{R}^n$ to $\mathbb{R}^m$: rotating, scaling, projecting.
3. **Composition.** $(AB)\mathbf{x} = A(B\mathbf{x})$. Stacking linear layers without nonlinearities is still one linear map, which is why neural networks need activation functions.

Cost: $O(mkn)$ multiply-adds. LLM training and inference consist overwhelmingly of matrix multiplications, which is why GPUs (massively parallel matmul engines) dominate AI.

### Transpose, Identity, Inverse

- $(A^\top)_{ij} = A_{ji}$, and $(AB)^\top = B^\top A^\top$.
- $I\mathbf{x} = \mathbf{x}$.
- $A^{-1}A = I$ exists only if $A$ is square and full-rank (non-zero determinant).

### Linear Independence, Span, Rank

A set of vectors is **linearly independent** if none is a combination of the others. The **rank** of a matrix is the number of linearly independent columns. Low-rank matrices compress information. This idea powers **LoRA** fine-tuning (Module 17), which learns weight updates $\Delta W = BA$ with a small inner dimension $r$.

### Tensors and Broadcasting

Deep learning frameworks operate on n-dimensional arrays. **Broadcasting** lets you combine arrays of different shapes by virtually stretching dimensions of size 1:

```
X:    (batch=32, features=768)
bias:             (768,)
X + bias → (32, 768)    # bias added to every row
```

Shape bugs are the most common bugs in ML code. Always annotate shapes in comments.

## Practice

### 🧪 Lab 1: NumPy Fundamentals

```python
import numpy as np

a = np.array([1.0, 2.0, 3.0])
b = np.array([4.0, -1.0, 0.5])
print("dot:", a @ b)
print("cosine:", a @ b / (np.linalg.norm(a) * np.linalg.norm(b)))

W = np.random.randn(4, 3)        # layer: R^3 -> R^4
x = np.random.randn(3)
print("Wx shape:", (W @ x).shape) # (4,)

X = np.random.randn(32, 3)       # batch of 32 samples
Y = X @ W.T + np.zeros(4)        # (32, 4), broadcasting the bias
print(Y.shape)
```

### 🧪 Lab 2: Linear Maps as Geometry

Plot the unit square and its image under these matrices, then describe each transformation:

$$
R = \begin{pmatrix}0 & -1\\ 1 & 0\end{pmatrix},\quad
S = \begin{pmatrix}2 & 0\\ 0 & 0.5\end{pmatrix},\quad
H = \begin{pmatrix}1 & 1\\ 0 & 1\end{pmatrix},\quad
P = \begin{pmatrix}1 & 0\\ 0 & 0\end{pmatrix}
$$

### ✍️ Exercises

1. Compute by hand $\begin{pmatrix}1&2\\3&4\end{pmatrix}\begin{pmatrix}0&1\\1&0\end{pmatrix}$. What did the right matrix do to the columns?
2. Prove that $\|\mathbf{a} - \mathbf{b}\|_2^2 = \|\mathbf{a}\|^2 + \|\mathbf{b}\|^2 - 2\,\mathbf{a}\cdot\mathbf{b}$. What does it imply for unit-norm embeddings?
3. A transformer layer receives input of shape `(8, 512, 1024)` and multiplies it by $W \in \mathbb{R}^{1024 \times 4096}$. What is the output shape, and how many multiply-adds are performed?
4. What is the rank of $\begin{pmatrix}1&2&3\\2&4&6\\1&0&1\end{pmatrix}$?

## Key Takeaways

- The dot product measures similarity; matrix multiplication is a batch of dot products.
- A neural network layer is a linear map followed by a nonlinearity.
- Rank measures how much information a matrix really contains.
- Track tensor shapes rigorously.

## References

- 3Blue1Brown, *Essence of Linear Algebra*, chapters 1–9.
- Deisenroth et al., *Mathematics for Machine Learning*, Chapter 2.
- Strang, G. *Introduction to Linear Algebra* and MIT OCW 18.06.
