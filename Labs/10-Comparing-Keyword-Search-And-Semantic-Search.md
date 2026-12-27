# Lab 10 – Comparing Keyword Search and Semantic Search

## 1. Context

The same catalog can answer two kinds of queries.

- Keyword search for `SKU-MUG` finds the mug by exact text.
- Semantic search for `hot drink` finds tea even though the query does not contain `tea`.

This lab runs both searches on the same Northwind Retail catalog, then shows the corner case where keyword search misses a paraphrase.

## 2. Goal

Create a .NET 10 console application named `SearchComparison`.

The application must print the keyword winner, the semantic winner, and the paraphrase miss.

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
mkdir C:\LearnPath\Module08\Lab10
cd C:\LearnPath\Module08\Lab10
dotnet new console -n SearchComparison -f net10.0
cd SearchComparison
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
    ["SKU-TEA"] = "masala tea beverage",
    ["SKU-MUG"] = "ceramic mug cup kitchenware"
};

Console.WriteLine($"Keyword SKU-MUG: {KeywordSearch(products, "SKU-MUG")}");
Console.WriteLine($"Keyword hot drink: {KeywordSearch(products, "hot drink")}");

IEmbeddingGenerator<string, Embedding<float>> generator = CreateGenerator();
Console.WriteLine($"Semantic hot drink: {await SemanticSearchAsync(generator, products, "hot drink")}");
Console.WriteLine($"Semantic kitchen cup: {await SemanticSearchAsync(generator, products, "kitchen cup")}");

static string KeywordSearch(Dictionary<string, string> products, string query)
{
    foreach ((string sku, string text) in products)
    {
        if (sku.Contains(query, StringComparison.OrdinalIgnoreCase) || text.Contains(query, StringComparison.OrdinalIgnoreCase))
        {
            return sku;
        }
    }

    return "no keyword match";
}

static async Task<string> SemanticSearchAsync(
    IEmbeddingGenerator<string, Embedding<float>> generator,
    Dictionary<string, string> products,
    string query)
{
    Embedding<float> queryEmbedding = await generator.GenerateAsync(query);
    string bestSku = "";
    double bestScore = double.NegativeInfinity;
    foreach ((string sku, string text) in products)
    {
        Embedding<float> embedding = await generator.GenerateAsync(text);
        double score = Cosine(queryEmbedding.Vector.Span, embedding.Vector.Span);
        if (score > bestScore)
        {
            bestScore = score;
            bestSku = sku;
        }
    }

    return bestSku;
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
Keyword SKU-MUG: SKU-MUG
Keyword hot drink: no keyword match
Semantic hot drink: SKU-TEA
Semantic kitchen cup: SKU-MUG
```

## 7. Verification

1. Confirm keyword search finds `SKU-MUG`.
2. Confirm keyword search misses the paraphrase `hot drink`.
3. Confirm semantic search finds `SKU-TEA` for `hot drink`.
4. Confirm semantic search finds `SKU-MUG` for `kitchen cup`.
