---
name: rag-implementation
description: Build Retrieval-Augmented Generation (RAG) systems for LLM applications with vector databases, chunking, hybrid retrieval, reranking, and evaluation. Use when implementing knowledge-grounded AI, document Q&A, or semantic search; verify installed SDK and embedding model versions before coding.
---

# RAG Implementation

Design and implement grounded Retrieval-Augmented Generation (RAG) pipelines with measurable retrieval quality, explicit citations, and low hallucination rates.

## When to Use This Skill

- Building Q&A or assistant workflows over proprietary or changing documents
- Implementing semantic or hybrid (lexical + vector) search
- Reducing hallucinations with grounded context and source citations
- Improving an existing pipeline's recall, precision, latency, or evaluation

For general LLM service architecture (streaming, observability, multi-provider routing), pair with `backend-ai-architect`.

## Inspect First

Before writing code, inspect the repository's language, installed SDKs (`package.json`, `pyproject.toml`, `requirements.txt`), vector store, and existing ingestion pipeline. Verify current embedding model IDs, vector DB client APIs, and framework versions rather than copying legacy imports.

## Architecture Decisions

### 1. Document Parsing & Chunking

- Preserve document structure (headings, sections, tables, metadata) before splitting.
- Default starting point: recursive or structure-aware splitting (~400–800 tokens, 10–15% overlap); tune against real queries rather than guessing.
- Use parent-child (small-to-big) chunking when you need precise retrieval on small spans but rich surrounding context for generation.

### 2. Embeddings & Vector Storage

- Choose embedding models based on domain, language coverage, max context length, latency, and cost (e.g., current OpenAI `text-embedding-3-*`, Cohere, or open-weight models such as `BAAI/bge-m3` / `nomic-embed-text`). Never switch embedding models on an existing index without re-embedding.
- Pick storage to fit operational constraints: pgvector/Postgres when transactional metadata filtering and simplicity matter; dedicated vector engines (Qdrant, Weaviate, Milvus, Pinecone) for high-scale filtered search; local stores (Chroma, FAISS) for prototyping or embedded workloads.

### 3. Retrieval & Reranking

- **Hybrid Search (BM25 + Dense):** Default choice for technical docs, part numbers, names, and exact terms where pure vector search misses keywords.
- **Metadata Filtering:** Filter by tenant, ACL permissions, recency, or document type _before_ or _during_ vector search. Enforce authorization filters at retrieval time.
- **Reranking:** Over-fetch candidates (`k=20–50`) and apply a cross-encoder or reranker API (e.g., Cohere Rerank, BGE reranker) or MMR for diversity to select the top 4–8 chunks.

### 4. Grounding & Generation

- Require explicit instructions to answer only from retrieved context and state when evidence is missing.
- Attach stable source identifiers (`doc_id`, `chunk_id`, `url`, `page`) so responses include verifiable citations.

### 5. Evaluation & Iteration

Measure retrieval and generation separately:

- **Retrieval:** Recall@k, MRR, NDCG on a curated query-document evaluation set.
- **Generation:** Faithfulness/groundedness (claims supported by retrieved context), answer relevance, and refusal accuracy on unanswerable queries.

## Implementation Reference

For modernized Python code examples (modular LangChain LCEL, hybrid BM25 + vector retrieval, parent-document retrieval, Pinecone v3+, Weaviate v4+, Chroma, cross-encoder reranking, and evaluation), see [references/patterns.md](references/patterns.md).

## Common Failure Modes

- **Missing exact terms or IDs:** Pure dense search used without BM25/hybrid retrieval.
- **Context truncation or mid-thought splits:** Overly naive fixed-character chunking or ignoring headings/tables.
- **Cross-tenant data leaks:** Missing ACL/tenant metadata filters in retrieval queries.
- **Stale index:** Missing document update/delete propagation (`doc_id` tombstoning or upserts).
