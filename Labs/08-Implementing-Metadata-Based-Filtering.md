# Lab 08 – Implementing Metadata-Based Filtering

## 1. Context

Nearest-neighbor search can return a product from the wrong warehouse. **Metadata filtering** keeps only rows that match a field such as `warehouse = WH-NORTH` before or during the vector search.

This lab stores warehouse metadata in pgvector, searches `WH-NORTH` and `WH-SOUTH`, and rejects an unknown warehouse.

## 2. Goal

Create a .NET 10 console application named `FilteredVectorSearch`.

The nearest `WH-NORTH` product for `hot drink` must be `SKU-TEA`. A `WH-SOUTH` search for `kitchen cup` must return `SKU-MUG`. An unknown warehouse must print `Warehouse WH-EAST: no rows`.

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

This lab is self-contained.

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module08\Lab08
cd C:\LearnPath\Module08\Lab08
dotnet new console -n FilteredVectorSearch -f net10.0
cd FilteredVectorSearch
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
var products = new[]
{
    new Product("SKU-TEA", "WH-NORTH", "masala tea hot drink beverage"),
    new Product("SKU-MUG", "WH-SOUTH", "ceramic mug cup kitchenware"),
    new Product("SKU-MUG-NORTH", "WH-NORTH", "travel mug insulated drinkware")
};

Embedding<float> first = await generator.GenerateAsync(products[0].Description);
NpgsqlDataSourceBuilder builder = new("Host=localhost;Port=5433;Username=learnpath;Password=LearnPath!2026;Database=learnpath");
builder.UseVector();
await using NpgsqlDataSource dataSource = builder.Build();
await using NpgsqlConnection connection = await dataSource.OpenConnectionAsync();
await ExecuteAsync(connection, "CREATE EXTENSION IF NOT EXISTS vector");
await connection.ReloadTypesAsync();
await ExecuteAsync(connection, $"DROP TABLE IF EXISTS products_08_filter; CREATE TABLE products_08_filter (sku text primary key, warehouse text not null, description text not null, embedding vector({first.Vector.Length}))");

foreach (Product product in products)
{
    Embedding<float> embedding = await generator.GenerateAsync(product.Description);
    await InsertAsync(connection, product, embedding.Vector.ToArray());
}

await SearchAsync(connection, generator, "WH-NORTH", "hot drink");
await SearchAsync(connection, generator, "WH-SOUTH", "kitchen cup");
await SearchAsync(connection, generator, "WH-EAST", "hot drink");

static async Task SearchAsync(NpgsqlConnection connection, IEmbeddingGenerator<string, Embedding<float>> generator, string warehouse, string query)
{
    Embedding<float> embedding = await generator.GenerateAsync(query);
    await using NpgsqlCommand search = new("""
        SELECT sku FROM products_08_filter
        WHERE warehouse = $1
        ORDER BY embedding <=> $2
        LIMIT 1
        """, connection);
    search.Parameters.AddWithValue(warehouse);
    search.Parameters.AddWithValue(new Vector(embedding.Vector.ToArray()));
    object? sku = await search.ExecuteScalarAsync();
    if (sku is null)
    {
        Console.WriteLine($"Warehouse {warehouse}: no rows");
        return;
    }

    Console.WriteLine($"Warehouse {warehouse} query '{query}': {sku}");
}

static async Task ExecuteAsync(NpgsqlConnection connection, string sql)
{
    await using NpgsqlCommand command = new(sql, connection);
    await command.ExecuteNonQueryAsync();
}

static async Task InsertAsync(NpgsqlConnection connection, Product product, float[] embedding)
{
    await using NpgsqlCommand insert = new("INSERT INTO products_08_filter (sku, warehouse, description, embedding) VALUES ($1, $2, $3, $4)", connection);
    insert.Parameters.AddWithValue(product.Sku);
    insert.Parameters.AddWithValue(product.Warehouse);
    insert.Parameters.AddWithValue(product.Description);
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

sealed record Product(string Sku, string Warehouse, string Description);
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
Warehouse WH-NORTH query 'hot drink': SKU-TEA
Warehouse WH-SOUTH query 'kitchen cup': SKU-MUG
Warehouse WH-EAST: no rows
```

## 7. Verification

1. Confirm `WH-NORTH` `hot drink` returns `SKU-TEA`.
2. Confirm `WH-SOUTH` does not return a north-warehouse SKU.
3. Confirm `WH-EAST` prints `no rows`.
4. Confirm the filter is applied in SQL, not after an unfiltered nearest-neighbor search.
