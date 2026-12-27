# Module 08 – Embeddings and Vector Search

This module teaches semantic search for enterprise documents and knowledge bases. You will generate embeddings, measure similarity, and store vectors in PostgreSQL, Azure AI Search, and Redis. Later labs add metadata filters and hybrid search, then compare keyword search with semantic search.

## Learning objectives

- Explain vector embeddings and why similar text sits close together.
- Generate text embeddings from a .NET application.
- Compute cosine similarity and vector distance.
- Implement semantic search over enterprise content.
- Store and query vectors in PostgreSQL, Azure AI Search, and Redis.
- Filter results by metadata.
- Combine keyword and vector search.
- Compare keyword search with semantic search on the same corpus.

## Prerequisites

- C# and ASP.NET Core experience.
- Embedding concepts from Module 05 or Module 06.

## Required software and technology

- .NET 10 SDK
- Git
- Docker Desktop
- An embedding model provider: OpenAI or a local Ollama model. Groq is used for chat labs; embeddings use OpenAI or Ollama.
- PostgreSQL with vector support container `learnpath-pgvector`
- Redis Stack container `learnpath-redis-stack`
- An Azure subscription and Azure AI Search service for the Azure lab

## Labs

1. [Understanding Vector Embeddings](Labs/01-Understanding-Vector-Embeddings.md)
2. [Generating Text Embeddings](Labs/02-Generating-Text-Embeddings.md)
3. [Understanding Cosine Similarity and Vector Distance](Labs/03-Understanding-Cosine-Similarity-And-Vector-Distance.md)
4. [Implementing Semantic Search](Labs/04-Implementing-Semantic-Search.md)
5. [Implementing Vector Storage Using PostgreSQL](Labs/05-Implementing-Vector-Storage-Using-PostgreSQL.md)
6. [Implementing Vector Search Using Azure AI Search](Labs/06-Implementing-Vector-Search-Using-Azure-AI-Search.md)
7. [Implementing Vector Search Using Redis](Labs/07-Implementing-Vector-Search-Using-Redis.md)
8. [Implementing Metadata-Based Filtering](Labs/08-Implementing-Metadata-Based-Filtering.md)
9. [Implementing Hybrid Search](Labs/09-Implementing-Hybrid-Search.md)
10. [Comparing Keyword Search and Semantic Search](Labs/10-Comparing-Keyword-Search-And-Semantic-Search.md)

## Recommended learning sequence

Follow the labs in the order listed above. Learn embeddings and similarity before you store vectors in an external engine.
