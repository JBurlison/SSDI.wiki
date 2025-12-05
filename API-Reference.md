# API Reference

Complete API documentation for SSDI.

## DependencyInjectionContainer

The main entry point for SSDI. Inherits from `ActivationBuilder`.

```csharp
public class DependencyInjectionContainer : ActivationBuilder
```

### Methods

#### Configure

Registers services with the container. Can be called multiple times.

```csharp
public void Configure(Action<ExportRegistration> registration)
```

**Example:**
```csharp
container.Configure(c =>
{
    c.Export<MyService>();
    c.Export<MyRepository>().As<IRepository>().Lifestyle.Singleton();
});
```

---

#### Locate\<T\>

Resolves a service by type.

```csharp
public T Locate<T>()
public T Locate<T>(params DIParameter[] parameters)
public T Locate<T>(int position, object value)
```

**Examples:**
```csharp
var service = container.Locate<IMyService>();

var player = container.Locate<Player>(
    DIParameter.Named("id", "player-1"));

var item = container.Locate<Item>(0, "sword");
```

---

#### Locate (non-generic)

Resolves a service by runtime type.

```csharp
public object Locate(Type type)
```

**Example:**
```csharp
Type serviceType = typeof(IMyService);
object service = container.Locate(serviceType);
```

---

#### LocateWithPositionalParams\<T\>

Resolves with positional parameters.

```csharp
public T LocateWithPositionalParams<T>(params object[] parameters)
```

**Example:**
```csharp
var server = container.LocateWithPositionalParams<Server>("localhost", 8080);
```

---

#### LocateWithNamedParameters\<T\>

Resolves with named parameters.

```csharp
public T LocateWithNamedParameters<T>(params (string name, object value)[] parameters)
```

**Example:**
```csharp
var server = container.LocateWithNamedParameters<Server>(
    ("host", "localhost"),
    ("port", 8080));
```

---

#### LocateWithTypedParams\<T\>

Resolves with type-matched parameters.

```csharp
public T LocateWithTypedParams<T>(params object[] parameters)
```

**Example:**
```csharp
var server = container.LocateWithTypedParams<Server>("localhost", 8080);
```

---

#### IsRegistered

Checks if a type is registered.

```csharp
public bool IsRegistered<T>()
public bool IsRegistered(Type type)
```

**Example:**
```csharp
if (container.IsRegistered<ILogger>())
{
    var logger = container.Locate<ILogger>();
}
```

---

#### Unregister

Removes a type registration. Disposes singleton instances if `IDisposable`.

```csharp
public bool Unregister<T>(bool removeFromAliases = true)
public bool Unregister(Type type, bool removeFromAliases = true)
```

**Parameters:**
- `removeFromAliases`: If `true`, also removes interface mappings. Default: `true`.

**Returns:** `true` if the type was registered and removed.

**Example:**
```csharp
container.Unregister<OldService>();
container.Unregister<OldImpl>(removeFromAliases: false);
```

---

#### UnregisterAsync

Removes a type registration asynchronously. Properly awaits `IAsyncDisposable.DisposeAsync()` for singletons.

```csharp
public Task<bool> UnregisterAsync<T>(bool removeFromAliases = true)
public Task<bool> UnregisterAsync(Type type, bool removeFromAliases = true)
```

**Parameters:**
- `removeFromAliases`: If `true`, also removes interface mappings. Default: `true`.

**Returns:** Task containing `true` if the type was registered and removed.

**Example:**
```csharp
await container.UnregisterAsync<AsyncDisposableService>();
```

---

#### UnregisterAll

Removes all implementations of an interface.

```csharp
public int UnregisterAll<TAlias>()
public int UnregisterAll(Type aliasType)
```

**Returns:** Number of types unregistered.

**Example:**
```csharp
int count = container.UnregisterAll<IPacketHandler>();
```

---

#### UnregisterAllAsync

Removes all implementations of an interface asynchronously.

```csharp
public Task<int> UnregisterAllAsync<TAlias>()
public Task<int> UnregisterAllAsync(Type aliasType)
```

**Returns:** Task containing the number of types unregistered.

**Example:**
```csharp
int count = await container.UnregisterAllAsync<IPacketHandler>();
```

---

#### CreateScope

Creates a new scope for scoped services.

```csharp
public IScope CreateScope()
```

**Example:**
```csharp
using var scope = container.CreateScope();
var service = scope.Locate<IScopedService>();
```

---

### Properties

#### EagerCompilation

Controls when factories are compiled.

```csharp
public bool EagerCompilation { get; set; }
```

- `false` (default): Lazy compilation. Factories are compiled on first `Locate<T>()` call. Fast registration (~27μs), slower first-time resolution for each type.
- `true`: Eager compilation. Factories are pre-compiled during `Configure()` with singletons embedded as constants. Slower registration (~10ms), fastest resolution (~19ns, near-parity with MS.DI/Grace).

