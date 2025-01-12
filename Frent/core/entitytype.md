[`< Back`](../../)

---

# EntityType

Namespace: Frent.Core

Represents an entity's type, or set of component and tag types that make it up

```csharp
public struct EntityType
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [ValueType](https://docs.microsoft.com/en-us/dotnet/api/system.valuetype) → [EntityType](./frent/core/entitytype)<br>
Implements [IEquatable&lt;EntityType&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.iequatable-1)

## Properties

### **Types**

The component types

```csharp
public ImmutableArray<Type> Types { get; }
```

#### Property Value

ImmutableArray&lt;Type&gt;<br>

### **Tags**

The tag types

```csharp
public ImmutableArray<Type> Tags { get; }
```

#### Property Value

ImmutableArray&lt;Type&gt;<br>

## Methods

### **HasComponent(ComponentID)**

Checks if this [EntityType](./frent/core/entitytype) has a component represented by a [ComponentID](./frent/core/componentid)

```csharp
bool HasComponent(ComponentID componentID)
```

#### Parameters

`componentID` [ComponentID](./frent/core/componentid)<br>
The ID of the component type to check if this [EntityType](./frent/core/entitytype) has

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
if this Entity type has a component of the specified component ID,  otherwise

### **HasTag(TagID)**

Checks if this [EntityType](./frent/core/entitytype) has a tag represented by a [TagID](./frent/core/tagid)

```csharp
bool HasTag(TagID tagID)
```

#### Parameters

`tagID` [TagID](./frent/core/tagid)<br>
The ID of the tag type to check if this [EntityType](./frent/core/entitytype) has

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
if this Entity type has a tag of the specified tag ID,  otherwise

### **Equals(EntityType)**

Checks if this [EntityType](./frent/core/entitytype) represents the same ID as `other`

```csharp
bool Equals(EntityType other)
```

#### Parameters

`other` [EntityType](./frent/core/entitytype)<br>
The EntityType to compare against

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
if they represent the same ID,  otherwise

### **Equals(Object)**

Checks if this [EntityType](./frent/core/entitytype) represents the same ID as `obj`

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

Gets the hash code for this [EntityType](./frent/core/entitytype)

```csharp
int GetHashCode()
```

#### Returns

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
An integer hash code representing this [EntityType](./frent/core/entitytype)

---

[`< Back`](../../)
