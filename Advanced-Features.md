# Advanced Features

This guide covers advanced SSDI features for complex scenarios.

## Non-Public Constructors

SSDI can use constructors with any access modifier, not just public:

```csharp
public class SecureService
{
    internal SecureService(ILogger logger)
    {
        // Internal constructor
    }
}

public class SingletonPattern
{
    private SingletonPattern()
    {
        // Private constructor
    }
}

container.Configure(c =>
{
    c.Export<SecureService>();      // Uses internal constructor
    c.Export<SingletonPattern>();   // Uses private constructor
});
```

### Use Cases

- Factory patterns with private constructors
- Internal implementation details
- Legacy code integration
- Framework types with non-public constructors

## Automatic Fallback Resolution

SSDI can resolve unregistered types with accessible constructors:

```csharp
public class SimpleService
{
    public SimpleService() { }
}

// Works without explicit registration
var service = container.Locate<SimpleService>();
```

### Resolution with Dependencies

```csharp
public class ServiceWithDeps
{
    public ServiceWithDeps(ILogger logger) { }
}

container.Configure(c =>
{
    c.Export<ConsoleLogger>().As<ILogger>();
    // ServiceWithDeps not registered
});

// Still works - ILogger is resolved, ServiceWithDeps created on-demand
var service = container.Locate<ServiceWithDeps>();
```

> **Note:** For better performance and explicit control, prefer registering all types.

## Constructor Selection

SSDI selects constructors based on a scoring algorithm:

1. **Parameter Match Score** - How many parameters can be resolved
2. **Registration Priority** - Registered parameters score higher
3. **Dependency Availability** - Services in container score higher

### Multiple Constructors

```csharp
public class FlexibleService
{
    public FlexibleService() { }
    public FlexibleService(ILogger logger) { }
    public FlexibleService(ILogger logger, IDatabase db) { }
}

container.Configure(c =>
{
    c.Export<ConsoleLogger>().As<ILogger>();
    c.Export<SqlDatabase>().As<IDatabase>();
    c.Export<FlexibleService>();
});

// Uses constructor with most resolvable parameters
var service = container.Locate<FlexibleService>();
// Uses FlexibleService(ILogger, IDatabase)
```

### Forcing Constructor Selection

Use parameters to select a specific constructor:

```csharp
public class ConfigurableService
{
    public ConfigurableService(ILogger logger) { _mode = "default"; }
    public ConfigurableService(ILogger logger, string mode) { _mode = mode; }
}

container.Configure(c =>
{
    c.Export<ConsoleLogger>().As<ILogger>();

    // Force second constructor
    c.Export<ConfigurableService>()
        .WithCtorParam("mode", "advanced");
});
```

## Resolving Multiple Implementations

Get all implementations of an interface:

```csharp
container.Configure(c =>
{
    c.Export<KeyboardInput>().As<IInputHandler>();
    c.Export<MouseInput>().As<IInputHandler>();
    c.Export<GamepadInput>().As<IInputHandler>();
});

// Get all handlers
var handlers = container.Locate<IEnumerable<IInputHandler>>();

foreach (var handler in handlers)
{
    handler.Initialize();
}
```

### Composite Pattern

```csharp
public class CompositeInputHandler : IInputHandler
{
    private readonly IEnumerable<IInputHandler> _handlers;

    public CompositeInputHandler(IEnumerable<IInputHandler> handlers)
    {
        _handlers = handlers;
    }

    public void Process()
    {
        foreach (var handler in _handlers)
        {
            handler.Process();
        }
    }
}

container.Configure(c =>
{
    c.Export<KeyboardInput>().As<IInputHandler>();
    c.Export<MouseInput>().As<IInputHandler>();
    c.Export<GamepadInput>().As<IInputHandler>();
    c.Export<CompositeInputHandler>();
});

var composite = container.Locate<CompositeInputHandler>();
// All three handlers are injected
```

## Plugin Systems

SSDI's dynamic registration makes it ideal for plugin architectures:

