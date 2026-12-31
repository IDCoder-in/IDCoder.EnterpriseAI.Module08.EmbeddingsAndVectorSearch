# Lab 07 – Implementing Vector Search Using Redis

## 1. Context

**Redis** keeps its data in the main memory (RAM). That makes it very fast. Most applications use it as a **cache**: a place for answers that you may need again soon. With **Redis Stack**, it can also search vectors.

> **Concept – desk and archive.** PostgreSQL is the archive in the basement: large, safe, a little slower. Redis is your desk: small, and everything is within reach. You put things on the desk for a while, and later you throw them away.

This leads to the typical AI use of Redis: a **semantic cache**. If somebody asks almost the same question again, you return the stored answer and do not pay for a model call.

## 2. Goal

- Store a vector in Redis, and understand the byte format.
- Search with KNN and with a tag filter.
- Let entries expire by themselves.
- Build a small semantic cache, and see its danger.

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

This lab also needs **Redis Stack** (normal Redis has no vector search). The `docker run` line is needed only the first time:

```powershell
docker run -d --name learnpath-redis-stack -p 6380:6379 redis/redis-stack-server:latest
docker start learnpath-redis-stack
```

It uses port `6380`, so that it does not collide with a normal Redis on `6379`. All keys of this lab start with `lab0807:`.

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module08\Lab07
cd C:\LearnPath\Module08\Lab07
dotnet new console -n RedisVectors -f net10.0
cd RedisVectors
dotnet add package Microsoft.Extensions.AI --version 11.1.0
dotnet add package Microsoft.Extensions.AI.OpenAI --version 11.1.0
dotnet add package StackExchange.Redis --version 2.8.16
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

**Create:** `Store.cs`

```csharp
using System.Runtime.InteropServices;
using StackExchange.Redis;

public static class Store
{
    private static readonly Lazy<Task<ConnectionMultiplexer>> Connection = new(() => ConnectionMultiplexer.ConnectAsync("localhost:6380"));
    public static async Task<IDatabase> OpenAsync() => (await Connection.Value).GetDatabase();

    // Redis stores a vector as raw bytes: 4 bytes for each float.
    public static byte[] ToBytes(float[] vector) => MemoryMarshal.AsBytes<float>(vector).ToArray();
}
```

### Step 2 – Create an index and search

> **Concept – three commands.** `HSET` stores an entry with several fields. `FT.CREATE` tells Redis: "watch all keys that start with this prefix, and make these fields searchable". `FT.SEARCH` asks. **KNN 2** means *k nearest neighbours*: give me the 2 closest.

**Create:** `FirstSearch.cs`

```csharp
using StackExchange.Redis;

public static class FirstSearch
{
    public static async Task RunAsync()
    {
        IDatabase db = await Store.OpenAsync();
        try { await db.ExecuteAsync("FT.DROPINDEX", "lab0807:products", "DD"); } catch (RedisServerException) { }      // DD = delete the entries too

        int size = (await Embed.TextAsync("size")).Length;
        await db.ExecuteAsync("FT.CREATE", "lab0807:products", "ON", "HASH", "PREFIX", "1", "lab0807:product:",
            "SCHEMA", "name", "TEXT", "warehouse", "TAG",
            "embedding", "VECTOR", "FLAT", "6", "TYPE", "FLOAT32", "DIM", size, "DISTANCE_METRIC", "COSINE");

        foreach (var (id, name, warehouse) in new[]
        {
            (1, "Electric kettle, 1.5 litres", "north"), (2, "Travel kettle, 0.5 litres", "south"),
            (3, "Wool blanket for cold evenings", "north"), (4, "Ceramic mug, blue, 300 ml", "south")
        })
            await db.HashSetAsync($"lab0807:product:{id}",
                [new("name", name), new("warehouse", warehouse), new("embedding", Store.ToBytes(await Embed.TextAsync(name)))]);

        foreach (string question in new[] { "boil water quickly", "I am always cold" })
        {
            Console.WriteLine($"Q: {question}");
            foreach (var (name, distance) in await SearchAsync(question, "*"))
                Console.WriteLine($"   distance {distance:0.000}  {name}");
        }
    }

    public static async Task<List<(string Name, double Distance)>> SearchAsync(string question, string filter)
    {
        IDatabase db = await Store.OpenAsync();
        RedisResult raw = await db.ExecuteAsync("FT.SEARCH", "lab0807:products", $"({filter})=>[KNN 2 @embedding $q AS distance]",
            "PARAMS", "2", "q", Store.ToBytes(await Embed.TextAsync(question)),
            "SORTBY", "distance", "RETURN", "2", "name", "distance", "DIALECT", "2");

        // The answer is a flat list: count, key, [field, value, field, value], key, [...]
        RedisResult[] parts = (RedisResult[])raw!;
        List<(string, double)> hits = [];
        for (int i = 2; i < parts.Length; i += 2)
        {
            string[] f = (string[])parts[i]!;
            hits.Add((f[Array.IndexOf(f, "name") + 1], double.Parse(f[Array.IndexOf(f, "distance") + 1], System.Globalization.CultureInfo.InvariantCulture)));
        }
        return hits;
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "1") await FirstSearch.RunAsync();
```

