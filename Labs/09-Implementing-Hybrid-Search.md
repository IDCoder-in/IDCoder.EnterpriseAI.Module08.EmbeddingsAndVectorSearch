# Lab 09 – Implementing Hybrid Search

## 1. Context

Keyword search is strong when the user types an exact SKU. Semantic search is strong when the user types a description. **Hybrid search** combines both scores.

This lab ranks the catalog for `SKU-TEA hot drink`, `SKU-MUG`, and an empty query.

## 2. Goal

Create a .NET 10 console application named `HybridSearch`.

`SKU-TEA` must be first for `SKU-TEA hot drink`. `SKU-MUG` must be first for `SKU-MUG`. An empty query must be rejected.

## 3. Prerequisites

- .NET 10 SDK
- Docker Desktop
- An OpenAI API key, or Ollama with `nomic-embed-text`
- PowerShell or another terminal

```powershell
dotnet --version
docker start learnpath-ollama
```

This lab is self-contained.

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module08\Lab09
cd C:\LearnPath\Module08\Lab09
dotnet new console -n HybridSearch -f net10.0
cd HybridSearch
dotnet add package Microsoft.Extensions.AI --version 11.1.0
dotnet add package Microsoft.Extensions.AI.OpenAI --version 11.1.0
```

### Step 2 – Replace Program.cs

```csharp
using System.ClientModel;
using Microsoft.Extensions.AI;
using OpenAI;
using OpenAI.Embeddings;

var products = new Dictionary<string, string>
{
    ["SKU-TEA"] = "SKU-TEA masala tea hot drink beverage",
    ["SKU-MUG"] = "SKU-MUG ceramic mug cup kitchenware"
};

IEmbeddingGenerator<string, Embedding<float>> generator = CreateGenerator();
await RankAsync(generator, products, "SKU-TEA hot drink");
await RankAsync(generator, products, "SKU-MUG");
await RankAsync(generator, products, "");

static async Task RankAsync(
    IEmbeddingGenerator<string, Embedding<float>> generator,
    Dictionary<string, string> products,
    string query)
{
    if (string.IsNullOrWhiteSpace(query))
    {
        Console.WriteLine("Query '': rejected");
        return;
    }

    Embedding<float> queryEmbedding = await generator.GenerateAsync(query);
    var ranked = new List<(string Sku, double Score)>();
    foreach ((string sku, string text) in products)
    {
        Embedding<float> embedding = await generator.GenerateAsync(text);
        double vectorScore = Cosine(queryEmbedding.Vector.Span, embedding.Vector.Span);
        double keywordScore = text.Contains(query, StringComparison.OrdinalIgnoreCase) || query.Contains(sku, StringComparison.OrdinalIgnoreCase) ? 1 : 0;
        double hybrid = (0.5 * vectorScore) + (0.5 * keywordScore);
        ranked.Add((sku, hybrid));
    }

    string winner = ranked.OrderByDescending(item => item.Score).First().Sku;
    Console.WriteLine($"Query '{query}': {winner}");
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
Query 'SKU-TEA hot drink': SKU-TEA
Query 'SKU-MUG': SKU-MUG
Query '': rejected
```

## 7. Verification

1. Confirm the mixed query ranks `SKU-TEA` first.
2. Confirm the exact SKU query ranks `SKU-MUG` first.
3. Confirm the empty query is rejected.
4. Confirm both keyword and vector scores are used.
