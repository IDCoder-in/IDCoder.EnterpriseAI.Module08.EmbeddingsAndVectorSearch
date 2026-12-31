# Lab 09 – Implementing Hybrid Search

## 1. Context

Word search and semantic search have opposite strengths:

| Question | Word search | Semantic search |
|---|---|---|
| `ORD-1002` | Finds it exactly | Confuses it with `ORD-1001` |
| "I want my money back" | Finds nothing | Finds the returns page |

**Hybrid search** runs both and merges the results.

> **Concept – two advisers.** You ask two people for the best restaurant. One knows every name by heart. The other understands what you like. A place that **both** recommend is a very good choice. Hybrid search listens to both.

## 2. Goal

- See each search fail at a different question.
- Learn why you cannot simply add the two scores.
- Merge with weights, and with ranks (RRF).
- Compare all variants with several questions.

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
mkdir C:\LearnPath\Module08\Lab09
cd C:\LearnPath\Module08\Lab09
dotnet new console -n HybridSearch -f net10.0
cd HybridSearch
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

**Create:** `Searches.cs`

```csharp
using System.Text.RegularExpressions;

public static class Searches
{
    public static readonly string[] Pages =
    [
        "Order ORD-1001: 2 tea, delivered on Monday",
        "Order ORD-1002: 1 kettle, delivered on Friday",
        "Order ORD-1010: 3 mugs, delivered on Friday",
        "Order ORD-1021: 4 tea, delivered on Tuesday",
        "Returns: You can send products back within 14 days",
        "Warranty: Kettles have a guarantee of 2 years",
        "Delivery: Parcels arrive in 3 working days",
        "Payment: We accept card and bank transfer"
    ];
    private static float[][]? _vectors;

    // Small words appear everywhere and say nothing about the topic, so we ignore them.
    private static readonly HashSet<string> Filler = [.. "the and you can are how when what want please for with after until here this that our get take".Split(' ')];
    private static string[] Words(string text) =>
        Regex.Matches(text.ToLowerInvariant(), @"[a-z0-9-]{3,}").Select(m => m.Value).Where(w => !Filler.Contains(w)).ToArray();

    // Word search: how many words of the question appear in the page?
    public static double[] ByWords(string question)
    {
        string[] q = Words(question).Distinct().ToArray();
        return Pages.Select(p => (double)q.Count(w => Words(p).Contains(w))).ToArray();
    }

    // Semantic search: cosine similarity
    public static async Task<double[]> ByMeaningAsync(string question)
    {
        _vectors ??= (await Embed.Generator.GenerateAsync(Pages)).Select(e => e.Vector.ToArray()).ToArray();
        float[] q = await Embed.TextAsync(question);
        return _vectors.Select(v => Embed.Cosine(q, v)).ToArray();
    }

    public static string Best(double[] scores) => scores.Max() <= 0 ? "(nothing)" : Pages[Array.IndexOf(scores, scores.Max())].Split(':')[0];
}
```

### Step 2 – Two searches, two weaknesses

> **Concept.** A search does not fail everywhere. It fails at a certain **kind** of question. If you know the weakness of each search, you know why two are better than one.

**Create:** `EachAlone.cs`

```csharp
public static class EachAlone
{
    public static async Task RunAsync()
    {
        foreach (string question in new[] { "Status of ORD-1021 please", "I want a refund", "How long until my parcel is here?" })
        {
            double[] words = Searches.ByWords(question), meaning = await Searches.ByMeaningAsync(question);
            Console.WriteLine($"{question}\n   words  : {Searches.Best(words)}");
            var top = Searches.Pages.Zip(meaning).OrderByDescending(x => x.Second).Take(2);
            Console.WriteLine($"   meaning: {string.Join(" | ", top.Select(t => $"{t.First.Split(':')[0]} {t.Second:0.000}"))}");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "1") await EachAlone.RunAsync();
```

```powershell
dotnet run -- 1
```

Output:

```text
Status of ORD-1021 please
   words  : Order ORD-1021
   meaning: Order ORD-1001 0.627 | Order ORD-1021 0.627
I want a refund
   words  : (nothing)
   meaning: Returns 0.571 | Payment 0.441
How long until my parcel is here?
   words  : (nothing)
   meaning: Delivery 0.747 | Returns 0.599
```

**Read the output.** For the order question, the semantic search puts the **wrong order** first. All order numbers look almost the same on the map of meaning. The word search has no doubt. For the refund it is the other way round: the page does not contain this word, and only the semantic search finds it.

### Step 3 – Why you cannot simply add

