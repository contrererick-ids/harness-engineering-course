# PyTorch Fundamentals

## Learning Objectives

- Install PyTorch with GPU support on Windows/WSL2 or use free cloud GPUs.
- Use tensors, autograd, `nn.Module`, `Dataset`/`DataLoader`, and optimizers.
- Write a clean, reproducible training loop with device management, checkpointing, and mixed precision.

## Theory

### Why PyTorch?

PyTorch is the dominant framework for research and for most open-source LLM work (Hugging Face Transformers, vLLM, and most training libraries). JAX is popular at Google and DeepMind; TensorFlow/Keras remains in some production systems.

### Installation

Check your GPU first (Module 0, subtopic 03), then use the selector at [pytorch.org/get-started](https://pytorch.org/get-started/locally/):

```bash
# Inside WSL2, NVIDIA GPU (choose the CUDA version the selector recommends)
uv pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu124
# CPU only
uv pip install torch torchvision torchaudio
```

```python
import torch
print(torch.__version__, torch.cuda.is_available(), torch.cuda.get_device_name(0) if torch.cuda.is_available() else "CPU")
```

**No suitable GPU?** Use [Google Colab](https://colab.research.google.com/) (free T4 GPU with session limits) or [Kaggle Notebooks](https://www.kaggle.com/code) (free GPU hours per week).

### Core Concepts

```python
import torch, torch.nn as nn, torch.nn.functional as F

# Tensors
x = torch.randn(32, 784, device="cuda" if torch.cuda.is_available() else "cpu")
# Autograd
w = torch.randn(784, 10, requires_grad=True)
loss = F.cross_entropy(x @ w.to(x.device), torch.randint(0, 10, (32,), device=x.device))
loss.backward()   # w.grad now holds dL/dw

# Modules
class MLP(nn.Module):
    def __init__(self):
        super().__init__()
        self.net = nn.Sequential(nn.Linear(784, 256), nn.ReLU(), nn.Linear(256, 10))
    def forward(self, x): return self.net(x)
```

### The Canonical Training Loop

```python
def train(model, loader, opt, scaler, device):
    model.train()
    for x, y in loader:
        x, y = x.to(device, non_blocking=True), y.to(device, non_blocking=True)
        opt.zero_grad(set_to_none=True)
        with torch.autocast(device_type=device, dtype=torch.bfloat16 if device == "cuda" else torch.float32):
            loss = F.cross_entropy(model(x), y)
        loss.backward()
        torch.nn.utils.clip_grad_norm_(model.parameters(), 1.0)
        opt.step()

@torch.no_grad()
def evaluate(model, loader, device):
    model.eval(); correct = total = 0
    for x, y in loader:
        pred = model(x.to(device)).argmax(1)
        correct += (pred == y.to(device)).sum().item(); total += len(y)
    return correct / total
```

Key points:

- `model.train()` / `model.eval()` toggle dropout and BatchNorm behavior.
- `torch.no_grad()` disables graph building during evaluation.
- **Mixed precision** (`autocast`) uses 16-bit math for speed and memory. BF16 needs Ampere (RTX 30xx) or newer GPUs; on older GPUs, use FP16 with `torch.amp.GradScaler`.
- `torch.compile(model)` can speed up training through graph compilation.

### Data Pipeline

```python
from torch.utils.data import DataLoader
from torchvision import datasets, transforms
tf = transforms.Compose([transforms.ToTensor(), transforms.Normalize((0.1307,), (0.3081,))])
train_ds = datasets.MNIST("data", train=True, download=True, transform=tf)
train_dl = DataLoader(train_ds, batch_size=128, shuffle=True, num_workers=4, pin_memory=True)
```

### Reproducibility and Checkpointing

```python
torch.manual_seed(0)
torch.save({"model": model.state_dict(), "opt": opt.state_dict(), "epoch": epoch}, "ckpt.pt")
```

### Experiment Tracking

Use **TensorBoard** (`torch.utils.tensorboard`) or **Weights & Biases** (free for personal use) to log metrics, hyperparameters, and artifacts.

## Practice

### 🧪 Lab 1: Tensor Gym

Complete 20 tensor exercises: reshaping, broadcasting, indexing, `einsum`. Example: compute pairwise cosine similarities of 100 vectors with a single `einsum`. Suggested source: [srush/Tensor-Puzzles](https://github.com/srush/Tensor-Puzzles).

### 🧪 Lab 2: Port `numpynet` to PyTorch

Reimplement the subtopic 08 MNIST model in PyTorch. Compare your NumPy gradients with autograd on the same weights.

### 🧪 Lab 3: GPU vs. CPU Benchmark

Time a 4096×4096 matrix multiplication and one MNIST training epoch on CPU vs. GPU (local or Colab), in FP32 vs. BF16/FP16. Report the speedups.

### 🧪 Lab 4: Custom Dataset

Write a `Dataset` subclass for a folder of images or a CSV file, with train/val splitting and augmentation.

## Key Takeaways

- PyTorch = tensors + autograd + modules + optimizers + data loaders.
- Always handle `train()`/`eval()`, devices, and `no_grad()` correctly.
- Use mixed precision and free cloud GPUs to work around limited local hardware.

## References

- [PyTorch Tutorials: Learn the Basics](https://pytorch.org/tutorials/beginner/basics/intro.html).
- Stevens, Antiga & Viehmann, *Deep Learning with PyTorch* (Manning).
- [Tensor Puzzles by Sasha Rush](https://github.com/srush/Tensor-Puzzles).
