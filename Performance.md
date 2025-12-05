# Performance

SSDI is designed for high-performance scenarios like game servers and real-time applications. This page covers benchmarks, optimization techniques, and performance characteristics.

## Benchmarks

Benchmarks comparing SSDI against popular DI containers, run on Windows 11.

### Singleton Resolution

Singleton resolution is the fastest operation - just a dictionary lookup.

| Container | .NET 8 | .NET 10 | Allocated |
|-----------|-------:|--------:|----------:|
| Grace | 4.72 ns | 2.89 ns | - |
| DryIoc | 5.57 ns | 4.99 ns | - |
| **SSDI** | **5.93 ns** | **3.45 ns** | **-** |
| MS.DI | 6.58 ns | 5.82 ns | - |
| SimpleInjector | 7.91 ns | 4.79 ns | - |
| Autofac | 100.53 ns | 74.12 ns | 808 B |

**Key insight:** SSDI achieves near-zero overhead singleton resolution, competitive with the fastest containers. On .NET 10, SSDI is the **2nd fastest** at just 3.45ns.

### Transient Resolution

Creating new instances on each resolution.

| Container | .NET 8 | .NET 10 | Allocated |
|-----------|-------:|--------:|----------:|
| Grace | 65.18 ns | 48.81 ns | 240 B |
| **SSDI** | **63.17 ns** | **58.42 ns** | **240 B** |
| DryIoc | 74.92 ns | 67.45 ns | 240 B |
| MS.DI | 81.57 ns | 69.00 ns | 240 B |
| SimpleInjector | 106.42 ns | 86.25 ns | 240 B |
| Autofac | 1,415.67 ns | 1,179.15 ns | 8,320 B |

**Key insight:** SSDI is the **fastest** on .NET 8 for transient resolution and matches top containers on .NET 10 with minimal allocations.

### Combined (Singleton + Transient)

Mixed resolution patterns typical in real applications.

| Container | .NET 8 | .NET 10 | Allocated |
|-----------|-------:|--------:|----------:|
| Grace | 9.28 ns | 7.49 ns | 56 B |
| MS.DI | 10.76 ns | 9.27 ns | 56 B |
| DryIoc | 10.81 ns | 9.71 ns | 56 B |
| SimpleInjector | 13.99 ns | 9.85 ns | 56 B |
| **SSDI** | **15.12 ns** | **12.66 ns** | **56 B** |
| Autofac | 345.04 ns | 271.40 ns | 1,720 B |

### Complex Graph Resolution

Resolving types with multiple dependencies. This benchmark highlights the difference between **lazy** and **eager** compilation modes.

| Container | .NET 8 | .NET 10 | Allocated |
|-----------|-------:|--------:|----------:|
| MS.DI | 17.99 ns | 15.76 ns | 136 B |
| Grace | 17.71 ns | 16.09 ns | 136 B |
| DryIoc | 18.32 ns | 17.09 ns | 136 B |
| **SSDI (eager)** | **22.47 ns** | **19.42 ns** | **136 B** |
| SimpleInjector | 23.68 ns | 17.42 ns | 136 B |
| **SSDI (lazy)** | **46.97 ns** | **41.28 ns** | **136 B** |
| Autofac | 1,155.34 ns | 846.74 ns | 4,384 B |

#### Lazy vs Eager: The Key Difference

| Mode | Resolution (.NET 10) | Registration (.NET 10) | Best For |
|------|---------------------:|-----------------------:|----------|
| **Lazy (default)** | 41.28 ns | 26.91 μs | Hot-swapping, plugins, dynamic registration |
| **Eager** | 19.42 ns | 10.40 ms | Fixed service graphs, maximum resolution speed |

**SSDI Eager mode achieves near-parity with MS.DI/Grace/DryIoc** - only ~3ns slower on .NET 10. The trade-off is ~10ms registration time vs ~27μs for lazy mode.

Use eager mode when you want maximum resolution performance and can accept slower startup.

### Container Setup (Registration)

Time to register services.

