# Cosmos DB

```
dotnet add package Ephemerally.Azure.Cosmos
```

## Database

```csharp
// Create a new ephemeral database with a random name
await using var randomDatabase = cosmosClient.CreateEphemeralDatabaseAsync();
```

```csharp
// Make an existing database ephemeral
Database existingDatabase = cosmosClient.GetDatabase("myCoolDatabase");
await using var ephemeralExistingDatabase.ToEphemeral();
```

## Container

```csharp
// Create a new ephemeral container with a random name
await using var randomContainer = cosmosDatabase.CreateEphemeralContainerAsync();
```

```csharp
// Make an existing container ephemeral
Container existingContainer = cosmosDatabase.GetContainer("myCoolContainer");
await using var ephemeralExistingContainer.ToEphemeral();
```