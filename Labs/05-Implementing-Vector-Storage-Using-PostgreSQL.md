# Lab 05 – Implementing Vector Storage Using PostgreSQL

## 1. Context

A list in memory is lost when the program ends, and comparing each question with millions of vectors is slow. A **vector database** stores vectors and finds the nearest ones quickly.

You do not always need a special product. **PostgreSQL** is a normal database, and the extension **pgvector** teaches it a new column type `vector`.

> **Concept – a new kind of column.** You know `text`, `integer` and `date`. pgvector adds `vector(768)`: a column that holds 768 numbers. Everything else stays normal SQL. So your products and their vectors can live in the **same table**.

| Operator | Meaning | Good match |
|---|---|---|
| `<=>` | Cosine **distance** (1 − similarity) | Small |
| `<->` | Euclidean distance | Small |
| `<#>` | Negative dot product | Small |

## 2. Goal

- Create a table with vectors and search it with SQL.
- See that the data survives the end of the program.
- Combine a vector search with normal SQL conditions.
- Compare a search with and without an index.
- Understand the typical errors.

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

This lab also needs PostgreSQL with pgvector. The `docker run` line is needed only the first time:

```powershell
docker run -d --name learnpath-pgvector -e POSTGRES_USER=learnpath -e POSTGRES_PASSWORD=LearnPath!2026 -e POSTGRES_DB=learnpath -p 5433:5432 pgvector/pgvector:pg16
docker start learnpath-pgvector
```

The password is for local practice only. The lab uses its own tables, whose names start with `lab0805`.

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module08\Lab05
cd C:\LearnPath\Module08\Lab05
dotnet new console -n PgVectorBasics -f net10.0
cd PgVectorBasics
dotnet add package Microsoft.Extensions.AI --version 11.1.0
dotnet add package Microsoft.Extensions.AI.OpenAI --version 11.1.0
dotnet add package Npgsql --version 10.0.4
dotnet add package Pgvector --version 0.3.2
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

**Create:** `Db.cs`

```csharp
using Npgsql;

public static class Db
{
    private const string Connection = "Host=localhost;Port=5433;Username=learnpath;Password=LearnPath!2026;Database=learnpath";
    private static NpgsqlDataSource? _source;

    public static async Task<NpgsqlDataSource> OpenAsync()
    {
        if (_source is not null) return _source;
        // The extension must exist BEFORE the driver learns the type "vector".
        await using (NpgsqlConnection first = new(Connection))
        {
            await first.OpenAsync();
            await using NpgsqlCommand cmd = new("CREATE EXTENSION IF NOT EXISTS vector", first);
            await cmd.ExecuteNonQueryAsync();
        }
        NpgsqlDataSourceBuilder builder = new(Connection);
        builder.UseVector();                                    // from the package Pgvector
        return _source = builder.Build();
    }

    public static async Task RunAsync(string sql)
    {
        await using NpgsqlCommand cmd = (await OpenAsync()).CreateCommand(sql);
        await cmd.ExecuteNonQueryAsync();
    }
}
```

### Step 2 – Create, insert, search

> **Concept.** Three SQL commands are enough. `CREATE TABLE` with a `vector` column, `INSERT` with the numbers, and `SELECT ... ORDER BY embedding <=> question`. The database calculates the distance for each row and sorts.

**Create:** `FirstTable.cs`

```csharp
using Npgsql;
using Pgvector;

public static class FirstTable
{
    public static async Task RunAsync()
    {
        int size = (await Embed.TextAsync("size")).Length;             // the column must fit the model
        await Db.RunAsync($"""
            DROP TABLE IF EXISTS lab0805_products;
            CREATE TABLE lab0805_products (id serial PRIMARY KEY, name text, price numeric, stock int, embedding vector({size}));
            """);

        NpgsqlDataSource db = await Db.OpenAsync();
        foreach (var (name, price, stock) in new[]
        {
            ("Electric kettle, 1.5 litres", 49.90m, 0), ("Travel kettle, 0.5 litres", 19.90m, 12),
            ("Wool blanket for cold evenings", 35.00m, 7), ("Ceramic mug, blue, 300 ml", 7.08m, 3)
        })
        {
            await using NpgsqlCommand insert = db.CreateCommand("INSERT INTO lab0805_products (name, price, stock, embedding) VALUES ($1, $2, $3, $4)");
            insert.Parameters.AddWithValue(name);
            insert.Parameters.AddWithValue(price);
            insert.Parameters.AddWithValue(stock);
            insert.Parameters.AddWithValue(new Vector(await Embed.TextAsync(name)));
            await insert.ExecuteNonQueryAsync();
        }

        foreach (string question in new[] { "boil water quickly", "I am always cold" })
        {
            Console.WriteLine($"Q: {question}");
            await using NpgsqlCommand search = db.CreateCommand("""
                SELECT name, 1 - (embedding <=> $1) AS similarity
                FROM lab0805_products
                ORDER BY embedding <=> $1
                LIMIT 2
                """);
            search.Parameters.AddWithValue(new Vector(await Embed.TextAsync(question)));
            await using NpgsqlDataReader reader = await search.ExecuteReaderAsync();
            while (await reader.ReadAsync()) Console.WriteLine($"   {reader.GetDouble(1):0.000}  {reader.GetString(0)}");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "1") await FirstTable.RunAsync();
```

