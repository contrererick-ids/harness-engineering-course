# Model Evaluation and Metrics

## Learning Objectives

- Split data correctly and avoid data leakage.
- Compute and interpret classification, regression, and ranking metrics.
- Use cross-validation and select metrics aligned with business goals.

## Theory

### Data Splits

| Split | Purpose |
|---|---|
| Training | Fit model parameters |
| Validation | Choose hyperparameters, models, prompts |
| Test | Final, unbiased estimate. **Touch once** |

**Data leakage** occurs when information from the test set (or the future) influences training. Common causes: fitting a scaler on the full dataset, duplicate examples across splits, target-derived features, and random splits on time series. For LLMs, the equivalent is **benchmark contamination**: test questions that appeared in pretraining data.

### Cross-Validation

**k-fold CV** trains $k$ models, each validated on a different fold, and reports mean ± standard deviation. Use **stratified** folds for imbalanced classes, **group** folds when samples are related (same user), and **time-series** splits for temporal data.

### Classification Metrics

Confusion matrix:

|  | Predicted + | Predicted − |
|---|---|---|
| **Actual +** | TP | FN |
| **Actual −** | FP | TN |

$$
\text{Precision} = \frac{TP}{TP+FP}, \quad \text{Recall} = \frac{TP}{TP+FN}, \quad F_1 = \frac{2PR}{P+R}
$$

- **Accuracy** misleads on imbalanced data (99% accuracy by always predicting "no fraud").
- **Precision** matters when false positives are costly (spam filter deleting real mail).
- **Recall** matters when false negatives are costly (cancer screening).
- **ROC-AUC:** the probability that a random positive is ranked above a random negative. **PR-AUC** is more informative under heavy imbalance.
- **Calibration:** do predicted probabilities match observed frequencies? Reliability diagrams; Brier score. Calibration also matters when you use LLM confidence scores.

### Regression Metrics

$$
\text{MAE} = \frac1n\sum|y-\hat y|, \quad \text{RMSE} = \sqrt{\frac1n\sum(y-\hat y)^2}, \quad R^2 = 1 - \frac{\sum(y-\hat y)^2}{\sum(y-\bar y)^2}
$$

RMSE penalizes large errors more heavily than MAE.

### Ranking and Retrieval Metrics (Used in RAG)

- **Precision@k / Recall@k:** relevant items in the top $k$.
- **MRR:** mean of $1/\text{rank}$ of the first relevant item.
- **nDCG@k:** graded relevance discounted by position.

### Text Generation Metrics (Preview of Module 16)

BLEU/ROUGE (n-gram overlap), BERTScore (embedding similarity), exact match, pass@k for code, and **LLM-as-a-judge** for open-ended outputs.

### Statistical Significance

Compare models on the **same** examples (paired tests: McNemar's test for classifiers, paired bootstrap). Report confidence intervals, not single numbers.

## Practice

### 🧪 Lab 1: Metrics from Scratch

Implement `confusion_matrix`, `precision`, `recall`, `f1`, and `roc_auc` (via sorting and the trapezoidal rule) in NumPy. Verify them against `sklearn.metrics`.

### 🧪 Lab 2: Imbalanced Fraud Detection

Using the [Credit Card Fraud dataset](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud) (0.17% positives):

1. Train logistic regression and report accuracy, precision, recall, F1, ROC-AUC, and PR-AUC.
2. Plot precision–recall vs. threshold, and choose a threshold for a target recall of 90%.
3. Try `class_weight="balanced"` and compare.

### 🧪 Lab 3: Find the Leak

```python
from sklearn.preprocessing import StandardScaler
from sklearn.feature_selection import SelectKBest
from sklearn.model_selection import cross_val_score
from sklearn.linear_model import LogisticRegression
import numpy as np
X = np.random.randn(100, 10000); y = np.random.randint(0, 2, 100)  # pure noise
X_sel = SelectKBest(k=20).fit_transform(StandardScaler().fit_transform(X), y)
print(cross_val_score(LogisticRegression(), X_sel, y, cv=5).mean())  # suspiciously high!
```

Explain why the accuracy is far above 50% on random data, and fix it with a `Pipeline`.

### ✍️ Exercises

1. A classifier has TP=80, FP=20, FN=40, TN=860. Compute accuracy, precision, recall, and F1.
2. Which metric would you optimize for (a) a content moderation filter, (b) a legal document retrieval system, (c) a medical triage tool? Justify.

## Key Takeaways

- Never let test information influence training decisions.
- Choose metrics by the cost of each type of error.
- Report uncertainty, and compare models on identical examples.

## References

- Raschka, S. (2018). *Model Evaluation, Model Selection, and Algorithm Selection in Machine Learning*. arXiv:1811.12808.
- Saito & Rehmsmeier (2015). *The Precision-Recall Plot Is More Informative than the ROC Plot When Evaluating Binary Classifiers on Imbalanced Datasets*. PLOS ONE.
- Kapoor & Narayanan (2023). *Leakage and the Reproducibility Crisis in ML-based Science*. Patterns.
