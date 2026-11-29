# Zero-Shot and Few-Shot Prompting

## Learning Objectives

- Explain in-context learning.
- Decide when to use zero-shot, one-shot, and few-shot prompting.
- Design examples that are diverse, representative, and unbiased.

## Theory

### In-Context Learning (ICL)

GPT-3 (Brown et al., 2020) showed that LLMs can learn a task from examples **in the prompt**, with no weight updates. Mechanistically, attention heads (including induction heads) find patterns in the examples and apply them to the new input.

### Zero-Shot

Instructions only. Modern instruction-tuned models handle most common tasks zero-shot. Start here.

### Few-Shot

Provide input→output demonstrations. Use it when:

- The output **format or style** is hard to describe but easy to show.
- The task has **subtle decision boundaries** (edge cases in classification).
- You need **consistent** outputs across many calls.

### Designing Examples

1. **Diversity:** cover different input types and edge cases, so the model doesn't copy one surface pattern.
2. **Representativeness:** examples should look like real inputs.
3. **Label balance:** majority and recency biases are real. Models over-predict labels that appear often or last (Zhao et al., 2021, *Calibrate Before Use*).
4. **Order:** shuffle, and test several orders.
5. **Format consistency:** identical structure in every example.
6. **Quality:** wrong examples teach wrong behavior (although Min et al., 2022 found that the *format* and label space matter surprisingly more than label correctness).
7. **Quantity:** 3–5 examples often suffice; more helps for complex formats. Watch the token cost.

Wrap examples in tags:

```xml
<examples>
<example>
<input>The app crashes when I upload a PNG larger than 10MB.</input>
<output>{"category": "bug", "component": "upload", "severity": "high"}</output>
</example>
<example>
<input>It would be great to have dark mode.</input>
<output>{"category": "feature_request", "component": "ui", "severity": "low"}</output>
</example>
</examples>
```

### Dynamic Few-Shot

Retrieve the **most similar** labeled examples for each input from a database using embeddings (Module 12). This is often better than fixed examples.

### Many-Shot ICL

With long context windows, hundreds or thousands of examples can approach fine-tuning performance on some tasks (Agarwal et al., 2024), at a higher per-call cost.

## Practice

### 🧪 Lab 1: Zero vs. Few-Shot Classification

Classify 100 AG News headlines (the dataset from Module 4) into 4 classes with a free API model:

- Zero-shot.
- 1-shot per class.
- 3-shot per class (fixed).
- 3-shot per class (dynamic, retrieved by TF-IDF or embedding similarity).

Report accuracy and token cost. Compare with your TF-IDF and fine-tuned BERT baselines from Module 4.

### 🧪 Lab 2: Bias Experiments

With 4 examples, try (a) all examples labeled "positive", (b) balanced labels, and (c) balanced but with the "negative" examples last. Measure the shift in predictions on 50 neutral-ish inputs.

### ✍️ Exercise

Write a few-shot prompt that converts informal Spanish meeting notes into formal English action items (owner, task, deadline). Include three diverse examples, one of which has no deadline.

## Key Takeaways

- Start zero-shot; add examples when format or boundaries are hard to describe.
- Diverse, balanced, consistently formatted examples beat many similar ones.
- Retrieve examples dynamically for scalable quality.

## References

- Brown, T. et al. (2020). *Language Models are Few-Shot Learners*. arXiv:2005.14165.
- Zhao, Z. et al. (2021). *Calibrate Before Use*. arXiv:2102.09690.
- Min, S. et al. (2022). *Rethinking the Role of Demonstrations*. arXiv:2202.12837.
- Agarwal, R. et al. (2024). *Many-Shot In-Context Learning*. arXiv:2404.11018.
