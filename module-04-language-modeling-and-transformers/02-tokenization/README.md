# Tokenization

## Learning Objectives

- Compare character-, word-, and subword-level tokenization.
- Implement Byte-Pair Encoding (BPE) from scratch.
- Describe WordPiece, Unigram/SentencePiece, and byte-level BPE.
- Explain how tokenization affects cost, multilingual fairness, arithmetic, and model failures.

## Theory

### The Tokenization Trade-Off

| Level | Vocabulary | Sequence length | Problems |
|---|---|---|---|
| Character | Tiny (~100s) | Very long | Expensive attention, weak semantics per token |
| Word | Huge (~1M) | Short | Out-of-vocabulary words, morphology |
| **Subword** | 32k–260k | Medium | Best balance. **Used by all LLMs** |

### Byte-Pair Encoding (Sennrich et al., 2016)

Training:

1. Start with a base vocabulary (characters or the 256 bytes).
2. Count all adjacent symbol pairs in the corpus.
3. Merge the most frequent pair into a new symbol and record the merge.
4. Repeat until the vocabulary reaches the target size.

Encoding applies the learned merges in order. **Byte-level BPE** (GPT-2 onward) starts from raw UTF-8 bytes, so *any* string can be encoded, with no unknown tokens. GPT-style tokenizers also apply a **regex pre-tokenization** that splits on spaces, punctuation, and digits before merging.

### Other Algorithms

- **WordPiece** (BERT): merges by likelihood gain rather than frequency; uses `##` for continuations.
- **Unigram LM** (Kudo, 2018): starts with a large vocabulary and prunes the tokens that least reduce corpus likelihood.
- **SentencePiece:** a library that treats input as a raw stream (spaces become `▁`), implements BPE and Unigram, and is language-agnostic. Used by Llama 1/2, T5, Gemma, and others.

### Special Tokens and Chat Templates

`<|endoftext|>`, `<s>`, `</s>`, `<pad>`, and role markers like `<|im_start|>user`. Chat models are trained with a specific **chat template**. Formatting a conversation incorrectly when you run open models locally degrades quality (Module 18).

### Why Tokenization Matters in Practice

1. **Cost and limits:** APIs bill per token, and context windows are measured in tokens. A rough English rule of thumb is **1 token ≈ 4 characters ≈ 0.75 words**.
2. **Multilingual disparity:** languages underrepresented in the tokenizer's training data need more tokens for the same content (Petrov et al., 2023). Spanish is usually somewhat more expensive than English; many other languages are far more so.
3. **Arithmetic and spelling:** numbers split inconsistently ("12345" → "123" + "45"), and models do not "see" letters. That is why "count the r's in strawberry" was historically hard.
4. **Code:** whitespace handling affects how efficiently code is tokenized.
5. **Glitch tokens:** tokens that were in the vocabulary but rare in training (e.g., " SolidGoldMagikarp" in GPT-2/3) caused bizarre behavior.

Karpathy's summary: many strange LLM behaviors trace back to tokenization.

## Practice

### 🧪 Lab 1: Explore Real Tokenizers

```python
import tiktoken
from transformers import AutoTokenizer
enc = tiktoken.get_encoding("o200k_base")       # used by recent OpenAI models
llama = AutoTokenizer.from_pretrained("Qwen/Qwen2.5-0.5B")   # any open model tokenizer
for text in ["Hello world!", "Hola mundo, ¿cómo estás?", "12345 + 67890", "def fibonacci(n):\n    return n"]:
    print(repr(text), len(enc.encode(text)), [enc.decode([t]) for t in enc.encode(text)])
    print("   open-model:", llama.tokenize(text))
```

Also explore [tiktokenizer.vercel.app](https://tiktokenizer.vercel.app/).

### 🧪 Lab 2: Implement BPE (Assignment Part 1)

```python
def get_stats(ids):
    counts = {}
    for pair in zip(ids, ids[1:]): counts[pair] = counts.get(pair, 0) + 1
    return counts

def merge(ids, pair, idx):
    out, i = [], 0
    while i < len(ids):
        if i < len(ids) - 1 and (ids[i], ids[i+1]) == pair: out.append(idx); i += 2
        else: out.append(ids[i]); i += 1
    return out

text = open("corpus.txt", encoding="utf-8").read()
ids = list(text.encode("utf-8")); merges = {}
for i in range(4096 - 256):
    stats = get_stats(ids); pair = max(stats, key=stats.get)
    ids = merge(ids, pair, 256 + i); merges[pair] = 256 + i
# TODO: build vocab bytes for decoding; implement encode() applying merges by priority; add regex pre-splitting
```

### 🧪 Lab 3: Tokenization Tax

Take the same paragraph in English, Spanish, and two other languages of your choice (e.g., Hindi, Japanese). Count tokens with `o200k_base` and an open-model tokenizer. Compute the cost ratio relative to English.

### ✍️ Exercises

1. Run three BPE merges by hand on the corpus `"low lower lowest"` (treat spaces as separate symbols).
2. Why can't byte-level BPE produce an "unknown token"?
3. A 300-page book has ~90,000 words. Estimate its token count and whether it fits in a 128k-token context.

## Key Takeaways

- LLMs read tokens, not characters or words.
- Byte-level BPE is the dominant scheme.
- Tokenization drives cost, context usage, multilingual fairness, and many odd failures.

## References

- Sennrich, Haddow & Birch (2016). *Neural Machine Translation of Rare Words with Subword Units*. arXiv:1508.07909.
- Kudo & Richardson (2018). *SentencePiece*. arXiv:1808.06226.
- Petrov, A. et al. (2023). *Language Model Tokenizers Introduce Unfairness Between Languages*. arXiv:2305.15425.
- Karpathy, A. *Let's build the GPT Tokenizer* (YouTube) and [minbpe](https://github.com/karpathy/minbpe).
