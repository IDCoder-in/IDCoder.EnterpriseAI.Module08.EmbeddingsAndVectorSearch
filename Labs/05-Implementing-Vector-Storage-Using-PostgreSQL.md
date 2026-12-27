# Lab 05 – Implementing Vector Storage Using PostgreSQL

## 1. Context

In-memory search is enough for two products. A catalog needs durable storage. PostgreSQL with the `vector` extension can store embeddings and order rows by cosine distance.

This lab stores `SKU-TEA` and `SKU-MUG` in pgvector, searches `hot drink` and `kitchen cup`, and rejects an empty query.

## 2. Goal

Create a .NET 10 console application named `PgVectorStore`.

When PostgreSQL with pgvector is running, the application must print `SKU-TEA` for `hot drink`, `SKU-MUG` for `kitchen cup`, and reject an empty query.

## 3. Prerequisites

- .NET 10 SDK
- Docker Desktop
- An OpenAI API key, or Ollama with `nomic-embed-text`
- PowerShell or another terminal

```powershell
dotnet --version
docker start learnpath-pgvector
docker start learnpath-ollama
```

If the pgvector container does not exist yet:

```powershell
docker run -d --name learnpath-pgvector -e POSTGRES_USER=learnpath -e POSTGRES_PASSWORD=LearnPath!2026 -e POSTGRES_DB=learnpath -p 5433:5432 pgvector/pgvector:pg16
```

This lab is self-contained.

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module08\Lab05
cd C:\LearnPath\Module08\Lab05
dotnet new console -n PgVectorStore -f net10.0
cd PgVectorStore
dotnet add package Microsoft.Extensions.AI --version 11.1.0
dotnet add package Microsoft.Extensions.AI.OpenAI --version 11.1.0
dotnet add package Npgsql --version 10.0.4
dotnet add package Pgvector --version 0.3.2
```

### Step 2 – Replace Program.cs

```csharp
using System.ClientModel;
using Microsoft.Extensions.AI;
using Npgsql;
using OpenAI;
using OpenAI.Embeddings;
using Pgvector;

IEmbeddingGenerator<string, Embedding<float>> generator = CreateGenerator();
Embedding<float> tea = await generator.GenerateAsync("masala tea hot drink beverage");
Embedding<float> mug = await generator.GenerateAsync("ceramic mug cup kitchenware");
int dimensions = tea.Vector.Length;

NpgsqlDataSourceBuilder builder = new("Host=localhost;Port=5433;Username=learnpath;Password=LearnPath!2026;Database=learnpath");
builder.UseVector();
await using NpgsqlDataSource dataSource = builder.Build();
await using NpgsqlConnection connection = await dataSource.OpenConnectionAsync();

await ExecuteAsync(connection, "CREATE EXTENSION IF NOT EXISTS vector");
await connection.ReloadTypesAsync();
await ExecuteAsync(connection, $"DROP TABLE IF EXISTS products_08; CREATE TABLE products_08 (sku text primary key, description text not null, embedding vector({dimensions}))");

await InsertAsync(connection, "SKU-TEA", "masala tea hot drink beverage", tea.Vector.ToArray());
await InsertAsync(connection, "SKU-MUG", "ceramic mug cup kitchenware", mug.Vector.ToArray());

await SearchAsync(connection, generator, "hot drink");
await SearchAsync(connection, generator, "kitchen cup");
await SearchAsync(connection, generator, "");

static async Task SearchAsync(NpgsqlConnection connection, IEmbeddingGenerator<string, Embedding<float>> generator, string query)
{
    if (string.IsNullOrWhiteSpace(query))
    {
        Console.WriteLine("Query '': rejected");
        return;
    }

    Embedding<float> embedding = await generator.GenerateAsync(query);
    await using NpgsqlCommand search = new("SELECT sku FROM products_08 ORDER BY embedding <=> $1 LIMIT 1", connection);
    search.Parameters.AddWithValue(new Vector(embedding.Vector.ToArray()));
    string? sku = (string?)await search.ExecuteScalarAsync();
    Console.WriteLine($"Query '{query}': {sku}");
}

static async Task ExecuteAsync(NpgsqlConnection connection, string sql)
{
    await using NpgsqlCommand command = new(sql, connection);
    await command.ExecuteNonQueryAsync();
}

static async Task InsertAsync(NpgsqlConnection connection, string sku, string description, float[] embedding)
{
    await using NpgsqlCommand insert = new("INSERT INTO products_08 (sku, description, embedding) VALUES ($1, $2, $3)", connection);
    insert.Parameters.AddWithValue(sku);
    insert.Parameters.AddWithValue(description);
    insert.Parameters.AddWithValue(new Vector(embedding));
    await insert.ExecuteNonQueryAsync();
}

static IEmbeddingGenerator<string, Embedding<float>> CreateGenerator()
{
    string? openAiKey = Environment.GetEnvironmentVariable("OPENAI_API_KEY");
    if (!string.IsNullOrWhiteSpace(openAiKey))
    {
        return new EmbeddingClient("text-embedding-3-small", openAiKey).AsIEmbeddingGenerator();
    }

    return new EmbeddingClient(
        model: "nomic-embed-text",
        credential: new ApiKeyCredential("ollama"),
        options: new OpenAIClientOptions { Endpoint = new Uri("http://localhost:11434/v1") })
        .AsIEmbeddingGenerator();
}
```

### Step 3 – Build

```powershell
dotnet build
```

## 5. Execution

```powershell
dotnet run
```

## 6. Expected Output

```text
Query 'hot drink': SKU-TEA
Query 'kitchen cup': SKU-MUG
Query '': rejected
```

## 7. Verification

1. Confirm `hot drink` returns `SKU-TEA`.
2. Confirm `kitchen cup` returns `SKU-MUG`.
3. Confirm the empty query is rejected.
4. Confirm table `products_08` exists in the pgvector database.
