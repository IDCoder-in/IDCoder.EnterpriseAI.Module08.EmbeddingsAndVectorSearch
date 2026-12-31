# Lab 08 – Implementing Metadata-Based Filtering

## 1. Context

Vector search answers one question: *what is similar?* It does not know if a product is in stock, too expensive, or meant for another country. These facts are **metadata**: data *about* a text, stored next to its vector.

> **Concept – looking for a flat.** "Bright and cosy" is a matter of meaning. "At most 900, in Berlin, free from May" are hard conditions. First you remove all flats that do not fit, and then you choose the cosiest. **Metadata filters** are the hard conditions.

| Meaning (vector) | Metadata (filter) |
|---|---|
| "for cold evenings" | price ≤ 30 |
| "a nice present" | in stock |
| Result: more or less similar | Result: yes or no |

## 2. Goal

- See wrong results without a filter.
- Understand why the filter must come **before** the ranking.
- Combine several conditions.
- Handle filters that leave nothing.
- Turn words of the user into a filter.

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

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module08\Lab08
cd C:\LearnPath\Module08\Lab08
dotnet new console -n MetadataFilters -f net10.0
cd MetadataFilters
dotnet add package Microsoft.Extensions.AI --version 11.1.0
dotnet add package Microsoft.Extensions.AI.OpenAI --version 11.1.0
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

**Create:** `Catalog.cs`

```csharp
public sealed record Product(string Name, decimal Price, int Stock, string Country, float[] Vector);

public static class Catalog
{
    private static List<Product>? _all;

    public static async Task<List<Product>> LoadAsync()
    {
        if (_all is not null) return _all;
        _all = [];
        foreach (var (name, price, stock, country) in new[]
        {
            ("Electric blanket for cold evenings", 89.00m, 5, "DE"), ("Wool blanket for cold evenings", 59.00m, 0, "DE"),
            ("Cotton blanket for the sofa", 24.00m, 8, "DE"), ("Fleece blanket, warm and light", 19.00m, 4, "US"),
            ("Electric kettle, 1.5 litres", 49.90m, 0, "DE"), ("Travel kettle, 0.5 litres", 19.90m, 12, "DE"),
            ("Ceramic mug, blue, 300 ml", 7.08m, 3, "DE")
        })
            _all.Add(new(name, price, stock, country, await Embed.TextAsync(name)));
        return _all;
    }

    public static List<(Product Product, double Score)> Rank(IEnumerable<Product> products, float[] question, int top) =>
        products.Select(p => (p, Embed.Cosine(question, p.Vector))).OrderByDescending(x => x.Item2).Take(top).ToList();
}
```

### Step 2 – Without and with a filter

> **Concept.** A `Where` before the ranking removes everything that does not fit. The vector search then chooses only among products that the customer can really buy.

**Create:** `WithoutAndWith.cs`

```csharp
public static class WithoutAndWith
{
    public static async Task RunAsync()
    {
        List<Product> all = await Catalog.LoadAsync();
        foreach (string wish in new[] { "a blanket for cold evenings", "boil water quickly" })
        {
            float[] q = await Embed.TextAsync(wish);
            Product without = Catalog.Rank(all, q, 1)[0].Product;
            Product with = Catalog.Rank(all.Where(p => p.Stock > 0 && p.Price <= 30 && p.Country == "DE"), q, 1)[0].Product;
            Console.WriteLine($"{wish}\n   without: {without.Name} (price {without.Price:0.00}, stock {without.Stock})\n   with   : {with.Name} (price {with.Price:0.00}, stock {with.Stock})");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "1") await WithoutAndWith.RunAsync();
```

```powershell
dotnet run -- 1
```

Output:

```text
a blanket for cold evenings
   without: Wool blanket for cold evenings (price 59.00, stock 0)
   with   : Cotton blanket for the sofa (price 24.00, stock 8)
boil water quickly
   without: Electric kettle, 1.5 litres (price 49.90, stock 0)
   with   : Travel kettle, 0.5 litres (price 19.90, stock 12)
```

The customer in Germany has 30 to spend. Without the filter, we recommend something that they cannot buy. The score alone does not tell you that.

### Step 3 – Before or after?

> **Concept.** **Pre-filter**: first remove what does not fit, then take the best 3. **Post-filter**: take the best 3, then remove what does not fit. The second way looks harmless, but often only one result or none is left.

**Create:** `BeforeOrAfter.cs`

```csharp
public static class BeforeOrAfter
{
    public static async Task RunAsync()
    {
        List<Product> all = await Catalog.LoadAsync();
        float[] q = await Embed.TextAsync("a blanket for cold evenings");
        static bool Fits(Product p) => p.Stock > 0 && p.Price <= 30;

        var post = Catalog.Rank(all, q, 3).Where(r => Fits(r.Product)).ToList();
        var pre = Catalog.Rank(all.Where(Fits), q, 3);
        Console.WriteLine($"rank, then filter: {post.Count} result(s): {string.Join(" | ", post.Select(r => r.Product.Name))}");
        Console.WriteLine($"filter, then rank: {pre.Count} result(s): {string.Join(" | ", pre.Select(r => r.Product.Name))}");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "2") await BeforeOrAfter.RunAsync();
```

