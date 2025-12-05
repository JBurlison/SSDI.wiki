# Unregistration & Events

SSDI supports dynamic unregistration of services and provides events to hook into the service lifecycle. This enables hot-swapping implementations and plugin systems.

## Unregistering Services

### Unregister a Single Type

Remove a specific type registration:

```csharp
container.Configure(c =>
{
    c.Export<OldLogger>().As<ILogger>();
});

// Later...
bool removed = container.Unregister<OldLogger>();
// removed = true if the type was registered
```

### Non-Generic Unregistration

```csharp
Type serviceType = typeof(OldLogger);
bool removed = container.Unregister(serviceType);
```

### Unregister All Implementations

Remove all implementations of an interface:

```csharp
container.Configure(c =>
{
    c.Export<AuthHandler>().As<IPacketHandler>();
    c.Export<GameHandler>().As<IPacketHandler>();
    c.Export<ChatHandler>().As<IPacketHandler>();
});

// Remove all IPacketHandler implementations
int count = container.UnregisterAll<IPacketHandler>();
// count = 3
```

## Singleton Disposal

When unregistering singleton services, the existing instance is automatically disposed if it implements `IDisposable`:

```csharp
public class DatabaseConnection : IDisposable
{
    public void Dispose()
    {
        Console.WriteLine("Connection disposed");
    }
}

container.Configure(c =>
{
    c.Export<DatabaseConnection>().Lifestyle.Singleton();
});

// Create the singleton
var conn = container.Locate<DatabaseConnection>();

// Unregister - disposes the instance
container.Unregister<DatabaseConnection>();
// Output: "Connection disposed"
```

### Async Disposal

For singletons implementing `IAsyncDisposable`, use the async unregister methods:

```csharp
public class AsyncDatabaseConnection : IAsyncDisposable
{
    public async ValueTask DisposeAsync()
    {
        await CloseConnectionAsync();
        Console.WriteLine("Connection disposed asynchronously");
    }
}

container.Configure(c =>
{
    c.Export<AsyncDatabaseConnection>().Lifestyle.Singleton();
});

// Create the singleton
var conn = container.Locate<AsyncDatabaseConnection>();

// Unregister - properly awaits DisposeAsync()
await container.UnregisterAsync<AsyncDatabaseConnection>();
// Output: "Connection disposed asynchronously"
```

**Note:** The sync `Unregister()` method will also dispose `IAsyncDisposable` instances, but blocks on the async disposal. Use `UnregisterAsync()` for proper async disposal.

### Preserve Aliases

By default, unregistration also removes alias mappings. To keep aliases:

```csharp
container.Configure(c =>
{
    c.Export<SqlRepository>().As<IRepository>();
});

// Remove implementation but keep alias (default: removeFromAliases = true)
container.Unregister<SqlRepository>();
// IRepository alias is also removed

// OR preserve alias for re-registration
container.Unregister<SqlRepository>(removeFromAliases: false);
// IRepository alias still exists, can register new implementation
```

## Hot-Swapping Implementations

Replace implementations at runtime:

```csharp
container.Configure(c =>
{
    c.Export<FileLogger>().As<ILogger>().Lifestyle.Singleton();
});

var logger = container.Locate<ILogger>();
logger.Log("Using file logger");

// Hot-swap to a different implementation
container.Unregister<FileLogger>();
container.Configure(c =>
{
    c.Export<CloudLogger>().As<ILogger>().Lifestyle.Singleton();
});

var newLogger = container.Locate<ILogger>();
newLogger.Log("Now using cloud logger");
```

### Hot-Swap Pattern

```csharp
public void SwapImplementation<TInterface, TOld, TNew>()
    where TOld : TInterface
    where TNew : TInterface
{
    container.Unregister<TOld>();
    container.Configure(c =>
    {
        c.Export<TNew>().As<TInterface>();
    });
}

// Usage
SwapImplementation<ILogger, FileLogger, CloudLogger>();
```

## Events

SSDI provides both sync and async events for registration and unregistration.

### Registered Event

Subscribe to notifications when services are registered:

```csharp
container.Registered += (sender, args) =>
{
    Console.WriteLine($"Registered: {args.RegisteredType.Name}");
    Console.WriteLine($"  Lifestyle: {args.Lifestyle}");

    foreach (var alias in args.Aliases)
    {
        Console.WriteLine($"  Alias: {alias.Name}");
    }

    if (args.HasInstance)
    {
        Console.WriteLine("  Pre-existing instance registered");
    }
};
```

