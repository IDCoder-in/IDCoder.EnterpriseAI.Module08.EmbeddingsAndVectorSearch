# Lab 06 – Implementing Vector Search Using Azure AI Search

## 1. Context

Azure AI Search can store vectors and run nearest-neighbor queries in a managed service. The application needs:

- `AZURE_SEARCH_ENDPOINT`
- `AZURE_SEARCH_KEY`
- `AZURE_SEARCH_INDEX`

This LearnPath also keeps a local path so the lab can run on a laptop. When the Azure variables are missing, the application searches the same catalog in local pgvector and prints `Provider: local-pgvector`.

## 2. Goal

Create a .NET 10 console application named `AzureVectorSearch`.

When Azure AI Search is configured, the application must print a nearest SKU for `hot drink`.

When Azure is not configured, the application must search local pgvector and print `SKU-TEA` for `hot drink`.

When the application is forced into Azure mode with a missing variable, it must stop with an error that names the missing variable.

## 3. Prerequisites

- .NET 10 SDK
- Docker Desktop
- An OpenAI API key, or Ollama with `nomic-embed-text`
- Optional Azure AI Search service
- PowerShell or another terminal

```powershell
dotnet --version
docker start learnpath-pgvector
docker start learnpath-ollama
$env:AZURE_SEARCH_ENDPOINT = "https://<service>.search.windows.net"
$env:AZURE_SEARCH_KEY = "<your-admin-key>"
$env:AZURE_SEARCH_INDEX = "northwind-products"
```

Never commit the key. Leave the Azure variables unset to use the local path.

This lab is self-contained.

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
dotnet add package Npgsql --version 10.0.4
dotnet add package Pgvector --version 0.3.2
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
using Npgsql;
using OpenAI;
using OpenAI.Embeddings;
using Pgvector;

IEmbeddingGenerator<string, Embedding<float>> generator = CreateGenerator();
float[] tea = (await generator.GenerateAsync("masala tea hot drink beverage")).Vector.ToArray();
float[] mug = (await generator.GenerateAsync("ceramic mug cup kitchenware")).Vector.ToArray();

string? endpoint = Environment.GetEnvironmentVariable("AZURE_SEARCH_ENDPOINT");
string? key = Environment.GetEnvironmentVariable("AZURE_SEARCH_KEY");
string? indexName = Environment.GetEnvironmentVariable("AZURE_SEARCH_INDEX");
bool azureReady = !string.IsNullOrWhiteSpace(endpoint) && !string.IsNullOrWhiteSpace(key) && !string.IsNullOrWhiteSpace(indexName);

if (azureReady)
{
    Console.WriteLine("Provider: azure-search");
    await SearchAzureAsync(endpoint!, key!, indexName!, tea, mug, generator);
}
else
{
    Console.WriteLine("Provider: local-pgvector");
    await SearchLocalAsync(tea, mug, generator);
}

if (args.Contains("--require-azure") && !azureReady)
{
    throw new InvalidOperationException("AZURE_SEARCH_ENDPOINT is required.");
}

static async Task SearchAzureAsync(
    string endpoint,
    string key,
    string indexName,
    float[] tea,
    float[] mug,
    IEmbeddingGenerator<string, Embedding<float>> generator)
{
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

    await PrintAzureNearestAsync(searchClient, generator, "hot drink");
    await PrintAzureNearestAsync(searchClient, generator, "kitchen cup");
}

static async Task PrintAzureNearestAsync(SearchClient searchClient, IEmbeddingGenerator<string, Embedding<float>> generator, string query)
{
    float[] vector = (await generator.GenerateAsync(query)).Vector.ToArray();
    SearchOptions options = new()
    {
        VectorSearch = new()
        {
            Queries = { new VectorizedQuery(vector) { KNearestNeighborsCount = 1, Fields = { "embedding" } } }
        }
    };
    SearchResults<SearchDocument> results = await searchClient.SearchAsync<SearchDocument>(null, options);
    await foreach (SearchResult<SearchDocument> result in results.GetResultsAsync())
    {
        Console.WriteLine($"Query '{query}': {result.Document["sku"]}");
    }
}

static async Task SearchLocalAsync(float[] tea, float[] mug, IEmbeddingGenerator<string, Embedding<float>> generator)
{
    NpgsqlDataSourceBuilder builder = new("Host=localhost;Port=5433;Username=learnpath;Password=LearnPath!2026;Database=learnpath");
    builder.UseVector();
    await using NpgsqlDataSource dataSource = builder.Build();
    await using NpgsqlConnection connection = await dataSource.OpenConnectionAsync();
    await ExecuteAsync(connection, "CREATE EXTENSION IF NOT EXISTS vector");
    await connection.ReloadTypesAsync();
    await ExecuteAsync(connection, $"DROP TABLE IF EXISTS products_08_azurefallback; CREATE TABLE products_08_azurefallback (sku text primary key, embedding vector({tea.Length}))");
    await InsertAsync(connection, "SKU-TEA", tea);
    await InsertAsync(connection, "SKU-MUG", mug);
    await PrintLocalNearestAsync(connection, generator, "hot drink");
    await PrintLocalNearestAsync(connection, generator, "kitchen cup");
    await PrintLocalNearestAsync(connection, generator, "");
}

static async Task PrintLocalNearestAsync(NpgsqlConnection connection, IEmbeddingGenerator<string, Embedding<float>> generator, string query)
{
    if (string.IsNullOrWhiteSpace(query))
    {
        Console.WriteLine("Query '': rejected");
        return;
    }

    float[] vector = (await generator.GenerateAsync(query)).Vector.ToArray();
    await using NpgsqlCommand search = new("SELECT sku FROM products_08_azurefallback ORDER BY embedding <=> $1 LIMIT 1", connection);
    search.Parameters.AddWithValue(new Vector(vector));
    Console.WriteLine($"Query '{query}': {await search.ExecuteScalarAsync()}");
}

static async Task ExecuteAsync(NpgsqlConnection connection, string sql)
{
    await using NpgsqlCommand command = new(sql, connection);
    await command.ExecuteNonQueryAsync();
}

static async Task InsertAsync(NpgsqlConnection connection, string sku, float[] embedding)
{
    await using NpgsqlCommand insert = new("INSERT INTO products_08_azurefallback (sku, embedding) VALUES ($1, $2)", connection);
    insert.Parameters.AddWithValue(sku);
    insert.Parameters.AddWithValue(new Vector(embedding));
    await insert.ExecuteNonQueryAsync();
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

Local path:

```powershell
dotnet run
```

Azure required-variable corner case:

```powershell
dotnet run -- --require-azure
```

## 6. Expected Output

Local path:

```text
Provider: local-pgvector
Query 'hot drink': SKU-TEA
Query 'kitchen cup': SKU-MUG
Query '': rejected
```

If Azure is configured, the provider line is `Provider: azure-search` and the nearest SKUs still follow the same queries.

If you pass `--require-azure` without Azure variables, the application throws `AZURE_SEARCH_ENDPOINT is required.`

## 7. Verification

1. Run without Azure variables and confirm the local provider prints `SKU-TEA` for `hot drink`.
2. Confirm `kitchen cup` returns `SKU-MUG` on the local path.
3. Confirm the empty query is rejected on the local path.
4. Run `dotnet run -- --require-azure` with Azure variables unset and confirm the named error.
5. If you have Azure AI Search, set the three variables and confirm `Provider: azure-search`.
