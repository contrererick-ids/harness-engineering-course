# Recurrent Neural Networks and LSTMs

## Learning Objectives

- Describe how RNNs process sequences with hidden state.
- Explain backpropagation through time and why vanilla RNNs struggle with long dependencies.
- Describe LSTM and GRU gating.
- Understand seq2seq models and the bottleneck that led to attention.

## Theory

### Vanilla RNN

$$\mathbf h_t = \tanh(W_{hh}\mathbf h_{t-1} + W_{xh}\mathbf x_t + \mathbf b), \qquad \mathbf y_t = W_{hy}\mathbf h_t$$

The **same weights** are applied at every time step. The hidden state $\mathbf h_t$ is a compressed summary of the past.

### Backpropagation Through Time (BPTT)

Unroll the network over $T$ steps and backpropagate. The gradient from step $t$ to step $k$ includes:

$$\frac{\partial\mathbf h_t}{\partial\mathbf h_k} = \prod_{i=k+1}^{t}\mathrm{diag}(\tanh'(\cdot))\,W_{hh}$$

If the largest singular value of $W_{hh}$ is below 1, gradients **vanish** exponentially; above 1, they **explode**. Vanilla RNNs effectively remember only about 10–20 steps.

### LSTM (Hochreiter & Schmidhuber, 1997)

A separate **cell state** $\mathbf c_t$ with additive updates, controlled by gates:

$$
\begin{aligned}
\mathbf f_t &= \sigma(W_f[\mathbf h_{t-1},\mathbf x_t] + \mathbf b_f) &\text{forget gate}\\
\mathbf i_t &= \sigma(W_i[\mathbf h_{t-1},\mathbf x_t] + \mathbf b_i) &\text{input gate}\\
\tilde{\mathbf c}_t &= \tanh(W_c[\mathbf h_{t-1},\mathbf x_t] + \mathbf b_c) &\text{candidate}\\
\mathbf c_t &= \mathbf f_t\odot\mathbf c_{t-1} + \mathbf i_t\odot\tilde{\mathbf c}_t &\text{cell update (additive!)}\\
\mathbf o_t &= \sigma(W_o[\mathbf h_{t-1},\mathbf x_t] + \mathbf b_o) &\text{output gate}\\
\mathbf h_t &= \mathbf o_t\odot\tanh(\mathbf c_t)
\end{aligned}
$$

The additive cell update creates a gradient path (the "constant error carousel") much like residual connections do.

### GRU (Cho et al., 2014)

A simplified LSTM with two gates (update and reset) and no separate cell state. It often performs comparably with fewer parameters.

### Sequence-to-Sequence (Sutskever et al., 2014)

An **encoder** RNN reads the input sentence into a final hidden vector; a **decoder** RNN generates the output from it. This works for translation, but there is a **bottleneck**: the whole input must be squeezed into one fixed-size vector.

**Bahdanau attention (2014)** lets the decoder look back at *all* encoder states with learned weights at each step. Module 4 takes that idea to its conclusion: *attention is all you need*.

### Limitations of RNNs

1. **Sequential computation:** step $t$ needs step $t-1$, so training cannot be parallelized over time.
2. **Long-range dependencies** remain hard, even with LSTMs.
3. **Fixed-size memory.**

Transformers solve 1 and 2 at the cost of quadratic attention. Modern **state-space models** (Mamba) and linear-attention RNNs (RWKV) revisit recurrence for efficient long-context inference, and several recent LLMs are hybrids.

## Practice

### 🧪 Lab 1: Character-Level RNN

Train a character-level LSTM language model on a public-domain text (Shakespeare from Karpathy's `char-rnn`, or any Gutenberg book):

```python
import torch, torch.nn as nn
class CharLSTM(nn.Module):
    def __init__(self, vocab, emb=64, hidden=256, layers=2):
        super().__init__()
        self.emb = nn.Embedding(vocab, emb)
        self.lstm = nn.LSTM(emb, hidden, layers, batch_first=True, dropout=0.2)
        self.out = nn.Linear(hidden, vocab)
    def forward(self, x, state=None):
        h, state = self.lstm(self.emb(x), state)
        return self.out(h), state
```

Train it with sequences of 128 characters and gradient clipping at 1.0. Sample at temperatures 0.5, 1.0, and 1.5. Report the validation perplexity and compare it with the bigram model from Module 1.

### 🧪 Lab 2: Vanishing Gradients in Practice

Create a synthetic task: the label is the first token of a sequence of length $T$. Train a vanilla RNN and an LSTM for $T \in \{10, 50, 100, 200\}$. Plot accuracy against $T$.

### ✍️ Exercises

1. Count the parameters of an LSTM layer with input size 64 and hidden size 256.
2. Explain in your own words why the LSTM's additive cell update helps gradients flow.
3. List two reasons transformers replaced RNNs for language modeling.

## Key Takeaways

- RNNs carry a hidden state through time but train sequentially and forget.
- LSTM/GRU gates create additive gradient paths for longer memory.
- The seq2seq bottleneck motivated attention, which led to transformers.

## References

- Hochreiter & Schmidhuber (1997). *Long Short-Term Memory*. Neural Computation.
- Olah, C. (2015). *Understanding LSTM Networks* (colah.github.io).
- Karpathy, A. (2015). *The Unreasonable Effectiveness of Recurrent Neural Networks*.
- Bahdanau, Cho & Bengio (2014). *Neural Machine Translation by Jointly Learning to Align and Translate*. arXiv:1409.0473.
- Gu & Dao (2023). *Mamba: Linear-Time Sequence Modeling with Selective State Spaces*. arXiv:2312.00752.
