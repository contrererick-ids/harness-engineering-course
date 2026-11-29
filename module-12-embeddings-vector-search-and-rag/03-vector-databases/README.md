# Vector Databases

## Learning Objectives

- Compare vector database options.
- Store embeddings with metadata and run filtered queries.
- Design collections, IDs, and update strategies.

## Theory

### Options

| Type | Examples | Good for |
|---|---|---|
| Embedded/local libraries | **Chroma**, **LanceDB**, FAISS, sqlite-vec | Prototypes, desktop apps, this course |
| Dedicated vector DBs | **Qdrant**, Weaviate, Milvus, Pinecone (managed) | Production scale, filtering, multi-tenancy |
| Extensions to existing DBs | **pgvector** (PostgreSQL), Elasticsearch/OpenSearch, Redis, MongoDB Atlas | When you already run that database; joins with relational data |

Many offer free tiers or can be self-hosted with Docker.

### Core Concepts

- **Collection/index:** a set of vectors with the same dimension and metric.
- **Record:** `id`, `vector`, `payload/metadata` (source, page, module, date, permissions), and often the original text.
- **Metadata filtering:** `where module == "module-04" and year >= 2023`. Pre-filtering vs. post-filtering affects recall.
- **Upserts and deletes:** stable IDs (e.g., a hash of source + chunk index) make re-indexing idempotent.
- **Multi-tenancy and access control:** filter by user/organization so users only retrieve what they are allowed to see.

### Example: Chroma

```python
import chromadb
from chromadb.utils import embedding_functions
ef = embedding_functions.SentenceTransformerEmbeddingFunction(model_name="intfloat/multilingual-e5-small")
client = chromadb.PersistentClient(path="./chroma")
col = client.get_or_create_collection("course", embedding_function=ef, metadata={"hnsw:space": "cosine"})
col.upsert(ids=["m04-s04-c0"], documents=["passage: Attention = softmax(QK^T/sqrt(d))V ..."],
           metadatas=[{"module": "04", "subtopic": "attention"}])
res = col.query(query_texts=["query: why divide by sqrt(d_k)?"], n_results=3, where={"module": "04"})
```

### Example: pgvector

```sql
CREATE EXTENSION vector;
CREATE TABLE chunks (id text PRIMARY KEY, module text, content text, embedding vector(384));
CREATE INDEX ON chunks USING hnsw (embedding vector_cosine_ops);
SELECT id, content FROM chunks WHERE module = '04'
ORDER BY embedding <=> $1 LIMIT 5;      -- <=> is cosine distance
```

## Practice

### 🧪 Lab 1: Two Databases

Index the course READMEs (chunked by heading) in Chroma and in Qdrant (Docker: `docker run -p 6333:6333 qdrant/qdrant`) or pgvector. Implement the same `search(query, k, filters)` function for both. Compare the setup effort, query latency, and filtering features.

### 🧪 Lab 2: Incremental Updates

Implement re-indexing that only updates changed files (content hashes), deletes chunks of removed files, and is idempotent.

## Key Takeaways

- Start embedded (Chroma/LanceDB), and move to Qdrant/pgvector for production.
- Metadata and stable IDs are as important as the vectors.
- Enforce access control through filters.

## References

- Docs: Chroma, Qdrant, LanceDB, Weaviate, pgvector.
- Pan, J. J. et al. (2023). *Survey of Vector Database Management Systems*. arXiv:2310.14021.
