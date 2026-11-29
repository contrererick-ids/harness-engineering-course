# Multivariable Calculus and Gradients

## Learning Objectives

- Compute derivatives, partial derivatives, and gradients.
- Apply the chain rule to compositions of functions, the basis of backpropagation.
- Understand Jacobians and Hessians, and verify gradients numerically.

## Theory

### Derivatives

The derivative measures the instantaneous rate of change:

$$
f'(x) = \lim_{h\to 0}\frac{f(x+h)-f(x)}{h}
$$

Rules you will use constantly:

| Function | Derivative |
|---|---|
| $x^n$ | $nx^{n-1}$ |
| $e^x$ | $e^x$ |
| $\ln x$ | $1/x$ |
| $\sigma(x) = \frac{1}{1+e^{-x}}$ | $\sigma(x)(1-\sigma(x))$ |
| $\tanh x$ | $1 - \tanh^2 x$ |
| $\max(0,x)$ (ReLU) | $1$ if $x>0$, $0$ otherwise |

### Partial Derivatives and the Gradient

For $f: \mathbb{R}^n \to \mathbb{R}$, the **gradient** collects all partial derivatives:

$$
\nabla f(\mathbf{x}) = \left(\frac{\partial f}{\partial x_1}, \dots, \frac{\partial f}{\partial x_n}\right)^\top
$$

**Key fact:** $\nabla f$ points in the direction of steepest *ascent*. Moving against it decreases $f$ fastest. This is the entire idea behind gradient descent.

### The Chain Rule

For $y = f(g(x))$:

$$
\frac{dy}{dx} = \frac{dy}{dg}\cdot\frac{dg}{dx}
$$

For a neural network $L = \ell(f_3(f_2(f_1(\mathbf{x}))))$, the gradient with respect to early parameters is a **product of local derivatives**. Backpropagation (Module 3) evaluates this product efficiently from the output backward, reusing intermediate results.

### Computational Graphs

```
x ──► [×w] ──► z ──► [+b] ──► u ──► [σ] ──► ŷ ──► [loss] ──► L
```

- **Forward pass:** compute values left to right.
- **Backward pass:** compute $\frac{\partial L}{\partial \text{node}}$ right to left, multiplying local derivatives.

This is **reverse-mode automatic differentiation**, the engine inside PyTorch, JAX, and TensorFlow.

### Jacobian and Hessian

For $\mathbf{f}: \mathbb{R}^n \to \mathbb{R}^m$, the **Jacobian** is the $m \times n$ matrix $J_{ij} = \frac{\partial f_i}{\partial x_j}$. In vectorized backprop, gradients flow through vector–Jacobian products: $\nabla_\mathbf{x} L = J^\top \nabla_\mathbf{f} L$.

The **Hessian** $H_{ij} = \frac{\partial^2 f}{\partial x_i \partial x_j}$ captures curvature. Its eigenvalues tell you whether a critical point is a minimum (all positive), a maximum (all negative), or a saddle (mixed). In high-dimensional neural networks, **saddle points are far more common than local minima**.

### Useful Matrix Calculus Identities

$$
\nabla_\mathbf{x}(\mathbf{a}^\top\mathbf{x}) = \mathbf{a}, \qquad
\nabla_\mathbf{x}(\mathbf{x}^\top A\mathbf{x}) = (A + A^\top)\mathbf{x}, \qquad
\nabla_W \|W\mathbf{x} - \mathbf{y}\|^2 = 2(W\mathbf{x}-\mathbf{y})\mathbf{x}^\top
$$

### Numerical Gradient Checking

Central differences approximate derivatives with error $O(h^2)$:

$$
\frac{\partial f}{\partial x_i} \approx \frac{f(\mathbf{x} + h\mathbf{e}_i) - f(\mathbf{x} - h\mathbf{e}_i)}{2h}
$$

Use this to **verify** analytical gradients. Never use it for training, because it is far too slow.

## Practice

### 🧪 Lab 1: Gradient Checking

```python
import numpy as np

def f(x):  # f(x, y) = x^2 y + sin(y)
    return x[0]**2 * x[1] + np.sin(x[1])

def grad_f(x):
    return np.array([2*x[0]*x[1], x[0]**2 + np.cos(x[1])])

def numerical_grad(f, x, h=1e-5):
    g = np.zeros_like(x)
    for i in range(len(x)):
        e = np.zeros_like(x); e[i] = h
        g[i] = (f(x + e) - f(x - e)) / (2 * h)
    return g

x = np.array([1.5, -0.7])
print(grad_f(x), numerical_grad(f, x))
rel_err = np.linalg.norm(grad_f(x) - numerical_grad(f, x)) / np.linalg.norm(grad_f(x))
print("relative error:", rel_err)   # should be < 1e-7
```

### 🧪 Lab 2: Manual Backprop Through a Neuron

For $\hat{y} = \sigma(wx + b)$ and $L = (\hat y - y)^2$, with $x = 2, w = 0.5, b = -1, y = 1$:

1. Compute the forward pass by hand.
2. Compute $\partial L/\partial w$ and $\partial L/\partial b$ using the chain rule.
3. Verify with `numerical_grad`.
4. Verify with PyTorch autograd:

```python
import torch
w = torch.tensor(0.5, requires_grad=True); b = torch.tensor(-1.0, requires_grad=True)
L = (torch.sigmoid(w * 2 + b) - 1) ** 2
L.backward(); print(w.grad, b.grad)
```

### ✍️ Exercises

1. Compute $\nabla f$ for $f(x,y,z) = e^{xy} + z^2 \ln x$.
2. Derive $\sigma'(x) = \sigma(x)(1-\sigma(x))$.
3. Compute the Hessian of $f(x,y) = x^2 - y^2$ at $(0,0)$. What kind of critical point is it?
4. Derive $\nabla_\mathbf{w} \frac{1}{n}\|X\mathbf{w} - \mathbf{y}\|^2$ (the linear regression gradient).

## Key Takeaways

- The gradient points uphill; learning means stepping downhill.
- The chain rule multiplied along a computational graph is backpropagation.
- Always gradient-check custom implementations.

## References

- 3Blue1Brown, *Essence of Calculus*.
- Parr & Howard (2018). *The Matrix Calculus You Need for Deep Learning*. arXiv:1802.01528.
- Baydin et al. (2018). *Automatic Differentiation in Machine Learning: a Survey*. JMLR.
