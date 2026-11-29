# Module 3 — Solutions

> Attempt each exercise before reading this file.

## 01 · Perceptrons and MLPs

1. $(784\cdot512+512) + (512\cdot256+256) + (256\cdot10+10) = 401{,}920 + 131{,}328 + 2{,}570 =$ **535,818**.
2. The linear layers compose to a single affine map $W'\mathbf x + \mathbf b'$. A sigmoid on top gives $\sigma(W'\mathbf x + \mathbf b')$, which is exactly logistic regression.

**Hand-solved XOR (step activation):** $h_1 = \text{step}(x_1 + x_2 - 0.5)$ (OR), $h_2 = \text{step}(x_1 + x_2 - 1.5)$ (AND), $y = \text{step}(h_1 - h_2 - 0.5)$.

## 02 · Activations

1. Max $0.25$ at $z = 0$.
2. For $z = \sum_i w_i x_i$ with $x_i = \mathrm{ReLU}(z'_i)$ and symmetric $z'$: $\mathbb E[x_i^2] = \frac12\mathrm{Var}(z')$. So $\mathrm{Var}(z) = n\,\mathrm{Var}(w)\,\frac12\mathrm{Var}(z')$. Setting $\mathrm{Var}(z) = \mathrm{Var}(z')$ gives $\mathrm{Var}(w) = 2/n$.
3. Gates need outputs in $(0,1)$ to act as soft switches that multiply and scale information flow. Saturation is acceptable there because the gradient also flows through the additive cell path.

## 03 · Backpropagation

1. $\mathcal L = -\log p_y$, $\log p_y = z_y - \log\sum_j e^{z_j}$. So $\frac{\partial\mathcal L}{\partial z_k} = -\mathbb 1[k=y] + \frac{e^{z_k}}{\sum_j e^{z_j}} = p_k - y_k$.
2. $\delta^{(l)}_j = \sum_k\frac{\partial\mathcal L}{\partial z^{(l+1)}_k}\frac{\partial z^{(l+1)}_k}{\partial a^{(l)}_j}\frac{\partial a^{(l)}_j}{\partial z^{(l)}_j} = \sum_k\delta^{(l+1)}_kW^{(l+1)}_{kj}\phi'(z^{(l)}_j)$, which is $(W^{(l+1)\top}\boldsymbol\delta^{(l+1)})\odot\phi'(\mathbf z^{(l)})$.
3. Example: $y = x\cdot x$ or $y = a + a$. The node $x$ feeds two edges; the true derivative is the **sum** of the contributions from each path. Assignment would keep only the last path's gradient.

## 04 · Optimizers

1. $m_1 = \beta_1\cdot0 + (1-\beta_1)g_1 \Rightarrow \mathbb E[m_1] = (1-\beta_1)\mathbb E[g]$. Dividing by $1-\beta_1^1$ removes the bias.
2. BF16 weights: 14 GB; BF16 gradients: 14 GB; FP32 master weights: 28 GB; FP32 $m$, $v$: 56 GB. Total ≈ **112 GB** (16 bytes/parameter), before activations. This is why LLM training needs multiple GPUs plus sharding (ZeRO/FSDP).

## 05 · Regularization

1. At training time, each unit is kept with probability $1-p$. Inverted dropout rescales so the expected activation stays unchanged. Without the scaling (and with dropout disabled at test time), test activations would be $\frac{1}{1-p}$ times larger than during training, which shifts every downstream layer. Leaving dropout on at test time makes predictions random.
2. The batch mean equals the single example, so the normalized value is 0 and the variance estimate is meaningless. Training statistics also diverge from inference statistics.
3. $y_i = \frac{x_i}{\sqrt{\frac1d\sum_j x_j^2 + \epsilon}}\gamma_i$. There are $d =$ **4,096** learnable parameters (no $\beta$).

## 06 · CNNs

1. Output $32\times32\times64$ (with padding 2 and a 5×5 kernel, the size is preserved). Parameters: $64\times(3\cdot5\cdot5+1) = 4{,}864$.
2. The receptive field is 7×7. Three 3×3 layers use $3\cdot9C^2 = 27C^2$ weights vs. $49C^2$ and add two more nonlinearities.

## 07 · RNNs/LSTMs

1. $4\times[(64 + 256)\times256 + 256] = 4\times82{,}176 = 328{,}704$. PyTorch uses two bias vectors per gate, adding another 1,024: **329,728**.
2. The cell state is updated by addition, $\mathbf c_t = \mathbf f_t\odot\mathbf c_{t-1} + \dots$, so $\partial\mathbf c_t/\partial\mathbf c_{t-1} = \mathbf f_t$. When the forget gate is near 1, the gradient passes through almost unchanged instead of being repeatedly multiplied by $W_{hh}$ and squashed by $\tanh'$.
3. (a) Parallel training over all positions; (b) direct access to any previous token through attention, giving better long-range dependencies; (c) better scaling with compute.
