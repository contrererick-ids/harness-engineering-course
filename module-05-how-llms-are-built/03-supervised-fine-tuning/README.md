# Supervised Fine-Tuning

## Learning Objectives

- Explain instruction tuning and how it transforms a base model into an assistant.
- Describe chat templates, loss masking, and SFT dataset design.
- Understand the trade-offs of SFT: format learning vs. knowledge learning.

## Theory

### Instruction Tuning

SFT trains the base model on **(instruction, response)** pairs with the same next-token loss, but usually **only on the response tokens** (loss masking). Landmark work: FLAN (Wei et al., 2021), InstructGPT (Ouyang et al., 2022), and Alpaca (2023, which used GPT-generated data).

### Chat Templates

Conversations are serialized with special tokens, for example (ChatML style):

```
<|im_start|>system
You are a helpful assistant.<|im_end|>
<|im_start|>user
What is 2+2?<|im_end|>
<|im_start|>assistant
2+2 equals 4.<|im_end|>
```

The model learns that after `<|im_start|>assistant` comes a helpful answer, and when to stop. System prompts, multi-turn context, and **tool calls** (Module 11) are all just structured text the model was trained on.

### Loss Masking

$$\mathcal L = -\frac{1}{|R|}\sum_{t\in R}\log p_\theta(x_t\mid x_{<t})$$

where $R$ is the set of response token positions. Computing the loss on prompts would teach the model to generate user messages.

### What SFT Teaches

- **Format and style:** how to respond, the persona, when to stop.
- **Task coverage:** coding, summarization, refusal of harmful requests, tool use.
- **Not much new knowledge.** The "Superficial Alignment Hypothesis" (LIMA, Zhou et al., 2023) argues that most knowledge comes from pretraining, and that ~1,000 carefully chosen examples can produce a strong assistant.

### Dataset Design

- **Quality > quantity.** Diverse, accurate, well-formatted responses.
- **Coverage:** domains, difficulty levels, languages, multi-turn conversations.
- **Sources:** human-written (expensive), model-generated + filtered (common), and user conversations (with consent).
- **Risks:** teaching hallucination if responses contain facts the model doesn't know (Gekhman et al., 2024); overfitting to one style.

## Practice

### 🧪 Lab 1: Apply Chat Templates

```python
from transformers import AutoTokenizer
tok = AutoTokenizer.from_pretrained("Qwen/Qwen2.5-0.5B-Instruct")
msgs = [{"role": "system", "content": "You are concise."},
        {"role": "user", "content": "Explain RoPE in one sentence."}]
print(tok.apply_chat_template(msgs, tokenize=False, add_generation_prompt=True))
```

Compare the templates of two other model families (e.g., Llama 3 and Gemma). Note their differences.

### 🧪 Lab 2: SFT with TRL (Assignment Part 2)

```python
from datasets import load_dataset
from trl import SFTTrainer, SFTConfig
from peft import LoraConfig
ds = load_dataset("HuggingFaceH4/ultrachat_200k", split="train_sft[:5000]")
trainer = SFTTrainer(
    model="Qwen/Qwen2.5-0.5B",
    train_dataset=ds,
    args=SFTConfig(output_dir="sft-out", per_device_train_batch_size=4, gradient_accumulation_steps=4,
                   learning_rate=2e-4, num_train_epochs=1, logging_steps=20, bf16=False, fp16=True,
                   max_length=1024),
    peft_config=LoraConfig(r=16, lora_alpha=32, target_modules="all-linear", task_type="CAUSAL_LM"),
)
trainer.train()
```

(The TRL API evolves; check the current docs for argument names, including the options for computing the loss only on assistant tokens. On a T4, use `fp16=True`.)

### ✍️ Exercises

1. Why mask the loss on the prompt tokens?
2. According to LIMA, what does SFT mostly teach? What is the implication for fine-tuning a model on your company's documents?

## Key Takeaways

- SFT teaches the assistant format and behavior using curated demonstrations.
- Chat templates are just text conventions, and they must match at inference.
- SFT adds little knowledge; RAG (Module 12) is usually better for adding facts.

## References

- Ouyang, L. et al. (2022). *Training language models to follow instructions with human feedback* (InstructGPT). arXiv:2203.02155.
- Zhou, C. et al. (2023). *LIMA: Less Is More for Alignment*. arXiv:2305.11206.
- Gekhman, Z. et al. (2024). *Does Fine-Tuning LLMs on New Knowledge Encourage Hallucinations?* arXiv:2405.05904.
- [Hugging Face TRL documentation](https://huggingface.co/docs/trl).
