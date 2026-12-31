# Lab 06 – Implementing Vector Search Using Azure AI Search

## 1. Context

**Azure AI Search** is a search service in the cloud. You do not install or update anything. You describe an **index**, send your documents, and ask questions.

> **Concept – rent or build.** With PostgreSQL (Lab 05) you own the kitchen and cook yourself. Azure AI Search is a rented kitchen with staff: word search, vector search, hybrid search and filters are ready. You pay a monthly price, even if nobody searches.

| Word | Meaning | In a database |
|---|---|---|
| **Index** | The place where documents are stored | Table |
| **Field** | A property with a type | Column |
| **Attribute** | What a field may be used for: *searchable*, *filterable* ... | Index on a column |
| **Vector profile** | Which algorithm searches the vectors | HNSW index |

## 2. Goal

- Describe an index, and understand each field attribute.
- Build three kinds of requests: word, vector and hybrid.
- See which settings must fit together, before anything is sent to Azure.
- Run the same code against a real service, if you have one.

## 3. Prerequisites

- .NET 10 SDK (`dotnet --version` prints `10.0.x`)
- PowerShell or another terminal
- **One** AI provider: local Ollama (free, used for the outputs in this lab), or an OpenAI API key. Groq has no embedding model in this LearnPath

Local setup with Docker Desktop. The `docker run` line is needed only the first time:

```powershell
docker run -d --name learnpath-ollama -p 11434:11434 ollama/ollama
docker start learnpath-ollama
docker exec learnpath-ollama ollama pull nomic-embed-text
```

To use a hosted provider instead, set its key in the terminal. Never write a key in a source file.

```powershell
$env:OPENAI_API_KEY = "<your-openai-key>"
```

This lab stands alone. You do not need code from any other lab.

**Without an Azure account** you can do Steps 1 to 4. They build and check everything locally. **With an account**, Step 5 creates a real index. The *Free* tier is enough for this lab. You need the endpoint and an admin key from the Azure portal.

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module08\Lab06
cd C:\LearnPath\Module08\Lab06
dotnet new console -n AzureSearchBasics -f net10.0
cd AzureSearchBasics
dotnet add package Microsoft.Extensions.AI --version 11.1.0
dotnet add package Microsoft.Extensions.AI.OpenAI --version 11.1.0
dotnet add package Azure.Search.Documents --version 12.1.0
```

**Replace the entire file:** `Program.cs`

```csharp
// dotnet run        -> runs every part
// dotnet run -- 2   -> runs only part 2
Console.OutputEncoding = System.Text.Encoding.UTF8;   // show é, ₹ and emoji correctly
string only = args.FirstOrDefault() ?? "all";
```

Each step below adds one small file (one idea) and one line here, so you can run the ideas one at a time.

**Create:** `Embed.cs`

```csharp
using System.ClientModel;
using Microsoft.Extensions.AI;
using OpenAI;

public static class Embed
{
    public static IEmbeddingGenerator<string, Embedding<float>> Generator { get; } = Create();

    public static async Task<float[]> TextAsync(string text) =>
        (await Generator.GenerateAsync(text)).Vector.ToArray();

    // 1.0 = same direction (same meaning), near 0 = unrelated.
    public static double Cosine(float[] a, float[] b)
    {
        double dot = 0, lengthA = 0, lengthB = 0;
        for (int i = 0; i < a.Length; i++)
        {
            dot += a[i] * b[i];
            lengthA += a[i] * a[i];
            lengthB += b[i] * b[i];
        }
        return dot / (Math.Sqrt(lengthA) * Math.Sqrt(lengthB));
    }

