# Module 5: How Large Language Models Are Built

**Estimated effort:** 20 hours · **Prerequisites:** Module 4

## Overview

You built a small GPT. This module explains how frontier labs turn the same architecture into assistants like Claude, ChatGPT, and Gemini: trillions of curated tokens, scaling laws, instruction tuning, preference optimization, reasoning via reinforcement learning, efficient inference, sparse experts, and multimodality. It ends with a clear-eyed look at what these models can and cannot do. That understanding is the foundation of every harness decision you will make later.

## Learning Objectives

- Explain pretraining at scale and apply compute-optimal scaling laws.
- Describe how pretraining data is collected, filtered, deduplicated, and mixed.
- Explain SFT, RLHF (reward models + PPO), DPO, and Constitutional AI.
- Control generation with decoding parameters and explain their effects.
- Quantify KV cache memory and explain long-context trade-offs.
- Describe Mixture-of-Experts architectures.
- Explain reasoning models, chain of thought, and test-time compute scaling.
- Describe how vision, audio, and text are combined in multimodal models.
- Identify the causes of hallucinations and other limitations.

## Contents

| # | Subtopic | Type |
|---|---|---|
| 01 | [Pretraining and Scaling Laws](01-pretraining-and-scaling-laws/) | 📖 🧪 |
| 02 | [Training Data and Data Curation](02-training-data-and-data-curation/) | 📖 🧪 |
| 03 | [Supervised Fine-Tuning](03-supervised-fine-tuning/) | 📖 🧪 |
| 04 | [RLHF, DPO and Constitutional AI](04-rlhf-dpo-and-constitutional-ai/) | 📖 🧪 |
| 05 | [Inference and Decoding Strategies](05-inference-and-decoding-strategies/) | 📖 🧪 |
| 06 | [Context Windows and KV Cache](06-context-windows-and-kv-cache/) | 📖 🧪 |
| 07 | [Mixture of Experts](07-mixture-of-experts/) | 📖 🧪 |
| 08 | [Reasoning Models and Test-Time Compute](08-reasoning-models-and-test-time-compute/) | 📖 🧪 |
| 09 | [Multimodal Models](09-multimodal-models/) | 📖 🧪 |
| 10 | [Capabilities, Limitations and Hallucinations](10-capabilities-limitations-and-hallucinations/) | 📖 🧪 |

## 🛠️ Module Assignment: From Base Model to Assistant

In `submissions/module-05-how-llms-are-built/` (Colab/Kaggle free GPU):

1. Take a small open **base** model (e.g., `Qwen/Qwen2.5-0.5B` or `HuggingFaceTB/SmolLM2-360M`). Show that it continues text but does not follow instructions.
2. **SFT:** fine-tune it on a small instruction dataset (e.g., a 5k-example subset of `HuggingFaceH4/ultrachat_200k` or `yahma/alpaca-cleaned`) with Hugging Face TRL's `SFTTrainer` (LoRA allowed).
3. **DPO:** further align it with a preference dataset subset (e.g., `trl-lib/ultrafeedback_binarized`) using TRL's `DPOTrainer`.
4. Build a 30-prompt evaluation set and compare base → SFT → DPO outputs side by side, scored by you (or an LLM judge) on helpfulness and instruction following.
5. A 1–2 page report explaining what changed at each stage and why, with reference to the theory in this module.

## Recommended Resources

- Stanford CS336: *Language Modeling from Scratch* (free lectures online).
- Raschka, S. *Build a Large Language Model (From Scratch)* (Manning).
- Hugging Face *LLM Course* and the *Smol Training Playbook*.
- Lambert, N. *RLHF Book* ([rlhfbook.com](https://rlhfbook.com/), free).
- Karpathy, A. *Deep Dive into LLMs like ChatGPT* (YouTube, 3.5 h).

## Solutions

See [solutions/](solutions/).
