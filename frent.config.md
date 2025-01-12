[`< Back`](./)

---

# Config

Namespace: Frent

Config information for a [World](./frent.world)

```csharp
public class Config
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Config](./frent.config)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute)

## Properties

### **ThreadCount**

The number of threads to use when multithreading

```csharp
public int ThreadCount { get; }
```

#### Property Value

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

### **MultiThreadedUpdate**

Whether or not to multithread [World.Update()](./frent.world#update)

```csharp
public bool MultiThreadedUpdate { get; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **Multithreaded**

The default multithreaded config

```csharp
public static Config Multithreaded { get; }
```

#### Property Value

[Config](./frent.config)<br>

### **Singlethreaded**

The default singlethreaded config

```csharp
public static Config Singlethreaded { get; }
```

#### Property Value

[Config](./frent.config)<br>

## Constructors

### **Config(Int32, Boolean)**

Config information for a [World](./frent.world)

```csharp
public Config(int threadCount, bool multiThreadedUpdate)
```

#### Parameters

`threadCount` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
The number of threads to use when multithreading

`multiThreadedUpdate` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
Whether or not to multithread [World.Update()](./frent.world#update)

---

[`< Back`](./)
