# Lab 03 – Understanding Cosine Similarity and Vector Distance

## 1. Context

Two texts are now two vectors. How do you say in **one number** how similar they are? There are three common ways:

| Measure | Question | Best value |
|---|---|---|
| **Cosine similarity** | Do both arrows point in the same **direction**? | High (1 = same direction) |
| **Euclidean distance** | How far apart are the **ends** of the arrows? | Low (0 = same place) |
| **Dot product** | Direction **and** length together | High |

> **Concept – arrows.** Draw each vector as an arrow from the centre of a sheet of paper. Two people point at the same star. One has a long arm and the other a short one. The **direction** is the same (cosine = 1), but their fingertips are apart (distance > 0).

In embeddings, the direction carries the meaning. That is why cosine similarity is the usual choice.

## 2. Goal

- Calculate all three measures by yourself.
- See when they give different answers.
- Understand normalisation, and why it makes them agree.
- Avoid the typical mistakes: wrong sort order, zero vectors, different lengths.

## 3. Prerequisites

- .NET 10 SDK (`dotnet --version` prints `10.0.x`)
- PowerShell or another terminal

Nothing else. This lab does not call a model, needs no API key, and prints the same result every time.

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module08\Lab03
cd C:\LearnPath\Module08\Lab03
dotnet new console -n SimilarityMeasures -f net10.0
cd SimilarityMeasures
```

**Replace the entire file:** `Program.cs`

```csharp
// dotnet run        -> runs every part
// dotnet run -- 2   -> runs only part 2
Console.OutputEncoding = System.Text.Encoding.UTF8;   // show é, ₹ and emoji correctly
string only = args.FirstOrDefault() ?? "all";
```

Each step below adds one small file (one idea) and one line here, so you can run the ideas one at a time.

### Step 2 – The three measures

> **Concept.** The **dot product** multiplies the numbers in pairs and adds the results. The **length** of an arrow comes from Pythagoras. **Cosine** is the dot product divided by both lengths, so only the direction is left. **Distance** measures the straight line between the two ends.

**Create:** `Measures.cs`

```csharp
public static class Measures
{
    public static double Dot(double[] a, double[] b) => a.Zip(b, (x, y) => x * y).Sum();          // multiply pairs, add them
    public static double Length(double[] a) => Math.Sqrt(Dot(a, a));                               // Pythagoras
    public static double Cosine(double[] a, double[] b) => Dot(a, b) / (Length(a) * Length(b));    // remove the influence of the length
    public static double Distance(double[] a, double[] b) => Math.Sqrt(a.Zip(b, (x, y) => (x - y) * (x - y)).Sum());

    public static Task RunAsync()
    {
        double[] start = [3, 4];
        Console.WriteLine($"{"compared with [3, 4]",-26} {"cosine",7} {"distance",9} {"dot",6}");
        foreach (var (label, v) in new (string, double[])[]
        {
            ("the same [3, 4]", [3, 4]),
            ("twice as long [6, 8]", [6, 8]),
            ("a little different [4, 3]", [4, 3]),
            ("right angle [-4, 3]", [-4, 3]),
            ("opposite [-3, -4]", [-3, -4])
        })
            Console.WriteLine($"{label,-26} {Cosine(start, v),7:0.00} {Distance(start, v),9:0.00} {Dot(start, v),6:0}");
        return Task.CompletedTask;
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "1") await Measures.RunAsync();
```

```powershell
dotnet run -- 1
```

Output:

```text
compared with [3, 4]        cosine  distance    dot
the same [3, 4]               1.00      0.00     25
twice as long [6, 8]          1.00      5.00     50
a little different [4, 3]     0.96      1.41     24
right angle [-4, 3]           0.00      7.07      0
opposite [-3, -4]            -1.00     10.00    -25
```

**Read the output.** Look at the second line. For cosine, `[6, 8]` is *identical* to `[3, 4]`: same direction. For distance, it is far away. Cosine always lies between -1 and 1: 1 = same direction, 0 = nothing in common, -1 = opposite.

> With real embeddings you will rarely see negative values. Even unrelated texts often score 0.3 to 0.5. And two *opposite statements* ("hot" and "not hot") do **not** point in opposite directions, because they are about the same topic.

### Step 3 – When the measures disagree

> **Concept.** Imagine that you simply count words. A long article about tea has large numbers, and a short note about tea has small ones. The **topic** is the same, only the amount of text differs.

**Create:** `Disagree.cs`

```csharp
public static class Disagree
{
    public static Task RunAsync()
    {
        //                word counts:   tea, tax
        double[] question = [1, 0];
        Dictionary<string, double[]> texts = new()
        {
            ["long article about tea"] = [40, 2],
            ["short note about tax"] = [0, 1],
            ["long article about tax, tea 1x"] = [50, 90]
        };
        void Show(string name, IEnumerable<KeyValuePair<string, double[]>> order) =>
            Console.WriteLine($"{name,-9} 1st: {string.Join("  2nd: ", order.Take(2).Select(t => t.Key))}");

        Show("cosine", texts.OrderByDescending(t => Measures.Cosine(question, t.Value)));
        Show("distance", texts.OrderBy(t => Measures.Distance(question, t.Value)));
        Show("dot", texts.OrderByDescending(t => Measures.Dot(question, t.Value)));
        return Task.CompletedTask;
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "2") await Disagree.RunAsync();
```

```powershell
dotnet run -- 2
```

Output:

```text
cosine    1st: long article about tea  2nd: long article about tax, tea 1x
distance  1st: short note about tax  2nd: long article about tea
dot       1st: long article about tax, tea 1x  2nd: long article about tea
```

**What changed?** The question is about tea. Only **cosine** puts the tea article first. The distance prefers the short tax note, because it is short like the question. The dot product prefers the tax article, because it is long.

### Step 4 – Normalise, and everybody agrees

> **Concept – normalisation.** Divide each number by the length of the vector. The direction stays, and the length becomes 1. Now all three measures give the **same order**. Many embedding models already return vectors of length 1. The dot product is then the fastest choice, because it needs the fewest steps.

**Create:** `Normalised.cs`

```csharp
public static class Normalised
{
    private static double[] Normalise(double[] v) { double l = Measures.Length(v); return v.Select(x => x / l).ToArray(); }

