# Lab 07 – Implementing Vector Search Using Redis

## 1. Context

Redis Stack can store vectors and run KNN queries. This LearnPath uses a Redis Stack container on port `6380` so it does not collide with the plain Redis container on `6379`.

This lab stores `SKU-TEA` and `SKU-MUG` as Redis hashes and searches for `hot drink`.

## 2. Goal

Create a .NET 10 console application named `RedisVectorSearch`.

When Redis Stack is running, the application must print `SKU-TEA` as the nearest product for `hot drink`.

## 3. Prerequisites

- .NET 10 SDK
- Docker Desktop
- An OpenAI API key, or Ollama with `nomic-embed-text`
- PowerShell or another terminal

```powershell
dotnet --version
docker start learnpath-redis-stack
docker start learnpath-ollama
```

If the Redis Stack container does not exist yet:

```powershell
docker run -d --name learnpath-redis-stack -p 6380:6379 redis/redis-stack-server:latest
```

This lab is self-contained.

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module08\Lab07
cd C:\LearnPath\Module08\Lab07
dotnet new console -n RedisVectorSearch -f net10.0
cd RedisVectorSearch
dotnet add package NRedisStack --version 1.9.0
dotnet add package Microsoft.Extensions.AI --version 11.1.0
dotnet add package Microsoft.Extensions.AI.OpenAI --version 11.1.0
```

### Step 2 – Replace Program.cs

```csharp
using System.ClientModel;
using Microsoft.Extensions.AI;
using NRedisStack;
using NRedisStack.RedisStackCommands;
using NRedisStack.Search;
using NRedisStack.Search.Literals.Enums;
using OpenAI;
using OpenAI.Embeddings;
using StackExchange.Redis;

IEmbeddingGenerator<string, Embedding<float>> generator = CreateGenerator();
float[] tea = (await generator.GenerateAsync("masala tea hot drink beverage")).Vector.ToArray();
float[] mug = (await generator.GenerateAsync("ceramic mug cup kitchenware")).Vector.ToArray();
float[] query = (await generator.GenerateAsync("hot drink")).Vector.ToArray();

ConnectionMultiplexer redis = await ConnectionMultiplexer.ConnectAsync("localhost:6380");
IDatabase db = redis.GetDatabase();
ISearchCommands ft = db.FT();

try { ft.DropIndex("products"); } catch (RedisServerException) { }

Schema schema = new Schema()
    .AddTagField("sku")
    .AddHnswVectorField(
        "embedding",
        Schema.VectorField.VectorType.FLOAT32,
        tea.Length,
        Schema.VectorField.VectorDistanceMetric.CosineDistance);

ft.Create(
    "products",
    new FTCreateParams().On(IndexDataType.HASH).Prefix("product:"),
    schema);

db.HashSet("product:SKU-TEA", [new HashEntry("sku", "SKU-TEA"), new HashEntry("embedding", ToBytes(tea))]);
db.HashSet("product:SKU-MUG", [new HashEntry("sku", "SKU-MUG"), new HashEntry("embedding", ToBytes(mug))]);

Query search = new Query("*=>[KNN 1 @embedding $vec AS score]")
    .AddParam("vec", ToBytes(query))
    .ReturnFields(["sku"])
    .SetSortBy("score")
    .Dialect(2);
SearchResult result = ft.Search("products", search);
Console.WriteLine($"Nearest: {result.Documents[0]["sku"]}");

static byte[] ToBytes(float[] values)
{
    byte[] bytes = new byte[values.Length * sizeof(float)];
    Buffer.BlockCopy(values, 0, bytes, 0, bytes.Length);
    return bytes;
}

static IEmbeddingGenerator<string, Embedding<float>> CreateGenerator()
{
    string? openAiKey = Environment.GetEnvironmentVariable("OPENAI_API_KEY");
    if (!string.IsNullOrWhiteSpace(openAiKey))
    {
        return new EmbeddingClient("text-embedding-3-small", openAiKey).AsIEmbeddingGenerator();
    }

    return new EmbeddingClient(
        model: "nomic-embed-text",
        credential: new ApiKeyCredential("ollama"),
        options: new OpenAIClientOptions { Endpoint = new Uri("http://localhost:11434/v1") })
        .AsIEmbeddingGenerator();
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
Nearest: SKU-TEA
```

## 7. Verification

1. Confirm the application prints `Nearest: SKU-TEA`.
2. Confirm Redis Stack is listening on port `6380`.
3. Change the query to `kitchen cup` and confirm the nearest product can become `SKU-MUG`.
4. Restore the original query.
