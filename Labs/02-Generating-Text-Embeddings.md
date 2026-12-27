# Lab 02 – Generating Text Embeddings

## 1. Context

Hand-written vectors are useful for learning. A real catalog search generates embeddings from a model. OpenAI can embed text with `text-embedding-3-small`. Groq currently has no embedding model in this LearnPath, so a Groq-only setup uses Ollama `nomic-embed-text`.

This lab loads `SKU-TEA` and `SKU-MUG` from SQL Server, embeds both descriptions, and also tries an empty description as a corner case.

## 2. Goal

Create a .NET 10 console application named `TextEmbeddings`.

The application must print a provider name, two vector lengths greater than 0, and `Empty text: rejected`.

## 3. Prerequisites

- .NET 10 SDK
- Docker Desktop
- An OpenAI API key, or Ollama with `nomic-embed-text`
- PowerShell or another terminal

```powershell
dotnet --version
docker start learnpath-sql
docker start learnpath-ollama
docker exec learnpath-ollama ollama pull nomic-embed-text
```

This lab is self-contained.

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module08\Lab02
cd C:\LearnPath\Module08\Lab02
dotnet new console -n TextEmbeddings -f net10.0
cd TextEmbeddings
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

string? openAiKey = Environment.GetEnvironmentVariable("OPENAI_API_KEY");
Console.WriteLine(string.IsNullOrWhiteSpace(openAiKey) ? "Provider: Ollama" : "Provider: OpenAI");

IEmbeddingGenerator<string, Embedding<float>> generator = CreateGenerator();
foreach ((string sku, string description) in products)
{
    Embedding<float> embedding = await generator.GenerateAsync(description);
    Console.WriteLine($"{sku} vector length {embedding.Vector.Length}");
}

try
{
    await EmbedOrRejectAsync(generator, "   ");
}
catch (InvalidOperationException ex)
{
    Console.WriteLine($"Empty text: {ex.Message}");
}

static async Task EmbedOrRejectAsync(IEmbeddingGenerator<string, Embedding<float>> generator, string text)
{
    if (string.IsNullOrWhiteSpace(text))
    {
        throw new InvalidOperationException("rejected");
    }

    await generator.GenerateAsync(text);
}

static async Task SeedCatalogAsync()
{
    const string master = "Server=localhost,1433;Database=master;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True";
    await using (SqlConnection connection = new(master))
    {
        await connection.OpenAsync();
        await using SqlCommand createDb = new("IF DB_ID('NorthwindCatalog02') IS NULL CREATE DATABASE [NorthwindCatalog02];", connection);
        await createDb.ExecuteNonQueryAsync();
    }

    await using SqlConnection db = new("Server=localhost,1433;Database=NorthwindCatalog02;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True");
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
    await using SqlConnection db = new("Server=localhost,1433;Database=NorthwindCatalog02;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True");
    await db.OpenAsync();
    await using SqlCommand command = new("SELECT Sku, Description FROM dbo.Products ORDER BY Sku", db);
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

The vector length depends on the model. Ollama `nomic-embed-text` prints `768`.

```text
Provider: Ollama
SKU-MUG vector length 768
SKU-TEA vector length 768
Empty text: rejected
```

SKU order follows the SQL `ORDER BY Sku` result.

## 7. Verification

1. Confirm the provider is `OpenAI` or `Ollama`.
2. Confirm both vector lengths are greater than 0.
3. Confirm the empty description is rejected.
4. Confirm Groq is not used for embeddings.
