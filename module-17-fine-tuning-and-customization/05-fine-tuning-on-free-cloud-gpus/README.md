# Fine-Tuning on Free Cloud GPUs

## Learning Objectives

- Use Google Colab and Kaggle GPUs effectively within their limits.
- Fine-tune with Unsloth and/or TRL + PEFT using QLoRA.
- Save, merge, export (GGUF), and share models.

## Theory

### Free GPU Options (Verify Current Limits)

| Platform | GPU (typical free) | Limits |
|---|---|---|
| Google Colab (free) | NVIDIA T4 16 GB | Session time limits; availability varies; disconnects when idle |
| Kaggle Notebooks | T4 ×2 or P100 | Weekly GPU-hour quota; 12 h sessions |
| Hugging Face (ZeroGPU Spaces) | Shared GPUs | For demos, not training |
| Your laptop GPU | Depends (Module 0.03) | Small models with QLoRA if VRAM ≥ 6 GB |

Tips: save checkpoints to Google Drive or the Hugging Face Hub regularly, use gradient checkpointing, keep sequences short, and use small batches with gradient accumulation.

### Unsloth

Unsloth provides optimized kernels for faster, lower-memory LoRA/QLoRA fine-tuning of popular open models, with free Colab/Kaggle notebooks.

```python
from unsloth import FastLanguageModel
model, tokenizer = FastLanguageModel.from_pretrained(
    model_name="unsloth/Qwen2.5-1.5B-Instruct-bnb-4bit", max_seq_length=2048, load_in_4bit=True)
model = FastLanguageModel.get_peft_model(
    model, r=16, lora_alpha=16, lora_dropout=0,
    target_modules=["q_proj","k_proj","v_proj","o_proj","gate_proj","up_proj","down_proj"],
    use_gradient_checkpointing="unsloth")
# Then train with TRL's SFTTrainer on your dataset (see Unsloth's notebooks for the current API)
model.save_pretrained_gguf("my-model", tokenizer, quantization_method="q4_k_m")  # export for Ollama/llama.cpp
```

(Check Unsloth's current docs and notebooks: APIs evolve quickly.)

### Running Your Model Locally

```bash
# Modelfile
FROM ./my-model/unsloth.Q4_K_M.gguf
TEMPLATE """{{ .Prompt }}"""     # use the correct chat template for your base model (Module 18)
```

```bash
ollama create my-bug-reporter -f Modelfile
ollama run my-bug-reporter "la app se cierra al abrir el chat"
```

### Sharing

Push the adapters or merged models to the Hugging Face Hub with a **model card** (intended use, training data, evaluation, limitations, license).

## Practice

### 🧪 Lab: End-to-End QLoRA (Assignment Core)

Run your module assignment's training on Colab or Kaggle with Unsloth (or TRL + PEFT + bitsandbytes). Log to Weights & Biases or TensorBoard, export to GGUF, run the model in Ollama on your laptop, and evaluate it.

## Key Takeaways

- Free T4/P100 GPUs + QLoRA + Unsloth make fine-tuning 1–8B models feasible at $0.
- Checkpoint often, export to GGUF, and document with a model card.

## References

- [Unsloth documentation](https://docs.unsloth.ai/).
- Hugging Face TRL `SFTTrainer` docs; PEFT docs; bitsandbytes docs.
- Ollama *Modelfile* reference.
