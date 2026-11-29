# Regularization Techniques

## Learning Objectives

- Apply weight decay, dropout, data augmentation, early stopping, and label smoothing.
- Explain batch normalization and layer normalization, and when to use each.
- Understand why normalization stabilizes deep network training.

## Theory

### Weight Decay (L2)

$$\mathcal L_\text{total} = \mathcal L + \frac\lambda2\|\theta\|^2$$

This pushes weights toward zero, which favors simpler functions. It is the Bayesian equivalent of a Gaussian prior on the weights.

### Dropout (Srivastava et al., 2014)

During training, each activation is zeroed with probability $p$ and the survivors are scaled by $\frac{1}{1-p}$ (inverted dropout). At inference, dropout is disabled.

Interpretations: it prevents co-adaptation of neurons and approximates averaging an exponential ensemble of subnetworks. Typical $p$ = 0.1 in transformers, 0.5 in older MLP heads. Many large LLMs use **no dropout** during pretraining, because a single pass over huge data rarely overfits.

### Early Stopping

Monitor validation loss and stop (restoring the best checkpoint) after $k$ epochs without improvement ("patience").

### Data Augmentation

Create label-preserving variations: random crops, flips, color jitter, Mixup/CutMix for images; back-translation, synonym replacement, and LLM paraphrasing for text; time-stretching and noise for audio.

### Label Smoothing

Replace a one-hot target with $(1-\epsilon)\mathbf y + \epsilon/K$. This prevents overconfidence and improves calibration.

### Batch Normalization (Ioffe & Szegedy, 2015)

For each feature, normalize across the **batch**:

$$\hat x = \frac{x - \mu_\mathcal B}{\sqrt{\sigma^2_\mathcal B + \epsilon}}, \qquad y = \gamma\hat x + \beta$$

- $\gamma, \beta$ are learned. Running statistics are used at inference.
- It enables higher learning rates and is standard in CNNs.
- Downsides: it depends on batch size and is awkward for variable-length sequences.

### Layer Normalization (Ba et al., 2016)

Normalize across the **features** of each example independently. It does not depend on the batch, which suits sequences. **Standard in transformers.**

**RMSNorm** (Zhang & Sennrich, 2019) drops the mean-centering: $y = \frac{x}{\mathrm{RMS}(x)}\gamma$. It is cheaper and used in Llama, Mistral, Qwen, and many other models.

```
BatchNorm: normalize each column (feature) over the batch rows
LayerNorm: normalize each row (example) over its feature columns
```

### Pre-LN vs. Post-LN

Original transformer: `x = LN(x + Sublayer(x))` (Post-LN). Modern LLMs: `x = x + Sublayer(LN(x))` (Pre-LN). This is more stable for deep stacks and needs less warmup.

## Practice

### 🧪 Lab 1: Overfit, Then Regularize

Take 1,000 MNIST examples and train a large MLP (784-1024-1024-10) until training accuracy reaches 100%. Then add, one at a time: weight decay, dropout, augmentation (random affine), and early stopping. Record the validation accuracy for each in a table.

### 🧪 Lab 2: Implement BatchNorm and LayerNorm

Implement both as `nn.Module` subclasses (forward only; let autograd handle backward). Include running statistics for BatchNorm in eval mode. Check your outputs against `nn.BatchNorm1d` and `nn.LayerNorm`.

### 🧪 Lab 3: Normalization and Depth

Train a 20-layer MLP on CIFAR-10 (flattened) with no normalization, BatchNorm, and LayerNorm. Compare convergence speed and the maximum stable learning rate.

### ✍️ Exercises

1. Why must dropout be disabled at inference? What happens to activation magnitudes if you forget the $\frac{1}{1-p}$ scaling?
2. Why is BatchNorm problematic with batch size 1?
3. Write the RMSNorm formula and count its learnable parameters for $d = 4096$.

## Key Takeaways

- Regularization trades training fit for generalization.
- Normalization layers make deep networks trainable; LayerNorm/RMSNorm are the transformer standard.
- Huge-data pretraining often needs little explicit regularization.

## References

- Srivastava, N. et al. (2014). *Dropout: A Simple Way to Prevent Neural Networks from Overfitting*. JMLR.
- Ioffe & Szegedy (2015). *Batch Normalization*. arXiv:1502.03167.
- Ba, Kiros & Hinton (2016). *Layer Normalization*. arXiv:1607.06450.
- Xiong, R. et al. (2020). *On Layer Normalization in the Transformer Architecture*. arXiv:2002.04745.
