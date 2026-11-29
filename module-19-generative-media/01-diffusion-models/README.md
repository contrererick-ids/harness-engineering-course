# Diffusion Models

## Learning Objectives

- Derive the forward and reverse diffusion processes and the denoising objective.
- Explain latent diffusion, text conditioning, and classifier-free guidance.
- Describe flow matching and diffusion transformers (DiT).

## Theory

### Forward Process

Gradually add Gaussian noise over $T$ steps:

$$q(\mathbf x_t\mid\mathbf x_{t-1}) = \mathcal N\left(\sqrt{1-\beta_t}\,\mathbf x_{t-1},\,\beta_t I\right)$$

With $\alpha_t = 1-\beta_t$ and $\bar\alpha_t = \prod_{s\le t}\alpha_s$, you can jump directly to any step:

$$\mathbf x_t = \sqrt{\bar\alpha_t}\,\mathbf x_0 + \sqrt{1-\bar\alpha_t}\,\boldsymbol\epsilon,\qquad \boldsymbol\epsilon\sim\mathcal N(0, I)$$

### Reverse Process and Training (DDPM)

Learn a network $\boldsymbol\epsilon_\theta(\mathbf x_t, t)$ that predicts the noise. The simplified objective is:

$$\mathcal L = \mathbb E_{\mathbf x_0, t, \boldsymbol\epsilon}\left[\|\boldsymbol\epsilon - \boldsymbol\epsilon_\theta(\mathbf x_t, t)\|^2\right]$$

Sampling starts from pure noise $\mathbf x_T\sim\mathcal N(0,I)$ and denoises step by step. Faster samplers (DDIM, DPM-Solver, Euler) need 20–50 steps instead of 1,000, and distilled models need 1–8.

### Latent Diffusion (Stable Diffusion)

Diffusing in pixel space is expensive. A **VAE** compresses images into a smaller latent space (e.g., 512×512×3 → 64×64×4), diffusion runs there, and the VAE decoder maps the result back to pixels.

### Text Conditioning

The text prompt is encoded (CLIP or T5 text encoders) and injected through **cross-attention** layers (Module 4.04) in the denoiser (a U-Net or a transformer).

### Classifier-Free Guidance (CFG)

Train with the conditioning randomly dropped, then at sampling time extrapolate away from the unconditional prediction:

$$\hat{\boldsymbol\epsilon} = \boldsymbol\epsilon_\theta(\mathbf x_t, \varnothing) + w\left(\boldsymbol\epsilon_\theta(\mathbf x_t, c) - \boldsymbol\epsilon_\theta(\mathbf x_t, \varnothing)\right)$$

A higher guidance scale $w$ follows the prompt more closely, at the cost of diversity and with artifacts at extremes. **Negative prompts** replace $\varnothing$ with undesired concepts.

### Flow Matching and DiT

Recent models (e.g., Stable Diffusion 3, FLUX) use **rectified flow / flow matching** (learning a velocity field that moves noise to data along nearly straight paths) and **Diffusion Transformers (DiT)**, which replace the U-Net with a transformer over latent patches. Video models extend this to spatiotemporal patches.

### Autoregressive Image Generation

Some multimodal LLMs generate images as sequences of discrete tokens, or with hybrid approaches. This enables tight integration with conversation and text rendering.

## Practice

### 🧪 Lab 1: Forward Diffusion Visualized

Implement the closed-form forward process with a linear $\beta$ schedule on an image, and show $\mathbf x_t$ for $t \in \{0, 50, 200, 500, 999\}$.

### 🧪 Lab 2: Tiny DDPM

Train a small DDPM on MNIST (28×28) on Colab, using a minimal U-Net (the Hugging Face Diffusion Course notebook is a good template). Sample 64 digits. Then add class conditioning + CFG and generate specific digits with $w \in \{0, 1, 3, 7\}$.

### ✍️ Exercises

1. Derive $\mathbf x_t = \sqrt{\bar\alpha_t}\mathbf x_0 + \sqrt{1-\bar\alpha_t}\boldsymbol\epsilon$ from the single-step definition (by induction).
2. Why does latent diffusion reduce compute by roughly the ratio of pixel to latent dimensions?

## Key Takeaways

- Diffusion learns to reverse a gradual noising process by predicting noise.
- Latent diffusion + cross-attention text conditioning + CFG power modern image models.
- Flow matching and DiT are the current architectures; video extends them over time.

## References

- Ho, Jain & Abbeel (2020). *DDPM*. arXiv:2006.11239.
- Song, Meng & Ermon (2020). *DDIM*. arXiv:2010.02502.
- Ho & Salimans (2022). *Classifier-Free Diffusion Guidance*. arXiv:2207.12598.
- Peebles & Xie (2022). *Scalable Diffusion Models with Transformers (DiT)*. arXiv:2212.09748.
- Lipman, Y. et al. (2022). *Flow Matching for Generative Modeling*. arXiv:2210.02747.
