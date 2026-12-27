# Lab 01 – Understanding Vector Embeddings

## 1. Context

A **vector embedding** is a list of numbers that represents text. The sentence `Northwind Retail order for masala tea` becomes a vector. A similar sentence lands near that vector. An unrelated sentence lands farther away.

This lab does not call a model. It uses small hand-written vectors for `SKU-TEA` and `SKU-MUG` so you can see length, dimension, nearest-neighbor choice, and corner cases in C#.

## 2. Goal

Create a .NET 10 console application named `EmbeddingBasics`.

When the application runs, it must print the tea-query result, the mug-query result, and the empty-query corner case.

## 3. Prerequisites

- .NET 10 SDK
- PowerShell or another terminal

```powershell
dotnet --version
```

This lab is self-contained.

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module08\Lab01
cd C:\LearnPath\Module08\Lab01
dotnet new console -n EmbeddingBasics -f net10.0
cd EmbeddingBasics
```

### Step 2 – Replace Program.cs

```csharp
float[] tea = [0.90f, 0.10f, 0.05f];
float[] mug = [0.10f, 0.85f, 0.20f];

Console.WriteLine($"tea dimensions {tea.Length}");
Console.WriteLine($"mug dimensions {mug.Length}");

PrintNearest("tea-query", [0.88f, 0.12f, 0.04f], tea, mug);
PrintNearest("mug-query", [0.12f, 0.80f, 0.18f], tea, mug);
PrintNearest("empty-query", [0.00f, 0.00f, 0.00f], tea, mug);

static void PrintNearest(string name, float[] query, float[] tea, float[] mug)
{
    if (query.All(value => value == 0f))
    {
        Console.WriteLine($"{name}: rejected empty vector");
        return;
    }

    string nearest = Distance(query, tea) < Distance(query, mug) ? "SKU-TEA" : "SKU-MUG";
    Console.WriteLine($"nearest to {name}: {nearest}");
}

static double Distance(float[] left, float[] right)
{
    if (left.Length != right.Length)
    {
        throw new InvalidOperationException("Vector dimensions must match.");
    }

    double sum = 0;
    for (int i = 0; i < left.Length; i++)
    {
        double diff = left[i] - right[i];
        sum += diff * diff;
    }

    return Math.Sqrt(sum);
}
```

### Step 3 – Build

```powershell
dotnet build
```

## 5. Execution

```powershell
dotnet run
```

## 6. Expected Output

```text
tea dimensions 3
mug dimensions 3
nearest to tea-query: SKU-TEA
nearest to mug-query: SKU-MUG
empty-query: rejected empty vector
```

## 7. Verification

1. Confirm both catalog vectors have dimension 3.
2. Confirm the tea query returns `SKU-TEA`.
3. Confirm the mug query returns `SKU-MUG`.
4. Confirm the zero vector is rejected.
5. Temporarily compare a 2-value query with a 3-value product vector and confirm the application throws `Vector dimensions must match.`
6. Restore the original queries.