```csharp
public interface IGamePlugin
{
    string Name { get; }
    void Initialize();
    void Shutdown();
}

public class PluginLoader
{
    private readonly DependencyInjectionContainer _container;
    private readonly List<Assembly> _loadedAssemblies = new();

    public PluginLoader(DependencyInjectionContainer container)
    {
        _container = container;
    }

    public void LoadPluginsFromDirectory(string directory)
    {
        foreach (var dll in Directory.GetFiles(directory, "*.dll"))
        {
            try
            {
                var assembly = Assembly.LoadFrom(dll);
                RegisterPluginTypes(assembly);
                _loadedAssemblies.Add(assembly);
            }
            catch (Exception ex)
            {
                Console.WriteLine($"Failed to load {dll}: {ex.Message}");
            }
        }
    }

    private void RegisterPluginTypes(Assembly assembly)
    {
        _container.Configure(c =>
        {
            // Register all plugin implementations
            foreach (var type in assembly.GetExportedTypes())
            {
                if (typeof(IGamePlugin).IsAssignableFrom(type) && !type.IsAbstract)
                {
                    c.Export(type).As<IGamePlugin>();
                }

                // Register other service interfaces
                foreach (var iface in type.GetInterfaces())
                {
                    if (iface.Namespace?.StartsWith("MyGame.Plugins") == true)
                    {
                        c.Export(type).As(iface);
                    }
                }
            }
        });
    }

    public void InitializePlugins()
    {
        var plugins = _container.Locate<IEnumerable<IGamePlugin>>();
        foreach (var plugin in plugins)
        {
            Console.WriteLine($"Initializing: {plugin.Name}");
            plugin.Initialize();
        }
    }
}
```

## Service Locator Pattern

While dependency injection is preferred, SSDI can be used as a service locator:

```csharp
public static class ServiceLocator
{
    private static DependencyInjectionContainer _container;

    public static void Initialize(DependencyInjectionContainer container)
    {
        _container = container;
    }

    public static T Get<T>() => _container.Locate<T>();
    public static object Get(Type type) => _container.Locate(type);
    public static bool Has<T>() => _container.IsRegistered<T>();
}

// Setup
var container = new DependencyInjectionContainer();
container.Configure(c => { /* ... */ });
ServiceLocator.Initialize(container);

// Usage (anywhere in code)
var logger = ServiceLocator.Get<ILogger>();
```

> **Warning:** Service locator is generally an anti-pattern. Prefer constructor injection when possible.

## Conditional Registration

Register services based on runtime conditions:

```csharp
public void ConfigureServices(DependencyInjectionContainer container, AppConfig config)
{
    container.Configure(c =>
    {
        // Always register core services
        c.Export<GameEngine>().Lifestyle.Singleton();

        // Conditional logging
        if (config.UseCloudLogging)
        {
            c.Export<CloudLogger>().As<ILogger>();
        }
        else
        {
            c.Export<FileLogger>().As<ILogger>();
        }

        // Feature flags
        if (config.EnableMultiplayer)
        {
            c.Export<NetworkManager>().Lifestyle.Singleton();
            c.Export<PlayerSync>();
        }

        // Environment-specific
        if (config.IsDevelopment)
        {
            c.Export<DebugOverlay>().Lifestyle.Singleton();
            c.Export<CheatConsole>().Lifestyle.Singleton();
        }
    });
}
```

## Modular Registration

Organize registrations into modules:

```csharp
public interface IServiceModule
{
    void Register(ExportRegistration registration);
}

public class CoreModule : IServiceModule
{
    public void Register(ExportRegistration c)
    {
        c.Export<GameEngine>().Lifestyle.Singleton();
        c.Export<InputManager>().Lifestyle.Singleton();
        c.Export<AudioManager>().Lifestyle.Singleton();
    }
}

public class NetworkModule : IServiceModule
{
    public void Register(ExportRegistration c)
    {
        c.Export<NetworkManager>().Lifestyle.Singleton();
        c.Export<PacketSerializer>();
        c.Export<ConnectionPool>().Lifestyle.Singleton();
    }
}

public class UIModule : IServiceModule
{
    public void Register(ExportRegistration c)
    {
        c.Export<UIManager>().Lifestyle.Singleton();
        c.Export<MenuController>();
        c.Export<HUDController>();
    }
}

// Usage
var modules = new IServiceModule[]
{
    new CoreModule(),
    new NetworkModule(),
    new UIModule()
};

foreach (var module in modules)
{
    container.Configure(c => module.Register(c));
}
```

