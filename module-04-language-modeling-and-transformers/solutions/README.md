# Module 4 — Solutions

> Attempt each exercise before reading this file.

## 01 · NLP Fundamentals

1. tf = 3/100 = 0.03; idf = $\ln(1000/10) = 4.605$; TF-IDF ≈ **0.138** (natural log).
2. Lexical: "bat" (animal/equipment). Syntactic: "I saw the man with the telescope". Referential: "John told Bill he was late" (who is "he"?).

## 02 · Tokenization

1. Corpus symbols: `l o w _ l o w e r _ l o w e s t`. Pair counts: (l,o)=3, (o,w)=3, (w,e)=2, … Merge 1: `lo` (first among ties). Merge 2: `low`. Merge 3: `lowe` (count 2), or `e`+`r`/`e`+`s` depending on the tie-break. Result: `low _ lowe r _ lowe s t`.
2. Every string is a sequence of bytes and all 256 bytes are in the base vocabulary, so any input can be represented, in the worst case byte by byte.
3. 90,000 words / 0.75 ≈ **120,000 tokens**. It just fits in a 128k context, leaving little room for instructions and output.

## 04 · Attention

1. Mask row 2 (1-indexed) allows positions 1–2: scores $(1, 2, -\infty, -\infty)$ → softmax = $(e^1, e^2)/(e^1+e^2) = (0.269, 0.731, 0, 0)$.
2. KV heads 32 → 8: a **4× smaller** KV cache.
3. Attention computes a weighted sum whose weights depend only on content similarity. Permuting the inputs permutes the outputs identically, so nothing distinguishes order.

## 05 · Transformer Architecture

1. Attention: $4d^2 = 4\cdot4096^2 = 67.1$M. SwiGLU: $3\cdot4096\cdot14336 = 176.2$M. Per layer ≈ 243.3M × 32 = **7.79B**. Embeddings: $128{,}000\times4096 = 524$M (×2 if untied: another 524M). Total ≈ **8.3B** tied, **8.8B** untied. (With GQA, 8 KV heads: attention becomes $2d^2 + 2d\cdot1024 = 41.9$M per layer, giving the ~8.0B of Llama-3-8B.)
2. $6\times8\times10^9\times15\times10^{12} \approx 7.2\times10^{23}$ FLOPs.
3. Embeddings, MLPs, and norms act on each position independently. Only attention combines vectors across positions.

## 06 · Positional Encoding

1. Rotation matrices are orthogonal, $R_m^\top = R_{-m}$, and rotations compose by adding angles: $R_{-m}R_n = R_{n-m}$.
2. In high dimensions, random/learned subspaces are nearly orthogonal, so the model can learn projections that separate positional and semantic content. Addition also saves dimensions and computation.

## 07 · Architectures

1. Encoder: a full 5×5 matrix of ✓. Decoder: lower-triangular. Prefix LM: the first 3 columns are ✓ for all rows; the last 2 columns are causal (row $i$ sees output column $j$ only if $j \le i$).
2. (a) Encoder-only (a distilled BERT, possibly quantized). (b) Decoder-only LLM. (c) Encoder-decoder (Whisper-style).