```powershell
dotnet run -- 1
```

Output:

```text
Q: boil water quickly
   0.544  Electric kettle, 1.5 litres
   0.535  Travel kettle, 0.5 litres
Q: I am always cold
   0.541  Wool blanket for cold evenings
   0.373  Electric kettle, 1.5 litres
```

The search is one line of SQL: `ORDER BY embedding <=> $1 LIMIT 2`. The question is a **parameter** (`$1`). Never build SQL by joining strings with user text.

### Step 3 – The data stays

> **Concept.** Part 1 has ended. Its variables are gone, but the table is not. This part creates **no** product embeddings.

**Create:** `StillThere.cs`

```csharp
using Npgsql;

public static class StillThere
{
    public static async Task RunAsync()
    {
        await using NpgsqlCommand cmd = (await Db.OpenAsync()).CreateCommand("SELECT count(*), max(vector_dims(embedding)) FROM lab0805_products");
        await using NpgsqlDataReader reader = await cmd.ExecuteReaderAsync();
        await reader.ReadAsync();
        Console.WriteLine($"{reader.GetInt64(0)} products with {reader.GetInt32(1)} numbers each are still stored");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "2") await StillThere.RunAsync();
```

```powershell
dotnet run -- 2
```

Output:

```text
4 products with 768 numbers each are still stored
```

### Step 4 – Meaning and normal conditions together

> **Concept.** This is the great advantage of a normal database: `WHERE` works as always. Meaning finds *similar* products, and SQL makes sure that they are in stock and not too expensive.

**Create:** `WithWhere.cs`

```csharp
using Npgsql;
using Pgvector;

public static class WithWhere
{
    public static async Task RunAsync()
    {
        NpgsqlDataSource db = await Db.OpenAsync();
        Vector question = new(await Embed.TextAsync("boil water quickly"));
        foreach (var (label, where) in new[]
        {
            ("without a condition", ""),
            ("only in stock", "WHERE stock > 0"),
            ("in stock and below 10", "WHERE stock > 0 AND price < 10")
        })
        {
            await using NpgsqlCommand cmd = db.CreateCommand($"SELECT name FROM lab0805_products {where} ORDER BY embedding <=> $1 LIMIT 1");
            cmd.Parameters.AddWithValue(question);
            Console.WriteLine($"{label,-24} -> {await cmd.ExecuteScalarAsync()}");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "3") await WithWhere.RunAsync();
```

```powershell
dotnet run -- 3
```

Output:

```text
without a condition      -> Electric kettle, 1.5 litres
only in stock            -> Travel kettle, 0.5 litres
in stock and below 10    -> Ceramic mug, blue, 300 ml
```

The first result cannot be bought. The third result fits the conditions but not the wish: a mug does not boil water. `LIMIT` returns the best of what is left, so also check the score.

### Step 5 – With and without an index

> **Concept – HNSW index.** Without an index, PostgreSQL compares the question with **every** row. An **HNSW** index connects neighbours like a road network: first the motorway, then the main road, then the small street. It is much faster, but **approximate**: sometimes a good result is missed.

We use 20,000 random vectors with 64 numbers, because only the speed matters here.

**Create:** `WithIndex.cs`