    private static IEmbeddingGenerator<string, Embedding<float>> Create()
    {
        string? openAiKey = Environment.GetEnvironmentVariable("OPENAI_API_KEY");
        if (!string.IsNullOrWhiteSpace(openAiKey))
            return new OpenAIClient(openAiKey)
                .GetEmbeddingClient("text-embedding-3-small").AsIEmbeddingGenerator();

        OpenAIClientOptions local = new() { Endpoint = new Uri("http://localhost:11434/v1") };
        return new OpenAIClient(new ApiKeyCredential("ollama"), local)
            .GetEmbeddingClient("nomic-embed-text").AsIEmbeddingGenerator();
    }
}
```

`Embed.cs` is plumbing. It picks an embedding provider (OpenAI, otherwise local Ollama) and offers `Embed.TextAsync(text)` and `Embed.Cosine(a, b)`.

### Step 2 – Describe the index

> **Concept – attributes.** A field can do only what you allow. If `Price` is not *filterable*, a filter on it fails. Most attributes cannot be changed later. You must then create a new index and send all documents again, so plan them first.

**Create:** `IndexPlan.cs`

```csharp
using Azure.Search.Documents.Indexes.Models;

public static class IndexPlan
{
    public const string Name = "learnpath-products";

    public static SearchIndex Create(int dimensions) => new(Name)
    {
        Fields =
        [
            new SimpleField("id", SearchFieldDataType.String) { IsKey = true },
            new SearchableField("name"),                                                           // word search
            new SimpleField("price", SearchFieldDataType.Double) { IsFilterable = true, IsSortable = true },
            new VectorSearchField("embedding", dimensions, "fast")                                 // vector search
        ],
        VectorSearch = new VectorSearch
        {
            Profiles = { new VectorSearchProfile("fast", "hnsw") },                                // profile -> algorithm
            Algorithms = { new HnswAlgorithmConfiguration("hnsw") }
        }
    };

    public static Task RunAsync()
    {
        Console.WriteLine($"{"field",-10} {"type",-24} words filter vector");
        foreach (SearchField f in Create(768).Fields)
            Console.WriteLine($"{f.Name,-10} {f.Type.ToString().Replace("Edm.", ""),-24} {Mark(f.IsSearchable == true && f.VectorSearchDimensions is null)}     {Mark(f.IsFilterable == true)}      {f.VectorSearchDimensions?.ToString() ?? "-"}");
        return Task.CompletedTask;
        static string Mark(bool yes) => yes ? "x" : "-";
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "1") await IndexPlan.RunAsync();
```

```powershell
dotnet run -- 1
```

Output:

```text
field      type                     words filter vector
id         String                   -     -      -
name       String                   x     -      -
price      Double                   -     x      -
embedding  Collection(Single)       -     -      768
```

Each field has its job: `name` for words, `price` for filters, `embedding` for meaning.

### Step 3 – Check the plan before you send it

> **Concept.** Three settings must fit together: the **size** of the vector field and of your model, the **profile name** of the field, and the **algorithm name** of the profile. Finding a mistake locally is faster than reading an error from the cloud.

**Create:** `CheckPlan.cs`

```csharp
using Azure.Search.Documents.Indexes.Models;

public static class CheckPlan
{
    private static List<string> Problems(SearchIndex index, int modelSize)
    {
        List<string> problems = [];
        if (index.Fields.Count(f => f.IsKey == true) != 1) problems.Add("exactly one key field is needed");
        foreach (SearchField f in index.Fields.Where(f => f.VectorSearchDimensions is not null))
        {
            if (f.VectorSearchDimensions != modelSize) problems.Add($"field '{f.Name}' has {f.VectorSearchDimensions} numbers, the model returns {modelSize}");
            VectorSearchProfile? profile = index.VectorSearch.Profiles.FirstOrDefault(p => p.Name == f.VectorSearchProfileName);
            if (profile is null) problems.Add($"profile '{f.VectorSearchProfileName}' does not exist");
            else if (index.VectorSearch.Algorithms.All(a => a.Name != profile.AlgorithmConfigurationName)) problems.Add($"algorithm '{profile.AlgorithmConfigurationName}' does not exist");
        }
        return problems;
    }

