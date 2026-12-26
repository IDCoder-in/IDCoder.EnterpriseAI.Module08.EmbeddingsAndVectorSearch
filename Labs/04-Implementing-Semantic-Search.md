# Lab 04 – Implementing Semantic Search

## 1. Context

Keyword search finds exact words. **Semantic search** embeds the query and the documents, then returns the documents whose vectors are closest to the query.

This lab searches a small Northwind Retail catalog for `hot drink` and should rank `SKU-TEA` first.

## 2. Goal

Create a .NET 10 console application named `SemanticSearch`.

The application must print the top catalog match for `hot drink`. The first result must be `SKU-TEA`.

## 3. Prerequisites

- .NET 10 SDK
- An OpenAI API key, or Ollama with `nomic-embed-text`
- PowerShell or another terminal

```powershell
dotnet --version
docker start learnpath-ollama
docker exec learnpath-ollama ollama pull nomic-embed-text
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
```

### Step 2 – Replace Program.cs

```csharp
using System.ClientModel;
using Microsoft.Extensions.AI;
using OpenAI;
using OpenAI.Embeddings;

var catalog = new[]
{
    new { Sku = "SKU-TEA", Text = "masala tea hot drink beverage" },
    new { Sku = "SKU-MUG", Text = "ceramic mug cup kitchenware" }
};

IEmbeddingGenerator<string, Embedding<float>> generator = CreateGenerator();
Embedding<float> query = await generator.GenerateAsync("hot drink");

var ranked = new List<(string Sku, double Score)>();
foreach (var item in catalog)
{
    Embedding<float> embedding = await generator.GenerateAsync(item.Text);
    ranked.Add((item.Sku, Cosine(query.Vector.Span, embedding.Vector.Span)));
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
2. Confirm `SKU-TEA` ranks above `SKU-MUG` for `hot drink`.
3. Change the query to `kitchen cup` and confirm `SKU-MUG` can rank first.
4. Restore the original query.
