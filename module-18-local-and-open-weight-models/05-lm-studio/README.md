# LM Studio

## Learning Objectives

- Use LM Studio's GUI to discover, download, and chat with models.
- Configure GPU offload, context length, and sampling.
- Run LM Studio's local server and CLI.

## Practice

### 🧪 Lab 1: GUI Tour

Install LM Studio from [lmstudio.ai](https://lmstudio.ai). Use the **Discover** tab to search for models (it shows whether each one fits your hardware), download a 7–8B instruct GGUF, and chat with it. Explore the settings: GPU offload layers, context length, flash attention, KV-cache quantization, temperature, and top-p.

### 🧪 Lab 2: Chat with Documents

Attach a PDF (e.g., a course paper) to a chat and test its built-in document Q&A (RAG). Compare it with your Module 12 system.

### 🧪 Lab 3: Local Server and CLI

Start the server (Developer tab, or `lms server start`) and call it from Python with the OpenAI SDK at `http://localhost:1234/v1`. Use `lms ls`, `lms load <model>`, and `lms ps` from the terminal.

### ✍️ Exercise: Ollama vs. LM Studio

Compare them on: ease of use, model discovery, performance on the same GGUF file, API features, and scripting. When would you use each?

## Key Takeaways

- LM Studio offers a friendly GUI with hardware-aware model discovery, plus a local server and CLI.
- It is great for exploration and quick comparisons; Ollama shines for scripting and integrations.

## References

- [LM Studio documentation](https://lmstudio.ai/docs).