    public static async Task RunAsync()
    {
        int size = (await Embed.TextAsync("size")).Length;
        SearchIndex good = IndexPlan.Create(size);
        SearchIndex wrongModel = IndexPlan.Create(1000);
        SearchIndex noProfile = IndexPlan.Create(size);
        noProfile.VectorSearch.Profiles.Clear();

        foreach (var (label, index) in new[] { ("good plan", good), ("other model", wrongModel), ("profile forgotten", noProfile) })
            Console.WriteLine($"{label,-18}: {(Problems(index, size) is { Count: > 0 } p ? string.Join("; ", p) : "OK")}");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "2") await CheckPlan.RunAsync();
```

```powershell
dotnet run -- 2
```

Output:

```text
good plan         : OK
other model       : field 'embedding' has 1000 numbers, the model returns 768
profile forgotten : profile 'fast' does not exist
```

### Step 4 – Three kinds of requests

> **Concept.** One method, `SearchAsync(text, options)`, does everything:
>
> - only a **text**: word search
> - only a **vector**: semantic search
> - **both**: hybrid search. The service merges the two result lists by itself (Lab 09 explains how).

**Create:** `Requests.cs`

```csharp
using Azure.Search.Documents;
using Azure.Search.Documents.Models;

public static class Requests
{
    public static async Task<(string Label, string? Text, SearchOptions Options)[]> BuildAsync(string question, double maxPrice)
    {
        float[] vector = await Embed.TextAsync(question);
        VectorizedQuery Meaning() => new(vector) { KNearestNeighborsCount = 3, Fields = { "embedding" } };

        SearchOptions words = new() { Size = 2 };
        SearchOptions meaning = new() { Size = 2, VectorSearch = new() { Queries = { Meaning() } } };
        SearchOptions both = new() { Size = 2, Filter = SearchFilter.Create($"price le {maxPrice}"), VectorSearch = new() { Queries = { Meaning() } } };
        foreach (SearchOptions o in new[] { words, meaning, both }) o.Select.Add("name");
        return [("words", question, words), ("meaning", null, meaning), ("both + filter", question, both)];
    }

