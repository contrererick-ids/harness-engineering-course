# Module 3: Neural Networks and Deep Learning

**Estimated effort:** 25 hours · **Prerequisites:** Modules 1–2

## Overview

This module takes you from a single neuron to modern deep networks. You will derive backpropagation, implement a neural network framework from scratch, and then use PyTorch to train CNNs and RNNs on a GPU (yours, or a free Colab/Kaggle GPU). The RNN/LSTM limitations you meet at the end motivate the transformer in Module 4.

## Learning Objectives

- Explain how multilayer perceptrons represent nonlinear functions.
- Choose activation functions and initialization schemes and justify them.
- Derive and implement backpropagation for fully connected networks.
- Compare SGD, momentum, RMSProp, Adam, and AdamW.
- Apply regularization and normalization (dropout, weight decay, BatchNorm, LayerNorm).
- Build CNNs for images and RNNs/LSTMs for sequences.
- Train models efficiently in PyTorch on GPU.

## Contents

| # | Subtopic | Type |
|---|---|---|
| 01 | [Perceptrons and Multilayer Networks](01-perceptrons-and-multilayer-networks/) | 📖 🧪 |
| 02 | [Activation Functions](02-activation-functions/) | 📖 🧪 |
| 03 | [Backpropagation](03-backpropagation/) | 📖 🧪 |
| 04 | [Optimizers](04-optimizers/) | 📖 🧪 |
| 05 | [Regularization Techniques](05-regularization-techniques/) | 📖 🧪 |
| 06 | [Convolutional Neural Networks](06-convolutional-neural-networks/) | 📖 🧪 |
| 07 | [Recurrent Neural Networks and LSTMs](07-recurrent-neural-networks-and-lstms/) | 📖 🧪 |
| 08 | [Neural Networks from Scratch](08-neural-networks-from-scratch/) | 🧪 |
| 09 | [PyTorch Fundamentals](09-pytorch-fundamentals/) | 🧪 |

> **Tip:** Do subtopic 09 (PyTorch) early if you prefer to run the labs in PyTorch while reading 01–07. Subtopic 08 is best done after 03.

## 🛠️ Module Assignment: `micrograd`-Style Autograd Engine + Image Classifier

In `submissions/module-03-neural-networks-and-deep-learning/`:

**Part A: Autograd engine (from scratch, no NumPy).**
1. A `Value` class supporting `+`, `-`, `*`, `/`, `**`, `exp`, `log`, `tanh`, `relu` with reverse-mode autodiff (topological sort + `backward()`).
2. `Neuron`, `Layer`, `MLP` classes built on `Value`.
3. Train an MLP on `make_moons` and plot the decision boundary.
4. Tests that compare gradients against PyTorch.

**Part B: PyTorch CNN.**
1. Train a CNN on CIFAR-10 to **≥ 80% test accuracy** (GPU recommended; Colab is fine).
2. Use data augmentation, AdamW, a learning-rate schedule, and BatchNorm or dropout.
3. Log training/validation curves (TensorBoard or Weights & Biases free tier).
4. A short report on what each technique contributed (an ablation of at least two components).

## Recommended Resources

- Karpathy, A. *Neural Networks: Zero to Hero* (YouTube, free). Strongly recommended alongside this module.
- Nielsen, M. *Neural Networks and Deep Learning* (free online book).
- Goodfellow et al., *Deep Learning*, Chapters 6–10.
- Prince, S. *Understanding Deep Learning* (2023, free PDF at [udlbook.github.io](https://udlbook.github.io/udlbook/)).

## Solutions

See [solutions/](solutions/).
