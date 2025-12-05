# Parameter Injection

SSDI provides flexible ways to inject constructor parameters, both at registration time and at resolution time.

## Overview

Constructor parameters can be matched by:

| Method | Description | Use Case |
|--------|-------------|----------|
| **Type** | Match by parameter type | Simple, single parameter of that type |
| **Name** | Match by parameter name | Multiple parameters of same type |
| **Position** | Match by position (0-based) | Full control, any scenario |

## Registration-Time Parameters

Provide parameter values when registering a service.

### By Type

```csharp
public class GameServer
{
    public GameServer(string host, int port) { }
}

container.Configure(c =>
{
    c.Export<GameServer>()
        .WithCtorParam<string>("localhost")
        .WithCtorParam<int>(8080);
});

var server = container.Locate<GameServer>();
```

### By Name

```csharp
public class DatabaseConnection
{
    public DatabaseConnection(string connectionString, int timeout) { }
}

container.Configure(c =>
{
    c.Export<DatabaseConnection>()
        .WithCtorParam("connectionString", "Server=localhost;Database=game")
        .WithCtorParam("timeout", 30);
});
```

### By Position

Position is 0-based (first parameter is position 0):

```csharp
public class NetworkClient
{
    public NetworkClient(string host, int port, bool useSsl) { }
}

container.Configure(c =>
{
    c.Export<NetworkClient>()
        .WithCtorParam(0, "game.server.com")  // host
        .WithCtorParam(1, 443)                 // port
        .WithCtorParam(2, true);               // useSsl
});
```

### Multiple Positional Parameters

Use `WithCtorPositionalParams` for multiple parameters at once:

```csharp
public class ComplexService
{
    public ComplexService(string name, int value, bool enabled, double rate) { }
}

container.Configure(c =>
{
    c.Export<ComplexService>()
        .WithCtorPositionalParams("MyService", 42, true, 3.14);
});
```

## Resolution-Time Parameters

Provide parameters when resolving a service.

### DIParameter Struct (Recommended)

The `DIParameter` struct provides high-performance parameter matching:

```csharp
public class Player
{
    public Player(string name, int level) { }
}

container.Configure(c => c.Export<Player>());

// By name
var player = container.Locate<Player>(
    DIParameter.Named("name", "Hero"),
    DIParameter.Named("level", 10));

// By position
var player = container.Locate<Player>(
    DIParameter.Positional(0, "Hero"),
    DIParameter.Positional(1, 10));

// By type
var player = container.Locate<Player>(
    DIParameter.Typed("Hero"),
    DIParameter.Typed(10));
```

### Convenience Methods

SSDI provides shorthand methods for common patterns:

#### Positional Parameters

```csharp
var player = container.LocateWithPositionalParams<Player>("Hero", 10);
```

#### Named Parameters

```csharp
var player = container.LocateWithNamedParameters<Player>(
    ("name", "Hero"),
    ("level", 10));
```

#### Typed Parameters

```csharp
var player = container.LocateWithTypedParams<Player>("Hero", 10);
```

#### Single Positional Parameter

For the common case of a single positional parameter:

```csharp
var player = container.Locate<Player>(0, "Hero");
```

## Combining Registration and Resolution Parameters

Parameters from registration and resolution are combined. Registration parameters take precedence:

```csharp
public class GameServer
{
    public GameServer(string host, int port, bool useSsl) { }
}

// Register with some parameters fixed
container.Configure(c =>
{
    c.Export<GameServer>()
        .WithCtorParam(0, "game.server.com")  // host is fixed
        .WithCtorParam(1, 443);               // port is fixed
});

// Provide remaining parameter at resolution
var server = container.Locate<GameServer>(
    DIParameter.Positional(2, true));  // useSsl
```

## Mixed Dependencies and Parameters

SSDI automatically resolves registered dependencies while using provided parameters for others:

```csharp
public class PlayerService
{
    public PlayerService(ILogger logger, string playerId, IDatabase db) { }
}

container.Configure(c =>
{
    c.Export<ConsoleLogger>().As<ILogger>();
    c.Export<SqlDatabase>().As<IDatabase>();
    c.Export<PlayerService>();
});

// Only playerId needs to be provided; logger and db are auto-resolved
var service = container.Locate<PlayerService>(
    DIParameter.Named("playerId", "player-123"));
```

## Optional Parameters

SSDI respects optional parameters with default values:

