# Module 12: Embeddings, Vector Search and RAG

**Estimated effort:** 18 hours · **Prerequisites:** Modules 4 (embeddings theory), 10, 11

## Overview

Retrieval-Augmented Generation (RAG) gives LLMs access to knowledge they were never trained on (your documents, codebases, and databases) by retrieving relevant passages at query time and grounding the answer in them. This module goes from embedding models and similarity metrics to vector databases, chunking, hybrid search, reranking, advanced patterns (GraphRAG, agentic RAG), and rigorous evaluation.

## Learning Objectives

- Generate and use text embeddings with free/local models and APIs.
- Choose similarity metrics and understand approximate nearest neighbor (ANN) indexes.
- Store and query vectors with a vector database.
- Chunk documents effectively for retrieval.
- Build an end-to-end RAG pipeline with citations.
- Combine lexical and semantic search, and rerank results.
- Apply advanced patterns: query rewriting, contextual retrieval, GraphRAG, agentic RAG.
- Evaluate retrieval and generation quality separately.

## Contents

| # | Subtopic | Type |
|---|---|---|
| 01 | [Embeddings in Practice](01-embeddings-in-practice/) | 📖 🧪 |
| 02 | [Similarity Metrics](02-similarity-metrics/) | 📖 🧪 |
| 03 | [Vector Databases](03-vector-databases/) | 📖 🧪 |
| 04 | [Chunking Strategies](04-chunking-strategies/) | 📖 🧪 |
| 05 | [Retrieval-Augmented Generation Pipeline](05-rag-pipeline/) | 📖 🧪 |
| 06 | [Hybrid Search and Reranking](06-hybrid-search-and-reranking/) | 📖 🧪 |
| 07 | [Advanced RAG Patterns](07-advanced-rag-patterns/) | 📖 🧪 |
| 08 | [RAG Evaluation](08-rag-evaluation/) | 📖 🧪 |

## 🛠️ Module Assignment: "Ask the Course" RAG System

Build a RAG system over **this entire course repository** plus at least 10 referenced papers (PDFs from arXiv) in `submissions/module-12-embeddings-vector-search-and-rag/`:

1. Ingestion: parse Markdown and PDFs, chunk them with metadata (module, subtopic, heading path, source URL/page).
2. Indexing: local embeddings (`sentence-transformers` or Ollama embeddings) in a vector DB (Chroma, Qdrant, LanceDB, or pgvector) + a BM25 index.
3. Retrieval: hybrid search (Reciprocal Rank Fusion) + a cross-encoder reranker.
4. Generation: answers with **inline citations** (`[module-04/04-attention-mechanism]`), and "I don't know" when the context is insufficient.
5. Evaluation: a 50-question test set (with reference answers and the relevant source chunks), measuring Recall@k, MRR, faithfulness, and answer correctness. Compare at least 3 configurations (e.g., chunk sizes, with/without reranking, with/without hybrid).
6. Interface: CLI or a small web UI (Streamlit/Gradio), plus exposing retrieval as an MCP tool (reusing Module 11).

## Recommended Resources

- Lewis, P. et al. (2020). *Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks*. arXiv:2005.11401.
- Gao, Y. et al. (2023). *Retrieval-Augmented Generation for Large Language Models: A Survey*. arXiv:2312.10997.
- Anthropic (2024). *Introducing Contextual Retrieval*.
- [MTEB leaderboard](https://huggingface.co/spaces/mteb/leaderboard) for embedding models.

## Solutions

See [solutions/](solutions/).
