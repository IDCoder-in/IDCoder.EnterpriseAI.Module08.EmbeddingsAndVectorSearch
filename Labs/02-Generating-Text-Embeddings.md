# Lab 02 – Generating Text Embeddings

## 1. Context

Nobody writes hundreds of numbers by hand. An **embedding model** reads a text and returns its vector.

> **Concept – not a chat model.** A chat model *writes text*. An embedding model *returns numbers*. It is smaller, faster and cheaper, and it cannot answer questions.

```text
"Masala tea with ginger" ─▶ embedding model ─▶ [0.041, 0.036, -0.152, ...]
```

Creating an embedding is one line of code. The difficult question is: **which text do you give to the model?** The result of your search depends more on this than on the code. That is the main topic of this lab.

## 2. Goal

- Create an embedding and look at it.
- Compare good and bad input texts for the same product.
- See what happens when one text contains too many topics.
- Use the task prefixes of a model.
- Check the input before the call.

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
mkdir C:\LearnPath\Module08\Lab02
cd C:\LearnPath\Module08\Lab02
dotnet new console -n TextEmbeddings -f net10.0
cd TextEmbeddings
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

### Step 2 – One text, one vector

> **Concept.** You send a text and receive a list of numbers. The length of the list depends on the **model**, not on the text. The same model gives the same numbers for the same text.

**Create:** `FirstEmbedding.cs`

```csharp
public static class FirstEmbedding
{
    public static async Task RunAsync()
    {
        foreach (string text in new[] { "tea", "Masala tea with ginger and cardamom, 250 g pack" })
        {
            float[] v = await Embed.TextAsync(text);
            Console.WriteLine($"{text}\n   {v.Length} numbers: [{string.Join(", ", v.Take(4).Select(n => n.ToString("0.000")))}, ...]");
        }
        float[] a = await Embed.TextAsync("tea"), b = await Embed.TextAsync("tea");
        Console.WriteLine($"same text twice: {(Embed.Cosine(a, b) > 0.9999 ? "same vector" : "different vectors")}");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "1") await FirstEmbedding.RunAsync();
```

```powershell
dotnet run -- 1
```

Output:

```text
tea
   768 numbers: [-0.007, 0.081, -0.181, 0.000, ...]
Masala tea with ginger and cardamom, 250 g pack
   768 numbers: [0.004, 0.083, -0.170, 0.017, ...]
same text twice: same vector
```

A word and a sentence get the **same number of values**. The same text gives the same vector, so you can calculate it once and store it.

### Step 3 – Which text describes a product best?

> **Concept.** The model knows only what you send. A code such as `SKU-4711` has no meaning for it. Describe the product as a person would.

**Create:** `WhatToEmbed.cs`

```csharp
public static class WhatToEmbed
{
    public static async Task RunAsync()
    {
        float[] question = await Embed.TextAsync("a present for somebody who loves hot drinks");
        foreach (var (label, text) in new[]
        {
            ("only the code", "SKU-4711"),
            ("code and price", "SKU-4711 | 12.50 | 250 | WH-NORTH"),
            ("name", "Masala tea"),
            ("name and description", "Masala tea. A spiced hot drink with ginger and cardamom. A nice gift for tea lovers.")
        })
            Console.WriteLine($"{Embed.Cosine(question, await Embed.TextAsync(text)):0.000}  {label}");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "2") await WhatToEmbed.RunAsync();
```

```powershell
dotnet run -- 2
```

Output:

```text
0.350  only the code
0.285  code and price
0.500  name
0.767  name and description
```

It is always the same product. Compare the scores: the better the text describes *what it is and what it is for*, the closer it comes to the question. Keep codes and prices in **separate fields** of your database.

### Step 4 – One topic for each vector

> **Concept.** A vector is **one** point. If a text has five topics, the point lands somewhere between them and is not really close to any of them. That is why long documents are cut into parts (**chunks**, Module 09).

**Create:** `OneTopic.cs`

```csharp
public static class OneTopic
{
    public static async Task RunAsync()
    {
        const string returns = "You can send products back within 14 days and get your money back.";
        const string mixed = "Our company was founded in 1998. We have 40 employees. " + returns +
            " Our office has a garden. The coffee machine is on the second floor. We support a local football club.";

        float[] question = await Embed.TextAsync("How do I get a refund?");
        Console.WriteLine($"{Embed.Cosine(question, await Embed.TextAsync(returns)):0.000}  only the returns rule");
        Console.WriteLine($"{Embed.Cosine(question, await Embed.TextAsync(mixed)):0.000}  the same rule inside a text with many topics");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "3") await OneTopic.RunAsync();
```

```powershell
dotnet run -- 3
```

Output:

```text
0.583  only the returns rule
0.518  the same rule inside a text with many topics
```

Both texts contain the complete answer. In the mixed text it is diluted, like a drop of juice in a bucket of water.

### Step 5 – Task prefixes