## Testing Support

SSDI makes testing easy with mock injection:

```csharp
// Production setup
public void ConfigureProduction(DependencyInjectionContainer container)
{
    container.Configure(c =>
    {
        c.Export<SqlDatabase>().As<IDatabase>().Lifestyle.Singleton();
        c.Export<SmtpEmailService>().As<IEmailService>();
        c.Export<UserService>();
    });
}

// Test setup
public void ConfigureTests(DependencyInjectionContainer container)
{
    container.Configure(c =>
    {
        c.ExportInstance(new MockDatabase()).As<IDatabase>();
        c.ExportInstance(new MockEmailService()).As<IEmailService>();
        c.Export<UserService>();
    });
}

// Test
[Test]
public void UserService_CreateUser_SendsWelcomeEmail()
{
    var container = new DependencyInjectionContainer();
    var mockEmail = new MockEmailService();

    container.Configure(c =>
    {
        c.ExportInstance(new MockDatabase()).As<IDatabase>();
        c.ExportInstance(mockEmail).As<IEmailService>();
        c.Export<UserService>();
    });

    var userService = container.Locate<UserService>();
    userService.CreateUser("test@example.com");

    Assert.That(mockEmail.SentEmails, Contains.Item("test@example.com"));
}
```

## Thread Safety

SSDI uses `ConcurrentDictionary` internally for thread-safe operations:

```csharp
// Safe to resolve from multiple threads
Parallel.For(0, 1000, i =>
{
    var service = container.Locate<IService>();
    service.DoWork();
});

// Safe to register while resolving (though not recommended)
Task.Run(() => container.Configure(c => c.Export<NewService>()));
Task.Run(() => container.Locate<ExistingService>());
```

### Best Practices for Multi-Threading

```csharp
// ✅ Good - complete registration before use
container.Configure(c => { /* all registrations */ });
StartWorkerThreads(); // Then start using

// ⚠️ Okay but not ideal - dynamic registration
lock (_registrationLock)
{
    container.Configure(c => c.Export<DynamicService>());
}

// ❌ Avoid - unregistering during active use
// Can cause resolution failures in other threads
```

## Lazy Resolution

Defer service creation using `Lazy<T>`:

```csharp
public class ExpensiveConsumer
{
    private readonly Lazy<ExpensiveService> _service;

    public ExpensiveConsumer(Lazy<ExpensiveService> service)
    {
        _service = service;
    }

    public void DoWork()
    {
        // Service created only when accessed
        _service.Value.Process();
    }
}

container.Configure(c =>
{
    c.Export<ExpensiveService>();
    c.Export<ExpensiveConsumer>();
});
```

## Circular Dependency Handling

SSDI will throw if it detects circular dependencies. Resolve using lazy injection:

```csharp
// ❌ Circular dependency
public class A { public A(B b) { } }
public class B { public B(A a) { } }

// ✅ Break cycle with Lazy
public class A { public A(Lazy<B> b) { } }
public class B { public B(A a) { } }
```

## Best Practices Summary

1. **Register explicitly** - Don't rely on fallback resolution in production
2. **Use appropriate lifetimes** - Singleton for shared state, scoped for per-request
3. **Prefer constructor injection** - Avoid service locator pattern
4. **Organize with modules** - Keep registrations maintainable
5. **Complete registration early** - Register all services before use
6. **Test with mocks** - Use `ExportInstance` for test doubles

## Next Steps

- [[Performance]] - Optimization and benchmarks
- [[API Reference]] - Complete API documentation
- [[Scopes]] - Scope management