    public static async Task RunAsync()
    {
        foreach (var (label, text, o) in await BuildAsync("boil water quickly", 30))
            Console.WriteLine($"{label,-14} text: {(text is null ? "-" : $"'{text}'"),-22} vectors: {o.VectorSearch?.Queries.Count ?? 0}  filter: {o.Filter ?? "-"}");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "3") await Requests.RunAsync();
```

```powershell
dotnet run -- 3
```

Output:

```text
words          text: 'boil water quickly'   vectors: 0  filter: -
meaning        text: -                      vectors: 1  filter: -
both + filter  text: 'boil water quickly'   vectors: 1  filter: price le 30
```

`SearchFilter.Create` inserts values safely, like a parameter in SQL. `le` means *less than or equal*. (`eq`, `lt`, `ge` exist too.)

### Step 5 – With a real service

> **Concept.** The real way has four steps: create the index, upload the documents, search, and clean up. An admin **key** may do everything, so it stays in an environment variable and never in the code.

**Create:** `RealService.cs`

```csharp
using Azure;
using Azure.Search.Documents;
using Azure.Search.Documents.Indexes;
using Azure.Search.Documents.Models;

public static class RealService
{
    public static async Task RunAsync()
    {
        string? endpoint = Environment.GetEnvironmentVariable("AZURE_SEARCH_ENDPOINT"), key = Environment.GetEnvironmentVariable("AZURE_SEARCH_KEY");
        if (string.IsNullOrWhiteSpace(endpoint) || string.IsNullOrWhiteSpace(key))
        {
            Console.WriteLine("Skipped: set AZURE_SEARCH_ENDPOINT and AZURE_SEARCH_KEY to use a real service.");
            return;
        }

        SearchIndexClient admin = new(new Uri(endpoint), new AzureKeyCredential(key));
        await admin.CreateOrUpdateIndexAsync(IndexPlan.Create((await Embed.TextAsync("size")).Length));
        SearchClient client = admin.GetSearchClient(IndexPlan.Name);

        List<SearchDocument> documents = [];
        foreach (var (id, name, price) in new[] { ("1", "Electric kettle, 1.5 litres", 49.90), ("2", "Travel kettle, 0.5 litres", 19.90), ("3", "Wool blanket for cold evenings", 35.00) })
            documents.Add(new SearchDocument { ["id"] = id, ["name"] = name, ["price"] = price, ["embedding"] = await Embed.TextAsync(name) });
        await client.UploadDocumentsAsync(documents);
        await Task.Delay(2000);                                      // new documents become visible after a short time

        foreach (var (label, text, options) in await Requests.BuildAsync("boil water quickly", 30))
        {
            Console.WriteLine(label);
            SearchResults<SearchDocument> results = await client.SearchAsync<SearchDocument>(text, options);
            await foreach (SearchResult<SearchDocument> hit in results.GetResultsAsync())
                Console.WriteLine($"   {hit.Score:0.000}  {hit.Document["name"]}");
        }
        await admin.DeleteIndexAsync(IndexPlan.Name);                // clean up
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "4") await RealService.RunAsync();
```

```powershell
dotnet run -- 4
```

Output **without** Azure settings:

```text
Skipped: set AZURE_SEARCH_ENDPOINT and AZURE_SEARCH_KEY to use a real service.
```

With your own service:

```powershell
$env:AZURE_SEARCH_ENDPOINT = "https://<your-service>.search.windows.net"
$env:AZURE_SEARCH_KEY = "<your-admin-key>"
dotnet run -- 4
```

**What to expect.** The word search finds nothing, because no product name contains *boil*, *water* or *quickly*. The vector search puts the kettles first. With the filter, only the travel kettle is left. The scores of the three kinds have different scales and cannot be compared with each other.

> This lab was tested without an Azure account. Steps 2 to 4 were executed as shown. Step 5 was compiled, but not run against a real service.

## 5. Execution

Run every part in order:

```powershell
dotnet run
```

Or run one part, for example part 2:

```powershell
dotnet run -- 2
```

Your finished `Program.cs`:

```csharp
// dotnet run        -> runs every part
// dotnet run -- 2   -> runs only part 2
Console.OutputEncoding = System.Text.Encoding.UTF8;   // show é, ₹ and emoji correctly
string only = args.FirstOrDefault() ?? "all";

if (only is "all" or "1") await IndexPlan.RunAsync();
if (only is "all" or "2") await CheckPlan.RunAsync();
if (only is "all" or "3") await Requests.RunAsync();
if (only is "all" or "4") await RealService.RunAsync();
```

## 6. Expected Output

Parts 1 to 3 need no Azure account. The vector size depends on your embedding model.

| You need | Choose |
|---|---|
| Vectors next to your business data | PostgreSQL + pgvector |
| A managed service with word, vector and hybrid search | Azure AI Search |
| A small demo | A list in memory |

## 7. Verification

1. Part 1: only `price` can be filtered.
2. Part 2: two plans are rejected with a clear reason.
3. Part 3: only the third request has a text **and** a vector.
4. **Try it.** Add a filterable field `stock` to the plan and use it in a filter: `price le 30 and stock gt 0`.
5. **Think.** Your web page calls the search directly from the browser. Which key would you have to put there, and why is that a bad idea? (Everybody could read it. Call the service from your server.)

**Key takeaways**

- Plan the fields and their attributes before you create the index.
- Size, profile and algorithm must fit together.
- Text, vector or both: that is the difference between word, semantic and hybrid search.

Next: [Lab 07 – Implementing Vector Search Using Redis](07-Implementing-Vector-Search-Using-Redis.md)
