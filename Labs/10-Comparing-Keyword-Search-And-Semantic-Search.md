# Lab 10 – Comparing Keyword Search and Semantic Search

## 1. Context

"Semantic search is modern, so it is better." This is a common mistake. Which search is better depends on **your questions**. This lab shows how to find out with numbers and not with a feeling.

> **Concept – a fair race.** You do not decide which runner is better by watching one race. You let both run on several tracks and write down the times. Here the tracks are **types of questions**, and the runners are the two searches.

| Type | Example |
|---|---|
| Exact code | `KT-150` |
| Same word | "blanket" |
| Other word, same meaning | "something against the cold" |
| Typing mistake | "ketle" |
| Name | "Lena Vogt" |

## 2. Goal

- Compare both searches for each type of question.
- Improve the word search with simple tricks before you use AI.
- Measure with a test set: *hit rate* for each type.
- Compare the costs.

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
mkdir C:\LearnPath\Module08\Lab10
cd C:\LearnPath\Module08\Lab10
dotnet new console -n SearchComparison -f net10.0
cd SearchComparison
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

**Create:** `Data.cs`

```csharp
public static class Data
{
    public static readonly string[] Items =
    [
        "KT-150 Electric kettle, 1.5 litres",
        "KT-050 Travel kettle, 0.5 litres",
        "BL-200 Wool blanket for the sofa",
        "MG-300 Ceramic mug, blue",
        "TE-010 Green tea from Japan",
        "Contact for repairs: Lena Vogt",
        "Contact for invoices: Omar Haddad"
    ];
}
```

**Create:** `TwoSearches.cs`

```csharp
using System.Text.RegularExpressions;

public static class TwoSearches
{
    private static float[][]? _vectors;
    // Words that appear everywhere say nothing about the topic.
    private static readonly HashSet<string> Filler = [.. "a an the to for from me my on in of and something".Split(' ')];
    public static string[] Words(string text) =>
        Regex.Matches(text.ToLowerInvariant(), @"[a-z0-9-]+").Select(m => m.Value).Where(w => !Filler.Contains(w)).ToArray();

    // Returns null if no word matches.
    public static string? Keyword(string question)
    {
        string[] q = Words(question);
        var best = Data.Items.Select(i => (Item: i, Hits: q.Count(w => Words(i).Contains(w)))).MaxBy(x => x.Hits);
        return best.Hits == 0 ? null : best.Item;
    }

    public static async Task<(string Item, double Score)> SemanticAsync(string question)
    {
        _vectors ??= (await Embed.Generator.GenerateAsync(Data.Items)).Select(e => e.Vector.ToArray()).ToArray();
        float[] q = await Embed.TextAsync(question);
        return Data.Items.Select((item, i) => (item, Embed.Cosine(q, _vectors[i]))).MaxBy(x => x.Item2);
    }
}
```

### Step 2 – One example for each type

> **Concept.** "Which search is better?" has no answer. "Which search is better **for this type of question**?" has one. So we try one example for each type.

**Create:** `ByType.cs`

```csharp
public static class ByType
{
    public static async Task RunAsync()
    {
        foreach (var (type, question) in new[]
        {
            ("exact code", "KT-050"), ("same word", "blanket"), ("other word", "something against the cold"),
            ("typing mistake", "electric ketle"), ("name", "Omar Haddad"), ("not in the data", "winter tyres")
        })
        {
            var (item, score) = await TwoSearches.SemanticAsync(question);
            Console.WriteLine($"{type}: '{question}'\n   keyword : {TwoSearches.Keyword(question) ?? "(nothing)"}\n   semantic: {item} ({score:0.000})");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "1") await ByType.RunAsync();
```

```powershell
dotnet run -- 1
```

Output:

