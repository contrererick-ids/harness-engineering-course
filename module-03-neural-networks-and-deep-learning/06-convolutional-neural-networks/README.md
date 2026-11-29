# Convolutional Neural Networks

## Learning Objectives

- Explain convolution, padding, stride, pooling, and receptive fields.
- Compute output shapes and parameter counts of convolutional layers.
- Describe landmark architectures: LeNet, AlexNet, VGG, ResNet.
- Apply transfer learning with pretrained CNNs.

## Theory

### Why Convolutions?

A fully connected layer on a 224×224×3 image with 1,000 hidden units needs ~150M weights, and it ignores spatial structure. Convolutions exploit two **inductive biases**:

1. **Locality:** nearby pixels are related.
2. **Translation equivariance:** a cat is a cat anywhere in the image. The same filter (weight sharing) slides over every position.

### The Convolution Operation

For input $X$ and kernel $K$ of size $k\times k$:

$$(X * K)_{ij} = \sum_{m=0}^{k-1}\sum_{n=0}^{k-1} X_{i+m,\,j+n}K_{m,n}$$

(Technically this is cross-correlation, which is what deep learning libraries implement.)

**Output size:** $\left\lfloor\frac{W - K + 2P}{S}\right\rfloor + 1$ for input width $W$, kernel $K$, padding $P$, stride $S$.

**Parameters** of a conv layer: $C_\text{out}\times(C_\text{in}\times k\times k + 1)$.

### Building Blocks

- **Channels / feature maps:** each filter detects one pattern.
- **Pooling** (max/average): downsamples and adds local invariance.
- **Receptive field:** the input region that influences an activation. It grows with depth.
- **1×1 convolutions:** mix channels cheaply.
- **Depthwise-separable convolutions** (MobileNet): efficient on edge devices.

### Landmark Architectures

| Model | Year | Key idea |
|---|---|---|
| LeNet-5 | 1998 | Conv → pool → FC for digits |
| AlexNet | 2012 | ReLU, dropout, GPUs, data augmentation |
| VGG | 2014 | Deep stacks of 3×3 convolutions |
| GoogLeNet/Inception | 2014 | Parallel multi-scale filters |
| **ResNet** | 2015 | **Residual connections** $\mathbf y = F(\mathbf x) + \mathbf x$ enable 100+ layers |
| EfficientNet | 2019 | Compound scaling of depth/width/resolution |
| ConvNeXt | 2022 | A CNN modernized with transformer-era design choices |
| Vision Transformer (ViT) | 2020 | Image patches as tokens (Module 5) |

**Residual connections** are critical for you: they are why gradients flow through very deep networks, and every transformer layer uses them.

$$\frac{\partial\mathbf y}{\partial\mathbf x} = \frac{\partial F}{\partial\mathbf x} + I$$

The identity term gives the gradient a "highway" back to early layers.

### Transfer Learning

Pretrained CNNs learn general features (edges, textures, shapes). Two strategies:

1. **Feature extraction:** freeze the backbone and train a new head.
2. **Fine-tuning:** unfreeze some or all layers and train with a small learning rate.

This "pretrain broadly, adapt narrowly" recipe is the same idea behind LLM fine-tuning.

## Practice

### 🧪 Lab 1: Convolution from Scratch

Implement a 2D convolution in NumPy (with stride and padding). Apply hand-designed kernels (Sobel edges, blur, sharpen) to an image and visualize the results.

### 🧪 Lab 2: CNN on CIFAR-10 (Assignment Part B)

```python
import torch, torch.nn as nn
class Net(nn.Module):
    def __init__(self):
        super().__init__()
        def block(cin, cout): return nn.Sequential(
            nn.Conv2d(cin, cout, 3, padding=1), nn.BatchNorm2d(cout), nn.ReLU(),
            nn.Conv2d(cout, cout, 3, padding=1), nn.BatchNorm2d(cout), nn.ReLU(), nn.MaxPool2d(2))
        self.features = nn.Sequential(block(3, 64), block(64, 128), block(128, 256))
        self.head = nn.Sequential(nn.Flatten(), nn.Dropout(0.3), nn.Linear(256 * 4 * 4, 10))
    def forward(self, x): return self.head(self.features(x))
```

Train it with random-crop + horizontal-flip augmentation, AdamW, and a one-cycle schedule. Target ≥ 80% test accuracy.

### 🧪 Lab 3: Transfer Learning

Fine-tune a pretrained `torchvision.models.resnet18` on a small dataset (e.g., Oxford Flowers-102 or your own 5-class dataset of ~50 images per class). Compare feature extraction and full fine-tuning.

### 🧪 Lab 4: Visualize What CNNs Learn

Visualize the first-layer filters of the pretrained ResNet and compute Grad-CAM heatmaps (`pip install grad-cam`) for five images.

### ✍️ Exercises

1. Input 32×32×3, conv with 64 filters of 5×5, stride 1, padding 2. What is the output shape and the parameter count?
2. What is the receptive field of three stacked 3×3 convolutions (stride 1)? Why did VGG prefer this to one 7×7 convolution?

## Key Takeaways

- Convolutions encode locality and weight sharing, making them efficient for images.
- Residual connections make very deep networks trainable, and transformers inherit them.
- Transfer learning (pretrain → fine-tune) is the template for modern AI.

## References

- He, K. et al. (2015). *Deep Residual Learning for Image Recognition*. arXiv:1512.03385.
- Stanford CS231n: *Convolutional Neural Networks for Visual Recognition* (free notes).
- Dumoulin & Visin (2016). *A guide to convolution arithmetic for deep learning*. arXiv:1603.07285.
