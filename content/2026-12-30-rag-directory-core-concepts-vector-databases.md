Title: RAG Directory - Core Concepts and Vector Databases
Date: 2026-12-29
Category: GenAI
Tags: GenAI, RAG, LLM, vector-database, embeddings, directory
Slug: rag-directory-core-concepts-vector-databases

Retrieval-Augmented Generation (RAG) helps LLMs answer questions using your own data. Here's a quick directory of key concepts and vector databases worth knowing about. Two lines each, just enough to know what they do and why they matter.

## RAG Core Concepts

**RAG** — A technique that retrieves relevant documents and passes them to an LLM along with the question. It helps ground answers in real sources and reduces hallucinations without retraining the model.

**Chunking** — The process of splitting large documents into smaller passages before indexing them. Good chunk size and overlap keep the context intact and improve retrieval quality.

**Embeddings** — Numerical vectors that capture the meaning of text, images, or other data. Items with similar meanings sit close together, which makes semantic search possible.

**Semantic Search** — A search method that matches by meaning instead of exact words. A query for "car repair" can also find documents about "vehicle maintenance."

**Hybrid Search** — Combines keyword search, such as BM25, with vector search. It catches exact terms like product codes while still understanding intent.

**Reranking** — A second pass that reorders retrieved results by relevance, often using a cross-encoder model. It puts the most useful passages in front of the LLM.

**Agentic RAG** — A RAG setup where an AI agent decides what to search, when to search again, and which tools to use. It suits complex questions that need several steps.

## Vector Databases

**FAISS** — An open-source library from Meta for fast similarity search over dense vectors. It is a library rather than a full database, and is popular for prototypes and research.

**Chroma** — An open-source database designed for building LLM applications. Its simple API makes it a common choice for beginners and local development.

**Pinecone** — A fully managed vector database offered as a cloud service. It handles scaling and infrastructure so teams can focus on their application.

**Qdrant** — An open-source vector search engine written in Rust. It is known for strong performance and flexible metadata filtering.

**Weaviate** — An open-source vector database with built-in support for hybrid search. It integrates with many embedding and LLM providers.

**Milvus** — An open-source vector database built for very large collections. Its distributed design supports billions of vectors.

**pgvector** — An extension that adds vector search to PostgreSQL. It lets teams keep embeddings alongside their existing relational data.