```text
exact code: 'KT-050'
   keyword : KT-050 Travel kettle, 0.5 litres
   semantic: KT-050 Travel kettle, 0.5 litres (0.720)
same word: 'blanket'
   keyword : BL-200 Wool blanket for the sofa
   semantic: BL-200 Wool blanket for the sofa (0.691)
other word: 'something against the cold'
   keyword : (nothing)
   semantic: BL-200 Wool blanket for the sofa (0.487)
typing mistake: 'electric ketle'
   keyword : KT-150 Electric kettle, 1.5 litres
   semantic: KT-150 Electric kettle, 1.5 litres (0.630)
name: 'Omar Haddad'
   keyword : Contact for invoices: Omar Haddad
   semantic: Contact for invoices: Omar Haddad (0.753)
not in the data: 'winter tyres'
   keyword : (nothing)
   semantic: BL-200 Wool blanket for the sofa (0.438)
```

The first two rows are a draw: both searches find the item, and the keyword search does it without a model. Now look at the last question. We do not sell tyres. The keyword search says "nothing", and that is the **correct** answer. The semantic search always offers something, and only the low score is a warning.

### Step 3 – Improve the simple search first

> **Concept.** Before you use a model, try cheap improvements: treat singular and plural alike, and keep a small list of **synonyms**. They are free, fast, and you can explain every result.

**Create:** `BetterKeywords.cs`

```csharp
public static class BetterKeywords
{
    private static readonly Dictionary<string, string> Synonyms = new() { ["cup"] = "mug", ["throw"] = "blanket", ["bill"] = "invoice" };
    private static string Simplify(string word)
    {
        if (word.Length > 3 && word.EndsWith('s')) word = word[..^1];         // mugs -> mug
        return Synonyms.GetValueOrDefault(word, word);                         // cup -> mug
    }

    public static string? Search(string question)
    {
        string[] q = TwoSearches.Words(question).Select(Simplify).ToArray();
        var best = Data.Items.Select(i => (Item: i, Hits: q.Count(w => TwoSearches.Words(i).Select(Simplify).Contains(w)))).MaxBy(x => x.Hits);
        return best.Hits == 0 ? null : best.Item;
    }

    public static Task RunAsync()
    {
        foreach (string question in new[] { "mugs", "a cup", "bill", "something to warm me" })
            Console.WriteLine($"{question,-22} simple: {TwoSearches.Keyword(question) ?? "(nothing)",-36} improved: {Search(question) ?? "(nothing)"}");
        return Task.CompletedTask;
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "2") await BetterKeywords.RunAsync();
```

```powershell
dotnet run -- 2
```

Output:

```text
mugs                   simple: (nothing)                            improved: MG-300 Ceramic mug, blue
a cup                  simple: (nothing)                            improved: MG-300 Ceramic mug, blue
bill                   simple: (nothing)                            improved: Contact for invoices: Omar Haddad
something to warm me   simple: (nothing)                            improved: (nothing)
```

A few lines solve three of four questions. The fourth has no single word that you could put on a list, and that is where semantic search is worth its price.

### Step 4 – Measure

> **Concept – hit rate.** Write down questions **and** the correct result. *Hit rate = correct results divided by all questions.* Group them by type. A total number alone hides that one type never works.

**Create:** `Measure.cs`

