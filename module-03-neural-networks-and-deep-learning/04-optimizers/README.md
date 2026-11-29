# Optimizers

## Learning Objectives

- Derive the update rules for SGD, momentum, Nesterov, AdaGrad, RMSProp, Adam, and AdamW.
- Explain bias correction in Adam and decoupled weight decay in AdamW.
- Apply learning rate schedules and gradient clipping.

## Theory

Notation: parameters $\theta$, gradient $g_t = \nabla_\theta\mathcal L(\theta_t)$, learning rate $\eta$.

### SGD

$$\theta_{t+1} = \theta_t - \eta g_t$$

### Momentum (Polyak)

$$v_t = \beta v_{t-1} + g_t, \qquad \theta_{t+1} = \theta_t - \eta v_t$$

It accelerates along consistent directions and damps oscillations. Typical $\beta = 0.9$.

### Nesterov Accelerated Gradient

It evaluates the gradient at the "look-ahead" position $\theta_t - \eta\beta v_{t-1}$, which gives a slightly better correction.

### AdaGrad

$$G_t = G_{t-1} + g_t^2, \qquad \theta_{t+1} = \theta_t - \frac{\eta}{\sqrt{G_t}+\epsilon}g_t$$

Per-parameter learning rates: rare features get bigger updates. But $G_t$ only grows, so the learning rate decays to zero.

### RMSProp

$$s_t = \rho s_{t-1} + (1-\rho)g_t^2, \qquad \theta_{t+1} = \theta_t - \frac{\eta}{\sqrt{s_t}+\epsilon}g_t$$

An exponential moving average fixes AdaGrad's decay.

### Adam (Kingma & Ba, 2014)

$$
\begin{aligned}
m_t &= \beta_1 m_{t-1} + (1-\beta_1)g_t &\text{(1st moment: momentum)}\\
v_t &= \beta_2 v_{t-1} + (1-\beta_2)g_t^2 &\text{(2nd moment: scale)}\\
\hat m_t &= \frac{m_t}{1-\beta_1^t},\quad \hat v_t = \frac{v_t}{1-\beta_2^t} &\text{(bias correction)}\\
\theta_{t+1} &= \theta_t - \eta\frac{\hat m_t}{\sqrt{\hat v_t}+\epsilon}
\end{aligned}
$$

Defaults: $\beta_1 = 0.9$, $\beta_2 = 0.999$, $\epsilon = 10^{-8}$. LLMs often use $\beta_2 = 0.95$ for stability.

**Bias correction:** $m_0 = v_0 = 0$, so early estimates are biased toward zero. Dividing by $1-\beta^t$ corrects this.

### AdamW (Loshchilov & Hutter, 2017)

Adding L2 to the loss inside Adam couples the decay to the adaptive scaling, which weakens it for parameters with large gradients. AdamW **decouples** weight decay:

$$\theta_{t+1} = \theta_t - \eta\left(\frac{\hat m_t}{\sqrt{\hat v_t}+\epsilon} + \lambda\theta_t\right)$$

**AdamW is the default optimizer for training transformers.** Note its memory cost: two extra values ($m$, $v$) per parameter, so optimizer state is about 2× the model size in FP32.

### Newer Optimizers (Awareness)

- **Lion** (sign-based, less memory).
- **Adafactor** (factored second moments, low memory).
- **Muon** (orthogonalized momentum updates for matrix parameters; used in several recent LLM training runs).
- **Shampoo/SOAP** (preconditioned second-order-like methods).

### Learning Rate Schedules

- **Step decay**, **exponential decay**.
- **Warmup + cosine decay** (the LLM standard).
- **Warmup-Stable-Decay (WSD):** a constant phase followed by a short decay, which allows continued training.
- **One-cycle** (Smith): fast convergence for CNNs.
- **LR range test:** increase the LR exponentially for a few hundred steps and pick a value just below where the loss explodes.

### Gradient Clipping

$$g \leftarrow g\cdot\min\left(1, \frac{c}{\|g\|}\right)$$

This limits the global gradient norm (typically $c = 1.0$). It is essential for RNNs and transformers to prevent loss spikes.

## Practice

### 🧪 Lab 1: Implement the Optimizers

Implement SGD, Momentum, RMSProp, and Adam as Python classes with a `step(params, grads)` method. Run them on the Rosenbrock function and on Beale's function. Animate or plot the trajectories on contour plots.

### 🧪 Lab 2: Optimizer Showdown on MNIST

Train the same MLP (784-256-128-10) on MNIST with SGD (0.1), SGD+momentum, Adam (1e-3), and AdamW (1e-3, wd=0.01) for 10 epochs. Plot training loss and validation accuracy. Then run an LR range test for Adam.

### 🧪 Lab 3: Schedules

Implement linear warmup + cosine decay with `torch.optim.lr_scheduler.LambdaLR`. Compare it with a constant LR on your MNIST setup.

### ✍️ Exercises

1. Show that, without bias correction, $\mathbb E[m_1] = (1-\beta_1)\mathbb E[g]$.
2. A 7B-parameter model is trained with AdamW in mixed precision (BF16 weights + FP32 master weights, FP32 $m$ and $v$). Estimate the memory for weights + gradients + optimizer state.

## Key Takeaways

- Momentum smooths; adaptive methods rescale per parameter; Adam does both.
- AdamW + warmup + cosine decay + gradient clipping is the transformer recipe.
- Optimizer state can exceed the model's own memory.

## References

- Kingma & Ba (2014). *Adam: A Method for Stochastic Optimization*. arXiv:1412.6980.
- Loshchilov & Hutter (2017). *Decoupled Weight Decay Regularization*. arXiv:1711.05101.
- Ruder, S. (2016). *An overview of gradient descent optimization algorithms*.
- Smith, L. (2017). *Cyclical Learning Rates for Training Neural Networks*.
