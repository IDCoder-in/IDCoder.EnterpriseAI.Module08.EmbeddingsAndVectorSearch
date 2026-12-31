# Lab 04 – Implementing Semantic Search

## 1. Context

A classic search looks for the same **letters**. **Semantic search** looks for the same **meaning**. The user writes "I want my money back", and the page about *returns* appears.

```text
Once:           each page ─▶ embedding ─▶ store
Each question:  question  ─▶ embedding ─▶ compare with all ─▶ best pages
```

> **Concept – a good librarian.** An electronic catalogue finds only titles with your word. A librarian listens to your *wish* and brings a book, even if its title uses different words. Semantic search is the librarian.

## 2. Goal

- Compare word search and semantic search.
- Separate the slow part (indexing) from the fast part (searching).
- Choose how many results to return, and when to return none.
- Learn where semantic search is weak.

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
mkdir C:\LearnPath\Module08\Lab04
cd C:\LearnPath\Module08\Lab04
dotnet new console -n SemanticSearch -f net10.0
cd SemanticSearch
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

### Step 2 – Words or meaning

> **Concept.** The search has two parts. `CreateAsync` turns all pages into vectors and keeps them. `SearchAsync` turns only the question into a vector, compares it with each page, and sorts by similarity. We put a simple word search next to it, so that you see the difference.

**Create:** `HelpPages.cs`

```csharp
public static class HelpPages
{
    public static readonly string[] All =
    [
        "Returns: You can send products back within 14 days.",
        "Delivery: Parcels arrive in 3 working days.",
        "Payment: We accept card and bank transfer.",
        "Warranty: Kettles have a guarantee of 2 years.",
        "Storage: Keep tea dry and dark.",
        "Gift cards: They are valid for 3 years."
    ];
}
```

**Create:** `SearchIndex.cs`

```csharp
using Microsoft.Extensions.AI;

// The whole semantic search: texts, their vectors, and one method.
public sealed class SearchIndex
{
    private readonly List<(string Text, float[] Vector)> _items = [];

    public static async Task<SearchIndex> CreateAsync(IEnumerable<string> texts)
    {
        SearchIndex index = new();
        string[] list = texts.ToArray();
        GeneratedEmbeddings<Embedding<float>> vectors = await Embed.Generator.GenerateAsync(list);     // one call for all
        for (int i = 0; i < list.Length; i++) index._items.Add((list[i], vectors[i].Vector.ToArray()));
        return index;
    }

    public async Task<List<(string Text, double Score)>> SearchAsync(string question, int top)
    {
        float[] q = await Embed.TextAsync(question);
        return _items.Select(i => (i.Text, Score: Embed.Cosine(q, i.Vector)))
            .OrderByDescending(r => r.Score).Take(top).ToList();
    }
}
```

**Create:** `WordsOrMeaning.cs`

```csharp
public static class WordsOrMeaning
{
    private static string ByWord(string question)
    {
        string[] words = question.ToLowerInvariant().Split([' ', '?', ',', '.'], StringSplitOptions.RemoveEmptyEntries).Where(w => w.Length > 3).ToArray();
        return HelpPages.All.FirstOrDefault(p => words.Any(w => p.Contains(w, StringComparison.OrdinalIgnoreCase))) ?? "(nothing)";
    }

    public static async Task RunAsync()
    {
        SearchIndex index = await SearchIndex.CreateAsync(HelpPages.All);
        foreach (string question in new[] { "Tell me about delivery", "When will my order be here?", "I want a refund" })
        {
            var best = (await index.SearchAsync(question, 1))[0];
            Console.WriteLine($"Q: {question}\n   words  : {ByWord(question)}\n   meaning: {best.Text} ({best.Score:0.000})");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "1") await WordsOrMeaning.RunAsync();
```

```powershell
dotnet run -- 1
```

Output:

```text
Q: Tell me about delivery
   words  : Delivery: Parcels arrive in 3 working days.
   meaning: Delivery: Parcels arrive in 3 working days. (0.649)
Q: When will my order be here?
   words  : (nothing)
   meaning: Delivery: Parcels arrive in 3 working days. (0.581)
Q: I want a refund
   words  : (nothing)
   meaning: Returns: You can send products back within 14 days. (0.579)
```

**What changed?** The first question contains the word "delivery", so both ways work. The other two describe the same topics in the words of a customer, and only the semantic search finds the pages.

### Step 3 – Index once, search often

> **Concept.** Creating the vectors of all documents is the expensive part. Do it **once**. A search then needs only **one** new embedding, for the question.

**Create:** `IndexOnce.cs`

```csharp
using System.Diagnostics;

public static class IndexOnce
{
    public static async Task RunAsync()
    {
        string[] many = Enumerable.Range(1, 200).Select(i => $"{HelpPages.All[i % 6]} (page {i})").ToArray();
        await Embed.TextAsync("warm up");

        Stopwatch watch = Stopwatch.StartNew();
        SearchIndex index = await SearchIndex.CreateAsync(many);
        Console.WriteLine($"index 200 pages: {watch.ElapsedMilliseconds,6} ms  (once)");

        watch.Restart();
        await index.SearchAsync("When will my order be here?", 3);
        Console.WriteLine($"one search     : {watch.ElapsedMilliseconds,6} ms  (for each question)");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "2") await IndexOnce.RunAsync();
```

```powershell
dotnet run -- 2
```

Output:

```text
index 200 pages:  10818 ms  (once)
one search     :     54 ms  (for each question)
```

If you create the index again for every question, each user pays the first number. This is the most common beginner mistake.

### Step 4 – How many results, and when none?