```powershell
dotnet run -- 1
```

Output:

```text
Q: boil water quickly
   distance 0.456  Electric kettle, 1.5 litres
   distance 0.465  Travel kettle, 0.5 litres
Q: I am always cold
   distance 0.459  Wool blanket for cold evenings
   distance 0.627  Electric kettle, 1.5 litres
```

Redis returns a **distance**, so the smallest number is the best. The question is passed as a parameter (`$q`), not as a part of the text. `FLAT` compares with every entry: exact, and fine for some thousand entries. For more, use `HNSW`.

### Step 3 – Add a filter

> **Concept.** A `TAG` is a label with an exact value. Redis first keeps only the entries with this label, and then it looks for the nearest neighbours among them.

**Create:** `WithFilter.cs`

```csharp
public static class WithFilter
{
    public static async Task RunAsync()
    {
        foreach (var (label, filter) in new[] { ("all", "*"), ("south", "@warehouse:{south}"), ("east", "@warehouse:{east}") })
        {
            var hits = await FirstSearch.SearchAsync("boil water quickly", filter);
            Console.WriteLine($"{label,-6}: {(hits.Count == 0 ? "no products" : string.Join(" | ", hits.Select(h => h.Name)))}");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "2") await WithFilter.RunAsync();
```

```powershell
dotnet run -- 2
```

Output:

```text
all   : Electric kettle, 1.5 litres | Travel kettle, 0.5 litres
south : Travel kettle, 0.5 litres | Ceramic mug, blue, 300 ml
east  : no products
```

A `TAG` field is made for exact values such as a warehouse or a category. `*` means "everything". Choose the filter value in your code from a fixed list. Never copy user text into it.

### Step 4 – Entries that disappear

> **Concept – TTL (time to live).** Redis can delete an entry automatically after some time. That is ideal for things that become old: offers, sessions, cached answers. With most databases you must clean up yourself.

**Create:** `Expire.cs`

```csharp
using StackExchange.Redis;

public static class Expire
{
    public static async Task RunAsync()
    {
        IDatabase db = await Store.OpenAsync();
        const string key = "lab0807:product:99";
        await db.HashSetAsync(key, [new("name", "Kettle, offer of the day"), new("warehouse", "north"),
            new("embedding", Store.ToBytes(await Embed.TextAsync("Kettle to boil water quickly")))]);
        await db.KeyExpireAsync(key, TimeSpan.FromSeconds(2));

        Console.WriteLine($"now            : {(await FirstSearch.SearchAsync("boil water quickly", "*"))[0].Name}");
        await Task.Delay(3000);
        Console.WriteLine($"3 seconds later: {(await FirstSearch.SearchAsync("boil water quickly", "*"))[0].Name}");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "3") await Expire.RunAsync();
```

```powershell
dotnet run -- 3
```

Output:

```text
now            : Kettle, offer of the day
3 seconds later: Electric kettle, 1.5 litres
```