```powershell
dotnet run -- 2
```

Output:

```text
rank, then filter: 1 result(s): Fleece blanket, warm and light
filter, then rank: 3 result(s): Fleece blanket, warm and light | Cotton blanket for the sofa | Travel kettle, 0.5 litres
```

**What changed?** Same data, same conditions, different order. In the second line the last result does not really fit, so a minimum score is still useful.

> **For access rights, filtering before is a must.** A document that a user may not see should never even be loaded (Module 09, Lab 10).

### Step 4 – When nothing is left

> **Concept.** A strict filter can remove everything. "No results" is honest, but not helpful. You can **relax** the conditions step by step, and tell the user what you changed. Never relax legal or safety conditions.

**Create:** `NothingLeft.cs`

```csharp
public static class NothingLeft
{
    public static async Task RunAsync()
    {
        List<Product> all = await Catalog.LoadAsync();
        float[] q = await Embed.TextAsync("a blanket for cold evenings");
        (string Note, Func<Product, bool> Fits)[] steps =
        [
            ("exact wish", p => p.Name.Contains("blanket") && p.Stock > 0 && p.Price <= 15),
            ("price up to 30", p => p.Name.Contains("blanket") && p.Stock > 0 && p.Price <= 30),
            ("any price", p => p.Name.Contains("blanket") && p.Stock > 0)
        ];
        foreach (var (note, fits) in steps)
        {
            var hits = Catalog.Rank(all.Where(fits), q, 1);
            Console.WriteLine($"{note,-15}: {(hits.Count == 0 ? "nothing, relax one condition" : hits[0].Product.Name)}");
            if (hits.Count > 0) { Console.WriteLine($"Tell the user: 'Nothing for this price. The nearest offer costs {hits[0].Product.Price:0.00}.'"); break; }
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "3") await NothingLeft.RunAsync();
```

```powershell
dotnet run -- 3
```

Output:

```text
exact wish     : nothing, relax one condition
price up to 30 : Fleece blanket, warm and light
Tell the user: 'Nothing for this price. The nearest offer costs 19.00.'
```

### Step 5 – From words to filters

> **Concept.** Users write everything in one sentence: "a warm blanket under 30". The number belongs into a **filter**, and the rest into the **vector search**. For simple patterns, a regular expression is enough. For free sentences, a chat model can fill in the fields (Module 10, Lab 06).

**Create:** `FromWords.cs`

```csharp
using System.Text.RegularExpressions;

public static class FromWords
{
    public static async Task RunAsync()
    {
        List<Product> all = await Catalog.LoadAsync();
        foreach (string text in new[] { "a blanket under 30", "a blanket", "a kettle under 5" })
        {
            Match m = Regex.Match(text, @"\bunder (\d+)");
            decimal? max = m.Success ? decimal.Parse(m.Groups[1].Value) : null;
            string wish = m.Success ? text.Replace(m.Value, "").Trim() : text;

            var hits = Catalog.Rank(all.Where(p => p.Stock > 0 && (max is null || p.Price <= max)), await Embed.TextAsync(wish), 1);
            Console.WriteLine($"'{text}' -> wish '{wish}', price {(max is null ? "any" : $"<= {max}")} -> {(hits.Count == 0 ? "nothing found" : $"{hits[0].Product.Name} ({hits[0].Product.Price:0.00})")}");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "4") await FromWords.RunAsync();
```

```powershell
dotnet run -- 4
```

Output:

```text
'a blanket under 30' -> wish 'a blanket', price <= 30 -> Fleece blanket, warm and light (19.00)
'a blanket' -> wish 'a blanket', price any -> Fleece blanket, warm and light (19.00)
'a kettle under 5' -> wish 'a kettle', price <= 5 -> nothing found
```

A vector cannot calculate "under 30". For the embedding model, 30 is just a word. That is why numbers always belong into a filter.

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

if (only is "all" or "1") await WithoutAndWith.RunAsync();
if (only is "all" or "2") await BeforeOrAfter.RunAsync();
if (only is "all" or "3") await NothingLeft.RunAsync();
if (only is "all" or "4") await FromWords.RunAsync();
```

## 6. Expected Output

The scores depend on the model. The filters give the same result with every model.

| Condition | Where? |
|---|---|
| Price, date, stock, country, rights | Filter |
| Topic, style, purpose | Vector |

## 7. Verification

1. Part 1: the recommended products with the filter are in stock and cost at most 30.
2. Part 2: filtering first returns more results.
3. Part 4: the price limit is taken out of the wish.
4. **Try it.** Add a condition for `Country == "US"` in part 1.
5. **Think.** In PostgreSQL, what is the filter? (The `WHERE` clause, see Lab 05.) And in Redis? (The part before `=>`, see Lab 07.)

**Key takeaways**

- Meaning ranks, metadata decides.
- Filter first, then rank.
- Numbers, dates and rights never belong into the vector.

Next: [Lab 09 – Implementing Hybrid Search](09-Implementing-Hybrid-Search.md)