| Container | .NET 8 | .NET 10 | Allocated |
|-----------|-------:|--------:|----------:|
| DryIoc | 0.98 μs | 0.82 μs | 4.0 KB |
| MS.DI | 1.54 μs | 1.42 μs | 12.4 KB |
| Grace | 4.79 μs | 4.23 μs | 21.3 KB |
| SimpleInjector | 14.47 μs | 14.29 μs | 55.6 KB |
| Autofac | 17.02 μs | 14.48 μs | 73.8 KB |
| **SSDI (lazy)** | **29.31 μs** | **26.91 μs** | **30.4 KB** |
| **SSDI (eager)** | **9.75 ms** | **10.40 ms** | **490.6 KB** |

**Note:** SSDI lazy mode (default) has acceptable registration time (~27μs). Eager mode trades ~10ms registration time for the fastest resolution performance.

## Performance Characteristics

### Compilation Modes

SSDI supports two compilation modes, controlled by the `EagerCompilation` property:

```csharp
// Lazy mode (default) - fast registration, compiles on first resolution
var container = new DependencyInjectionContainer();

// Eager mode - slower registration, fastest resolution
var container = new DependencyInjectionContainer { EagerCompilation = true };
```

#### Lazy Mode (Default)

Factories are compiled on first resolution. Registration is fast, but the first `Locate<T>()` call for each type incurs compilation overhead.

```csharp
container.Configure(c =>
{
    c.Export<MyService>();  // Just metadata registered (~27μs)
});

var service = container.Locate<MyService>();  // Factory compiled here (slower)
var service2 = container.Locate<MyService>(); // Uses cached factory (fast)
```

**Benefit:** Fast registration (~27μs). Good for dynamic registration, hot-swapping, and plugin systems.

#### Eager Mode

Factories are pre-compiled during `Configure()` with singletons embedded as constants. Registration is slower, but all resolutions are fast.

```csharp
var container = new DependencyInjectionContainer { EagerCompilation = true };
container.Configure(c =>
{
    c.Export<MyService>();  // Factory compiled here (~10ms for all services)
});

var service = container.Locate<MyService>();  // Uses pre-compiled factory (fast)
```

**Benefit:** Fastest resolution (~19ns), near-parity with MS.DI/Grace/DryIoc. Singletons are embedded directly as constants - no dictionary lookups at runtime.

### Expression Trees

SSDI compiles resolution logic to IL using expression trees:

```csharp
// Conceptually, SSDI generates code like:
Func<Scope?, object> factory = scope =>
    new MyService(
        GetSingleton<ILogger>(),
        GetOrCreateScoped<IRepository>(scope));
```

**Benefit:** Near-native performance after first resolution.

### Generic Factory Cache

SSDI maintains separate caches for generic and non-generic resolution to avoid boxing:

```csharp
// No boxing - uses Func<T>
var service = container.Locate<MyService>();

// Boxing required - uses Func<object>
object service = container.Locate(typeof(MyService));
```

**Tip:** Use generic `Locate<T>()` for best performance.

### Concurrent Collections

All internal caches use `ConcurrentDictionary` for thread-safe access without locks:

```csharp
// Safe from multiple threads
Parallel.ForEach(requests, r =>
{
    var handler = container.Locate<IRequestHandler>();
    handler.Handle(r);
});
```

## Optimization Tips

### 1. Use Singletons for Shared Services

Singleton resolution is ~10x faster than transient:

```csharp
// ✅ Fast - singleton lookup
c.Export<GameEngine>().Lifestyle.Singleton();

// Slower - creates new instance each time
c.Export<GameEngine>(); // Transient
```

### 2. Resolve Once, Use Many

Cache resolved services when appropriate:

```csharp
// ❌ Resolving in hot loop
void Update()
{
    var engine = container.Locate<GameEngine>(); // Every frame
    engine.Update();
}

// ✅ Resolve once
private readonly GameEngine _engine;

public Game(GameEngine engine)
{
    _engine = engine;
}

void Update()
{
    _engine.Update();
}
```

### 3. Use Scopes for Per-Player State

Scopes provide singleton-like performance within their lifetime:

```csharp
// First resolution in scope: creates instance
var inventory = playerScope.Locate<PlayerInventory>();

// Subsequent resolutions: cached lookup
var inventory2 = playerScope.Locate<PlayerInventory>(); // Same instance
```

