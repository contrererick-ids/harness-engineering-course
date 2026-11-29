# Module 1: Mathematical Foundations for AI

**Estimated effort:** 20 hours · **Prerequisites:** Module 0, high-school algebra, basic Python

## Overview

Every modern AI system runs on four kinds of mathematics: **linear algebra** (how data and weights are represented), **calculus** (how models learn), **probability** (how models express uncertainty and generate text), and **information theory** (how we measure what models know). This module builds each one with code, so that later modules (backpropagation, attention, RLHF, diffusion) read as applications of ideas you already understand.

## Learning Objectives

- Represent data, embeddings, and layers as vectors, matrices, and tensors, and manipulate them in NumPy.
- Explain eigendecomposition and SVD and connect them to PCA, low-rank adaptation, and compression.
- Compute gradients, Jacobians, and apply the chain rule to composite functions.
- Use probability distributions, Bayes' theorem, expectation, and maximum likelihood.
- Define entropy, cross-entropy, KL divergence, and perplexity, and explain why they are used as losses.
- Implement gradient descent and analyze convexity, learning rates, and convergence.

## Contents

| # | Subtopic | Type |
|---|---|---|
| 01 | [Linear Algebra: Vectors, Matrices and Tensors](01-linear-algebra/) | 📖 🧪 |
| 02 | [Matrix Decompositions and Eigenvalues](02-matrix-decompositions-and-eigenvalues/) | 📖 🧪 |
| 03 | [Multivariable Calculus and Gradients](03-multivariable-calculus-and-gradients/) | 📖 🧪 |
| 04 | [Probability and Statistics](04-probability-and-statistics/) | 📖 🧪 |
| 05 | [Information Theory](05-information-theory/) | 📖 🧪 |
| 06 | [Optimization Fundamentals](06-optimization-fundamentals/) | 📖 🧪 |

## 🛠️ Module Assignment: `tinymath`, a Mini Numerical Library

Build a small Python package in `submissions/module-01-mathematical-foundations/tinymath/` that uses **only the Python standard library** (no NumPy) for the core and NumPy only for tests:

1. `Vector` and `Matrix` classes with addition, scalar multiplication, dot product, matrix multiplication, transpose, and norm.
2. `numerical_gradient(f, x, h=1e-5)` using central differences.
3. `softmax`, `cross_entropy`, `kl_divergence` (numerically stable).
4. `gradient_descent(f, grad_f, x0, lr, steps)` that returns the trajectory.
5. A `tests/` folder with `pytest` tests comparing your results with NumPy.
6. A notebook or script that minimizes the Rosenbrock function and plots the trajectory for three learning rates.

## Recommended Resources

- 3Blue1Brown, *Essence of Linear Algebra* and *Essence of Calculus* (YouTube, free).
- Deisenroth, Faisal & Ong, *Mathematics for Machine Learning* (free PDF: [mml-book.github.io](https://mml-book.github.io/)).
- Goodfellow, Bengio & Courville, *Deep Learning*, Chapters 2–4 ([deeplearningbook.org](https://www.deeplearningbook.org/)).

## Solutions

See [solutions/](solutions/).
