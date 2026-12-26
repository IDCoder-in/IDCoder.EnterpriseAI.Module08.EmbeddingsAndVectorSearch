# Lab 02 – Generating Text Embeddings

## 1. Context

Hand-written vectors are useful for learning. A real search system generates embeddings from a model. OpenAI can embed text with `text-embedding-3-small`. Groq currently has no embedding model in this LearnPath, so a Groq-only setup uses Ollama `nomic-embed-text`.

This lab embeds `SKU-TEA` and `SKU-MUG` descriptions and prints the vector length.

## 2. Goal

Create a .NET 10 console application named `TextEmbeddings`.

The application must print a provider name and a vector length greater than 0.

## 3. Prerequisites

- .NET 10 SDK
- An OpenAI API key, or Ollama with `nomic-embed-text`
- PowerShell or another terminal

```powershell
dotnet --version
$env:OPENAI_API_KEY = "<your-openai-key>"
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
```

### Step 2 – Replace Program.cs

```csharp
using System.ClientModel;
using Microsoft.Extensions.AI;
using OpenAI;
using OpenAI.Embeddings;

(string provider, IEmbeddingGenerator<string, Embedding<float>> generator) = CreateGenerator();
Embedding<float> tea = await generator.GenerateAsync("SKU-TEA masala tea 12.50");
Embedding<float> mug = await generator.GenerateAsync("SKU-MUG ceramic mug 7.08");

Console.WriteLine($"Provider: {provider}");
Console.WriteLine($"SKU-TEA length {tea.Vector.Length}");
Console.WriteLine($"SKU-MUG length {mug.Vector.Length}");

static (string Provider, IEmbeddingGenerator<string, Embedding<float>> Generator) CreateGenerator()
{
    string? openAiKey = Environment.GetEnvironmentVariable("OPENAI_API_KEY");
    if (!string.IsNullOrWhiteSpace(openAiKey))
    {
        return ("OpenAI", new EmbeddingClient("text-embedding-3-small", openAiKey).AsIEmbeddingGenerator());
    }

    EmbeddingClient ollama = new(
        model: "nomic-embed-text",
        credential: new ApiKeyCredential("ollama"),
        options: new OpenAIClientOptions { Endpoint = new Uri("http://localhost:11434/v1") });
    return ("Ollama", ollama.AsIEmbeddingGenerator());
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

The length varies by model. The output must look similar to:

```text
Provider: Ollama
SKU-TEA length 768
SKU-MUG length 768
```

## 7. Verification

1. Confirm the provider is `OpenAI` or `Ollama`.
2. Confirm both vector lengths are greater than 0 and equal.
3. Confirm a hosted key is not stored in source files.
4. If `OPENAI_API_KEY` is not set, stop Ollama and rerun. The application must fail to connect.
