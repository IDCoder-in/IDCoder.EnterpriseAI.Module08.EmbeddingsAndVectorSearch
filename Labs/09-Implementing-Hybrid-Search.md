# Lab 09 – Implementing Hybrid Search

## 1. Context

Keyword search is strong when the user types an exact SKU. Semantic search is strong when the user types a description. **Hybrid search** combines both scores.

This lab gives a keyword hit a bonus and then ranks the catalog for the query `SKU-TEA hot drink`.

## 2. Goal

Create a .NET 10 console application named `HybridSearch`.

The application must print a ranked list. `SKU-TEA` must be first for `SKU-TEA hot drink`.

## 3. Prerequisites

- .NET 10 SDK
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

string queryText = "SKU-TEA hot drink";
var catalog = new[]
{
    new { Sku = "SKU-TEA", Text = "masala tea hot drink beverage" },
    new { Sku = "SKU-MUG", Text = "ceramic mug cup kitchenware" }
};

IEmbeddingGenerator<string, Embedding<float>> generator = CreateGenerator();
Embedding<float> query = await generator.GenerateAsync(queryText);

var ranked = new List<(string Sku, double Score)>();
foreach (var item in catalog)
{
    Embedding<float> embedding = await generator.GenerateAsync(item.Text);
    double semantic = Cosine(query.Vector.Span, embedding.Vector.Span);
    double keyword = item.Sku.Contains(queryText, StringComparison.OrdinalIgnoreCase) ||
                     queryText.Contains(item.Sku, StringComparison.OrdinalIgnoreCase) ||
                     item.Text.Contains("tea", StringComparison.OrdinalIgnoreCase) && queryText.Contains("tea", StringComparison.OrdinalIgnoreCase)
        ? 0.25
        : 0;
    ranked.Add((item.Sku, semantic + keyword));
}

foreach (var item in ranked.OrderByDescending(item => item.Score))
{
    Console.WriteLine($"{item.Sku} {item.Score:0.000}");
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

The scores vary. The first printed SKU must be `SKU-TEA`.

## 7. Verification

1. Confirm two ranked lines are printed.
2. Confirm `SKU-TEA` is first.
3. Confirm the score includes a keyword bonus when the query contains the SKU.
4. Change the query to `SKU-MUG` and confirm `SKU-MUG` can rank first.