**Example:**
```csharp
// Lazy mode (default) - good for hot-swapping
var container = new DependencyInjectionContainer();

// Eager mode - for maximum resolution performance
var container = new DependencyInjectionContainer { EagerCompilation = true };
```

---

### Events

#### Registered

Fires when a service is registered.

```csharp
public event EventHandler<RegisteredEventArgs>? Registered
```

**Example:**
```csharp
container.Registered += (sender, args) =>
{
    Console.WriteLine($"Registered: {args.RegisteredType.Name}");
};
```

---

#### RegisteredAsync

Fires asynchronously (fire-and-forget) when a service is registered.

```csharp
public event Func<object?, RegisteredEventArgs, Task>? RegisteredAsync
```

**Example:**
```csharp
container.RegisteredAsync += async (sender, args) =>
{
    await NotifyServiceDiscovery(args.RegisteredType);
};
```

---

#### Unregistered

Fires when a service is unregistered.

```csharp
public event EventHandler<UnregisteredEventArgs>? Unregistered
```

**Example:**
```csharp
container.Unregistered += (sender, args) =>
{
    Console.WriteLine($"Unregistered: {args.UnregisteredType.Name}");
};
```

---

#### UnregisteredAsync

Fires asynchronously (fire-and-forget) when a service is unregistered.

```csharp
public event Func<object?, UnregisteredEventArgs, Task>? UnregisteredAsync
```

**Example:**
```csharp
container.UnregisteredAsync += async (sender, args) =>
{
    await CleanupExternalResources(args.UnregisteredType);
};
```

---

## ExportRegistration

Used within `Configure()` for registering services.

### Methods

#### Export\<T\>

Registers a type.

```csharp
public FluentExportRegistration Export<T>()
public FluentExportRegistration Export(Type type)
```

**Example:**
```csharp
c.Export<MyService>();
c.Export(typeof(MyService));
```

---

#### ExportInstance\<T\>

Registers an existing instance as a singleton.

```csharp
public FluentExportRegistration ExportInstance<T>(T instance)
```

**Example:**
```csharp
c.ExportInstance(configuration).As<IConfiguration>();
```

---

## FluentExportRegistration

Fluent API for configuring a registration.

### Methods

#### As\<TAlias\>

Registers the type as an interface.

```csharp
public FluentExportRegistration As<TAlias>()
public FluentExportRegistration As(Type type)
```

**Example:**
```csharp
c.Export<SqlRepository>().As<IRepository>();
c.Export<UniversalService>().As<IReader>().As<IWriter>();
```

---

#### WithCtorParam

Provides constructor parameters.

```csharp
public FluentExportRegistration WithCtorParam<TParam>(TParam value)
public FluentExportRegistration WithCtorParam(string name, object value)
public FluentExportRegistration WithCtorParam(int position, object value)
public FluentExportRegistration WithCtorParam(IDIParameter parameter)
```

**Examples:**
```csharp
// By type
c.Export<Server>().WithCtorParam<int>(8080);

// By name
c.Export<Server>().WithCtorParam("port", 8080);

// By position
c.Export<Server>().WithCtorParam(0, "localhost");
```

---

#### WithCtorPositionalParams

Provides multiple positional parameters.

```csharp
public FluentExportRegistration WithCtorPositionalParams(params object[] parameters)
```

**Example:**
```csharp
c.Export<Server>().WithCtorPositionalParams("localhost", 8080, true);
```

---

### Properties

#### Lifestyle

Access lifetime configuration.

```csharp
public LifestyleScope Lifestyle { get; }
```

**Example:**
```csharp
c.Export<MyService>().Lifestyle.Singleton();
```

---

## LifestyleScope

Configures service lifetime.

### Methods

#### Singleton

Service lives for the application lifetime.

```csharp
public FluentExportRegistration Singleton()
```

---

#### Transient

New instance every resolution (default).

```csharp
public FluentExportRegistration Transient()
```

---

#### Scoped

One instance per scope.

```csharp
public FluentExportRegistration Scoped()
```

---

## IScope

Represents a scope for scoped services.

```csharp
public interface IScope : IDisposable, IAsyncDisposable
```

### Properties

#### IsDisposed

Indicates if the scope has been disposed.

```csharp
bool IsDisposed { get; }
```

### Methods

All `Locate` methods from `DependencyInjectionContainer` are available:

```csharp
T Locate<T>()
object Locate(Type type)
T Locate<T>(params DIParameter[] parameters)
T Locate<T>(int position, object value)
T LocateWithPositionalParams<T>(params object[] parameters)
T LocateWithNamedParameters<T>(params (string name, object value)[] parameters)
T LocateWithTypedParams<T>(params object[] parameters)
```

---

## DIParameter

High-performance struct for parameter matching.

```csharp
public readonly struct DIParameter
```

### Static Methods

#### Named

Creates a parameter matched by name.

