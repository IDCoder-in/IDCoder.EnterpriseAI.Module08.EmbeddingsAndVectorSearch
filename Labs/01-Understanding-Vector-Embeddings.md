# Lab 01 – Understanding Vector Embeddings

## 1. Context

A computer can compare numbers easily, but not meanings. A **vector embedding** solves this: it describes a text with a **list of numbers**, so that texts with a similar meaning get similar lists.

> **Concept – a place on a map.** Two numbers (latitude and longitude) describe where a city is. Paris and Brussels have similar numbers, because they are close. An embedding is a place on a *map of meaning*. "Tea" and "coffee" are neighbours, and "tax form" lives far away. A real map has 2 numbers for each place. A map of meaning has several hundred.

| Word | What it means here |
|---|---|
| **Vector** | A list of numbers, for example `[0.9, 0.1]` |
| **Dimension** | One position in the list |
| **Embedding** | A vector that describes meaning |

In this lab we write the numbers **by hand**, so that you can understand each one. In Lab 02 a model creates them.

## 2. Goal

- Compare numbers with and without meaning.
- Find the nearest neighbour with your own vectors.
- See why two or three dimensions are not enough.
- Combine vectors, for example to describe the taste of a customer.

## 3. Prerequisites

- .NET 10 SDK (`dotnet --version` prints `10.0.x`)
- PowerShell or another terminal

Nothing else. This lab does not call a model, needs no API key, and prints the same result every time.

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module08\Lab01
cd C:\LearnPath\Module08\Lab01
dotnet new console -n EmbeddingBasics -f net10.0
cd EmbeddingBasics
```

**Replace the entire file:** `Program.cs`

```csharp
// dotnet run        -> runs every part
// dotnet run -- 2   -> runs only part 2
Console.OutputEncoding = System.Text.Encoding.UTF8;   // show é, ₹ and emoji correctly
string only = args.FirstOrDefault() ?? "all";
```

Each step below adds one small file (one idea) and one line here, so you can run the ideas one at a time.

### Step 2 – Numbers without meaning, numbers with meaning

> **Concept.** You could simply number your products: tea = 1, mug = 2, tax form = 3. But then the mug is "closer" to the tax form than tea is, and that is nonsense. An **identifier** only gives a name. An **embedding** describes *properties*.

**Create:** `Meaning.cs`

```csharp
public static class Meaning
{
    // Distance: the length of the straight line between two points. Small = similar.
    public static double Distance(double[] a, double[] b) =>
        Math.Sqrt(a.Zip(b, (x, y) => (x - y) * (x - y)).Sum());

    public static Task RunAsync()
    {
        // WITHOUT meaning: just a number for each word
        Dictionary<string, double[]> ids = new() { ["coffee"] = [1], ["tax form"] = [2], ["tea"] = [3] };

        // WITH meaning:                 drinkable, hot, about money   (0 = not at all, 1 = very much)
        Dictionary<string, double[]> meaning = new()
        {
            ["coffee"]   = [1.0, 0.9, 0.1],
            ["tax form"] = [0.0, 0.0, 1.0],
            ["tea"]      = [1.0, 0.8, 0.1]
        };

        foreach (var (name, map) in new[] { ("ids", ids), ("meaning", meaning) })
            Console.WriteLine($"{name,-8} tea-coffee: {Distance(map["tea"], map["coffee"]):0.00}   tea-tax form: {Distance(map["tea"], map["tax form"]):0.00}");
        return Task.CompletedTask;
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "1") await Meaning.RunAsync();
```

```powershell
dotnet run -- 1
```

Output:

```text
ids      tea-coffee: 2.00   tea-tax form: 1.00
meaning  tea-coffee: 0.10   tea-tax form: 1.57
```

**What changed?** With plain ids, tea is nearer to the tax form than to coffee. With meaningful numbers, tea and coffee are neighbours.

### Step 3 – Find the nearest neighbour

> **Concept.** Searching with embeddings means: put the question on the same map, and look for the closest point. This is called **nearest neighbour search**, and it is the basis of all following labs.

**Create:** `Nearest.cs`

```csharp
public static class Nearest
{
    // drinkable, hot, holds liquid
    public static readonly Dictionary<string, double[]> Products = new()
    {
        ["masala tea"] = [1.0, 0.9, 0.0],
        ["iced lemonade"] = [1.0, 0.0, 0.0],
        ["mug"] = [0.0, 0.3, 1.0],
        ["blanket"] = [0.0, 0.6, 0.0]
    };

