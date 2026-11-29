# Classical Machine Learning Algorithms

## Learning Objectives

- Explain the mathematics of linear/logistic regression, k-NN, decision trees, ensembles, SVMs, Naive Bayes, and k-means.
- Implement logistic regression from scratch.
- Select an algorithm based on data size, interpretability, and structure.

## Theory

### Linear Regression

$$
\hat y = \mathbf w^\top\mathbf x + b, \qquad \mathcal L = \frac1n\sum_i(y_i - \hat y_i)^2
$$

Closed form: $\mathbf w = (X^\top X)^{-1}X^\top\mathbf y$. **Ridge** adds $\lambda\|\mathbf w\|_2^2$; **Lasso** adds $\lambda\|\mathbf w\|_1$, which drives some weights to exactly zero (feature selection).

### Logistic Regression

$$
P(y=1\mid\mathbf x) = \sigma(\mathbf w^\top\mathbf x + b), \qquad \mathcal L = -\frac1n\sum_i\left[y_i\log\hat y_i + (1-y_i)\log(1-\hat y_i)\right]
$$

Gradient: $\nabla_\mathbf w\mathcal L = \frac1n X^\top(\hat{\mathbf y} - \mathbf y)$. The loss is convex. The multiclass version uses softmax + cross-entropy, which is exactly the output layer of a neural network classifier or an LLM.

### k-Nearest Neighbors (k-NN)

Predict using the majority label (or mean) of the $k$ closest training points. There is no training step, but prediction costs $O(n)$ per query. It suffers from the **curse of dimensionality**: in high dimensions, distances concentrate and everything becomes "far". The same nearest-neighbor idea, with approximate indexes, powers vector search (Module 12).

### Decision Trees

Recursively split the data on the feature/threshold that most reduces impurity:

$$
\text{Gini}(S) = 1 - \sum_k p_k^2, \qquad \text{Entropy}(S) = -\sum_k p_k\log_2 p_k
$$

They are interpretable and handle mixed data types, but they overfit easily (high variance).

### Ensembles

- **Bagging / Random Forests:** train many trees on bootstrap samples with random feature subsets and average them. This reduces variance.
- **Boosting (AdaBoost, Gradient Boosting, XGBoost, LightGBM, CatBoost):** train trees sequentially, each fitting the residual errors (negative gradients) of the ensemble so far. This reduces bias. **Gradient-boosted trees remain state of the art for most tabular data.**

### Support Vector Machines (SVM)

Find the maximum-margin hyperplane:

$$
\min_{\mathbf w,b}\frac12\|\mathbf w\|^2 + C\sum_i\max(0, 1 - y_i(\mathbf w^\top\mathbf x_i + b))
$$

The **kernel trick** ($K(\mathbf x, \mathbf x') = \phi(\mathbf x)^\top\phi(\mathbf x')$) handles nonlinear boundaries without explicitly computing $\phi$.

### Naive Bayes

$$
P(y\mid\mathbf x) \propto P(y)\prod_j P(x_j\mid y)
$$

It assumes features are conditionally independent. It is fast and strong for text classification with small data.

### k-Means Clustering

Alternate between (1) assigning points to the nearest centroid and (2) moving centroids to the mean of their points. This minimizes within-cluster squared distance. Initialize with k-means++.

### Choosing an Algorithm

| Situation | Good first choice |
|---|---|
| Tabular data, any size | Gradient boosting (LightGBM/XGBoost) |
| Need interpretability | Logistic regression, shallow trees |
| Small text dataset | Naive Bayes / logistic regression on TF-IDF |
| Images, audio, raw text at scale | Deep learning (or pretrained embeddings + linear model) |
| No labels | k-means, DBSCAN, PCA/UMAP |

## Practice

### 🧪 Lab 1: Logistic Regression from Scratch

```python
import numpy as np
from sklearn.datasets import load_breast_cancer
from sklearn.model_selection import train_test_split
from sklearn.preprocessing import StandardScaler

X, y = load_breast_cancer(return_X_y=True)
Xtr, Xte, ytr, yte = train_test_split(X, y, test_size=0.2, stratify=y, random_state=0)
sc = StandardScaler().fit(Xtr); Xtr, Xte = sc.transform(Xtr), sc.transform(Xte)

w, b, lr = np.zeros(X.shape[1]), 0.0, 0.1
sigmoid = lambda z: 1 / (1 + np.exp(-z))
for epoch in range(1000):
    p = sigmoid(Xtr @ w + b)
    w -= lr * Xtr.T @ (p - ytr) / len(ytr)
    b -= lr * np.mean(p - ytr)
print("test accuracy:", ((sigmoid(Xte @ w + b) > 0.5) == yte).mean())
```

Add L2 regularization and compare with `sklearn.linear_model.LogisticRegression`.

### 🧪 Lab 2: Algorithm Bake-Off

On `load_breast_cancer`, `load_wine`, and `make_moons(noise=0.3)`, compare k-NN, a decision tree, random forest, gradient boosting, SVM (RBF), and Naive Bayes with 5-fold CV. Plot the decision boundaries for `make_moons`.

### 🧪 Lab 3: Decision Tree by Hand

Implement a depth-limited decision tree classifier using Gini impurity (about 60 lines). Verify that it matches `DecisionTreeClassifier(criterion="gini", max_depth=3)` on the Iris dataset.

### ✍️ Exercises

1. Compute the Gini impurity of a node with 30 positive and 10 negative samples.
2. Why does bagging reduce variance but not bias?
3. Why is feature scaling important for k-NN and SVMs but not for trees?

## Key Takeaways

- Logistic regression is the conceptual ancestor of every neural classification head.
- Trees + boosting dominate tabular data; deep learning dominates unstructured data.
- Nearest neighbor search reappears as the core of vector databases.

## References

- James, Witten, Hastie & Tibshirani, *An Introduction to Statistical Learning* (free PDF), Chapters 3, 4, 8, 9, 12.
- Hastie, Tibshirani & Friedman, *The Elements of Statistical Learning* (free PDF).
- [scikit-learn User Guide](https://scikit-learn.org/stable/user_guide.html).
- Chen & Guestrin (2016). *XGBoost: A Scalable Tree Boosting System*.