```csharp
public static DIParameter Named(string name, object value)
```

---

#### Positional

Creates a parameter matched by position (0-based).

```csharp
public static DIParameter Positional(int position, object value)
```

---

#### Typed

Creates a parameter matched by type.

```csharp
public static DIParameter Typed(object value)
```

---

### Methods

#### Matches

Checks if this parameter matches a constructor parameter.

```csharp
public bool Matches(string parameterName, int parameterPosition, Type parameterType)
```

---

## Legacy Parameter Classes

### NamedParameter

Matches parameters by name.

```csharp
public class NamedParameter : IDIParameter
{
    public NamedParameter(string name, object value)
}
```

---

### PositionalParameter

Matches parameters by position.

```csharp
public class PositionalParameter : IDIParameter
{
    public PositionalParameter(int position, object value)
}
```

---

### TypedParameter

Matches parameters by type.

```csharp
public class TypedParameter : IDIParameter
{
    public TypedParameter(object value)
}
```

---

## IDIParameter

Interface for custom parameter matching.

```csharp
public interface IDIParameter
{
    object Value { get; }
    bool GetParameterValue(string parameterName, int parameterPosition, Type parameterType);
}
```

---

## RegisteredEventArgs

Event data for the `Registered` event.

```csharp
public class RegisteredEventArgs : EventArgs
```

### Properties

#### RegisteredType

The type that was registered.

```csharp
public Type RegisteredType { get; }
```

---

#### Aliases

The alias types this registration is exposed as.

```csharp
public IReadOnlyList<Type> Aliases { get; }
```

---

#### Lifestyle

The lifestyle of the registration.

```csharp
public LifestyleType Lifestyle { get; }
```

---

#### HasInstance

Whether this is a singleton with a pre-existing instance.

```csharp
public bool HasInstance { get; }
```

---

## UnregisteredEventArgs

Event data for the `Unregistered` event.

```csharp
public class UnregisteredEventArgs : EventArgs
```

### Properties

#### UnregisteredType

The type that was unregistered.

```csharp
public Type UnregisteredType { get; }
```

---

#### Instance

The singleton instance, if one existed. `null` for transient/scoped services.

```csharp
public object? Instance { get; }
```

---

#### WasDisposed

Whether the instance was disposed during unregistration.

```csharp
public bool WasDisposed { get; }
```

---

## LifestyleType

Enum defining service lifetimes.

```csharp
public enum LifestyleType
{
    Transient,  // New instance every resolution (default)
    Singleton,  // Single instance for app lifetime
    Scoped      // One instance per scope
}
```

---

## Quick Reference

### Registration Patterns

```csharp
container.Configure(c =>
{
    // Basic
    c.Export<Service>();

    // Interface
    c.Export<Service>().As<IService>();

    // Instance
    c.ExportInstance(obj).As<IService>();

    // Lifetime
    c.Export<Service>().Lifestyle.Singleton();
    c.Export<Service>().Lifestyle.Scoped();

    // Parameters
    c.Export<Service>().WithCtorParam("name", value);
    c.Export<Service>().WithCtorParam(0, value);
    c.Export<Service>().WithCtorParam<int>(value);
});
```

### Resolution Patterns

```csharp
// Basic
var s = container.Locate<IService>();

// With parameters
var s = container.Locate<Service>(DIParameter.Named("id", 1));
var s = container.LocateWithPositionalParams<Service>(1, "name");
var s = container.LocateWithNamedParameters<Service>(("id", 1));
var s = container.LocateWithTypedParams<Service>(1, "name");

// Multiple implementations
var all = container.Locate<IEnumerable<IPlugin>>();

// Scoped
using var scope = container.CreateScope();
var s = scope.Locate<IScopedService>();
```

### Unregistration Patterns

```csharp
// Sync
container.Unregister<Service>();
container.UnregisterAll<IPlugin>();
bool exists = container.IsRegistered<IService>();

// Async (for IAsyncDisposable singletons)
await container.UnregisterAsync<AsyncService>();
await container.UnregisterAllAsync<IAsyncPlugin>();
```

### Event Patterns

```csharp
// Registration events
container.Registered += (sender, args) =>
{
    Console.WriteLine($"Registered: {args.RegisteredType.Name}");
};

container.RegisteredAsync += async (sender, args) =>
{
    await NotifyExternalSystem(args.RegisteredType);
};

// Unregistration events
container.Unregistered += (sender, args) =>
{
    if (args.WasDisposed)
        Console.WriteLine($"Disposed: {args.UnregisteredType.Name}");
};

container.UnregisteredAsync += async (sender, args) =>
{
    await CleanupResources(args.UnregisteredType);
};
```

### Container Configuration

```csharp
// Lazy mode (default) - fast registration, slower first resolution
var container = new DependencyInjectionContainer();

// Eager mode - slower registration, fastest resolution
var container = new DependencyInjectionContainer { EagerCompilation = true };
```
