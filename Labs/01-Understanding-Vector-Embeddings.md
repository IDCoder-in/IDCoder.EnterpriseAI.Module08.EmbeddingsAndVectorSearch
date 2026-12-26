# Lab 01 – Understanding Vector Embeddings

## 1. Context

A **vector embedding** is a list of numbers that represents text. The sentence `Northwind Retail order for masala tea` becomes a vector. A similar sentence lands near that vector. An unrelated sentence lands farther away.

This lab does not call a model. It uses small hand-written vectors so you can see length, dimension, and a nearest-neighbor choice in C#.

## 2. Goal

Create a .NET 10 console application named `EmbeddingBasics`.

When the application runs, it must print:

```text
tea dimensions 3
mug dimensions 3
nearest to tea-query: SKU-TEA
```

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
float[] teaQuery = [0.88f, 0.12f, 0.04f];

Console.WriteLine($"tea dimensions {tea.Length}");
Console.WriteLine($"mug dimensions {mug.Length}");

string nearest = Distance(teaQuery, tea) < Distance(teaQuery, mug) ? "SKU-TEA" : "SKU-MUG";
Console.WriteLine($"nearest to tea-query: {nearest}");

static double Distance(float[] left, float[] right)
{
    double sum = 0;
    for (int i = 0; i < left.Length; i++)
    {
        double diff = left[i] - right[i];
        sum += diff * diff;
    }

    return Math.Sqrt(sum);
}
```

The tea query is close to the tea vector, so the nearest product is `SKU-TEA`.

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
```

## 7. Verification

1. Confirm both vectors have dimension 3.
2. Confirm the nearest product is `SKU-TEA`.
3. Change `teaQuery` to `[0.12f, 0.80f, 0.18f]` and confirm the nearest product becomes `SKU-MUG`.
4. Restore the original query.
