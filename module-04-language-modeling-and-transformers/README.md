# Module 4: Language Modeling and the Transformer

**Estimated effort:** 25 hours · **Prerequisites:** Modules 1–3

## Overview

This is the theoretical core of the course. You will learn how text becomes numbers (tokenization, embeddings), how attention lets every token look at every other token, and how the transformer architecture stacks these ideas into the engine behind GPT, Claude, Gemini, Llama, and nearly every modern AI model. You will finish by implementing and training your own GPT from scratch.

## Learning Objectives

- Explain classical NLP representations and the language modeling objective.
- Implement BPE tokenization and analyze its effects on cost and model behavior.
- Explain how embeddings encode meaning geometrically.
- Derive scaled dot-product attention and multi-head attention.
- Describe every component of a transformer block and its purpose.
- Compare positional encoding schemes (sinusoidal, learned, RoPE, ALiBi).
- Distinguish encoder-only, decoder-only, and encoder-decoder models.
- Implement, train, and sample from a decoder-only transformer.

## Contents

| # | Subtopic | Type |
|---|---|---|
| 01 | [Natural Language Processing Fundamentals](01-nlp-fundamentals/) | 📖 🧪 |
| 02 | [Tokenization](02-tokenization/) | 📖 🧪 |
| 03 | [Word Embeddings](03-word-embeddings/) | 📖 🧪 |
| 04 | [Attention Mechanism](04-attention-mechanism/) | 📖 🧪 |
| 05 | [Transformer Architecture](05-transformer-architecture/) | 📖 🧪 |
| 06 | [Positional Encoding](06-positional-encoding/) | 📖 🧪 |
| 07 | [Encoder, Decoder and Encoder-Decoder Models](07-encoder-decoder-models/) | 📖 🧪 |
| 08 | [Implementing a Mini-GPT](08-implementing-a-mini-gpt/) | 🧪 |

## 🛠️ Module Assignment: Train Your Own GPT

In `submissions/module-04-language-modeling-and-transformers/`:

1. Implement a **byte-level BPE tokenizer** (train, encode, decode) and train it on your corpus with a 4,096-token vocabulary.
2. Implement a **decoder-only transformer** in PyTorch from scratch (no `nn.Transformer`, no Hugging Face model classes): token embeddings, RoPE or learned positions, causal multi-head attention, pre-norm (RMSNorm), SwiGLU or GELU MLP, residuals, and weight tying.
3. Train it on a corpus of your choice (e.g., a Spanish- or English-language public-domain collection, Python source code, or TinyStories) on Colab/Kaggle or your GPU.
4. Report: training/validation loss curves, perplexity, samples at three temperatures, the number of parameters, tokens processed, and training time.
5. Ablation: compare at least two variants (e.g., learned positions vs. RoPE, 4 vs. 8 heads, with vs. without weight tying).
6. Visualize attention patterns for one input sentence across several heads, and describe any interpretable patterns.

## Recommended Resources

- Vaswani, A. et al. (2017). *Attention Is All You Need*. arXiv:1706.03762.
- Karpathy, A. *Let's build GPT: from scratch, in code, spelled out* and *Let's build the GPT Tokenizer* (YouTube).
- Alammar, J. *The Illustrated Transformer* (jalammar.github.io).
- Jurafsky & Martin, *Speech and Language Processing* (3rd ed. draft, free).
- 3Blue1Brown, *Neural Networks*, chapters 5–7 (transformers and attention, visually).

## Solutions

See [solutions/](solutions/).
