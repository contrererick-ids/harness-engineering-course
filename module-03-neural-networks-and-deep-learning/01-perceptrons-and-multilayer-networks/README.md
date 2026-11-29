# Perceptrons and Multilayer Networks

## Learning Objectives

- Describe the artificial neuron and the perceptron learning rule.
- Explain why single-layer models cannot solve XOR and how hidden layers fix this.
- State the universal approximation theorem and its practical limits.
- Write the forward pass of an MLP in matrix form.

## Theory

### The Artificial Neuron

$$
z = \sum_{i=1}^n w_i x_i + b = \mathbf w^\top\mathbf x + b, \qquad a = \phi(z)
$$

- $\mathbf w$: weights (learned importance of each input).
- $b$: bias (shifts the decision threshold).
- $\phi$: activation function (introduces nonlinearity).

### The Perceptron (Rosenblatt, 1958)

$\phi$ is a step function: $\hat y = \mathbb 1[\mathbf w^\top\mathbf x + b > 0]$. The learning rule for each misclassified example is:

$$
\mathbf w \leftarrow \mathbf w + \eta(y - \hat y)\mathbf x
$$

The **perceptron convergence theorem** guarantees it finds a separating hyperplane *if one exists*.

### The XOR Problem

| $x_1$ | $x_2$ | XOR |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

No single line separates the 1s from the 0s. A **hidden layer** fixes this: one hidden neuron computes OR, another computes AND, and the output computes "OR and not AND". Hidden layers **transform the space** until the classes become linearly separable.

### Multilayer Perceptron (MLP)

For layer $l$ with $n_l$ neurons:

$$
\mathbf h^{(l)} = \phi\left(W^{(l)}\mathbf h^{(l-1)} + \mathbf b^{(l)}\right), \qquad W^{(l)}\in\mathbb R^{n_l\times n_{l-1}}
$$

For a batch $X\in\mathbb R^{B\times d}$ (row-major, as in PyTorch): $H^{(l)} = \phi(H^{(l-1)}W^{(l)\top} + \mathbf b^{(l)})$.

```
Input (d) ──► Linear ──► ReLU ──► Linear ──► ReLU ──► Linear ──► Softmax ──► ŷ (classes)
```

**Parameter count** of a layer: $n_l \times n_{l-1} + n_l$.

### Why Nonlinearity Is Essential

Without $\phi$: $W_3(W_2(W_1\mathbf x)) = (W_3W_2W_1)\mathbf x = W'\mathbf x$. Any depth collapses to a single linear layer.

### Universal Approximation Theorem

An MLP with one hidden layer and a non-polynomial activation can approximate any continuous function on a compact domain to arbitrary precision, given enough hidden units (Cybenko, 1989; Hornik, 1991; Leshno et al., 1993).

Caveats:

- It says nothing about **how many** units are needed (possibly exponentially many).
- It says nothing about whether gradient descent will **find** the weights.
- It says nothing about **generalization**.

Deep networks are preferred because depth allows **compositional** representations that are exponentially more efficient for many natural functions.

### Output Layers and Losses

| Task | Output activation | Loss |
|---|---|---|
| Regression | Identity | MSE |
| Binary classification | Sigmoid | Binary cross-entropy |
| Multiclass | Softmax | Categorical cross-entropy |
| Multi-label | Sigmoid per label | BCE per label |
| Language modeling | Softmax over vocabulary | Cross-entropy on next token |

## Practice

### 🧪 Lab 1: Perceptron Learning

Implement the perceptron rule in NumPy. Train it on AND, OR, and XOR. Plot the decision line after each epoch. Confirm that XOR never converges.

### 🧪 Lab 2: Solve XOR by Hand

Choose weights manually (step activation) for a 2-2-1 network that computes XOR. Then train a 2-4-1 MLP with sigmoid activations using `sklearn.neural_network.MLPClassifier` and plot what each hidden neuron learned.

### 🧪 Lab 3: TensorFlow Playground

Open [playground.tensorflow.org](https://playground.tensorflow.org/). For the spiral dataset, find the smallest network that achieves a test loss < 0.1. Document the architecture, activation, and learning rate. Explain why adding the features $x_1^2$ or $\sin(x_1)$ changes the required depth.

### ✍️ Exercises

1. Count the parameters of an MLP with layer sizes 784 → 512 → 256 → 10.
2. Show that a network with linear activations and 10 layers is equivalent to logistic regression when the last layer uses a sigmoid.

## Key Takeaways

- A neuron is a dot product plus a nonlinearity.
- Hidden layers warp the input space to make problems linearly separable.
- Depth gives efficient compositional representations; nonlinearity is mandatory.

## References

- Rosenblatt, F. (1958). *The Perceptron*. Psychological Review.
- Cybenko, G. (1989). *Approximation by superpositions of a sigmoidal function*.
- Nielsen, M. *Neural Networks and Deep Learning*, Chapters 1 and 4 (a visual proof of universality).
