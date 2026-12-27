# Lab 03 – Understanding Cosine Similarity and Vector Distance

## 1. Context

Nearest-neighbor search needs a score. **Cosine similarity** is high when two vectors point in the same direction. **Euclidean distance** is low when two vectors sit close together.

This lab scores a tea query and a mug query against the catalog, then shows the corner case of a zero vector.

## 2. Goal

Create a .NET 10 console application named `SimilarityScores`.

The application must print cosine and distance scores for both queries. The tea query must rank `SKU-TEA` first. The zero-vector corner case must print `Zero vector: rejected`.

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
mkdir C:\LearnPath\Module08\Lab03
cd C:\LearnPath\Module08\Lab03
dotnet new console -n SimilarityScores -f net10.0
cd SimilarityScores
```

### Step 2 – Replace Program.cs

```csharp
float[] tea = [0.90f, 0.10f, 0.05f];
float[] mug = [0.10f, 0.85f, 0.20f];

Score("tea-query", [0.88f, 0.12f, 0.04f], tea, mug);
Score("mug-query", [0.12f, 0.80f, 0.18f], tea, mug);
Score("zero-query", [0.00f, 0.00f, 0.00f], tea, mug);

static void Score(string name, float[] query, float[] tea, float[] mug)
{
    if (query.All(value => value == 0f))
    {
        Console.WriteLine("Zero vector: rejected");
        return;
    }

    double teaCosine = Cosine(query, tea);
    double mugCosine = Cosine(query, mug);
    double teaDistance = Distance(query, tea);
    double mugDistance = Distance(query, mug);
    string nearest = teaCosine > mugCosine ? "SKU-TEA" : "SKU-MUG";

    Console.WriteLine($"{name} tea cosine {teaCosine:F3} distance {teaDistance:F3}");
    Console.WriteLine($"{name} mug cosine {mugCosine:F3} distance {mugDistance:F3}");
    Console.WriteLine($"{name} nearest {nearest}");
}

static double Cosine(float[] left, float[] right)
{
    double dot = 0;
    double leftNorm = 0;
    double rightNorm = 0;
    for (int i = 0; i < left.Length; i++)
    {
        dot += left[i] * right[i];
        leftNorm += left[i] * left[i];
        rightNorm += right[i] * right[i];
    }

    return dot / (Math.Sqrt(leftNorm) * Math.Sqrt(rightNorm));
}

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

### Step 3 – Build

```powershell
dotnet build
```

## 5. Execution

```powershell
dotnet run
```

## 6. Expected Output

The exact scores can vary slightly. The ranking must be:

```text
tea-query nearest SKU-TEA
mug-query nearest SKU-MUG
Zero vector: rejected
```

The tea query cosine with tea must be higher than the tea query cosine with mug.

## 7. Verification

1. Confirm the tea query ranks `SKU-TEA` first.
2. Confirm the mug query ranks `SKU-MUG` first.
3. Confirm the zero vector is rejected.
4. Confirm cosine and distance move in opposite directions for the winning product.
