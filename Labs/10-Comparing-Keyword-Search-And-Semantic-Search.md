# Lab 10 – Comparing Keyword Search and Semantic Search

## 1. Context

The same catalog can answer two kinds of queries.

- Keyword search for `SKU-MUG` finds the mug by exact text.
- Semantic search for `hot drink` finds tea even though the query does not contain `tea`.

This lab runs both searches on the same Northwind Retail catalog and prints both winners.

## 2. Goal

Create a .NET 10 console application named `SearchComparison`.

The application must print:

```text
Keyword SKU-MUG: SKU-MUG
Semantic hot drink: SKU-TEA
```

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

var catalog = new[]
{
    new { Sku = "SKU-TEA", Text = "masala tea hot drink beverage" },
    new { Sku = "SKU-MUG", Text = "ceramic mug cup kitchenware" }
};

string keywordHit = catalog.First(item => item.Sku.Contains("SKU-MUG", StringComparison.OrdinalIgnoreCase) ||
                                          item.Text.Contains("SKU-MUG", StringComparison.OrdinalIgnoreCase)).Sku;
Console.WriteLine($"Keyword SKU-MUG: {keywordHit}");

IEmbeddingGenerator<string, Embedding<float>> generator = CreateGenerator();
Embedding<float> query = await generator.GenerateAsync("hot drink");
string semanticHit = "";
double best = double.NegativeInfinity;
foreach (var item in catalog)
{
    Embedding<float> embedding = await generator.GenerateAsync(item.Text);
    double score = Cosine(query.Vector.Span, embedding.Vector.Span);
    if (score > best)
    {
        best = score;
        semanticHit = item.Sku;
    }
}

Console.WriteLine($"Semantic hot drink: {semanticHit}");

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
Keyword SKU-MUG: SKU-MUG
Semantic hot drink: SKU-TEA
```

## 7. Verification

1. Confirm keyword search returns `SKU-MUG`.
2. Confirm semantic search returns `SKU-TEA`.
3. Confirm the semantic query `hot drink` does not contain the word `tea`.
4. Change the keyword query to `SKU-TEA` and confirm the keyword winner changes.