    public static Task RunAsync()
    {
        double[] question = Normalise([1, 0]);
        Dictionary<string, double[]> texts = new() { ["tea article"] = [40, 2], ["tax note"] = [0, 1], ["tax article"] = [50, 90] };
        foreach (var (name, vector) in texts)
        {
            double[] v = Normalise(vector);
            Console.WriteLine($"{name,-12} length {Measures.Length(vector),6:0.0} -> {Measures.Length(v):0.0} | cosine {Measures.Cosine(question, v):0.00} | dot {Measures.Dot(question, v):0.00} | distance {Measures.Distance(question, v):0.00}");
        }
        return Task.CompletedTask;
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "3") await Normalised.RunAsync();
```

```powershell
dotnet run -- 3
```

Output:

```text
tea article  length   40.0 -> 1.0 | cosine 1.00 | dot 1.00 | distance 0.05
tax note     length    1.0 -> 1.0 | cosine 0.00 | dot 0.00 | distance 1.41
tax article  length  103.0 -> 1.0 | cosine 0.49 | dot 0.49 | distance 1.01
```

Cosine and dot are now the same number, and the smallest distance belongs to the highest cosine.

### Step 5 – Typical mistakes

> **Concept.** These mistakes cause no crash. The program runs and returns wrong results. That is why you should see them once.

**Create:** `Mistakes.cs`

```csharp
public static class Mistakes
{
    private static double SafeCosine(double[] a, double[] b)
    {
        if (a.Length != b.Length) throw new ArgumentException($"{a.Length} and {b.Length} numbers: these are two different models");
        double length = Measures.Length(a) * Measures.Length(b);
        return length == 0 ? throw new ArgumentException("a vector with only zeros has no direction") : Measures.Dot(a, b) / length;
    }

    public static Task RunAsync()
    {
        // 1. Sorting in the wrong direction
        Dictionary<string, double[]> texts = new() { ["tea"] = [1, 0.1], ["tax"] = [0, 1] };
        double[] question = [1, 0];
        Console.WriteLine($"distance, largest first : {texts.MaxBy(t => Measures.Distance(question, t.Value)).Key}   <- wrong: a large distance means NOT similar");
        Console.WriteLine($"distance, smallest first: {texts.MinBy(t => Measures.Distance(question, t.Value)).Key}");

        // 2. Vectors that cannot be compared
        Console.WriteLine($"zero vector without check: {Measures.Cosine([0, 0], [1, 0])}");
        foreach (var (a, b) in new (double[], double[])[] { ([0, 0], [1, 0]), ([1, 0], [1, 0, 0]) })
            try { SafeCosine(a, b); } catch (ArgumentException ex) { Console.WriteLine($"with check: {ex.Message}"); }

        // 3. "Distance" in databases is often 1 - cosine
        Console.WriteLine($"cosine similarity {Measures.Cosine([1, 0], [1, 0.1]):0.000} = cosine distance {1 - Measures.Cosine([1, 0], [1, 0.1]):0.000}");
        return Task.CompletedTask;
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "4") await Mistakes.RunAsync();
```

```powershell
dotnet run -- 4
```

Output:

```text
distance, largest first : tax   <- wrong: a large distance means NOT similar
distance, smallest first: tea
zero vector without check: NaN
with check: a vector with only zeros has no direction
with check: 2 and 3 numbers: these are two different models
cosine similarity 0.995 = cosine distance 0.005
```

`NaN` means "not a number". It causes no error, and every comparison with it is false, so your sorting becomes strange. The last line is important for Labs 05 and 07: databases often return the cosine **distance**, where *small* is good.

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

if (only is "all" or "1") await Measures.RunAsync();
if (only is "all" or "2") await Disagree.RunAsync();
if (only is "all" or "3") await Normalised.RunAsync();
if (only is "all" or "4") await Mistakes.RunAsync();
```

## 6. Expected Output

This lab calls no model, so your output should match exactly.

| Situation | Choose |
|---|---|
| Text embeddings, not sure | Cosine |
| Vectors have length 1, speed matters | Dot product |
| The model page recommends something | That |

## 7. Verification

1. Part 1: `[6, 8]` has cosine 1.00 and a distance of 5.00.
2. Part 2: only cosine finds the tea article.
3. Part 4: the zero vector gives `NaN` without a check.
4. **Try it.** Calculate the cosine of `[1, 1]` and `[1, 0]` on paper, then with the code. (0.71)
5. **Think.** Your search returns the *least* fitting products first. What do you check? (The sort order: similarity or distance?)

**Key takeaways**

- Cosine compares directions, and the direction is the meaning.
- With normalised vectors, all measures give the same order.
- Know if your number is a similarity (high is good) or a distance (low is good).

Next: [Lab 04 – Implementing Semantic Search](04-Implementing-Semantic-Search.md)
