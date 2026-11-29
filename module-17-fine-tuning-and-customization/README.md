# Module 17: Fine-Tuning and Model Customization

**Estimated effort:** 15 hours · **Prerequisites:** Modules 3, 5, 16

## Overview

Sometimes prompting and RAG aren't enough: you need a model with a specific style, format, behavior, or efficiency profile. This module teaches you when fine-tuning is the right tool, the mathematics and practice of full fine-tuning and parameter-efficient methods (LoRA, QLoRA), how to build training datasets, how to train on free cloud GPUs, and how to distill large models into small ones.

## Learning Objectives

- Decide between prompting, RAG, and fine-tuning using clear criteria.
- Explain full fine-tuning and its memory costs, and catastrophic forgetting.
- Derive LoRA and explain QLoRA's quantization tricks.
- Build high-quality SFT/preference datasets.
- Fine-tune open models on Colab/Kaggle with Hugging Face TRL, PEFT, and Unsloth.
- Distill knowledge from large teachers into small students.

## Contents

| # | Subtopic | Type |
|---|---|---|
| 01 | [Prompting vs. RAG vs. Fine-Tuning](01-prompting-vs-rag-vs-fine-tuning/) | 📖 |
| 02 | [Full Fine-Tuning](02-full-fine-tuning/) | 📖 🧪 |
| 03 | [LoRA and QLoRA](03-lora-and-qlora/) | 📖 🧪 |
| 04 | [Dataset Preparation](04-dataset-preparation/) | 📖 🧪 |
| 05 | [Fine-Tuning on Free Cloud GPUs](05-fine-tuning-on-free-cloud-gpus/) | 🧪 |
| 06 | [Knowledge Distillation](06-knowledge-distillation/) | 📖 🧪 |

## 🛠️ Module Assignment: A Specialized Small Model

Fine-tune a small open model (0.5B–8B) for a **narrow task** where it should beat its base version, in `submissions/module-17-fine-tuning-and-customization/`. Suggested tasks:

- Converting informal Spanish bug reports into structured English JSON issues.
- Generating commit messages from diffs in your style.
- Classifying support tickets with explanations.

Deliverables:

1. A task definition and a baseline (base model with your best prompt; a larger model via a free API).
2. A dataset of ≥ 1,000 examples (human + synthetic/distilled), with documented cleaning and splits.
3. QLoRA training on Colab/Kaggle (Unsloth or TRL), with logged loss curves.
4. An evaluation on a held-out test set with the Module 16 methodology, plus a forgetting check on general prompts.
5. Export to GGUF and run it locally in Ollama (Module 18).
6. A model card and a report: did fine-tuning beat prompting/RAG? At what cost?

## Recommended Resources

- Hu, E. et al. (2021). *LoRA*. arXiv:2106.09685; Dettmers, T. et al. (2023). *QLoRA*. arXiv:2305.14314.
- Hugging Face docs: TRL, PEFT, Transformers; [Unsloth docs and notebooks](https://docs.unsloth.ai/).
- Raschka, S. *Build a Large Language Model (From Scratch)*, fine-tuning chapters.

## Solutions

See [solutions/](solutions/).
