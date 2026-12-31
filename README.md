# Module 08 – Embeddings and Vector Search

This module is about **searching by meaning**. A customer writes "I want my money back", and the system finds the page about returns, although no word is the same.

The idea behind it: a model turns each text into a list of numbers (an **embedding**), and similar meaning becomes similar numbers. Everything else in this module is about storing, comparing and combining these numbers.

## How each lab works

Each lab is an **independent lesson about one topic**. It is not a part of a larger project, and you do not need code from any other lab. You can start with the lab that interests you.

Every lab follows the same path:

1. **Context** explains the idea in simple words, with an everyday comparison.
2. Each step starts with a **Concept** box. You read *what* and *why* before you write code.
3. You add **one small file per idea** and run only this part, for example `dotnet run -- 2`.
4. You compare: **without and with** the concept, or several inputs with the same code.
5. **Read the output** explains what you see, including mistakes that models make.
6. **Verification** has checks, small experiments (**Try it**) and the key takeaways.

> **Your output will look different.** Models do not always write the same words. The printed outputs come from real runs with the local model named below. Compare the *pattern*, not each word. Labs or parts that do not call a model are marked, and there your output should match.

## Learning objectives

- Explain embeddings and similarity in simple words.
- Choose the right text for an embedding.
- Build a semantic search, first in memory and then with a database.
- Combine meaning with filters and with keyword search.
- Measure which search fits your questions.

## Prerequisites

- C# with `async`/`await` and records.
- For Lab 05: basic SQL.
- No mathematics beyond school level.

## Setup

You need the **.NET 10 SDK** and an embedding model. The labs choose a provider in this order:

| Provider | Setting | Embedding model |
|---|---|---|
| OpenAI (hosted) | `OPENAI_API_KEY` | `text-embedding-3-small` |
| Ollama (local, free) | nothing | `nomic-embed-text` |

For the local way, install Docker Desktop and run this once:

```powershell
docker run -d --name learnpath-ollama -p 11434:11434 ollama/ollama
docker exec learnpath-ollama ollama pull nomic-embed-text   # embeddings
```

Later, `docker start learnpath-ollama` is enough.

> **Scores are not universal.** Each embedding model has its own scale. A limit such as 0.5 fits `nomic-embed-text`, and you must find it again for another model. Never mix vectors of two models.

Never write a real API key in a source file. Use environment variables or user secrets.

Most labs keep their data in memory. Only three labs need something more, because it is their topic:

| Lab | Needs |
|---|---|
| 05 | PostgreSQL with pgvector (container `learnpath-pgvector`, port 5433) |
| 06 | Nothing for Steps 1 to 4. An Azure AI Search service only for Step 5 |
| 07 | Redis Stack (container `learnpath-redis-stack`, port 6380) |

The labs contain the commands to start the containers.

## Labs

| Lab | The question it answers | What you compare |
|---|---|---|
| 1. [Understanding Vector Embeddings](Labs/01-Understanding-Vector-Embeddings.md) | What is an embedding? | Ids and meaning; few and many dimensions |
| 2. [Generating Text Embeddings](Labs/02-Generating-Text-Embeddings.md) | How do I create one, and from which text? | Good and bad input; one topic and many |
| 3. [Understanding Cosine Similarity and Vector Distance](Labs/03-Understanding-Cosine-Similarity-And-Vector-Distance.md) | How do I compare two vectors? | Cosine, distance, dot product |
| 4. [Implementing Semantic Search](Labs/04-Implementing-Semantic-Search.md) | How do I search by meaning? | Words and meaning; with and without a minimum score |
| 5. [Implementing Vector Storage Using PostgreSQL](Labs/05-Implementing-Vector-Storage-Using-PostgreSQL.md) | How do I store vectors in PostgreSQL? | Memory and database; with and without an index |
| 6. [Implementing Vector Search Using Azure AI Search](Labs/06-Implementing-Vector-Search-Using-Azure-AI-Search.md) | How do I describe a search index in Azure? | Word, vector and hybrid requests |
| 7. [Implementing Vector Search Using Redis](Labs/07-Implementing-Vector-Search-Using-Redis.md) | When do I use Redis for vectors? | With and without a filter; strict and generous cache |
| 8. [Implementing Metadata-Based Filtering](Labs/08-Implementing-Metadata-Based-Filtering.md) | How do I add hard conditions? | Without and with a filter; before and after |
| 9. [Implementing Hybrid Search](Labs/09-Implementing-Hybrid-Search.md) | How do I combine words and meaning? | Weights and ranks (RRF) |
| 10. [Comparing Keyword Search and Semantic Search](Labs/10-Comparing-Keyword-Search-And-Semantic-Search.md) | Which search is better for me? | Keyword and semantic for each type of question |

## Recommended learning sequence

Start with Labs 01 to 04 in this order. Then choose **one** of the stores (05, 06 or 07). Labs 08 to 10 are the preparation for RAG in Module 09.