> **Concept.** The word score here is 0, 1, 2 or more. The cosine goes from about 0.3 to 0.8. If you add them, the larger scale always wins. First bring both to the **same scale** from 0 to 1 (**min-max normalisation**), and then use a **weight**.

**Create:** `Weights.cs`

```csharp
public static class Weights
{
    private static double[] Scale(double[] s)                             // the worst becomes 0, the best becomes 1
    {
        double min = s.Min(), max = s.Max();
        return s.Select(x => max - min < 1e-9 ? 0 : (x - min) / (max - min)).ToArray();
    }

    public static async Task RunAsync()
    {
        const string question = "My kettle broke after a year";
        double[] words = Searches.ByWords(question), meaning = await Searches.ByMeaningAsync(question);
        double[] w = Scale(words), m = Scale(meaning);

        Console.WriteLine($"{"page",-16} words  meaning | scaled: words meaning | sum of raw");
        for (int i = 0; i < Searches.Pages.Length; i++)
            Console.WriteLine($"{Searches.Pages[i].Split(':')[0],-16} {words[i],5:0} {meaning[i],8:0.000} | {w[i],13:0.00} {m[i],7:0.00} | {words[i] + meaning[i],7:0.000}");

        foreach (double weight in new[] { 0.0, 0.5, 1.0 })
            Console.WriteLine($"weight of words {weight:0.0} -> {Searches.Best(w.Zip(m, (a, b) => weight * a + (1 - weight) * b).ToArray())}");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "2") await Weights.RunAsync();
```

```powershell
dotnet run -- 2
```

Output:

```text
page             words  meaning | scaled: words meaning | sum of raw
Order ORD-1001       0    0.415 |          0.00    0.18 |   0.415
Order ORD-1002       1    0.570 |          1.00    0.56 |   1.570
Order ORD-1010       0    0.369 |          0.00    0.07 |   0.369
Order ORD-1021       0    0.395 |          0.00    0.14 |   0.395
Returns              0    0.421 |          0.00    0.20 |   0.421
Warranty             0    0.755 |          0.00    1.00 |   0.755
Delivery             0    0.356 |          0.00    0.04 |   0.356
Payment              0    0.338 |          0.00    0.00 |   0.338
weight of words 0.0 -> Warranty
weight of words 0.5 -> Order ORD-1002
weight of words 1.0 -> Order ORD-1002
```

In the column "sum of raw", one matching word (1 point) is worth more than the best meaning (less than 1 point). So the order that contains the word *kettle* wins, although the customer asks about a guarantee. After scaling, both have the same influence, and the **weight** decides. The best weight depends on your data, so you must test it.

### Step 4 – Merge by rank

> **Concept – RRF (Reciprocal Rank Fusion).** Forget the scores and look only at the **place** in each list. A page gets `1 / (60 + place)` points from each list. Being near the top in *both* lists wins. There is nothing to scale and no weight to find. That is why many products, for example Azure AI Search, use it.

**Create:** `Rrf.cs`

```csharp
public static class Rrf
{
    // Only pages with a score above 0 take part in a list.
    public static double[] Merge(params double[][] lists)
    {
        double[] points = new double[lists[0].Length];
        foreach (double[] scores in lists)
        {
            int[] order = Enumerable.Range(0, scores.Length).Where(i => scores[i] > 0).OrderByDescending(i => scores[i]).ToArray();
            for (int place = 0; place < order.Length; place++) points[order[place]] += 1.0 / (60 + place + 1);
        }
        return points;
    }

    public static async Task RunAsync()
    {
        const string question = "kettle guarantee in years";
        double[] words = Searches.ByWords(question), meaning = await Searches.ByMeaningAsync(question), rrf = Merge(words, meaning);
        int Place(double[] s, int i) => s[i] <= 0 ? 0 : 1 + s.Count(x => x > s[i]);
        Console.WriteLine($"{"page",-16} place words  place meaning  points");
        foreach (int i in Enumerable.Range(0, rrf.Length).OrderByDescending(i => rrf[i]))
            Console.WriteLine($"{Searches.Pages[i].Split(':')[0],-16} {(Place(words, i) is 0 ? "-" : Place(words, i)),11} {Place(meaning, i),14} {rrf[i],7:0.0000}");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "3") await Rrf.RunAsync();
```

```powershell
dotnet run -- 3
```

Output:

```text
page             place words  place meaning  points
Warranty                   1              1  0.0328
Order ORD-1002             2              2  0.0323
Returns                    -              3  0.0159
Payment                    -              4  0.0156
Order ORD-1001             -              5  0.0154
Delivery                   -              6  0.0152
Order ORD-1021             -              7  0.0149
Order ORD-1010             -              8  0.0147
```

You can check the points with a calculator: place 1 in both lists gives 1/61 + 1/61 = 0.0328. The number 60 is a common choice. It makes the difference between place 1 and place 2 small, so that no single list can dominate.

### Step 5 – All variants, side by side

> **Concept.** A single example proves nothing. Write down several questions with the expected page, and count how often each search is right. Then you see what the merging brings, and what it costs.

**Create:** `SideBySide.cs`

```csharp
public static class SideBySide
{
    public static async Task RunAsync()
    {
        (string Question, string Expected)[] tests =
        [
            ("ORD-1002", "Order ORD-1002"), ("Status of ORD-1021 please", "Order ORD-1021"),
            ("What happened to order ORD-1010?", "Order ORD-1010"), ("I want a refund", "Returns"),
            ("How long until my parcel is here?", "Delivery"), ("Can I pay with Visa?", "Payment"),
            ("It stopped working after a year", "Warranty")
        ];
        int w = 0, m = 0, h = 0, r = 0;
        Console.WriteLine($"{"question",-34} words meaning hybrid hybrid+rule");
        foreach (var (question, expected) in tests)
        {
            double[] words = Searches.ByWords(question), meaning = await Searches.ByMeaningAsync(question);
            bool a = Searches.Best(words) == expected, b = Searches.Best(meaning) == expected, c = Searches.Best(Rrf.Merge(words, meaning)) == expected;
            // Rule: if the question contains an order number, trust only the word search.
            bool hasCode = System.Text.RegularExpressions.Regex.IsMatch(question, @"ORD-\d{4}");
            bool d = hasCode ? a : c;
            w += a ? 1 : 0; m += b ? 1 : 0; h += c ? 1 : 0; r += d ? 1 : 0;
            Console.WriteLine($"{question,-34} {(a ? "OK" : "-"),5} {(b ? "OK" : "-"),7} {(c ? "OK" : "-"),6} {(d ? "OK" : "-"),11}");
        }
        Console.WriteLine($"{"correct",-34} {w,5} {m,7} {h,6} {r,11}");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "4") await SideBySide.RunAsync();
```

```powershell
dotnet run -- 4
```

Output:

```text
question                           words meaning hybrid hybrid+rule
ORD-1002                              OK      OK     OK          OK
Status of ORD-1021 please             OK       -     OK          OK
What happened to order ORD-1010?      OK       -      -          OK
I want a refund                        -      OK     OK          OK
How long until my parcel is here?      -      OK     OK          OK
Can I pay with Visa?                   -      OK     OK          OK
It stopped working after a year        -      OK      -           -
correct                                3       5      5           6
```

**Read the output.** Hybrid search is no magic. In our run it repaired one order question and lost another one:

- "What happened to order ORD-1010?": the word *order* is in every order page, so all of them get points from the word list. RRF looks only at places and does not see that an exact number is a much stronger sign.
- "It stopped **working** after a year": the word search was misled by "3 **working** days".

The last column adds one simple rule in C#: *a question with an order number goes to the word search*. This rule costs nothing and helps more than any tuning. Look at your failed questions first, and then choose the solution.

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

if (only is "all" or "1") await EachAlone.RunAsync();
if (only is "all" or "2") await Weights.RunAsync();
if (only is "all" or "3") await Rrf.RunAsync();
if (only is "all" or "4") await SideBySide.RunAsync();
```

## 6. Expected Output

The word search is the same everywhere. The other columns depend on the embedding model.

| | Weights | RRF |
|---|---|---|
| Needs scaling | Yes | No |
| Settings to find | The weight | Almost none |
| Uses how *much* better a result is | Yes | No |
| Start with | | **RRF** |

## 7. Verification

1. Part 1: compare the two order scores of the semantic search.
2. Part 2: with weight 0.0 and 1.0, only one search decides.
3. Part 3: calculate the points of the first page by hand.
4. **Try it.** Add your own question to part 4, and write down your expectation first.
5. **Think.** In which kind of shop would you give words a high weight? (Where customers search by part numbers.)

**Key takeaways**

- Words are strong at codes and names, meaning is strong at descriptions.
- Never add scores with different scales.
- RRF merges by place, and is a good start without tuning.

Next: [Lab 10 – Comparing Keyword Search and Semantic Search](10-Comparing-Keyword-Search-And-Semantic-Search.md)