> **Concept.** Two settings control the result list. **Top k** is the maximum number of results. The **minimum score** removes bad ones. Without a minimum score, a search *always* returns something, even for nonsense.

**Create:** `TopAndMinimum.cs`

```csharp
public static class TopAndMinimum
{
    public static async Task RunAsync()
    {
        SearchIndex index = await SearchIndex.CreateAsync(HelpPages.All);
        foreach (string question in new[] { "My kettle broke after a year", "When will my order be here?", "Who won the football match?" })
        {
            Console.WriteLine($"Q: {question}");
            foreach (var (text, score) in await index.SearchAsync(question, top: 3))
                Console.WriteLine($"   {score:0.000} {(score >= 0.5 ? "keep" : "drop")}  {text}");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "3") await TopAndMinimum.RunAsync();
```

```powershell
dotnet run -- 3
```

Output:

```text
Q: My kettle broke after a year
   0.767 keep  Warranty: Kettles have a guarantee of 2 years.
   0.538 keep  Storage: Keep tea dry and dark.
   0.497 drop  Gift cards: They are valid for 3 years.
Q: When will my order be here?
   0.581 keep  Delivery: Parcels arrive in 3 working days.
   0.509 keep  Returns: You can send products back within 14 days.
   0.448 drop  Payment: We accept card and bank transfer.
Q: Who won the football match?
   0.410 drop  Payment: We accept card and bank transfer.
   0.379 drop  Delivery: Parcels arrive in 3 working days.
   0.354 drop  Gift cards: They are valid for 3 years.
```

**Read the output.** With a minimum of 0.5, the football question returns nothing, and that is correct. But look at the delivery question: a second page is also kept, although it is not needed. No limit is perfect. Find a good value with 20 to 50 real questions, and find it **again** if you change the model.

### Step 5 – Where semantic search is weak

> **Concept.** Semantic search finds what is **near** in meaning. Sometimes near is not good enough: a code must match exactly, and "not tea" is the opposite of "tea". Know these cases before your users find them.

**Create:** `WeakSpots.cs`

```csharp
public static class WeakSpots
{
    public static async Task RunAsync()
    {
        SearchIndex products = await SearchIndex.CreateAsync(
        [
            "Masala tea with ginger and cardamom, 250 g", "Ceramic mug, blue, 300 ml", "Electric kettle, 1.5 litres",
            "Wool blanket for cold evenings", "Green tea from Japan, 100 g", "Order form ORD-1001", "Order form ORD-1002"
        ]);
        foreach (var (kind, question) in new[]
        {
            ("works", "I am always cold"),
            ("works", "boil water quickly"),
            ("exact code", "ORD-1002"),
            ("negation", "a drink, but not tea"),
            ("near topic", "something hot to drink"),
            ("other language", "eine Tasse Kaffee")
        })
        {
            var hits = await products.SearchAsync(question, 2);
            Console.WriteLine($"{kind,-15} {question,-24} -> {string.Join(" | ", hits.Select(h => $"{h.Text} {h.Score:0.00}"))}");
        }
        Console.WriteLine($"{"empty",-15} {"",-24} -> check this in C# before you create an embedding");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "4") await WeakSpots.RunAsync();
```

```powershell
dotnet run -- 4
```

Output:

```text
works           I am always cold         -> Wool blanket for cold evenings 0.54 | Electric kettle, 1.5 litres 0.37
works           boil water quickly       -> Electric kettle, 1.5 litres 0.54 | Ceramic mug, blue, 300 ml 0.43
exact code      ORD-1002                 -> Order form ORD-1002 0.87 | Order form ORD-1001 0.78
negation        a drink, but not tea     -> Green tea from Japan, 100 g 0.55 | Electric kettle, 1.5 litres 0.53
near topic      something hot to drink   -> Ceramic mug, blue, 300 ml 0.54 | Electric kettle, 1.5 litres 0.52
other language  eine Tasse Kaffee        -> Masala tea with ginger and cardamom, 250 g 0.46 | Green tea from Japan, 100 g 0.43
empty                                    -> check this in C# before you create an embedding
```

Compare each result with what a person would choose:

- **Exact codes:** here the correct order wins, but the wrong one is close behind (0.87 and 0.78). In a longer sentence, the wrong one can win (Lab 09). Use a normal database query for codes.
- **Negation:** the word "not" has little influence.
- **Near topic:** things that belong together (a drink and its cup) are close on the map.
- **Other language:** depends on the model. This one was mainly trained with English.

Labs 08 to 10 show what you can do about it.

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

if (only is "all" or "1") await WordsOrMeaning.RunAsync();
if (only is "all" or "2") await IndexOnce.RunAsync();
if (only is "all" or "3") await TopAndMinimum.RunAsync();
if (only is "all" or "4") await WeakSpots.RunAsync();
```

## 6. Expected Output

Scores and times depend on the model and your computer. Compare the order of the results.

## 7. Verification

1. Part 1: the word search finds one of three pages.
2. Part 2: indexing takes much longer than one search.
3. Part 3: nothing is kept for the football question.
4. **Try it.** Add a page "Jobs: We are looking for drivers." and ask "Can I work for you?".
5. **Try it.** Change the minimum to 0.6. Which good results do you lose?
6. **Think.** You have 5 million pages. Is a loop over all of them still a good idea? (No. That is what vector databases are for, see Lab 05.)

**Key takeaways**

- Index once, then search with one embedding for each question.
- Use top k **and** a minimum score.
- Do not use meaning for codes, negation or exact values.

Next: [Lab 05 – Implementing Vector Storage Using PostgreSQL](05-Implementing-Vector-Storage-Using-PostgreSQL.md)