### RegisteredEventArgs

```csharp
public class RegisteredEventArgs : EventArgs
{
    // The type that was registered
    public Type RegisteredType { get; }

    // The alias types this registration is exposed as
    public IReadOnlyList<Type> Aliases { get; }

    // The lifestyle (Singleton, Transient, Scoped)
    public LifestyleType Lifestyle { get; }

    // True if this is a singleton with a pre-existing instance
    public bool HasInstance { get; }
}
```

### Unregistered Event

Subscribe to notifications when services are unregistered:

```csharp
container.Unregistered += (sender, args) =>
{
    Console.WriteLine($"Unregistered: {args.UnregisteredType.Name}");

    if (args.Instance != null)
    {
        Console.WriteLine($"  Instance: {args.Instance}");
    }

    if (args.WasDisposed)
    {
        Console.WriteLine("  Instance was disposed");
    }
};
```

### UnregisteredEventArgs

```csharp
public class UnregisteredEventArgs : EventArgs
{
    // The type that was unregistered
    public Type UnregisteredType { get; }

    // The singleton instance, if one existed (null for transient/scoped)
    public object? Instance { get; }

    // True if the instance was disposed during unregistration
    public bool WasDisposed { get; }
}
```

## Async Events (Fire-and-Forget)

SSDI also provides async event handlers that fire without blocking the calling code:

```csharp
// Async registration event - fires without blocking Configure()
container.RegisteredAsync += async (sender, args) =>
{
    await NotifyServiceDiscovery(args.RegisteredType);
    await UpdateMetrics("service.registered");
};

// Async unregistration event - fires without blocking Unregister()
container.UnregisteredAsync += async (sender, args) =>
{
    await CleanupExternalResources(args.UnregisteredType);
    await NotifyDependentSystems(args.UnregisteredType);
};
```

**Note:** Async events are fire-and-forget. They execute in the background and do not block the registration or unregistration operation. Use sync events if you need the handler to complete before the operation returns.

### Event Example

```csharp
container.Unregistered += (sender, args) =>
{
    // Log all unregistrations (sync)
    _logger.Info($"Service unregistered: {args.UnregisteredType.FullName}");

    // Track disposed resources
    if (args.WasDisposed)
    {
        _metrics.Increment("services.disposed");
    }
};

container.UnregisteredAsync += async (sender, args) =>
{
    // Notify dependent systems (async, fire-and-forget)
    await _eventBus.PublishAsync(new ServiceUnregisteredEvent(args.UnregisteredType));
};
```

## Plugin System Example

A complete example of a plugin system using unregistration and events:

```csharp
public class PluginManager
{
    private readonly DependencyInjectionContainer _container;
    private readonly Dictionary<string, List<Type>> _pluginTypes = new();

    public PluginManager(DependencyInjectionContainer container)
    {
        _container = container;

        // Track unregistrations
        _container.Unregistered += OnServiceUnregistered;
    }

    public void LoadPlugin(string pluginPath)
    {
        var assembly = Assembly.LoadFrom(pluginPath);
        var pluginName = Path.GetFileNameWithoutExtension(pluginPath);
        var types = new List<Type>();

        _container.Configure(c =>
        {
            foreach (var type in assembly.GetTypes())
            {
                if (typeof(IGamePlugin).IsAssignableFrom(type) && !type.IsAbstract)
                {
                    c.Export(type).As<IGamePlugin>();
                    types.Add(type);
                }

                if (typeof(IPacketHandler).IsAssignableFrom(type) && !type.IsAbstract)
                {
                    c.Export(type).As<IPacketHandler>();
                    types.Add(type);
                }
            }
        });

        _pluginTypes[pluginName] = types;
        Console.WriteLine($"Loaded plugin: {pluginName} ({types.Count} services)");
    }

    public void UnloadPlugin(string pluginName)
    {
        if (!_pluginTypes.TryGetValue(pluginName, out var types))
        {
            Console.WriteLine($"Plugin not found: {pluginName}");
            return;
        }

        foreach (var type in types)
        {
            _container.Unregister(type);
        }

        _pluginTypes.Remove(pluginName);
        Console.WriteLine($"Unloaded plugin: {pluginName}");
    }

    public void ReloadPlugin(string pluginPath)
    {
        var pluginName = Path.GetFileNameWithoutExtension(pluginPath);
        UnloadPlugin(pluginName);
        LoadPlugin(pluginPath);
    }

    private void OnServiceUnregistered(object sender, UnregisteredEventArgs args)
    {
        Console.WriteLine($"  - Unregistered: {args.UnregisteredType.Name}");
        if (args.WasDisposed)
        {
            Console.WriteLine($"    (disposed)");
        }
    }
}

// Usage
var container = new DependencyInjectionContainer();
var pluginManager = new PluginManager(container);

pluginManager.LoadPlugin("Plugins/CombatPlugin.dll");
pluginManager.LoadPlugin("Plugins/CraftingPlugin.dll");

// Later, hot-reload a plugin
pluginManager.ReloadPlugin("Plugins/CombatPlugin.dll");

// Get all plugins
var plugins = container.Locate<IEnumerable<IGamePlugin>>();
```