### 4. Prefer Generic Resolution

```csharp
// ✅ Faster - no boxing
var service = container.Locate<MyService>();

// Slower - requires boxing
var service = (MyService)container.Locate(typeof(MyService));
```

### 5. Use DIParameter Struct

The struct-based parameter API avoids allocations:

```csharp
// ✅ No allocation
var player = container.Locate<Player>(
    DIParameter.Named("id", playerId));

// Allocates parameter object
var player = container.Locate<Player>(
    new NamedParameter("id", playerId));
```

### 6. Pre-Warm or Use Eager Mode

For optimal resolution performance, either use eager mode or pre-warm in lazy mode:

```csharp
// Option 1: Eager mode - no pre-warming needed
var container = new DependencyInjectionContainer { EagerCompilation = true };
container.Configure(c =>
{
    c.Export<GameEngine>().Lifestyle.Singleton();
    c.Export<NetworkManager>().Lifestyle.Singleton();
});
// First resolution is already fast!

// Option 2: Lazy mode with pre-warming
var container = new DependencyInjectionContainer();
container.Configure(c =>
{
    c.Export<GameEngine>().Lifestyle.Singleton();
    c.Export<NetworkManager>().Lifestyle.Singleton();
});
// Pre-warm critical paths during startup
_ = container.Locate<GameEngine>();
_ = container.Locate<NetworkManager>();
```

### 7. Minimize Runtime Parameters

Registration-time parameters are faster than runtime parameters:

```csharp
// ✅ Faster - parameters baked into factory
container.Configure(c =>
{
    c.Export<Server>()
        .WithCtorParam("host", "localhost")
        .WithCtorParam("port", 8080);
});
var server = container.Locate<Server>();

// Slower - parameters matched at runtime
var server = container.Locate<Server>(
    DIParameter.Named("host", "localhost"),
    DIParameter.Named("port", 8080));
```

## When to Use SSDI

SSDI excels in scenarios where:

| Scenario | SSDI Fit |
|----------|----------|
| Game servers | ✅ Excellent |
| Real-time applications | ✅ Excellent |
| Plugin systems | ✅ Excellent |
| Dynamic registration | ✅ Excellent |
| Hot-swapping | ✅ Excellent |
| Complex dependency graphs | ✅ Excellent |
| ASP.NET Core (built-in DI available) | ⚠️ Consider MS.DI |

## Trade-offs

### SSDI Advantages

- **No build step** - Register at any time
- **Hot-swapping** - Unregister and re-register at runtime
- **Simple API** - Easy to learn and use
- **Lightweight** - Minimal memory footprint
- **Game-friendly** - Designed for game development patterns

### SSDI Trade-offs

- **Lazy mode**: Fast registration (~27μs) but ~2.5x slower complex resolution than top containers
- **Eager mode**: Slow registration (~10ms) but near-parity resolution with Grace/MS.DI/DryIoc (~19ns vs ~16ns)
- **No advanced features** - No interceptors, decorators, or child containers

Choose based on your needs:
- Use **lazy mode** for hot-swapping, plugin systems, and dynamic registration
- Use **eager mode** for fixed service graphs where maximum resolution speed matters

## Running Benchmarks

Run the included benchmarks yourself:

```bash
cd SSDI.Benchmarks
dotnet run -c Release
```

Benchmark configuration in `Benchmarks/BenchmarkConfig.cs`.

## Profiling Tips

Use a profiler to identify DI-related bottlenecks:

1. **Resolution frequency** - How often are you resolving?
2. **Transient vs Singleton** - Are frequently-used services singletons?
3. **Parameter overhead** - Are you passing runtime parameters in hot paths?
4. **Graph complexity** - How deep are your dependency trees?

```csharp
// Add timing for investigation
var sw = Stopwatch.StartNew();
var service = container.Locate<MyService>();
Console.WriteLine($"Resolution: {sw.ElapsedTicks} ticks");
```

## Next Steps

- [[Getting Started]] - Basic usage
- [[Lifetimes]] - Choosing the right lifetime
- [[API Reference]] - Complete API documentation
