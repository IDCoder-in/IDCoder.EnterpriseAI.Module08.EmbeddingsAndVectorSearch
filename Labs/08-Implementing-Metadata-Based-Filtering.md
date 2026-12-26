# Lab 08 – Implementing Metadata-Based Filtering

## 1. Context

Nearest-neighbor search can return a product from the wrong warehouse. **Metadata filtering** keeps only rows that match a field such as `warehouse = WH-NORTH` before or during the vector search.

This lab stores warehouse metadata with each product and searches only `WH-NORTH`.

## 2. Goal

Create a .NET 10 console application named `FilteredVectorSearch`.

When the application runs, the nearest `WH-NORTH` product for `hot drink` must be `SKU-TEA`. A `WH-SOUTH` mug must not be returned.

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
mkdir C:\LearnPath\Module08\Lab08
cd C:\LearnPath\Module08\Lab08
dotnet new console -n FilteredVectorSearch -f net10.0
cd FilteredVectorSearch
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
    new { Sku = "SKU-TEA", Warehouse = "WH-NORTH", Text = "masala tea hot drink beverage" },
    new { Sku = "SKU-MUG", Warehouse = "WH-NORTH", Text = "ceramic mug cup kitchenware" },
    new { Sku = "SKU-MUG-SOUTH", Warehouse = "WH-SOUTH", Text = "ceramic mug cup kitchenware" }
};

IEmbeddingGenerator<string, Embedding<float>> generator = CreateGenerator();
Embedding<float> query = await generator.GenerateAsync("hot drink");

var ranked = new List<(string Sku, string Warehouse, double Score)>();
foreach (var item in catalog.Where(item => item.Warehouse == "WH-NORTH"))
{
    Embedding<float> embedding = await generator.GenerateAsync(item.Text);
    ranked.Add((item.Sku, item.Warehouse, Cosine(query.Vector.Span, embedding.Vector.Span)));
}

var best = ranked.OrderByDescending(item => item.Score).First();
Console.WriteLine($"Nearest: {best.Sku}");
Console.WriteLine($"Warehouse: {best.Warehouse}");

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

```text
Nearest: SKU-TEA
Warehouse: WH-NORTH
```

## 7. Verification

1. Confirm the nearest SKU is `SKU-TEA`.
2. Confirm the warehouse is `WH-NORTH`.
3. Confirm `SKU-MUG-SOUTH` is excluded by the filter.
4. Change the filter to `WH-SOUTH` and confirm the result warehouse changes.
