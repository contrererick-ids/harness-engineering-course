# Module 2 — Solutions

> Attempt each exercise before reading this file.

## 01 · History

1. A single-layer perceptron can only learn **linearly separable** functions, so it cannot represent XOR.
2. Large datasets (ImageNet), GPU compute, and algorithmic improvements (ReLU, dropout, better initialization).
3. It replaced recurrence and convolution entirely with **self-attention**, enabling parallel training over sequences.

**ELIZA exercise (sample):**
```python
import re, random
rules = [(r"i need (.*)", ["Why do you need {0}?", "Would {0} really help you?"]),
         (r"i am (.*)", ["How long have you been {0}?", "Why do you think you are {0}?"]),
         (r"(.*)\bmother\b(.*)", ["Tell me more about your family."]),
         (r"(.*)", ["Please tell me more.", "How does that make you feel?"])]
def eliza(text):
    for pat, resp in rules:
        m = re.match(pat, text.lower().strip(".!?"))
        if m: return random.choice(resp).format(*m.groups())
while True: print(eliza(input("> ")))
```

## 02 · AI, ML and DL

1. ML. T = classify email; P = accuracy/false positive rate; E = user-labeled emails.
2. Not ML: explicit rules.
3. AI (search), but not ML: the evaluation function is hand-written.
4. ML (reinforcement learning). T = win games; P = win rate/Elo; E = self-play games.
5. ML (deep learning/foundation model). The chatbot *application* may add rule-based components.

## 03 · Learning Paradigms

1. Unsupervised (clustering), possibly with LLM embeddings.
2. Supervised regression.
3. Reinforcement learning.
4. Self-supervised (masked language modeling).
5. Reinforcement learning from human feedback (preference learning) after supervised fine-tuning.

**Q-learning update:** $Q(s,a) \leftarrow Q(s,a) + \alpha[\underbrace{r + \gamma\max_{a'}Q(s',a')}_{\text{TD target}} - Q(s,a)]$. The bracket is the temporal-difference error. With `is_slippery=True`, transitions become stochastic: learning is slower, the success rate drops, and the optimal policy becomes more cautious.

## 04 · Classical ML

1. $p_+ = 0.75, p_- = 0.25$; Gini $= 1 - (0.5625 + 0.0625) = 0.375$.
2. Averaging many models trained on resampled data reduces variance (fluctuations cancel). Each tree has roughly the same expected prediction, so the expected value (bias) does not change.
3. k-NN and SVMs use distances/dot products, so features with large scales dominate. Trees split on one feature at a time using thresholds, which are invariant to monotonic scaling.

## 05 · Evaluation

1. Accuracy = 940/1000 = 0.94; Precision = 80/100 = 0.80; Recall = 80/120 = 0.667; F1 = 0.727.
2. (a) Usually **recall** for harmful content, with human review to manage precision. (b) **Recall@k**, because missing a relevant document is costly. (c) **Recall** (sensitivity), because missing urgent patients is dangerous.

**Lab 3 (leak):** feature selection and scaling were fitted on *all* data, including validation folds, so the selector picked features that are correlated with the labels by chance in those same samples. Fix:
```python
from sklearn.pipeline import make_pipeline
pipe = make_pipeline(StandardScaler(), SelectKBest(k=20), LogisticRegression())
print(cross_val_score(pipe, X, y, cv=5).mean())  # ≈ 0.5, as expected for noise
```

## 06 · Bias–Variance

1. High variance. (1) Regularize or simplify the model and use early stopping; (2) get more data or use augmentation; (3) check for train/val distribution mismatch or leakage that would explain the gap.
2. Example: a model is fine-tuned on data similar to a popular benchmark's questions. Its score rises while real-world helpfulness does not improve, because the benchmark stopped measuring general ability once it became the optimization target.