## Checking Registration

Before resolving, check if a type is registered:

```csharp
if (container.IsRegistered<ILogger>())
{
    var logger = container.Locate<ILogger>();
}
else
{
    Console.WriteLine("No logger registered");
}

// Non-generic version
bool hasService = container.IsRegistered(typeof(ILogger));
```

### Conditional Logic

```csharp
public ILogger GetLogger()
{
    if (container.IsRegistered<ICloudLogger>())
    {
        return container.Locate<ICloudLogger>();
    }

    if (container.IsRegistered<IFileLogger>())
    {
        return container.Locate<IFileLogger>();
    }

    // Fallback
    return new ConsoleLogger();
}
```

## Feature Toggle Pattern

Use registration checks for feature toggles:

```csharp
public class FeatureManager
{
    private readonly DependencyInjectionContainer _container;

    public bool IsFeatureEnabled<TFeature>()
    {
        return _container.IsRegistered<TFeature>();
    }

    public void EnableFeature<TFeature, TImplementation>()
        where TImplementation : TFeature
    {
        if (!_container.IsRegistered<TFeature>())
        {
            _container.Configure(c =>
            {
                c.Export<TImplementation>().As<TFeature>();
            });
        }
    }

    public void DisableFeature<TFeature, TImplementation>()
        where TImplementation : TFeature
    {
        _container.Unregister<TImplementation>();
    }
}

// Usage
var features = new FeatureManager(container);

if (features.IsFeatureEnabled<IMultiplayer>())
{
    var mp = container.Locate<IMultiplayer>();
    mp.Connect();
}

// Enable a feature
features.EnableFeature<IVoiceChat, DiscordVoiceChat>();
```

## Best Practices

### 1. Subscribe to Events Before Operations

```csharp
// ✅ Subscribe first
container.Unregistered += HandleUnregistration;

// Then perform operations
container.Unregister<OldService>();
```

### 2. Handle Disposal Gracefully

```csharp
container.Unregistered += (sender, args) =>
{
    if (args.WasDisposed)
    {
        // Service is already disposed, don't try to use args.Instance
        _logger.Info($"{args.UnregisteredType.Name} was disposed");
    }
    else if (args.Instance != null)
    {
        // Instance exists but wasn't disposable
        _cache.Remove(args.Instance);
    }
};
```

### 3. Avoid Unregistering During Resolution

```csharp
// ❌ Dangerous - could cause issues
void ProcessRequest()
{
    container.Unregister<SomeService>();  // While other threads may be resolving
}

// ✅ Better - coordinate access
lock (_registrationLock)
{
    container.Unregister<SomeService>();
}
```

### 4. Clean Up Event Handlers

```csharp
public class PluginManager : IDisposable
{
    private readonly DependencyInjectionContainer _container;
    private readonly EventHandler<UnregisteredEventArgs> _handler;

    public PluginManager(DependencyInjectionContainer container)
    {
        _container = container;
        _handler = OnUnregistered;
        _container.Unregistered += _handler;
    }

    public void Dispose()
    {
        _container.Unregistered -= _handler;
    }

    private void OnUnregistered(object sender, UnregisteredEventArgs args) { }
}
```

## Next Steps

- [[Advanced Features]] - Plugin systems and more
- [[Registration]] - Service registration
- [[API Reference]] - Complete API documentation