```csharp
public class NetworkClient
{
    public NetworkClient(
        string host,
        int port = 8080,
        bool useSsl = false,
        int timeout = 30)
    { }
}

container.Configure(c => c.Export<NetworkClient>());

// Only provide required parameter
var client = container.Locate<NetworkClient>(
    DIParameter.Named("host", "localhost"));
// port=8080, useSsl=false, timeout=30 (defaults)

// Override some defaults
var secureClient = container.Locate<NetworkClient>(
    DIParameter.Named("host", "secure.server.com"),
    DIParameter.Named("useSsl", true));
// port=8080, timeout=30 (still defaults)
```

## Legacy Parameter Classes

SSDI also supports class-based parameters for backward compatibility:

```csharp
// Named parameter
var player = container.Locate<Player>(new NamedParameter("name", "Hero"));

// Positional parameter
var player = container.Locate<Player>(new PositionalParameter(0, "Hero"));

// Typed parameter
var player = container.Locate<Player>(new TypedParameter("Hero"));
```

> **Note:** The `DIParameter` struct is preferred for better performance as it avoids allocations.

## Custom Parameters

Implement `IDIParameter` for custom matching logic:

```csharp
public class ConditionalParameter : IDIParameter
{
    private readonly Func<string, int, Type, bool> _matcher;
    public object Value { get; }

    public ConditionalParameter(object value, Func<string, int, Type, bool> matcher)
    {
        Value = value;
        _matcher = matcher;
    }

    public bool GetParameterValue(string name, int position, Type type)
    {
        return _matcher(name, position, type);
    }
}

// Use custom parameter
var customParam = new ConditionalParameter(
    "value",
    (name, pos, type) => name.StartsWith("config"));

var service = container.Locate<MyService>(customParam);
```

## Scope Parameter Injection

Parameters work with scopes too:

```csharp
container.Configure(c =>
{
    c.Export<PlayerSession>().Lifestyle.Scoped();
});

using var scope = container.CreateScope();

var session = scope.Locate<PlayerSession>(
    DIParameter.Named("playerId", "player-123"));
```

All `Locate` overloads are available on `IScope`:

```csharp
var session = scope.LocateWithNamedParameters<PlayerSession>(
    ("playerId", "player-123"),
    ("sessionToken", "abc-xyz"));
```

## Parameter Resolution Order

When resolving a constructor parameter, SSDI checks in this order:

1. **Registration-time parameters** (highest priority)
2. **Resolution-time parameters**
3. **Registered services** (dependency resolution)
4. **Optional parameter defaults**

```csharp
public class Service
{
    public Service(ILogger logger, string name, int value = 100) { }
}

container.Configure(c =>
{
    c.Export<ConsoleLogger>().As<ILogger>();
    c.Export<Service>()
        .WithCtorParam("name", "DefaultName");
});

// Resolution:
// - logger: resolved from container (ILogger -> ConsoleLogger)
// - name: "DefaultName" from registration
// - value: 100 (default)
var service = container.Locate<Service>();

// Override at resolution time (name from registration still wins)
var service2 = container.Locate<Service>(
    DIParameter.Named("value", 200));
// value is now 200, name is still "DefaultName"
```

## Best Practices

### 1. Use Named Parameters for Clarity

```csharp
// ✅ Clear intent
c.Export<Server>()
    .WithCtorParam("host", "localhost")
    .WithCtorParam("port", 8080);

// ⚠️ Less clear
c.Export<Server>()
    .WithCtorPositionalParams("localhost", 8080);
```

### 2. Prefer Registration-Time for Constants

```csharp
// ✅ Good - fixed configuration at registration
c.Export<DatabaseConnection>()
    .WithCtorParam("connectionString", config.DbConnection);

// Use resolution-time only for dynamic values
var player = container.Locate<Player>(
    DIParameter.Named("playerId", currentPlayerId));
```

### 3. Use Typed Parameters Sparingly

```csharp
// ⚠️ Can be ambiguous with multiple strings
public class Service
{
    public Service(string host, string apiKey) { }
}

// ❌ Which string goes where?
container.LocateWithTypedParams<Service>("value1", "value2");

// ✅ Use named or positional instead
container.LocateWithNamedParameters<Service>(
    ("host", "localhost"),
    ("apiKey", "secret-key"));
```

### 4. Document Required Parameters

```csharp
/// <summary>
/// Player session service.
/// Requires "playerId" parameter at resolution time.
/// </summary>
public class PlayerSession
{
    public PlayerSession(ILogger logger, string playerId) { }
}
```

## Next Steps

- [[Registration]] - Service registration options
- [[Scopes]] - Scoped service management
- [[API Reference]] - Complete API documentation