```csharp
public static class Measure
{
    public static async Task RunAsync()
    {
        (string Type, string Question, string Expected)[] tests =
        [
            ("code", "KT-150", "KT-150"), ("code", "KT-050", "KT-050"), ("code", "MG-300", "MG-300"),
            ("word", "green tea", "TE-010"), ("word", "wool blanket", "BL-200"), ("word", "travel kettle", "KT-050"),
            ("meaning", "boil water", "KT-150"), ("meaning", "something to drink from", "MG-300"), ("meaning", "keep me warm on the couch", "BL-200"),
            ("typo", "blankt", "BL-200"), ("typo", "gren tee", "TE-010"), ("typo", "travl ketle", "KT-050")
        ];
        List<(string Type, bool Keyword, bool Semantic)> results = [];
        foreach (var (type, question, expected) in tests)
        {
            bool k = TwoSearches.Keyword(question)?.StartsWith(expected) == true;
            var (item, _) = await TwoSearches.SemanticAsync(question);
            results.Add((type, k, item.StartsWith(expected)));
            if (!item.StartsWith(expected)) Console.WriteLine($"semantic miss: '{question}' -> {item}");
        }
        Console.WriteLine($"\n{"type",-9} keyword semantic");
        foreach (var g in results.GroupBy(r => r.Type))
            Console.WriteLine($"{g.Key,-9} {g.Count(r => r.Keyword)}/{g.Count(),-6} {g.Count(r => r.Semantic)}/{g.Count()}");
        Console.WriteLine($"{"all",-9} {results.Count(r => r.Keyword)}/{results.Count,-5} {results.Count(r => r.Semantic)}/{results.Count}");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "3") await Measure.RunAsync();
```

```powershell
dotnet run -- 3
```

Output:

```text
semantic miss: 'blankt' -> KT-150 Electric kettle, 1.5 litres

type      keyword semantic
code      3/3      3/3
word      3/3      3/3
meaning   0/3      3/3
typo      0/3      2/3
all       6/12    11/12
```

Read the table by **rows**, not only the total. For codes and exact words it is a draw, so the simpler and cheaper search is the better choice there. For meaning and typing mistakes, only the semantic search helps. Then ask which rows matter to **your** users: a spare parts shop lives in the first row, and a gift shop in the third.

> In this small list, the semantic search also finds the codes. With many similar codes inside longer sentences it makes mistakes (Lab 09, Step 2). If you need all rows, use hybrid search.

### Step 5 – What does it cost?

> **Concept.** Quality is one side, and effort is the other. The keyword search only compares words. The semantic search needs a model call for each question, which takes time and sometimes money.

**Create:** `Costs.cs`

```csharp
using System.Diagnostics;

public static class Costs
{
    public static async Task RunAsync()
    {
        await TwoSearches.SemanticAsync("warm up");
        Stopwatch watch = Stopwatch.StartNew();
        for (int i = 0; i < 20; i++) TwoSearches.Keyword("wool blanket");
        Console.WriteLine($"keyword : {watch.Elapsed.TotalMilliseconds / 20,7:0.00} ms for each search, no model");
        watch.Restart();
        for (int i = 0; i < 20; i++) await TwoSearches.SemanticAsync("wool blanket");
        Console.WriteLine($"semantic: {watch.Elapsed.TotalMilliseconds / 20,7:0.00} ms for each search, one embedding call");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "4") await Costs.RunAsync();
```

```powershell
dotnet run -- 4
```

Output:

```text
keyword :    1.13 ms for each search, no model
semantic:   27.94 ms for each search, one embedding call
```

Both are fast enough for a person. The difference matters when you search millions of times, or when the model is not available.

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

if (only is "all" or "1") await ByType.RunAsync();
if (only is "all" or "2") await BetterKeywords.RunAsync();
if (only is "all" or "3") await Measure.RunAsync();
if (only is "all" or "4") await Costs.RunAsync();
```

## 6. Expected Output

The keyword results are the same everywhere. The semantic results depend on the model.

| Your users search for | Start with |
|---|---|
| Codes, names, exact terms | Keyword |
| Wishes and problems in their own words | Semantic |
| Both | Hybrid |

## 7. Verification

1. Part 1: only the keyword search says "nothing" for the tyres.
2. Part 2: the improved search solves three of four questions.
3. Part 3: some rows are a draw, and in others only one search works.
4. **Try it.** Add five questions of your own. Write the expected result **before** you run it.
5. **Try it.** Use `BetterKeywords.Search` in part 3. How far do you get without AI?

**Key takeaways**

- No search is always better. Measure with your own questions.
- Improve the simple solution first.
- A semantic search never says "nothing", so check the score.

You have finished Module 08. In Module 09 you use these searches to give a chat model the right information.
