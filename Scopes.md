# Scopes

Scopes provide isolated containers for scoped-lifetime services. Each scope maintains its own set of scoped service instances, which are disposed when the scope ends.

## Creating Scopes

Create a scope using `CreateScope()`:

```csharp
var container = new DependencyInjectionContainer();

container.Configure(c =>
{
    c.Export<PlayerInventory>().Lifestyle.Scoped();
});

using var scope = container.CreateScope();
var inventory = scope.Locate<PlayerInventory>();
```

## Scope Lifetime

Scoped services are created once per scope and reused within that scope:

```csharp
container.Configure(c =>
{
    c.Export<PlayerStats>().Lifestyle.Scoped();
});

using var scope = container.CreateScope();

var stats1 = scope.Locate<PlayerStats>();
var stats2 = scope.Locate<PlayerStats>();

// stats1 == stats2 (same instance within scope)
```

Different scopes get different instances:

```csharp
using var scope1 = container.CreateScope();
using var scope2 = container.CreateScope();

var stats1 = scope1.Locate<PlayerStats>();
var stats2 = scope2.Locate<PlayerStats>();

// stats1 != stats2 (different scopes)
```

## Scope Disposal

### Automatic Disposal

Scoped services implementing `IDisposable` are automatically disposed when the scope is disposed:

```csharp
public class DatabaseConnection : IDisposable
{
    public void Dispose()
    {
        Console.WriteLine("Connection closed");
    }
}

container.Configure(c =>
{
    c.Export<DatabaseConnection>().Lifestyle.Scoped();
});

using (var scope = container.CreateScope())
{
    var conn = scope.Locate<DatabaseConnection>();
    // Use connection...
} // "Connection closed" printed here
```

### Async Disposal

Scopes support `IAsyncDisposable` for async cleanup:

```csharp
public class AsyncResource : IAsyncDisposable
{
    public async ValueTask DisposeAsync()
    {
        await CleanupAsync();
    }
}

container.Configure(c =>
{
    c.Export<AsyncResource>().Lifestyle.Scoped();
});

await using (var scope = container.CreateScope())
{
    var resource = scope.Locate<AsyncResource>();
    // Use resource...
} // Async disposal happens here
```

### Checking Disposal State

```csharp
var scope = container.CreateScope();
Console.WriteLine(scope.IsDisposed); // false

scope.Dispose();
Console.WriteLine(scope.IsDisposed); // true
```

## Mixed Lifetimes in Scopes

Scopes can resolve services of any lifetime:

```csharp
container.Configure(c =>
{
    c.Export<GameEngine>().Lifestyle.Singleton();      // Shared globally
    c.Export<PlayerStats>().Lifestyle.Scoped();        // Per-scope
    c.Export<DamageCalculator>().Lifestyle.Transient(); // New each time
});

using var scope = container.CreateScope();

var engine = scope.Locate<GameEngine>();    // Same as container.Locate<GameEngine>()
var stats = scope.Locate<PlayerStats>();    // Scoped instance
var calc = scope.Locate<DamageCalculator>(); // New transient instance
```

### Lifetime Behavior Summary

| Lifetime | Resolved from Container | Resolved from Scope |
|----------|------------------------|---------------------|
| Singleton | Global instance | Same global instance |
| Scoped | Not available* | Per-scope instance |
| Transient | New instance | New instance |

*Resolving scoped services directly from the container is not recommended.

## Scoped Dependencies

Scoped services can depend on other scoped or singleton services:

```csharp
public class PlayerService
{
    private readonly ILogger _logger;              // Singleton - OK
    private readonly PlayerInventory _inventory;  // Scoped - OK

    public PlayerService(ILogger logger, PlayerInventory inventory)
    {
        _logger = logger;
        _inventory = inventory;
    }
}

container.Configure(c =>
{
    c.Export<ConsoleLogger>().As<ILogger>().Lifestyle.Singleton();
    c.Export<PlayerInventory>().Lifestyle.Scoped();
    c.Export<PlayerService>().Lifestyle.Scoped();
});
```

## Parameters in Scopes

All parameter injection methods work with scopes:

```csharp
container.Configure(c =>
{
    c.Export<PlayerSession>().Lifestyle.Scoped();
});

using var scope = container.CreateScope();

// DIParameter
var session = scope.Locate<PlayerSession>(
    DIParameter.Named("playerId", "player-123"));

// Positional
var session = scope.LocateWithPositionalParams<PlayerSession>("player-123");

// Named
var session = scope.LocateWithNamedParameters<PlayerSession>(
    ("playerId", "player-123"));

// Typed
var session = scope.LocateWithTypedParams<PlayerSession>("player-123");

// Single positional
var session = scope.Locate<PlayerSession>(0, "player-123");
```

## IScope Interface

The `IScope` interface provides the same resolution methods as the container:

```csharp
public interface IScope : IDisposable, IAsyncDisposable
{
    bool IsDisposed { get; }

    T Locate<T>();
    object Locate(Type type);
    T Locate<T>(params DIParameter[] parameters);
    T Locate<T>(int position, object value);
    T LocateWithPositionalParams<T>(params object[] parameters);
    T LocateWithNamedParameters<T>(params (string name, object value)[] parameters);
    T LocateWithTypedParams<T>(params object[] parameters);
}
```

## Common Patterns

### Per-Request Scope (Web Server)

```csharp
container.Configure(c =>
{
    c.Export<RequestContext>().Lifestyle.Scoped();
    c.Export<UserSession>().Lifestyle.Scoped();
    c.Export<DatabaseTransaction>().Lifestyle.Scoped();
});

async Task HandleRequest(HttpRequest request)
{
    await using var scope = container.CreateScope();

    var context = scope.Locate<RequestContext>();
    var session = scope.Locate<UserSession>();
    var transaction = scope.Locate<DatabaseTransaction>();

    try
    {
        await ProcessRequest(request, context);
        await transaction.CommitAsync();
    }
    catch
    {
        await transaction.RollbackAsync();
        throw;
    }
    // All scoped services disposed here
}
```

### Per-Player Scope (Game Server)

```csharp
public class GameServer
{
    private readonly DependencyInjectionContainer _container;
    private readonly Dictionary<PlayerId, IScope> _playerScopes = new();

    public void OnPlayerConnect(PlayerId playerId)
    {
        var scope = _container.CreateScope();
        _playerScopes[playerId] = scope;

        // Initialize player-specific services
        var inventory = scope.Locate<PlayerInventory>();
        var stats = scope.Locate<PlayerStats>();
        var quests = scope.Locate<PlayerQuests>();

        // These are unique to this player
    }

    public void OnPlayerDisconnect(PlayerId playerId)
    {
        if (_playerScopes.TryGetValue(playerId, out var scope))
        {
            scope.Dispose(); // Cleanup all player resources
            _playerScopes.Remove(playerId);
        }
    }

    public T GetPlayerService<T>(PlayerId playerId)
    {
        return _playerScopes[playerId].Locate<T>();
    }
}
```

### Unit of Work Pattern

```csharp
container.Configure(c =>
{
    c.Export<UnitOfWork>().Lifestyle.Scoped();
    c.Export<UserRepository>().Lifestyle.Scoped();
    c.Export<OrderRepository>().Lifestyle.Scoped();
});

public async Task ProcessOrder(OrderRequest request)
{
    await using var scope = container.CreateScope();

    var unitOfWork = scope.Locate<UnitOfWork>();
    var users = scope.Locate<UserRepository>();
    var orders = scope.Locate<OrderRepository>();

    var user = await users.GetByIdAsync(request.UserId);
    var order = new Order(user, request.Items);

    await orders.AddAsync(order);
    await unitOfWork.SaveChangesAsync();
}
```

### Nested Scopes

Scopes are independent - you can create nested scope patterns:

```csharp
using var gameScope = container.CreateScope();
var gameState = gameScope.Locate<GameState>();

// Each round gets its own scope
for (int round = 0; round < maxRounds; round++)
{
    using var roundScope = container.CreateScope();
    var roundState = roundScope.Locate<RoundState>();

    PlayRound(roundState);
    // RoundState disposed at end of each round
}

// GameState still alive
```

## Best Practices

### 1. Use `using` Statements

Always dispose scopes to clean up resources:

```csharp
// ✅ Sync disposal
using var scope = container.CreateScope();

// ✅ Async disposal
await using var scope = container.CreateScope();

// ❌ Memory leak potential
var scope = container.CreateScope();
// Forgot to dispose!
```

### 2. Don't Hold Scope References Long-Term

```csharp
// ❌ Bad - scope outlives its purpose
private IScope _scope;

public void Initialize()
{
    _scope = container.CreateScope();
}

// ✅ Good - scope has clear lifetime
public void ProcessRequest()
{
    using var scope = container.CreateScope();
    // Use scope...
}
```

### 3. Match Scope Lifetime to Logical Unit

```csharp
// ✅ Scope per request
async Task HandleRequest() { using var scope = ...; }

// ✅ Scope per player session
void OnPlayerConnect() { _playerScopes[id] = container.CreateScope(); }
void OnPlayerDisconnect() { _playerScopes[id].Dispose(); }

// ✅ Scope per transaction
void ProcessTransaction() { using var scope = ...; }
```

### 4. Avoid Resolving Scoped Services from Container

```csharp
// ❌ Avoid - no scope context
var stats = container.Locate<PlayerStats>();

// ✅ Use a scope
using var scope = container.CreateScope();
var stats = scope.Locate<PlayerStats>();
```

## Next Steps

- [[Lifetimes]] - Understanding lifetime modes
- [[Unregistration & Events]] - Dynamic service management
- [[Advanced Features]] - Plugin systems and more