```csharp
using System.Diagnostics;
using Npgsql;

public static class WithIndex
{
    public static async Task RunAsync()
    {
        await Db.RunAsync("""
            DROP TABLE IF EXISTS lab0805_speed;
            CREATE TABLE lab0805_speed (id int PRIMARY KEY, embedding vector(64));
            SELECT setseed(0.5);
            INSERT INTO lab0805_speed SELECT i, ARRAY(SELECT random() + i * 0 FROM generate_series(1, 64))::vector FROM generate_series(1, 20000) i;
            ANALYZE lab0805_speed;
            """);
        long[] exact = await SearchAsync("without index");
        await Db.RunAsync("CREATE INDEX ON lab0805_speed USING hnsw (embedding vector_cosine_ops)");
        long[] fast = await SearchAsync("with index   ");
        Console.WriteLine($"same results: {exact.Intersect(fast).Count()} of {exact.Length}");
        await Db.RunAsync("DROP TABLE lab0805_speed");
    }

    private static async Task<long[]> SearchAsync(string label)
    {
        NpgsqlDataSource db = await Db.OpenAsync();
        const string sql = "SELECT id FROM lab0805_speed ORDER BY embedding <=> (SELECT embedding FROM lab0805_speed WHERE id = 1) LIMIT 10";
        await using NpgsqlConnection connection = await db.OpenConnectionAsync();
        List<long> ids = [];
        Stopwatch watch = new();
        for (int run = 0; run < 6; run++)
        {
            if (run == 1) watch.Start();                             // the first run warms up
            ids.Clear();
            await using NpgsqlCommand cmd = new(sql, connection);
            await using NpgsqlDataReader reader = await cmd.ExecuteReaderAsync();
            while (await reader.ReadAsync()) ids.Add(reader.GetInt32(0));
        }
        await using NpgsqlCommand explain = new("EXPLAIN " + sql, connection);
        await using NpgsqlDataReader plan = await explain.ExecuteReaderAsync();
        string text = "";
        while (await plan.ReadAsync()) text += plan.GetString(0) + "\n";
        Console.WriteLine($"{label}: {watch.Elapsed.TotalMilliseconds / 5,6:0.0} ms, plan: {(text.Contains("hnsw") || text.Contains("embedding_idx") ? "uses the HNSW index" : "reads all rows")}");
        return ids.ToArray();
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "4") await WithIndex.RunAsync();
```

```powershell
dotnet run -- 4
```

Output:

```text
without index:    7.6 ms, plan: reads all rows
with index   :    2.1 ms, plan: uses the HNSW index
same results: 9 of 10
```

Compare the times, and also the last line: the index may miss some of the exact results. Random vectors are the hardest case for it. Real texts form groups, and the hit rate is usually much better. With a few thousand rows you need no index at all.

> The index and the operator must fit together: `vector_cosine_ops` helps only `<=>`. With `<->`, PostgreSQL would read all rows again, without a warning.

### Step 6 – Typical errors

> **Concept.** The database protects you from some mistakes, but its messages look strange when you see them for the first time. Here you cause them on purpose.

**Create:** `Errors.cs`

```csharp
using Npgsql;

public static class Errors
{
    public static async Task RunAsync()
    {
        foreach (var (label, sql) in new[]
        {
            ("other model, other size", "SELECT name FROM lab0805_products ORDER BY embedding <=> '[1,2,3]' LIMIT 1"),
            ("table does not exist", "SELECT name FROM lab0805_unknown")
        })
            try { await Db.RunAsync(sql); }
            catch (PostgresException ex) { Console.WriteLine($"{label}: {ex.MessageText}"); }

        try
        {
            await using NpgsqlConnection off = new("Host=localhost;Port=9;Username=x;Password=x;Timeout=2");
            await off.OpenAsync();
        }
        catch (Exception ex) when (ex is NpgsqlException or TimeoutException)
        {
            Console.WriteLine("database not running: start it with 'docker start learnpath-pgvector'");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "5") await Errors.RunAsync();
```

```powershell
dotnet run -- 5
```

Output:

```text
other model, other size: different vector dimensions 768 and 3
table does not exist: relation "lab0805_unknown" does not exist
database not running: start it with 'docker start learnpath-pgvector'
```

The first error is a good one: the database refuses vectors of another size. But two models can have the **same** size. Then there is no error, only bad results. Store the model name in the table or in its name.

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

if (only is "all" or "1") await FirstTable.RunAsync();
if (only is "all" or "2") await StillThere.RunAsync();
if (only is "all" or "3") await WithWhere.RunAsync();
if (only is "all" or "4") await WithIndex.RunAsync();
if (only is "all" or "5") await Errors.RunAsync();
```

To remove the practice table afterwards:

```powershell
docker exec learnpath-pgvector psql -U learnpath -c "DROP TABLE IF EXISTS lab0805_products"
```

## 6. Expected Output

Scores and times depend on your model and computer.

| | List in memory | PostgreSQL + pgvector |
|---|---|---|
| After a restart | Empty | Still there |
| Price, stock, rights | Write it yourself | `WHERE` |
| Millions of rows | Slow | Index |
| Effort | None | A database |

## 7. Verification

1. Part 1: the two questions find a kettle and the blanket.
2. Part 2 works without creating product embeddings.
3. Part 4: the plan changes from "reads all rows" to "uses the HNSW index".
4. **Try it.** Run only `dotnet run -- 2` again. The products are still there.
5. **Try it.** Replace `<=>` with `<->` in part 1. Does the order change?

**Key takeaways**

- pgvector adds one column type and a few operators to a normal database.
- `<=>` is a distance: small is good.
- An HNSW index trades a little accuracy for a lot of speed.

Next: [Lab 06 – Implementing Vector Search Using Azure AI Search](06-Implementing-Vector-Search-Using-Azure-AI-Search.md)