    public static Task RunAsync()
    {
        Dictionary<string, double[]> questions = new()
        {
            ["something warm to drink"] = [1.0, 0.8, 0.0],
            ["something cold to drink"] = [1.0, 0.1, 0.0],
            ["a cup"] = [0.0, 0.2, 0.9]
        };
        foreach (var (question, vector) in questions)
        {
            var sorted = Products.OrderBy(p => Meaning.Distance(vector, p.Value)).ToList();
            Console.WriteLine($"{question,-24} -> {string.Join(" | ", sorted.Select(p => $"{p.Key} {Meaning.Distance(vector, p.Value):0.00}"))}");
        }
        return Task.CompletedTask;
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "2") await Nearest.RunAsync();
```

```powershell
dotnet run -- 2
```

Output:

```text
something warm to drink  -> masala tea 0.10 | iced lemonade 0.80 | blanket 1.02 | mug 1.50
something cold to drink  -> iced lemonade 0.10 | masala tea 0.80 | blanket 1.12 | mug 1.43
a cup                    -> mug 0.14 | blanket 0.98 | iced lemonade 1.36 | masala tea 1.52
```

The word "cup" appears nowhere in the product list, and the mug is still found. The search compares **positions** and not letters.

### Step 4 – Why so many dimensions?

> **Concept.** Each dimension can express one difference. If a property has no dimension, the map cannot show it, and different things land on the same place.

**Create:** `MoreDimensions.cs`

```csharp
public static class MoreDimensions
{
    public static Task RunAsync()
    {
        //                          drinkable, hot
        double[] greenTea2 = [1.0, 0.9], coffee2 = [1.0, 0.9];
        //                          drinkable, hot, caffeine, bitter
        double[] greenTea4 = [1.0, 0.9, 0.3, 0.2], coffee4 = [1.0, 0.9, 1.0, 0.8];

        Console.WriteLine($"2 dimensions: distance green tea - coffee = {Meaning.Distance(greenTea2, coffee2):0.00} (no difference visible)");
        Console.WriteLine($"4 dimensions: distance green tea - coffee = {Meaning.Distance(greenTea4, coffee4):0.00}");
        return Task.CompletedTask;
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "3") await MoreDimensions.RunAsync();
```

```powershell
dotnet run -- 3
```

Output:

```text
2 dimensions: distance green tea - coffee = 0.00 (no difference visible)
4 dimensions: distance green tea - coffee = 0.92
```

Real embedding models use hundreds of dimensions, for example 768 or 1,536. They learned them from large amounts of text. Nobody named them, so you **cannot** read a single number as "hot" or "drinkable". Only the comparison has a meaning.

### Step 5 – Calculate with meaning

> **Concept.** Vectors are numbers, so you can calculate an **average**. The average of everything that a customer bought is a point in the middle of their taste. Look for neighbours there, and you have a simple recommendation.

**Create:** `Taste.cs`

```csharp
public static class Taste
{
    private static double[] Average(params double[][] vectors) =>
        Enumerable.Range(0, vectors[0].Length).Select(i => vectors.Average(v => v[i])).ToArray();

    public static Task RunAsync()
    {
        //                                     drinkable, hot, for children
        Dictionary<string, double[]> products = new()
        {
            ["black tea"] = [1.0, 0.9, 0.1], ["coffee"] = [1.0, 0.9, 0.0], ["hot chocolate"] = [1.0, 0.8, 0.9],
            ["apple juice"] = [1.0, 0.0, 0.8], ["toy train"] = [0.0, 0.0, 1.0]
        };
        foreach (string[] bought in new[] { new[] { "black tea" }, new[] { "apple juice", "toy train" } })
        {
            double[] taste = Average(bought.Select(b => products[b]).ToArray());
            string next = products.Where(p => !bought.Contains(p.Key)).MinBy(p => Meaning.Distance(taste, p.Value)).Key;
            Console.WriteLine($"bought {string.Join(" + ", bought),-24} -> recommend {next}");
        }
        return Task.CompletedTask;
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "4") await Taste.RunAsync();
```

```powershell
dotnet run -- 4
```

Output:

```text
bought black tea                -> recommend coffee
bought apple juice + toy train  -> recommend hot chocolate
```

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

if (only is "all" or "1") await Meaning.RunAsync();
if (only is "all" or "2") await Nearest.RunAsync();
if (only is "all" or "3") await MoreDimensions.RunAsync();
if (only is "all" or "4") await Taste.RunAsync();
```

## 6. Expected Output

This lab calls no model, so your output should match exactly.

| Idea | In one sentence |
|---|---|
| Embedding | A place on a map of meaning |
| Similar | Close together |
| Search | Find the nearest neighbours of the question |
| More dimensions | More differences can be expressed |

## 7. Verification

1. Part 1: only the second line puts tea next to coffee.
2. Part 2: "a cup" finds the mug.
3. **Try it.** Add "hot soup" to the products in part 2. Which numbers do you choose? Which question finds it?
4. **Try it.** In part 4, add a customer who bought coffee and black tea.
5. **Think.** Why can you not compare a vector with 3 numbers with a vector with 4 numbers? (They are places on two different maps.)

**Key takeaways**

- An embedding describes meaning with numbers.
- Similar meaning becomes a small distance.
- A single number says nothing. The comparison says everything.

Next: [Lab 02 – Generating Text Embeddings](02-Generating-Text-Embeddings.md)
