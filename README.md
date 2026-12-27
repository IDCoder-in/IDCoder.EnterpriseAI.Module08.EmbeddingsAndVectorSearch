# Module 08 – Embeddings and Vector Search

This module builds semantic search for the Northwind Retail catalog. You will generate embeddings, measure similarity, and store vectors in PostgreSQL, Redis Stack, and optionally Azure AI Search. Later labs add warehouse filters and hybrid search, then compare keyword search with semantic search.

Each lab uses a local catalog with `SKU-TEA`, `SKU-MUG`, and warehouse metadata. Labs print more than one query variation and include corner cases such as an empty query, an unknown warehouse, or a missing Azure setting.

## Learning objectives

- Explain vector embeddings and why similar text sits close together.
- Generate text embeddings from a .NET application.
- Compute cosine similarity and vector distance.
- Implement semantic search over enterprise content.
- Store and query vectors in PostgreSQL, Redis, and Azure AI Search.
- Filter results by metadata.
- Combine keyword and vector search.
- Compare keyword search with semantic search on the same corpus.
- Handle empty queries, unknown filters, and missing cloud settings.

## Prerequisites

- C# and ASP.NET Core experience.
- Embedding concepts from Module 05 or Module 06.
- Docker Desktop running.

## Required software and technology

- .NET 10 SDK
- Git
- Docker Desktop
- SQL Server container `learnpath-sql` for the catalog
- An embedding model provider: OpenAI or a local Ollama model. Groq is used for chat labs; embeddings use OpenAI or Ollama.
- PostgreSQL with vector support container `learnpath-pgvector`
- Redis Stack container `learnpath-redis-stack`
- An Azure subscription and Azure AI Search service for the Azure path in Lab 06. The same lab can run locally with pgvector when Azure is not configured.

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

Follow the labs in the order listed above. Learn embeddings and similarity before you store vectors in an external engine. Run each lab with the happy-path query, then repeat the corner cases in the verification section.
