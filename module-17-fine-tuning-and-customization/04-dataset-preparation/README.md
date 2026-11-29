# Dataset Preparation

## Learning Objectives

- Design SFT and preference datasets for a task.
- Generate, filter, and deduplicate synthetic training data.
- Format data with chat templates and verify it.

## Theory

### Formats

```json
// SFT (conversational)
{"messages": [{"role": "system", "content": "Convert bug reports to JSON issues."},
              {"role": "user", "content": "la app truena cuando subo una foto grande"},
              {"role": "assistant", "content": "{\"title\": \"App crashes on large photo upload\", \"severity\": \"high\", ...}"}]}
// Preference (DPO)
{"prompt": [...], "chosen": [...], "rejected": [...]}
```

### Quality Checklist

1. **Correct:** every target output is something you would accept from an expert.
2. **Consistent:** the same conventions everywhere (one style, one schema).
3. **Diverse:** inputs cover the real distribution, edge cases, and languages.
4. **Deduplicated:** exact and near-duplicate removal (MinHash or embeddings).
5. **Decontaminated:** no overlap with the eval test set.
6. **Balanced:** class/label distribution matches your goals.
7. **Safe and legal:** no PII without consent; respect the licenses and terms of the data sources (some model providers' terms restrict using their outputs to train competing models; read them).

### Synthetic Data via Distillation

Use a strong model (a free API tier or a large local model) to produce outputs for real or generated inputs, then **filter**: schema validation, LLM-judge scoring, and spot-checking by hand. **Quality filtering often matters more than quantity**: 1,000 excellent examples can beat 10,000 mediocre ones.

### Size Guidelines (Rough)

Format/style tasks: 500–2,000 examples. Narrow classification/extraction: 1,000–10,000. New complex behaviors: more, plus preference data.

## Practice

### 🧪 Lab: Build Your Assignment Dataset

1. Collect or write 100 seed inputs.
2. Generate 1,500 more input variations along the dimensions you define (Module 16.02).
3. Produce outputs with a teacher model; validate them with a schema and an LLM judge; manually review 100 random samples.
4. Deduplicate them, and split 80/10/10 with no overlap.
5. Render 3 examples through the target model's chat template and inspect the tokens.

## Key Takeaways

- Fine-tuning quality = data quality: correct, consistent, diverse, deduplicated, decontaminated.
- Distill from strong teachers, then filter aggressively.

## References

- Zhou, C. et al. (2023). *LIMA*. arXiv:2305.11206.
- Hugging Face *Smol Course* (data preparation and SFT/DPO).
- Wang, Y. et al. (2022). *Self-Instruct*. arXiv:2212.10560.
