# Lab 03 – Understanding Cosine Similarity and Vector Distance

## 1. Context

Two embeddings can be compared in more than one way.

- **Cosine similarity** measures the angle between vectors. `1.0` means the same direction.
- **Euclidean distance** measures straight-line distance. A smaller value means closer vectors.

This lab computes both scores for Northwind Retail product vectors.

## 2. Goal

Create a .NET 10 console application named `SimilarityScores`.

When the application runs, it must print cosine similarity and Euclidean distance for the tea pair and the tea-mug pair. The tea pair must have the higher cosine similarity and the lower distance.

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
float[] teaAgain = [0.88f, 0.12f, 0.04f];
float[] mug = [0.10f, 0.85f, 0.20f];

Print("tea vs tea-query", tea, teaAgain);
Print("tea vs mug", tea, mug);

static void Print(string label, float[] left, float[] right)
{
    Console.WriteLine($"{label} cosine {Cosine(left, right):0.000}");
    Console.WriteLine($"{label} distance {Distance(left, right):0.000}");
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

The exact scores are:

```text
tea vs tea-query cosine 1.000
tea vs tea-query distance 0.030
tea vs mug cosine 0.232
tea vs mug distance 1.107
```

Small rounding differences are acceptable. The tea pair must score as more similar.

## 7. Verification

1. Confirm the tea pair has the higher cosine similarity.
2. Confirm the tea pair has the lower Euclidean distance.
3. Replace `mug` with the same values as `tea` and confirm cosine becomes about `1.000`.
4. Restore the original mug vector.
