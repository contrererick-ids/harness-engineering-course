# Activation Functions

## Learning Objectives

- Compare sigmoid, tanh, ReLU, Leaky ReLU, GELU, SiLU/Swish, and SwiGLU.
- Explain vanishing gradients and dead neurons.
- Choose weight initialization to match the activation.

## Theory

### Common Activations

| Name | Formula | Derivative | Notes |
|---|---|---|---|
| Sigmoid | $\sigma(z)=\frac{1}{1+e^{-z}}$ | $\sigma(1-\sigma)$, max 0.25 | Saturates; outputs not zero-centered. Used for gates and binary outputs |
| Tanh | $\tanh z$ | $1-\tanh^2 z$ | Zero-centered, still saturates. Used in RNNs |
| ReLU | $\max(0,z)$ | $\mathbb 1[z>0]$ | Cheap, no saturation for $z>0$; "dead" neurons for $z<0$ |
| Leaky ReLU | $\max(\alpha z, z)$ | $1$ or $\alpha$ | Fixes dead neurons |
| GELU | $z\,\Phi(z)$ | smooth | Used in BERT and GPT-2/3 |
| SiLU / Swish | $z\,\sigma(z)$ | smooth | Used in many modern models |
| SwiGLU | $(\mathrm{SiLU}(xW_1)\odot xV)W_2$ | — | Gated feed-forward used in Llama, PaLM, Mistral, and many other LLMs |

$\Phi$ is the standard normal CDF. A common approximation: $\mathrm{GELU}(z)\approx 0.5z\left(1+\tanh\left[\sqrt{2/\pi}(z+0.044715z^3)\right]\right)$.

### Vanishing and Exploding Gradients

Backpropagation multiplies local derivatives across layers. With sigmoid, each factor is $\le 0.25$, so after 10 layers the gradient can shrink by a factor of $\sim 10^{-6}$. Early layers stop learning. Conversely, factors $>1$ make gradients explode.

Remedies: ReLU-family activations, careful **initialization**, **normalization** layers, **residual connections** (Module 4), and gradient clipping.

### Dead ReLUs

If a neuron's pre-activation is negative for all inputs, its gradient is zero forever. Causes include large learning rates and a negative bias drift. Leaky ReLU, GELU, and proper initialization help.

### Initialization

The goal is to keep the variance of activations (forward) and gradients (backward) roughly constant across layers.

- **Xavier/Glorot** (tanh/sigmoid): $\mathrm{Var}(W) = \frac{2}{n_\text{in} + n_\text{out}}$.
- **He/Kaiming** (ReLU): $\mathrm{Var}(W) = \frac{2}{n_\text{in}}$. The factor 2 compensates for ReLU zeroing half the inputs.

Derivation sketch: for $z = \sum_{i=1}^{n} w_i x_i$ with independent zero-mean terms, $\mathrm{Var}(z) = n\,\mathrm{Var}(w)\,\mathrm{Var}(x)$. Setting $\mathrm{Var}(z) = \mathrm{Var}(x)$ gives $\mathrm{Var}(w) = 1/n$.

## Practice

### 🧪 Lab 1: Plot Activations and Derivatives

Plot all the activations above and their derivatives on $[-5, 5]$ with NumPy and Matplotlib.

### 🧪 Lab 2: Watch Gradients Vanish

```python
import torch, torch.nn as nn
def grad_norms(act, init, depth=20, width=256):
    layers = []
    for _ in range(depth):
        lin = nn.Linear(width, width); init(lin.weight); nn.init.zeros_(lin.bias)
        layers += [lin, act()]
    net = nn.Sequential(*layers)
    x = torch.randn(512, width); net(x).pow(2).mean().backward()
    return [l.weight.grad.norm().item() for l in net if isinstance(l, nn.Linear)]

print("sigmoid+normal(0.01):", grad_norms(nn.Sigmoid, lambda w: nn.init.normal_(w, std=0.01))[:3])
print("relu+kaiming:        ", grad_norms(nn.ReLU, lambda w: nn.init.kaiming_normal_(w, nonlinearity="relu"))[:3])
```

Plot the gradient norm per layer for four combinations: {sigmoid, ReLU} × {naive, proper} initialization. Also plot the activation standard deviation per layer.

### ✍️ Exercises

1. What is the maximum value of $\sigma'(z)$, and at what $z$?
2. Derive the He initialization variance for ReLU.
3. Why are sigmoids still used inside LSTM gates?

## Key Takeaways

- Saturating activations cause vanishing gradients in deep networks.
- ReLU and its smooth cousins (GELU, SiLU) dominate; SwiGLU is standard in LLMs.
- Initialization must match the activation to preserve signal variance.

## References

- Glorot & Bengio (2010). *Understanding the difficulty of training deep feedforward neural networks*.
- He, K. et al. (2015). *Delving Deep into Rectifiers*. arXiv:1502.01852.
- Hendrycks & Gimpel (2016). *Gaussian Error Linear Units (GELUs)*. arXiv:1606.08415.
- Shazeer, N. (2020). *GLU Variants Improve Transformer*. arXiv:2002.05202.
