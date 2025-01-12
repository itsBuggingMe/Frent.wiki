[`< Back`](../../)

---

# Ref&lt;T&gt;

Namespace: Frent.Core

#### Caution

Types with embedded references are not supported in this version of your compiler.

---

A wrapper ref struct over a reference to a

```csharp
public struct Ref<T>
```

#### Type Parameters

`T`<br>
The type this [Ref&lt;T&gt;](frent/core/ref-1) wraps over

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [ValueType](https://docs.microsoft.com/en-us/dotnet/api/system.valuetype) → [Ref&lt;T&gt;](frent/core/ref-1)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute), [IsByRefLikeAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.isbyreflikeattribute), [ObsoleteAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.obsoleteattribute), [CompilerFeatureRequiredAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.compilerfeaturerequiredattribute)

## Properties

### **Component**

The wrapped reference to

```csharp
public T& Component { get; }
```

#### Property Value

T&<br>

## Methods

### **ToString()**

Calls the wrapped 's ToString() function, or returns null.

```csharp
string ToString()
```

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
A string representation of the wrapped 's

---

[`< Back`](../../)
