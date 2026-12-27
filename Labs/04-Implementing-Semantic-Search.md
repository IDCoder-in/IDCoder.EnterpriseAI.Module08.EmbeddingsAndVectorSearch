# Lab 04 – Implementing Semantic Search

## 1. Context

Keyword search finds exact words. **Semantic search** embeds the query and the documents, then returns the documents whose vectors are closest to the query.

This lab loads the Northwind catalog from SQL Server and searches with three variations: `hot drink`, `kitchen cup`, and an empty query.

## 2. Goal

Create a .NET 10 console application named `SemanticSearch`.

The application must print `SKU-TEA` for `hot drink`, `SKU-MUG` for `kitchen cup`, and reject an empty query.

## 3. Prerequisites

- .NET 10 SDK
- Docker Desktop
- An OpenAI API key, or Ollama with `nomic-embed-text`
- PowerShell or another terminal

```powershell
dotnet --version
docker start learnpath-sql
docker start learnpath-ollama
```

This lab is self-contained.

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module08\Lab04
cd C:\LearnPath\Module08\Lab04
dotnet new console -n SemanticSearch -f net10.0
cd SemanticSearch
dotnet add package Microsoft.Extensions.AI --version 11.1.0
dotnet add package Microsoft.Extensions.AI.OpenAI --version 11.1.0
dotnet add package Microsoft.Data.SqlClient --version 6.1.8
```

### Step 2 – Replace Program.cs

```csharp
using System.ClientModel;
using Microsoft.Data.SqlClient;
using Microsoft.Extensions.AI;
using OpenAI;
using OpenAI.Embeddings;

await SeedCatalogAsync();
List<(string Sku, string Description)> products = await ReadCatalogAsync();
IEmbeddingGenerator<string, Embedding<float>> generator = CreateGenerator();

await SearchAsync(generator, products, "hot drink");
await SearchAsync(generator, products, "kitchen cup");
await SearchAsync(generator, products, "   ");

static async Task SearchAsync(
    IEmbeddingGenerator<string, Embedding<float>> generator,
    List<(string Sku, string Description)> products,
    string query)
{
    if (string.IsNullOrWhiteSpace(query))
    {
        Console.WriteLine("Query '': rejected");
        return;
    }

    Embedding<float> queryEmbedding = await generator.GenerateAsync(query);
    string bestSku = products[0].Sku;
    double bestScore = double.NegativeInfinity;
    foreach ((string sku, string description) in products)
    {
        Embedding<float> embedding = await generator.GenerateAsync(description);
        double score = Cosine(queryEmbedding.Vector.Span, embedding.Vector.Span);
        if (score > bestScore)
        {
            bestScore = score;
            bestSku = sku;
        }
    }

    Console.WriteLine($"Query '{query}': {bestSku}");
}

static double Cosine(ReadOnlySpan<float> left, ReadOnlySpan<float> right)
{
    double dot = 0;
    double leftNorm = 0;
    double rightNorm = 0;
    for (int i = 0; i < left.Length; i++)
    {
        dot += left[i] * right[i];
        leftNorm += left[i] * left[i];
        rightNorm += right[i] * right[i];
    }

    return dot / (Math.Sqrt(leftNorm) * Math.Sqrt(rightNorm));
}

static async Task SeedCatalogAsync()
{
    const string master = "Server=localhost,1433;Database=master;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True";
    await using (SqlConnection connection = new(master))
    {
        await connection.OpenAsync();
        await using SqlCommand createDb = new("IF DB_ID('NorthwindCatalog04') IS NULL CREATE DATABASE [NorthwindCatalog04];", connection);
        await createDb.ExecuteNonQueryAsync();
    }

    await using SqlConnection db = new("Server=localhost,1433;Database=NorthwindCatalog04;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True");
    await db.OpenAsync();
    await using SqlCommand seed = new("""
        IF OBJECT_ID('dbo.Products') IS NULL
        CREATE TABLE dbo.Products (Sku nvarchar(20) PRIMARY KEY, Description nvarchar(200) NOT NULL);
        MERGE dbo.Products AS target
        USING (VALUES
            ('SKU-TEA', 'masala tea hot drink beverage'),
            ('SKU-MUG', 'ceramic mug cup kitchenware')) AS source(Sku, Description)
        ON target.Sku = source.Sku
        WHEN MATCHED THEN UPDATE SET Description = source.Description
        WHEN NOT MATCHED THEN INSERT VALUES (source.Sku, source.Description);
        """, db);
    await seed.ExecuteNonQueryAsync();
}

static async Task<List<(string Sku, string Description)>> ReadCatalogAsync()
{
    List<(string Sku, string Description)> products = [];
    await using SqlConnection db = new("Server=localhost,1433;Database=NorthwindCatalog04;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True");
    await db.OpenAsync();
    await using SqlCommand command = new("SELECT Sku, Description FROM dbo.Products", db);
    await using SqlDataReader reader = await command.ExecuteReaderAsync();
    while (await reader.ReadAsync())
    {
        products.Add((reader.GetString(0), reader.GetString(1)));
    }

    return products;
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
4. Confirm the catalog is read from SQL Server.
