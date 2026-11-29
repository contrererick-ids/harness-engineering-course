# Neural Networks from Scratch

## Learning Objectives

- Implement a modular neural network library in NumPy with forward and backward passes.
- Train it on MNIST to above 97% accuracy.
- Debug training with gradient checks and sanity checks.

## Theory

### Design: Layers as Modules

Every layer implements two methods:

```python
class Layer:
    def forward(self, x):    # compute output, cache what backward needs
        ...
    def backward(self, grad_out):  # given dL/d(output), return dL/d(input); store dL/d(params)
        ...
```

This is the same abstraction used by PyTorch's `nn.Module` + autograd, made explicit.

### Gradients You Need

| Layer | Forward | Backward |
|---|---|---|
| Linear | $Y = XW + \mathbf b$ | $\frac{\partial L}{\partial W} = X^\top G$, $\frac{\partial L}{\partial\mathbf b} = \sum_\text{rows}G$, $\frac{\partial L}{\partial X} = GW^\top$ |
| ReLU | $Y = \max(0,X)$ | $G\odot\mathbb 1[X>0]$ |
| Softmax-CE | $L = -\frac1B\sum\log p_{i,y_i}$ | $\frac1B(P - Y_\text{onehot})$ |

(Here $G = \partial L/\partial Y$ and $X$ is a $B\times d_\text{in}$ batch.)

### Debugging Checklist (Karpathy's "Recipe for Training Neural Networks")

1. **Check the initial loss.** For $K$ classes with random init it should be $\approx\ln K$ (2.30 for 10 classes).
2. **Overfit one batch.** A correct model must reach ~0 loss on 32 examples.
3. **Gradient check** every layer with central differences on tiny inputs (double precision).
4. **Visualize the inputs** right before they enter the network.
5. **Monitor** the loss, gradient norms, and activation statistics per layer.

## Practice

### 🧪 Lab: Build `numpynet`

Complete this skeleton:

```python
import numpy as np

class Linear:
    def __init__(self, din, dout):
        self.W = np.random.randn(din, dout) * np.sqrt(2 / din)  # He init
        self.b = np.zeros(dout)
    def forward(self, x):
        self.x = x; return x @ self.W + self.b
    def backward(self, g):
        self.dW = self.x.T @ g; self.db = g.sum(0); return g @ self.W.T
    def params(self): return [(self.W, self.dW), (self.b, self.db)]

class ReLU:
    def forward(self, x): self.mask = x > 0; return x * self.mask
    def backward(self, g): return g * self.mask
    def params(self): return []

class SoftmaxCrossEntropy:
    def forward(self, logits, y):
        z = logits - logits.max(1, keepdims=True)
        self.p = np.exp(z) / np.exp(z).sum(1, keepdims=True); self.y = y
        return -np.log(self.p[np.arange(len(y)), y] + 1e-12).mean()
    def backward(self):
        g = self.p.copy(); g[np.arange(len(self.y)), self.y] -= 1; return g / len(self.y)

class Sequential:
    def __init__(self, *layers): self.layers = layers
    def forward(self, x):
        for l in self.layers: x = l.forward(x)
        return x
    def backward(self, g):
        for l in reversed(self.layers): g = l.backward(g)
    def params(self): return [p for l in self.layers for p in l.params()]

# TODO 1: implement an SGD-with-momentum or Adam optimizer class
# TODO 2: load MNIST (e.g., sklearn.datasets.fetch_openml("mnist_784")), normalize to [0, 1]
# TODO 3: training loop with mini-batches, report validation accuracy per epoch
# TODO 4: add Dropout and a gradient-check utility
```

**Targets:** ≥ 97% test accuracy with 784-256-128-10, verified gradient checks for each layer (relative error < 1e-6 in float64), and a plot of training/validation curves.

### ✍️ Stretch Goals

- Add a `Conv2d` layer using `im2col`.
- Add `BatchNorm1d` with a correct backward pass.
- Compare the speed with PyTorch on CPU.

## Key Takeaways

- A deep learning framework is layers + cached forward values + chain rule + optimizer.
- Sanity checks (initial loss, overfit one batch, gradient check) catch most bugs.

## References

- Karpathy, A. (2019). [*A Recipe for Training Neural Networks*](https://karpathy.github.io/2019/04/25/recipe/).
- Stanford CS231n Assignment 2 (fully connected nets, BatchNorm, dropout).
