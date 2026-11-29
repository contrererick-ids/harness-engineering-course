# Module 2: Foundations of Artificial Intelligence

**Estimated effort:** 15 hours · **Prerequisites:** Module 1

## Overview

Before deep learning and LLMs, AI went through decades of ideas, booms, and "winters". This module gives you the vocabulary and the classical machine learning toolkit that every AI engineer is expected to know: learning paradigms, core algorithms, evaluation, and the bias–variance trade-off. These concepts transfer directly to evaluating and fine-tuning LLMs later.

## Learning Objectives

- Trace the history of AI from symbolic systems to foundation models.
- Distinguish AI, machine learning, deep learning, and generative AI.
- Classify problems as supervised, unsupervised, self-supervised, or reinforcement learning.
- Implement and apply classical algorithms with scikit-learn.
- Choose appropriate evaluation metrics and validation strategies.
- Diagnose underfitting and overfitting and apply remedies.

## Contents

| # | Subtopic | Type |
|---|---|---|
| 01 | [History of Artificial Intelligence](01-history-of-ai/) | 📖 |
| 02 | [AI, Machine Learning and Deep Learning](02-ai-ml-and-deep-learning/) | 📖 |
| 03 | [Learning Paradigms](03-learning-paradigms/) | 📖 🧪 |
| 04 | [Classical Machine Learning Algorithms](04-classical-ml-algorithms/) | 📖 🧪 |
| 05 | [Model Evaluation and Metrics](05-model-evaluation-and-metrics/) | 📖 🧪 |
| 06 | [Bias, Variance and Overfitting](06-bias-variance-and-overfitting/) | 📖 🧪 |

## 🛠️ Module Assignment: End-to-End ML Pipeline

Pick a public tabular dataset (e.g., [UCI Adult Income](https://archive.ics.uci.edu/dataset/2/adult), Titanic, or Telco Customer Churn from Kaggle) and deliver in `submissions/module-02-foundations-of-ai/`:

1. Exploratory data analysis notebook (distributions, missing values, class balance).
2. A preprocessing pipeline with `sklearn.pipeline.Pipeline` and `ColumnTransformer`.
3. At least four models compared: logistic regression, decision tree, random forest, gradient boosting (plus k-NN or SVM optional).
4. Stratified 5-fold cross-validation, with metrics appropriate to the class balance.
5. Hyperparameter tuning for the best model (`GridSearchCV` or `RandomizedSearchCV`).
6. Learning curves and a short bias–variance diagnosis.
7. A one-page model card: intended use, metrics, limitations, fairness considerations.

## Solutions

See [solutions/](solutions/).
