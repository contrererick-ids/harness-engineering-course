# Capabilities, Limitations and Hallucinations

## Learning Objectives

- Summarize what current LLMs do well and where they fail.
- Explain the mechanisms that cause hallucinations.
- Apply mitigation strategies at the model, prompt, and system levels.

## Theory

### What LLMs Do Well

- Language fluency, translation, summarization, rewriting.
- Code generation, explanation, and debugging.
- Broad world knowledge (up to the training cutoff).
- In-context learning from examples and instructions.
- Multi-step reasoning with thinking, especially in math and code.
- Tool use and agentic workflows when given a good harness.

### Systematic Limitations

| Limitation | Why |
|---|---|
| **Hallucination** | Trained to produce plausible continuations, not verified truth |
| **Knowledge cutoff** | Weights are frozen at training time |
| **No persistent memory** | Stateless between calls unless the harness adds memory |
| **Tokenization artifacts** | Letter counting, exact arithmetic on long numbers |
| **Brittleness** | Sensitivity to prompt phrasing and order of options |
| **Long-context degradation** | Lost in the middle; context rot |
| **Calibration** | Confidence often does not match accuracy, especially after RLHF |
| **Sycophancy** | Agreeing with the user's false premises |
| **Reversal curse** | Trained on "A is B", may fail on "B is A" (Berglund et al., 2023) |
| **Jagged frontier** | Superhuman on some tasks, surprisingly weak on adjacent ones (Dell'Acqua et al., 2023) |

### Why Hallucinations Happen

1. **Training objective:** next-token prediction rewards plausibility. Fluent fabrication has low loss when the true fact is rare in the data.
2. **Evaluation incentives:** benchmarks that grade only accuracy reward guessing over saying "I don't know" (Kalai et al., 2025, *Why Language Models Hallucinate*).
3. **Knowledge gaps:** facts seen rarely during pretraining are poorly stored; fine-tuning on unknown facts increases hallucination.
4. **Decoding:** sampling can pick a low-probability wrong token, and the model then stays consistent with its mistake (snowballing).
5. **Context failures:** ignoring or misreading provided documents (unfaithful summarization).

Types: **factual** (false claims), **faithfulness** (contradicts the source), **fabricated citations/URLs/APIs**, and **reasoning errors**.

### Mitigations

| Level | Technique |
|---|---|
| Model | RLHF on honesty, abstention training, calibration |
| Prompt | Allow "I don't know"; require quotes from sources; ask for confidence; reasoning |
| System | **RAG** with citations (Module 12), tool use (search, code execution, calculators), verification passes, self-consistency, human review |
| Evaluation | Measure hallucination rates on your own domain (Module 16) |

**Golden rule:** verify any output whose errors would be costly. LLMs are excellent drafters and poor sole authorities.

## Practice

### 🧪 Lab 1: Hallucination Hunt

Ask three free-tier assistants (with web search turned **off**) for:

1. Five academic papers (with DOIs) on a niche topic.
2. The biography of a minor local figure.
3. The API signature of an obscure library function.

Verify everything. Compute a hallucination rate per assistant. Then repeat with web search **on** and compare.

### 🧪 Lab 2: Abstention Prompting

Create 20 questions: 10 answerable and 10 unanswerable (fictional entities, future events). Test a model with and without the instruction: *"If you are not certain, say 'I don't know'."* Build a 2×2 table (correct/incorrect × answered/abstained).

### 🧪 Lab 3: Jagged Frontier Map

Find three tasks where a model you use is surprisingly strong and three where it is surprisingly weak. Document the prompts and outputs.

### ✍️ Exercise

Write a one-page "LLM capabilities and limits" guide for non-technical classmates, including five rules for safe use.

## Key Takeaways

- LLMs are powerful but jagged: strengths and weaknesses are uneven and sometimes surprising.
- Hallucination follows from the training objective and evaluation incentives.
- Systems (RAG, tools, verification) mitigate what models alone cannot.

## References

- Ji, Z. et al. (2023). *Survey of Hallucination in Natural Language Generation*. ACM Computing Surveys.
- Kalai, A. T. et al. (2025). *Why Language Models Hallucinate*. arXiv:2509.04664.
- Berglund, L. et al. (2023). *The Reversal Curse*. arXiv:2309.12288.
- Dell'Acqua, F. et al. (2023). *Navigating the Jagged Technological Frontier*. HBS Working Paper.
