# Module 1 — Solutions

> Attempt each exercise before reading this file.

## 01 · Linear Algebra

1. $\begin{pmatrix}1&2\\3&4\end{pmatrix}\begin{pmatrix}0&1\\1&0\end{pmatrix} = \begin{pmatrix}2&1\\4&3\end{pmatrix}$. Right-multiplying by a permutation matrix **swaps the columns**.
2. $\|\mathbf a-\mathbf b\|^2 = (\mathbf a-\mathbf b)\cdot(\mathbf a-\mathbf b) = \mathbf a\cdot\mathbf a - 2\mathbf a\cdot\mathbf b + \mathbf b\cdot\mathbf b$. For unit vectors, $\|\mathbf a-\mathbf b\|^2 = 2 - 2\cos\theta$, so **ranking by Euclidean distance equals ranking by cosine similarity**. This is why many vector databases normalize embeddings.
3. Output shape `(8, 512, 4096)`. Multiply-adds: $8 \times 512 \times 1024 \times 4096 \approx 1.72\times10^{10}$.
4. Row 2 = 2 × Row 1, and Row 3 is independent, so **rank = 2**.

## 02 · Matrix Decompositions

1. $\det\begin{pmatrix}4-\lambda&1\\2&3-\lambda\end{pmatrix} = \lambda^2 - 7\lambda + 10 = 0 \Rightarrow \lambda \in \{5, 2\}$.
2. $B \in \mathbb R^{4096\times16}$, $A\in\mathbb R^{16\times4096}$: $2\times 4096\times 16 = 131{,}072$ parameters vs. $16{,}777{,}216$, which is **0.78%**.
3. $C = \frac{1}{n-1}X_c^\top X_c$, so for any $\mathbf v$: $\mathbf v^\top C\mathbf v = \frac{1}{n-1}\|X_c\mathbf v\|^2 \ge 0$. $C$ is positive semi-definite, so its eigenvalues are $\ge 0$.

## 03 · Calculus

1. $\nabla f = \left(y e^{xy} + \frac{z^2}{x},\; x e^{xy},\; 2z\ln x\right)$.
2. $\sigma(x) = (1+e^{-x})^{-1} \Rightarrow \sigma'(x) = \frac{e^{-x}}{(1+e^{-x})^2} = \frac{1}{1+e^{-x}}\cdot\frac{e^{-x}}{1+e^{-x}} = \sigma(x)(1-\sigma(x))$.
3. $H = \begin{pmatrix}2&0\\0&-2\end{pmatrix}$. The eigenvalues have mixed signs, so it is a **saddle point**.
4. $\nabla_\mathbf w = \frac{2}{n}X^\top(X\mathbf w - \mathbf y)$.

**Lab 2 (manual backprop):** $z = 0.5\cdot2 - 1 = 0$, $\hat y = \sigma(0) = 0.5$, $L = 0.25$.
$\frac{\partial L}{\partial \hat y} = 2(\hat y - y) = -1$; $\frac{\partial \hat y}{\partial z} = 0.25$; so $\frac{\partial L}{\partial z} = -0.25$, $\frac{\partial L}{\partial w} = -0.25\cdot x = -0.5$, $\frac{\partial L}{\partial b} = -0.25$.

## 04 · Probability

1. $P(+) = 0.99\cdot0.01 + 0.05\cdot0.99 = 0.0594$. $P(D\mid+) = 0.0099/0.0594 \approx$ **16.7%**. Low base rates dominate.
2. With $y = f(x) + \epsilon$, $\epsilon\sim\mathcal N(0,\sigma^2)$: $-\log p(y\mid x) = \frac{(y-f(x))^2}{2\sigma^2} + \text{const}$. Minimizing the sum of NLL is minimizing the sum of squared errors.
3. $P(\text{the},\text{cat},\text{sat}) = P(\text{the})\,P(\text{cat}\mid\text{the})\,P(\text{sat}\mid\text{the cat})$.

**Lab 2 (Gaussian MLE):** $\hat\mu = \frac1n\sum x_i$, $\hat\sigma^2 = \frac1n\sum(x_i-\hat\mu)^2$ (biased; the unbiased version divides by $n-1$).

**Lab 3 (bootstrap):** with 100 examples, the 95% CI for a 4-point difference typically spans roughly −7 to +15 points. It includes 0, so **B is not reliably better**. You would need a larger eval set or paired comparisons.

## 05 · Information Theory

1. $H = 0.5\cdot1 + 0.25\cdot2 + 0.25\cdot2 = 1.5$ bits.
2. $D_{KL}(P\|Q) = 0.5\ln\frac{0.5}{0.9} + 0.5\ln\frac{0.5}{0.1} \approx 0.511$ nats; $D_{KL}(Q\|P) = 0.9\ln1.8 + 0.1\ln0.2 \approx 0.368$ nats. They are asymmetric.
3. $\mathrm{PPL} = e^{2.3} \approx 9.97$.
4. $\frac{e^{z_i+c}}{\sum_j e^{z_j+c}} = \frac{e^c e^{z_i}}{e^c\sum_j e^{z_j}} = \frac{e^{z_i}}{\sum_j e^{z_j}}$.

## 06 · Optimization

1. $f''(x) = 6 \Rightarrow \eta < 2/6 = 1/3$.
2. $\max(0,x)$ is convex (the maximum of convex functions). $\sin x$ is not convex.
3. A larger batch reduces gradient variance roughly by $1/|\mathcal B|$, so you can take larger steps without the noise causing divergence (the *linear scaling rule*, Goyal et al., 2017). This holds only up to a critical batch size.

**Lab 1:** `lr=1e-4` converges slowly along the curved valley; `lr=1e-3` diverges (loss overflows) from this starting point because the curvature near $(-1.5, 2)$ is large; momentum with `lr=1e-4` reaches the minimum region much faster.
