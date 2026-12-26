# Lab 06 – Implementing Vector Search Using Azure AI Search

## 1. Context

Azure AI Search can store vectors and run nearest-neighbor queries in a managed service. The application needs:

- `AZURE_SEARCH_ENDPOINT`
- `AZURE_SEARCH_KEY`
- `AZURE_SEARCH_INDEX`

This lab creates or updates an index, uploads `SKU-TEA` and `SKU-MUG`, and searches for `hot drink`.

## 2. Goal

Create a .NET 10 console application named `AzureVectorSearch`.

When the Azure variables are set, the application must print a nearest SKU for `hot drink`.

When a required variable is missing, the application must stop with an error that names the missing variable.

## 3. Prerequisites

- .NET 10 SDK
- An Azure AI Search service
- An OpenAI API key, or Ollama with `nomic-embed-text`
- PowerShell or another terminal

```powershell
dotnet --version
$env:AZURE_SEARCH_ENDPOINT = "https://<service>.search.windows.net"
$env:AZURE_SEARCH_KEY = "<your-admin-key>"
$env:AZURE_SEARCH_INDEX = "northwind-products"
docker start learnpath-ollama
```

Never commit the key. This lab is self-contained apart from Azure and the embedding model.

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module08\Lab06
cd C:\LearnPath\Module08\Lab06
dotnet new console -n AzureVectorSearch -f net10.0
cd AzureVectorSearch
dotnet add package Azure.Search.Documents --version 12.1.0
dotnet add package Microsoft.Extensions.AI --version 11.1.0
dotnet add package Microsoft.Extensions.AI.OpenAI --version 11.1.0
```

### Step 2 – Replace Program.cs

```csharp
using System.ClientModel;
using Azure;
using Azure.Search.Documents;
using Azure.Search.Documents.Indexes;
using Azure.Search.Documents.Indexes.Models;
using Azure.Search.Documents.Models;
using Microsoft.Extensions.AI;
using OpenAI;
using OpenAI.Embeddings;

string endpoint = Environment.GetEnvironmentVariable("AZURE_SEARCH_ENDPOINT")
    ?? throw new InvalidOperationException("AZURE_SEARCH_ENDPOINT is required.");
string key = Environment.GetEnvironmentVariable("AZURE_SEARCH_KEY")
    ?? throw new InvalidOperationException("AZURE_SEARCH_KEY is required.");
string indexName = Environment.GetEnvironmentVariable("AZURE_SEARCH_INDEX")
    ?? throw new InvalidOperationException("AZURE_SEARCH_INDEX is required.");

IEmbeddingGenerator<string, Embedding<float>> generator = CreateGenerator();
float[] tea = (await generator.GenerateAsync("masala tea hot drink beverage")).Vector.ToArray();
float[] mug = (await generator.GenerateAsync("ceramic mug cup kitchenware")).Vector.ToArray();
float[] query = (await generator.GenerateAsync("hot drink")).Vector.ToArray();

SearchIndexClient indexClient = new(new Uri(endpoint), new AzureKeyCredential(key));
SearchIndex index = new(indexName)
{
    Fields =
    {
        new SimpleField("sku", SearchFieldDataType.String) { IsKey = true, IsFilterable = true },
        new SearchableField("description"),
        new SearchField("embedding", SearchFieldDataType.Collection(SearchFieldDataType.Single))
        {
            IsSearchable = true,
            VectorSearchDimensions = tea.Length,
            VectorSearchProfileName = "product-profile"
        }
    },
    VectorSearch = new VectorSearch
    {
        Profiles = { new VectorSearchProfile("product-profile", "product-hnsw") },
        Algorithms = { new HnswAlgorithmConfiguration("product-hnsw") }
    }
};
await indexClient.CreateOrUpdateIndexAsync(index);

SearchClient searchClient = indexClient.GetSearchClient(indexName);
await searchClient.MergeOrUploadDocumentsAsync(new[]
{
    new SearchDocument { ["sku"] = "SKU-TEA", ["description"] = "masala tea hot drink beverage", ["embedding"] = tea },
    new SearchDocument { ["sku"] = "SKU-MUG", ["description"] = "ceramic mug cup kitchenware", ["embedding"] = mug }
});

SearchOptions options = new()
{
    VectorSearch = new()
    {
        Queries = { new VectorizedQuery(query) { KNearestNeighborsCount = 1, Fields = { "embedding" } } }
    }
};
SearchResults<SearchDocument> results = await searchClient.SearchAsync<SearchDocument>(null, options);
await foreach (SearchResult<SearchDocument> result in results.GetResultsAsync())
{
    Console.WriteLine($"Nearest: {result.Document["sku"]}");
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

When Azure AI Search is configured, the output must look similar to:

```text
Nearest: SKU-TEA
```

If a required variable is missing, the application throws an error that names that variable.

## 7. Verification

1. Confirm the application fails when `AZURE_SEARCH_ENDPOINT` is missing.
2. Set valid Azure values and confirm a nearest SKU is printed.
3. Confirm the index name comes from `AZURE_SEARCH_INDEX`.
4. Clear the key from the current terminal after the lab.
