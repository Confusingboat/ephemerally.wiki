# Cosmos DB xUnit Fixtures
```
dotnet add package Ephemerally.Azure.Cosmos.Xunit
```

## Client Fixture

Use the default `CosmosEmulatorClientFixture` to connect to the emulator on the default port
```csharp
public class ClientFixtureUsageExampleTests(CosmosEmulatorClientFixture fixture)
    : IClassFixture<CosmosEmulatorClientFixture>
{
    [Fact]
    public void TestUsingClient()
    {
        // Do something with the client
        var db = fixture.Client.GetDatabase("myCoolDatabase");
    }
}
```

Use a customized fixture to use any `CosmosClient`
```csharp
public class ClientFixtureUsageExampleTests(CustomCosmosClientFixture fixture)
    : IClassFixture<CustomCosmosClientFixture >
{
    [Fact]
    public void TestUsingClient()
    {
        // Do something with the client
        var db = fixture.Client.GetDatabase("myCoolDatabase");
    }
}

public class CustomCosmosClientFixture : CosmosClientFixture
{
    protected override Task<CosmosClient> CreateSubjectAsync()
    {
        var client = new CosmosClient(
            "https://my-azure-cosmos-db-endpoint:443",
            new DefaultAzureCredential(),
            new CosmosClientOptions
            {
                TokenCredentialBackgroundRefreshInterval = TimeSpan.FromMinutes(3)
            });

        return Task.FromResult(client);
    }
}
```

## Database Fixture

Use the default `EphemeralCosmosDatabaseFixture`, which uses `CosmosEmulatorClientFixture` by default, to provide an ephemeral `Database` instance
```csharp
public class DatabaseFixtureUsageExampleTests(EphemeralCosmosDatabaseFixture fixture)
    : IClassFixture<EphemeralCosmosDatabaseFixture>
{
    [Fact]
    public async Task TestUsingDatabase()
    {
        // Ephemeral databases go nicely with ephemeral containers to keep tests isolated
        await using var container = await fixture.Database.CreateEphemeralContainerAsync();
    }
}
```

Combine with the `CustomCosmosClientFixture` from a previous example by passing the client fixture type
```csharp
public class CustomDatabaseFixtureWithCustomClientUsageExampleTests(EphemeralCosmosDatabaseFixture<CustomCosmosClientFixture>fixture)
    : IClassFixture<EphemeralCosmosDatabaseFixture<CustomCosmosClientFixture>>
{
    [Fact]
    public async Task TestUsingDatabase()
    {
        // Ephemeral databases go nicely with ephemeral containers to keep tests isolated
        await using var container = await fixture.Database.CreateEphemeralContainerAsync();
    }
}
```

or longhand with a custom database fixture
```csharp
public class CustomDatabaseFixtureWithCustomClientUsageExampleTests(CustomEphemeralDatabaseFixture fixture)
    : IClassFixture<CustomEphemeralDatabaseFixture>
{
    [Fact]
    public async Task TestUsingDatabase()
    {
        // Ephemeral databases go nicely with ephemeral containers to keep tests isolated
        await using var container = await fixture.Database.CreateEphemeralContainerAsync();
    }
}

public class CustomEphemeralDatabaseFixture() : EphemeralCosmosDatabaseFixture(new CustomCosmosClientFixture());
```

## Container Fixture

Use the default `EphemeralCosmosContainerFixture, which uses `EphemeralCosmosDatabaseFixture` by default, to provide an ephemeral `Container` instance
```csharp
public class ContainerFixtureUsageExampleTests(EphemeralCosmosContainerFixture fixture)
    : IClassFixture<EphemeralCosmosContainerFixture>
{
    [Fact]
    public async Task TestUsingContainer()
    {
        // Do something with the container
        await fixture.Container.CreateItemAsync(
            new
            {
                id = "12345",
                message = "Hello World!"
            });
    }
}
```