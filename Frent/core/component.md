[`< Back`](../../)

---

# Component

Namespace: Frent.Core

Class for registering components

```csharp
public static class Component
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Component](frent/core/component)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute)

## Methods

### **RegisterComponent&lt;T&gt;()**

Register components with this method to be able to use them programmically. Note that components that implement an IComponent interface do not need to be registered

```csharp
public static void RegisterComponent<T>()
```

#### Type Parameters

`T`<br>
The type of component to implement

---

[`< Back`](../../)
