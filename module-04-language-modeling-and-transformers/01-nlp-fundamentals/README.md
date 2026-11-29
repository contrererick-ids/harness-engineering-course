# Natural Language Processing Fundamentals

## Learning Objectives

- Describe classical text preprocessing and representations (bag-of-words, TF-IDF, n-grams).
- Define the language modeling task and evaluate it with perplexity.
- Understand the limitations that led to neural language models.

## Theory

### Why Language Is Hard

- **Ambiguity:** "I saw the man with the telescope."
- **Compositionality:** meaning depends on structure ("dog bites man" vs. "man bites dog").
- **Long-range dependencies:** "The keys that I left on the kitchen table *are* missing."
- **World knowledge:** "The trophy didn't fit in the suitcase because *it* was too big." (Winograd schemas)
- **Open vocabulary:** new words, names, typos, code, emojis.

### Classical Pipeline

1. **Normalization:** lowercasing, Unicode normalization (NFC/NFKC).
2. **Tokenization:** splitting into words or subwords.
3. **Stop word removal, stemming/lemmatization** (classical only; neural models keep everything).
4. **Representation:** vectors for the model.

### Bag-of-Words and TF-IDF

Represent a document as word counts, ignoring order. **TF-IDF** downweights common words:

$$\text{tfidf}(t,d) = \text{tf}(t,d)\times\log\frac{N}{\text{df}(t)}$$

It is simple and strong for search and classification, and **BM25**, a TF-IDF descendant, is still a key component of hybrid search in RAG (Module 12).

### N-Gram Language Models

Markov assumption: $P(w_t\mid w_{<t}) \approx P(w_t\mid w_{t-n+1:t-1})$, estimated by counting:

$$P(w_t\mid w_{t-1}) = \frac{C(w_{t-1}, w_t)}{C(w_{t-1})}$$

Problems: **sparsity** (most n-grams are never seen, which needs smoothing: Laplace, Kneser-Ney), **no generalization** ("cat" and "dog" share nothing), and **fixed short context**.

### Neural Language Models

Bengio et al. (2003) learned **word embeddings** jointly with a neural network that predicts the next word. Similar words get similar vectors, so knowledge transfers between them. RNNs (Module 3) removed the fixed context, and transformers (this module) made training parallel and scalable.

### Evaluating Language Models

- **Intrinsic:** perplexity on held-out text (Module 1).
- **Extrinsic:** performance on downstream tasks (benchmarks; Module 16).

### Classic NLP Tasks

Text classification, named entity recognition (NER), part-of-speech tagging, parsing, machine translation, summarization, question answering, natural language inference. **Today, most of them are solved by prompting or fine-tuning one LLM.**

## Practice

### 🧪 Lab 1: TF-IDF Classifier

Train a TF-IDF + logistic regression classifier on the [AG News](https://huggingface.co/datasets/ag_news) dataset. Report accuracy, and show the top 10 weighted words per class. This is your **baseline**: in Module 12 you will compare it against embeddings, and in Module 7 against zero-shot LLM classification.

### 🧪 Lab 2: Word-Level N-Gram Models

Build unigram, bigram, and trigram word models with add-k smoothing on a public-domain book. Compute the held-out perplexity of each and generate text. Explain the trend.

### ✍️ Exercises

1. Compute the TF-IDF of "model" in a document where it appears 3 times out of 100 words, given that it appears in 10 of 1,000 documents.
2. Give one example each of lexical, syntactic, and referential ambiguity.

## Key Takeaways

- Classical NLP relied on counts and hand-built features; neural NLP learns representations.
- Language modeling (predicting the next token) is the core self-supervised task.
- TF-IDF/BM25 remain useful baselines and retrieval tools.

## References

- Jurafsky & Martin, *Speech and Language Processing*, Chapters 2–4.
- Bengio, Y. et al. (2003). *A Neural Probabilistic Language Model*. JMLR.
- Manning, Raghavan & Schütze, *Introduction to Information Retrieval*, Chapter 6 (free online).
