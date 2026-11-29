# Backpropagation

## Learning Objectives

- Derive backpropagation equations for a fully connected network.
- Understand reverse-mode automatic differentiation on computational graphs.
- Compute the softmax + cross-entropy gradient.
- Analyze the computational and memory cost of backprop.

## Theory

### Setup

For an $L$-layer network with pre-activations $\mathbf z^{(l)} = W^{(l)}\mathbf a^{(l-1)} + \mathbf b^{(l)}$ and activations $\mathbf a^{(l)} = \phi(\mathbf z^{(l)})$, with $\mathbf a^{(0)} = \mathbf x$ and loss $\mathcal L(\mathbf a^{(L)}, \mathbf y)$.

Define the **error signal** at layer $l$: $\boldsymbol\delta^{(l)} = \frac{\partial\mathcal L}{\partial\mathbf z^{(l)}}$.

### The Four Equations of Backpropagation

$$
\begin{aligned}
\text{(BP1)}\quad & \boldsymbol\delta^{(L)} = \nabla_{\mathbf a^{(L)}}\mathcal L \odot \phi'(\mathbf z^{(L)}) \\
\text{(BP2)}\quad & \boldsymbol\delta^{(l)} = \left(W^{(l+1)\top}\boldsymbol\delta^{(l+1)}\right)\odot\phi'(\mathbf z^{(l)}) \\
\text{(BP3)}\quad & \frac{\partial\mathcal L}{\partial W^{(l)}} = \boldsymbol\delta^{(l)}\,\mathbf a^{(l-1)\top} \\
\text{(BP4)}\quad & \frac{\partial\mathcal L}{\partial\mathbf b^{(l)}} = \boldsymbol\delta^{(l)}
\end{aligned}
$$

For a mini-batch (rows = examples), BP3 becomes $\frac{\partial\mathcal L}{\partial W} = \Delta^\top A_{\text{prev}}$ (averaged over the batch).

### Softmax + Cross-Entropy: A Beautiful Gradient

With logits $\mathbf z$, $\mathbf p = \mathrm{softmax}(\mathbf z)$, a one-hot target $\mathbf y$, and $\mathcal L = -\sum_k y_k\log p_k$:

$$
\frac{\partial\mathcal L}{\partial z_k} = p_k - y_k
$$

The gradient is simply *prediction minus target*. That is why frameworks fuse these two operations (`nn.CrossEntropyLoss` takes raw logits).

### Reverse-Mode Autodiff

Every operation is a node that knows its **local derivative**. Backprop:

1. **Forward:** compute and cache all intermediate values.
2. Topologically sort the graph.
3. **Backward:** start with $\frac{\partial\mathcal L}{\partial\mathcal L} = 1$, and for each node in reverse order, push its gradient to its inputs: `input.grad += local_derivative * node.grad`.

The `+=` is crucial: when a value is used in several places, the gradients **accumulate** (multivariate chain rule).

### Cost

- **Time:** a backward pass costs about 2× the forward pass. Training FLOPs ≈ 3× forward FLOPs. For transformers, this gives the standard estimate **training compute ≈ 6 × parameters × tokens** (Module 5).
- **Memory:** activations from the forward pass must be stored. **Gradient checkpointing** trades compute for memory by recomputing activations during the backward pass.

## Practice

### 🧪 Lab 1: Backprop by Hand

Network: 2 inputs → 2 hidden (sigmoid) → 1 output (sigmoid), MSE loss. Using $\mathbf x = (0.05, 0.10)$, target 0.01, and the weights from [Matt Mazur's worked example](https://mattmazur.com/2015/03/17/a-step-by-step-backpropagation-example/), compute every gradient by hand, then verify with PyTorch.

### 🧪 Lab 2: Verify the Softmax Gradient

```python
import torch
z = torch.randn(5, requires_grad=True); y = 2
loss = torch.nn.functional.cross_entropy(z.unsqueeze(0), torch.tensor([y]))
loss.backward()
p = torch.softmax(z.detach(), 0); onehot = torch.zeros(5); onehot[y] = 1
print(z.grad, p - onehot)   # identical
```

### 🧪 Lab 3: Build micrograd

Follow Karpathy's ["The spelled-out intro to neural networks and backpropagation: building micrograd"](https://www.youtube.com/watch?v=VMj-3S1tku0). This is Part A of the module assignment.

### ✍️ Exercises

1. Derive $\partial\mathcal L/\partial z_k = p_k - y_k$ for softmax + cross-entropy.
2. Derive BP2 from the chain rule.
3. Why must gradients accumulate (`+=`) rather than be assigned (`=`)? Give a graph where this matters.

## Key Takeaways

- Backprop = the chain rule + caching + reverse topological order.
- Gradients flow backward through transposed weight matrices.
- Training costs about 3× inference per token, and activation memory is often the bottleneck.

## References

- Rumelhart, Hinton & Williams (1986). *Learning representations by back-propagating errors*. Nature.
- Nielsen, M., Chapter 2: *How the backpropagation algorithm works*.
- Karpathy, A. (2016). *Yes you should understand backprop* (Medium).
- Olah, C. *Calculus on Computational Graphs: Backpropagation* (colah.github.io).
