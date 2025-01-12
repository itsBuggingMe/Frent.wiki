[`< Back`](../../)

---

# TagID

Namespace: Frent.Core

Represents a specific type as a tag, and can be used for tag related queries

```csharp
public struct TagID
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [ValueType](https://docs.microsoft.com/en-us/dotnet/api/system.valuetype) → [TagID](./frent/core/tagid)<br>
Implements [IEquatable&lt;TagID&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.iequatable-1)<br>
Attributes [IsReadOnlyAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.isreadonlyattribute)

## Properties

### **Type**

The type that this TagID represents

```csharp
public Type Type { get; }
```

#### Property Value

[Type](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>

## Methods

### **Equals(TagID)**

Checks if this TagID instance represents the same type as `other`

```csharp
bool Equals(TagID other)
```

#### Parameters

`other` [TagID](./frent/core/tagid)<br>
The tag to compare against

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
when they represent the same type,  otherwise

### **Equals(Object)**

Checks if this TagID instance represents the same type as `other`

```csharp
bool Equals(object other)
```

#### Parameters

`other` [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>
The tag to compare against

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
when they represent the same type,  otherwise

### **GetHashCode()**

Gets the hashcode of this [TagID](./frent/core/tagid)

```csharp
int GetHashCode()
```

#### Returns

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
A unique code representing the [TagID](./frent/core/tagid)

---

[`< Back`](../../)