Nobody deleted the offer. Redis removed it from the data **and** from the index.

### Step 5 – A semantic cache

> **Concept.** A normal cache needs exactly the same text. A **semantic cache** also recognises a similar question. If the distance is below a limit, it returns the stored answer.

**Create:** `SemanticCache.cs`

```csharp
public static class SemanticCache
{
    // A list is enough to show the idea. In production, these entries live in Redis with a TTL.
    private static readonly List<(string Question, float[] Vector, string Answer)> Entries = [];

    private static async Task<string> AskAsync(string question, double limit)
    {
        float[] v = await Embed.TextAsync(question);
        var best = Entries.Select(e => (e.Question, e.Answer, Distance: 1 - Embed.Cosine(v, e.Vector))).OrderBy(e => e.Distance).FirstOrDefault();
        return best.Answer is not null && best.Distance < limit
            ? $"CACHE ({best.Distance:0.000})  {best.Answer}"
            : $"model call{(best.Answer is null ? "" : $" ({best.Distance:0.000})")}";
    }

    public static async Task RunAsync()
    {
        const string first = "How long does delivery to Germany take?";
        Entries.Add((first, await Embed.TextAsync(first), "3 working days"));

        foreach (double limit in new[] { 0.10, 0.30 })
        {
            Console.WriteLine($"limit {limit:0.00}");
            foreach (string question in new[]
            {
                "How long does delivery to Germany take?",
                "How long does a delivery to Germany take?",
                "How long does delivery to Japan take?",
                "How do I clean a kettle?"
            })
                Console.WriteLine($"   {question,-44} {await AskAsync(question, limit)}");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "4") await SemanticCache.RunAsync();
```

```powershell
dotnet run -- 4
```

Output:

```text
limit 0.10
   How long does delivery to Germany take?      CACHE (0.000)  3 working days
   How long does a delivery to Germany take?    CACHE (0.003)  3 working days
   How long does delivery to Japan take?        model call (0.241)
   How do I clean a kettle?                     model call (0.723)
limit 0.30
   How long does delivery to Germany take?      CACHE (0.000)  3 working days
   How long does a delivery to Germany take?    CACHE (0.003)  3 working days
   How long does delivery to Japan take?        CACHE (0.241)  3 working days
   How do I clean a kettle?                     model call (0.723)
```

**Read the output carefully.** The generous limit saves more model calls, but look at the question about **Japan**. If it gets the answer for Germany, the cache gives a **wrong answer very fast**. Similar questions can have different answers. Use a strict limit, and add a filter for the important values (country, customer, order number).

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

if (only is "all" or "1") await FirstSearch.RunAsync();
if (only is "all" or "2") await WithFilter.RunAsync();
if (only is "all" or "3") await Expire.RunAsync();
if (only is "all" or "4") await SemanticCache.RunAsync();
```

Remove the entries afterwards:

```powershell
docker exec learnpath-redis-stack redis-cli FT.DROPINDEX lab0807:products DD
```

## 6. Expected Output

Distances depend on your embedding model.

| | PostgreSQL | Redis |
|---|---|---|
| Data lives | On disk | In memory |
| Best for | Your main data | Caches and short-lived data |
| Deletes old entries itself | No | Yes, with a TTL |
| Very large amounts | Cheaper | Expensive, because RAM is expensive |

## 7. Verification

1. Part 1: the smallest distance comes first.
2. Part 2: "south" finds the travel kettle, "east" finds nothing.
3. Part 3: the offer disappears without a delete command.
4. Part 4: compare the answer for Japan with both limits.
5. **Try it.** Write all questions of part 4 in lower case. Do you still hit the cache?
6. **Think.** May a semantic cache be shared between customers? (Only for public answers. "Where is my order?" is the same question with a different answer for each customer.)

**Key takeaways**

- Redis Stack searches vectors in memory, and can forget them on its own.
- Redis returns distances: small is good.
- A semantic cache saves money, and a careless limit gives wrong answers.

Next: [Lab 08 – Implementing Metadata-Based Filtering](08-Implementing-Metadata-Based-Filtering.md)
