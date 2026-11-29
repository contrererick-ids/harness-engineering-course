# Encoder, Decoder and Encoder-Decoder Models

## Learning Objectives

- Distinguish encoder-only, decoder-only, and encoder-decoder transformers.
- Match each architecture to its pretraining objective and typical tasks.
- Explain why decoder-only models came to dominate.

## Theory

### Three Families

| Family | Attention | Pretraining objective | Examples | Best for |
|---|---|---|---|---|
| **Encoder-only** | Bidirectional | Masked language modeling (MLM) | BERT, RoBERTa, DeBERTa, ModernBERT | Classification, NER, embeddings, reranking |
| **Decoder-only** | Causal | Next-token prediction | GPT, Claude, Llama, Gemini*, Mistral, Qwen | Generation, chat, general-purpose tasks |
| **Encoder-decoder** | Bidirectional encoder + causal decoder with cross-attention | Span corruption / denoising | T5, BART, the original Transformer, Whisper | Translation, summarization, speech-to-text |

\*Architectural details of proprietary models are not always published.

### Encoder-Only: BERT (Devlin et al., 2018)

- Mask ~15% of tokens and predict them from **both** directions.
- The `[CLS]` token representation is used for classification.
- It produces excellent representations, but it is not naturally generative.
- It is still widely used in production for fast classification, **embedding models**, and **cross-encoder rerankers** in RAG.

### Decoder-Only: GPT (Radford et al., 2018–2020)

- Causal attention; predict the next token.
- Any task can be framed as text continuation: "Translate to French: cheese →".
- **In-context learning** emerged at scale (GPT-3).

### Encoder-Decoder: T5 (Raffel et al., 2019)

- "Text-to-text" framework: every task is mapped from input text to output text.
- Span corruption: replace spans with sentinels and generate the missing spans.
- The decoder **cross-attends** to the encoder's outputs.

### Why Decoder-Only Won for General-Purpose LLMs

1. **Simplicity:** one stack, one objective, any task as continuation.
2. **Training efficiency:** every token provides a learning signal (unlike MLM's 15%).
3. **KV-cache-friendly** inference and natural multi-turn chat.
4. **Scaling behavior:** empirically excellent; the ecosystem converged on it.

Encoder-decoder models remain strong where the input and output are clearly distinct (speech recognition, translation).

### Prefix LMs and Hybrids

Prefix LMs attend bidirectionally over the prompt and causally over the output (UniLM, some T5 variants). Multimodal models often pair a vision **encoder** with a language **decoder** (Module 5).

## Practice

### 🧪 Lab 1: Three Models, Three Tasks

With Hugging Face `pipeline`:

```python
from transformers import pipeline
fill = pipeline("fill-mask", model="bert-base-uncased")
print(fill("The capital of France is [MASK]."))
gen = pipeline("text-generation", model="gpt2")
print(gen("The capital of France is", max_new_tokens=10))
t2t = pipeline("text2text-generation", model="google/flan-t5-base")
print(t2t("Translate English to German: The house is wonderful."))
```

Explain each output in terms of the model's architecture and objective.

### 🧪 Lab 2: Fine-Tune an Encoder for Classification

Fine-tune `distilbert-base-uncased` (or `answerdotai/ModernBERT-base`) on AG News with the Hugging Face `Trainer` (Colab GPU, ~20 min). Compare its accuracy with your TF-IDF baseline from subtopic 01.

### ✍️ Exercises

1. Draw the attention masks of an encoder, a decoder, and a prefix LM for a 3-token prompt + 2-token output.
2. You need (a) a spam classifier with 2 ms latency, (b) a chatbot, and (c) a speech transcriber. Pick an architecture family for each and justify it.

## Key Takeaways

- Encoders understand (bidirectional), decoders generate (causal), encoder-decoders transform.
- Decoder-only dominates general LLMs; encoders dominate embeddings and reranking.

## References

- Devlin, J. et al. (2018). *BERT*. arXiv:1810.04805.
- Radford, A. et al. (2019). *Language Models are Unsupervised Multitask Learners* (GPT-2).
- Raffel, C. et al. (2019). *Exploring the Limits of Transfer Learning with a Unified Text-to-Text Transformer* (T5). arXiv:1910.10683.
- Hugging Face *LLM Course*, Chapter 1 (free).
