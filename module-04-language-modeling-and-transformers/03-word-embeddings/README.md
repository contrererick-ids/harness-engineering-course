# Word Embeddings

## Learning Objectives

- Explain the distributional hypothesis and dense vector representations.
- Describe word2vec (skip-gram with negative sampling) and GloVe.
- Contrast static embeddings with contextual embeddings from transformers.
- Explore embedding geometry: similarity, analogies, and bias.

## Theory

### The Distributional Hypothesis

*"You shall know a word by the company it keeps."* (Firth, 1957). Words in similar contexts have similar meanings.

### One-Hot vs. Dense

One-hot vectors are $|V|$-dimensional and orthogonal: "cat" and "dog" are as different as "cat" and "democracy". **Dense embeddings** map each token to $\mathbf e\in\mathbb R^d$ ($d$ = 100–12,288), where similarity reflects meaning.

An **embedding layer** is a lookup table $E\in\mathbb R^{|V|\times d}$: the embedding of token $i$ is row $i$, which is mathematically the same as multiplying a one-hot vector by $E$.

### word2vec (Mikolov et al., 2013)

**Skip-gram:** predict the context words from a center word. With negative sampling, the objective for a center word $c$, a true context word $o$, and $k$ sampled negatives $n_i$ is:

$$\mathcal L = -\log\sigma(\mathbf u_o^\top\mathbf v_c) - \sum_{i=1}^{k}\log\sigma(-\mathbf u_{n_i}^\top\mathbf v_c)$$

True pairs are pulled together and random pairs pushed apart. This is an early form of **contrastive learning**.

**CBOW** does the reverse: it predicts the center word from the averaged context.

### GloVe (Pennington et al., 2014)

It factorizes the log co-occurrence matrix: $\mathbf w_i^\top\tilde{\mathbf w}_j + b_i + \tilde b_j \approx \log X_{ij}$.

### Embedding Arithmetic

$$\mathbf v_\text{king} - \mathbf v_\text{man} + \mathbf v_\text{woman}\approx\mathbf v_\text{queen}$$

Relationships become approximately linear directions (gender, tense, country–capital). The same geometry also encodes **social biases** from the training data (e.g., "man : programmer :: woman : homemaker", Bolukbasi et al., 2016).

### Static vs. Contextual Embeddings

Static embeddings give "bank" one vector for both "river bank" and "bank account". **Contextual embeddings** (ELMo, BERT, GPT) produce a different vector for each occurrence, computed by the network from the surrounding tokens. Inside a transformer, the token embedding is only the *starting point*; each layer refines it with context.

### Sentence and Document Embeddings

Modern **embedding models** (e.g., sentence-transformers, and the embedding APIs from major providers) map whole texts to single vectors trained with contrastive objectives. They are the foundation of semantic search and RAG (Module 12).

## Practice

### 🧪 Lab 1: Explore Pretrained Embeddings

```python
import gensim.downloader as api
wv = api.load("glove-wiki-gigaword-100")
print(wv.most_similar("python"))
print(wv.most_similar(positive=["king", "woman"], negative=["man"])[:3])
print(wv.most_similar(positive=["paris", "germany"], negative=["france"])[:3])
print(wv.doesnt_match(["breakfast", "lunch", "dinner", "keyboard"]))
```

Visualize 200 words with PCA and t-SNE, colored by category.

### 🧪 Lab 2: Train word2vec from Scratch

Implement skip-gram with negative sampling in PyTorch on the `text8` dataset (or a smaller corpus). Train with $d=100$ and window 5, then evaluate on 10 analogies of your choice.

### 🧪 Lab 3: Contextual Embeddings

Use `bert-base-uncased` to extract the embedding of "bank" in 10 sentences (5 financial, 5 river). Compute pairwise cosine similarities and show the two clusters.

### 🧪 Lab 4: Measure Bias

Using GloVe, compute the projection of occupation words onto the $\mathbf v_\text{he} - \mathbf v_\text{she}$ direction. List the 10 most "male" and "female" occupations, and discuss the implications.

### ✍️ Exercises

1. Show that an embedding lookup equals one-hot × embedding matrix.
2. Why does negative sampling make word2vec training tractable compared with a full softmax over $|V|$?

## Key Takeaways

- Embeddings place meaning in geometry: similar meaning gives nearby vectors.
- Transformers produce contextual embeddings refined layer by layer.
- Embeddings inherit biases from their data.

## References

- Mikolov, T. et al. (2013). *Distributed Representations of Words and Phrases and their Compositionality*. arXiv:1310.4546.
- Pennington, Socher & Manning (2014). *GloVe*.
- Bolukbasi, T. et al. (2016). *Man is to Computer Programmer as Woman is to Homemaker?* arXiv:1607.06520.
- Alammar, J. *The Illustrated Word2vec*.
