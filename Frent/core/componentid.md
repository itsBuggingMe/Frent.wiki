[`< Back`](../../)

---

# ComponentID

Namespace: Frent.Core

A lightweight struct that represents a component type. Used for fast lookups

```csharp
public struct ComponentID
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [ValueType](https://docs.microsoft.com/en-us/dotnet/api/system.valuetype) → [ComponentID](./frent/core/componentid)<br>
Implements [IEquatable&lt;ComponentID&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.iequatable-1)<br>
Attributes [IsReadOnlyAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.isreadonlyattribute)

## Properties

### **Type**

The type of component this component ID represents

```csharp
public Type Type { get; }
```

#### Property Value

[Type](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>

## Methods

### **Equals(ComponentID)**

Checks if this ComponentID instance represents the same ID as `other`

```csharp
bool Equals(ComponentID other)
```

#### Parameters

`other` [ComponentID](./frent/core/componentid)<br>
The ComponentID to compare against

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
if they represent the same ID,  otherwise

### **Equals(Object)**

Checks if this ComponentID instance represents the same ID as `obj`

```csharp
bool Equals(object obj)
```

#### Parameters

`obj` [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>
The object to compare against

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
if they represent the same ID,  otherwise

### **GetHashCode()**

Gets the hash code for this ComponentID

```csharp
int GetHashCode()
```

#### Returns

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
An integer hash code representing this ComponentID

---

[`< Back`](../../)