> **Concept.** A question and its answer look different: *"When will it arrive?"* and *"Parcels take 3 days."* Some models are trained with a short **prefix** that says what the text is. For `nomic-embed-text` these are `search_query: ` and `search_document: `. OpenAI models need no prefix. Always read the page of your model.

**Create:** `Prefixes.cs`

```csharp
public static class Prefixes
{
    public static async Task RunAsync()
    {
        const string question = "I don't like it, can I get my money back?";
        string[] pages = ["You can send products back within 14 days.", "We accept card and bank transfer.", "Kettles have a guarantee of 2 years."];

        foreach (var (label, q, d) in new[] { ("without prefixes", "", ""), ("with prefixes", "search_query: ", "search_document: ") })
        {
            float[] v = await Embed.TextAsync(q + question);
            Console.WriteLine(label);
            foreach (string page in pages)
                Console.WriteLine($"   {Embed.Cosine(v, await Embed.TextAsync(d + page)):0.000}  {page}");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "4") await Prefixes.RunAsync();
```

```powershell
dotnet run -- 4
```

Output:

```text
without prefixes
   0.511  You can send products back within 14 days.
   0.452  We accept card and bank transfer.
   0.363  Kettles have a guarantee of 2 years.
with prefixes
   0.579  You can send products back within 14 days.
   0.502  We accept card and bank transfer.
   0.468  Kettles have a guarantee of 2 years.
```

Look at the distance between the correct page and the others. Prefixes change all scores a little. They help on average over many questions, not in each single case, so test it with your own data. One rule is strict: use the **same method** for all stored texts. Never mix texts with and without a prefix.

> The other labs of this LearnPath leave the prefixes out, so that the code also fits other models.

### Step 6 – Check the input

> **Concept.** The model accepts almost everything, also an empty line or HTML code. It returns a vector for it, and this useless vector later appears in your search results. So check and clean the text **before** the call.

**Create:** `CheckInput.cs`

```csharp
using System.Text.RegularExpressions;

public static class CheckInput
{
    public static (string? Text, string Note) Prepare(string? raw)
    {
        if (string.IsNullOrWhiteSpace(raw)) return (null, "rejected: empty");
        string text = Regex.Replace(raw, "<[^>]+>", " ");               // remove HTML tags
        text = Regex.Replace(text, @"\s+", " ").Trim();                 // one space instead of many
        if (!text.Any(char.IsLetter)) return (null, "rejected: no words");
        if (text.Length > 2000) return (null, "rejected: too long, split it into parts");
        return (text, text == raw ? "ok" : "cleaned");
    }

    public static async Task RunAsync()
    {
        foreach (string? raw in new[] { "Green tea", "<b>Green</b>   tea\n", "", "12345 ---", new string('x', 5000) })
        {
            var (text, note) = Prepare(raw);
            Console.WriteLine($"{note,-40} {(text is null ? "" : $"-> '{text}', {(await Embed.TextAsync(text)).Length} numbers")}");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "5") await CheckInput.RunAsync();
```

```powershell
dotnet run -- 5
```

Output:

```text
ok                                       -> 'Green tea', 768 numbers
cleaned                                  -> 'Green tea', 768 numbers
rejected: empty                          
rejected: no words                       
rejected: too long, split it into parts  
```

Many models cut a text that is too long **without telling you**. The end of the text is then missing in the vector. So check the length yourself. The exact limit is counted in tokens and depends on the model.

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

if (only is "all" or "1") await FirstEmbedding.RunAsync();
if (only is "all" or "2") await WhatToEmbed.RunAsync();
if (only is "all" or "3") await OneTopic.RunAsync();
if (only is "all" or "4") await Prefixes.RunAsync();
if (only is "all" or "5") await CheckInput.RunAsync();
```

## 6. Expected Output

The scores depend on the model. `nomic-embed-text` returns 768 numbers, OpenAI `text-embedding-3-small` 1,536.

| Do | Do not |
|---|---|
| Describe the product in words | Embed codes, prices, table rows |
| One topic for each text | A whole document in one vector |
| The same model and method for everything | Mix models or prefixes |

## 7. Verification

1. Part 2: the description has the highest score.
2. Part 3: the short text has the higher score.
3. Part 5: three inputs are rejected.
4. **Try it.** Embed "heißes Getränk" (German: hot drink) and compare it with "hot drink". `nomic-embed-text` was mainly trained with English. Then pull `bge-m3`, a model for many languages, change the model name in `Embed.cs`, and compare again.
5. **Think.** You improve the product descriptions. What must you do with the stored vectors? (Create them again.)

**Key takeaways**

- Creating a vector is easy. Choosing the text is the real work.
- One text, one topic.
- Clean the input, and stay with one model.

Next: [Lab 03 – Understanding Cosine Similarity and Vector Distance](03-Understanding-Cosine-Similarity-And-Vector-Distance.md)
