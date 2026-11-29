# Module 5 — Solutions

> Attempt each exercise before reading this file.

## 01 · Scaling Laws

1. $C = 6ND$ with $D = 20N$ gives $C = 120N^2$, so $N = \sqrt{10^{24}/120} \approx 9.1\times10^{10}$ (**~91B params**) and $D \approx 1.8\times10^{12}$ (**~1.8T tokens**).
2. Effective throughput per GPU is $0.4\times10^{15}$ FLOP/s, so the run takes $10^{24}/(0.4\times10^{15}) = 2.5\times10^9$ GPU-seconds ≈ **28,900 GPU-days** (e.g., 1,000 GPUs for about 29 days).
3. Inference cost scales with model size and is paid on every request. A smaller model trained on more data reaches comparable quality and is far cheaper and faster to serve. It also fits more easily on consumer hardware.

**Lab 2 sample:** $C = 10^{21}$: $N \approx 2.9$B, $D \approx 58$B; $C = 10^{23}$: $N \approx 29$B, $D \approx 580$B; $C = 10^{25}$: $N \approx 289$B, $D \approx 5.8$T.

## 02 · Data

1. Repeated documents are seen many times, which increases their effective weight in the loss and the model's ability to reproduce them verbatim. Removing duplicates spreads learning over diverse content.
2. If test questions (and answers) appear in the training data, the model can recall them instead of solving them, which inflates scores. Detection: n-gram overlap search between benchmark items and the training corpus; comparing performance on original items vs. paraphrased or freshly written equivalents; testing whether the model completes benchmark items verbatim from a prefix.

## 03 · SFT

1. Otherwise the model also learns to generate user and system turns, and gradients are spent on text you don't want it to produce. Masking focuses learning on the assistant's behavior.
2. Mostly format, style, and how to surface existing knowledge. Fine-tuning on company documents is a weak way to *add facts* (and can increase hallucinations); use RAG for knowledge, and fine-tune for format, tone, or specialized behavior.

## 04 · RLHF / DPO

1. $\beta\to0$: there is no KL constraint, so the policy maximizes the reward freely, which leads to reward hacking and degenerate text. $\beta\to\infty$: the policy stays identical to the reference, so no learning happens.
2. From $\pi^* = \frac1Z\pi_\text{ref}e^{r/\beta}$: $\log\pi^* = \log\pi_\text{ref} + r/\beta - \log Z$, so $r = \beta\log\frac{\pi^*}{\pi_\text{ref}} + \beta\log Z$.
3. Example: the user says "I think the answer is 42, right?" and the model agrees despite having computed 41. Mitigation: "Evaluate my claim independently before responding; disagree if I'm wrong," or ask without revealing your own answer.

## 05 · Decoding

1. Top-p 0.8: cumulative 0.5, 0.7, 0.85 → **{0.5, 0.2, 0.15}**. Top-k 2: **{0.5, 0.2}**. Min-p 0.25: threshold $0.25\times0.5 = 0.125$ → **{0.5, 0.2, 0.15}**.
2. Decode processes one token per sequence, so each weight is loaded from memory and used for only a few FLOPs (low arithmetic intensity). Prefill processes many tokens per weight load, so compute dominates.

## 06 · KV Cache

1. $2\times80\times8\times128\times32{,}768\times2\text{ bytes}\times4 = 42.9$ GB (≈ 10.7 GB per sequence).
2. GQA shares K/V across query heads, which shrinks the stored K/V tensors, but every query head still computes its own attention scores, and the MLP dominates FLOPs anyway. Only the K/V projection FLOPs shrink.

## 07 · MoE

1. Total = $64\times0.2 + 5 = 17.8$B. Active = $2\times0.2 + 5 = 5.4$B.
2. Any token might be routed to any expert, so every expert's weights must be resident in memory, even though each token computes with only $k$ of them.

## 08 · Reasoning

1. Mean = 3/8 = 0.375; std (population) = $\sqrt{0.375\times0.625} = 0.484$. Advantages: correct = $(1-0.375)/0.484 = +1.29$; incorrect = $-0.375/0.484 = -0.77$.
2. Correctness can be checked automatically and cheaply (exact answers, unit tests), which gives a reliable reward signal that is hard to hack, with no human labeling required.

## 09 · Multimodal

1. $(336/14)^2 = 24^2 =$ **576** tokens.
2. Each example's negatives come from the other items in the batch. More negatives give a harder, more informative contrastive task and better embeddings.
