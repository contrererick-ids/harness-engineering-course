# History of Artificial Intelligence

## Learning Objectives

- Describe the major eras of AI research and their key ideas.
- Explain the causes of the AI winters and the factors behind the deep learning revolution.
- Place today's foundation models within this history.

## Theory

### Timeline

| Year | Milestone | Why it matters |
|---|---|---|
| 1943 | McCulloch & Pitts artificial neuron | First mathematical model of a neuron |
| 1950 | Turing, *Computing Machinery and Intelligence* | The "imitation game" (Turing test) |
| 1956 | Dartmouth Workshop | The term "Artificial Intelligence" is coined |
| 1958 | Rosenblatt's Perceptron | First trainable neural network |
| 1966 | ELIZA | Early chatbot. People attributed understanding to simple pattern matching (the "ELIZA effect") |
| 1969 | Minsky & Papert, *Perceptrons* | Shows that single-layer perceptrons cannot learn XOR; neural network research declines |
| 1970s | **First AI winter** | Funding cuts after unmet promises |
| 1980s | Expert systems (XCON, MYCIN) | Hand-written rules. Commercially successful, but brittle |
| 1986 | Rumelhart, Hinton & Williams popularize **backpropagation** | Multilayer networks become trainable |
| late 1980s–90s | **Second AI winter** | The expert systems market collapses |
| 1989–98 | LeCun's CNNs (LeNet) | Handwritten digit recognition |
| 1997 | Deep Blue beats Kasparov; LSTM published | Search + compute; recurrent memory |
| 1990s–2000s | Statistical ML: SVMs, random forests, boosting | Data-driven, mathematically grounded |
| 2006 | Hinton's deep belief nets | "Deep learning" rebranding |
| 2009 | ImageNet dataset | Large labeled data becomes available |
| **2012** | **AlexNet** wins ImageNet by a wide margin using GPUs | Start of the deep learning revolution |
| 2013 | word2vec | Dense word embeddings |
| 2014 | GANs; seq2seq; attention (Bahdanau) | Generative models; neural machine translation |
| 2016 | AlphaGo beats Lee Sedol | Deep RL + search |
| **2017** | **"Attention Is All You Need"** (the Transformer) | Architecture behind all modern LLMs |
| 2018 | BERT, GPT-1 | Pretrain-then-fine-tune paradigm |
| 2020 | GPT-3; scaling laws | In-context learning emerges with scale |
| 2020–22 | AlphaFold 2; DALL·E; Stable Diffusion | AI for science; text-to-image |
| **2022** | **ChatGPT** | RLHF-tuned chat assistant reaches the mass market |
| 2023 | GPT-4, Claude, Llama, Gemini | Multimodality; open-weight models |
| 2024 | Reasoning models (OpenAI o1), long context, agents | Test-time compute scaling |
| 2025–26 | Agentic coding tools, MCP, computer use, widespread open-weight reasoning models | AI shifts from chat to autonomous work |

### Recurring Themes

1. **Symbolic vs. connectionist.** Rules written by humans vs. representations learned from data. Data-driven learning won at scale, but symbolic ideas return in tools, code execution, and structured reasoning.
2. **Hype cycles.** Every era overpromised. Distinguish demonstrated capabilities from extrapolation.
3. **"The Bitter Lesson"** (Sutton, 2019): general methods that leverage computation (search and learning) eventually beat approaches that encode human knowledge.
4. **Three ingredients of the deep learning era:** data (the internet), compute (GPUs/TPUs), and algorithms (backprop, ReLU, attention, normalization).

## Practice

### 📖 Reading

- Sutton, R. (2019). [*The Bitter Lesson*](http://www.incompleteideas.net/IncIdeas/BitterLesson.html).
- Turing, A. (1950). *Computing Machinery and Intelligence*, Sections 1–2 and 6.

### ✍️ Exercise: Timeline Essay

Write 400–600 words in your learning log answering: *Which past AI winter is most similar to risks facing the AI industry today, and why?* Use at least two primary sources.

### ✍️ Exercise: ELIZA Today

Implement a 30-line ELIZA-style chatbot in Python using regular expressions. Then chat with a modern LLM about the same topics. List three behaviors the LLM shows that ELIZA cannot, and one way both can mislead users.

### ❓ Quiz

1. What limitation did Minsky and Papert identify in single-layer perceptrons?
2. Name the three ingredients that converged around 2012.
3. What was the architectural innovation of the 2017 transformer paper?

## Key Takeaways

- AI progress came in waves driven by data, compute, and algorithms.
- Learned representations beat hand-crafted ones at scale.
- History teaches healthy skepticism toward hype.

## References

- Russell & Norvig, *Artificial Intelligence: A Modern Approach* (4th ed.), Chapter 1.
- Mitchell, M. (2019). *Artificial Intelligence: A Guide for Thinking Humans*.
- Krizhevsky, Sutskever & Hinton (2012). *ImageNet Classification with Deep Convolutional Neural Networks*.
