[`< Back`](./)

---

# Entity

Namespace: Frent

Represents an Entity; a collection of components of unqiue type

```csharp
public struct Entity
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [ValueType](https://docs.microsoft.com/en-us/dotnet/api/system.valuetype) → [Entity](./frent.entity)<br>
Implements [IEquatable&lt;Entity&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.iequatable-1)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute), [DebuggerDisplayAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.diagnostics.debuggerdisplayattribute), [DebuggerTypeProxyAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.diagnostics.debuggertypeproxyattribute)

## Properties

### **IsNull**

Checks to see if this [Entity](./frent.entity) instance is the null entity: ([Entity](./frent.entity))

```csharp
public bool IsNull { get; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **World**

Gets the world this entity belongs to

```csharp
public World World { get; }
```

#### Property Value

[World](./frent.world)<br>

#### Exceptions

[InvalidOperationException](https://docs.microsoft.com/en-us/dotnet/api/system.invalidoperationexception)<br>
[Entity](./frent.entity) is dead.

### **ComponentTypes**

Gets the component types for this entity, ordered in update order

```csharp
public ImmutableArray<Type> ComponentTypes { get; }
```

#### Property Value

ImmutableArray&lt;Type&gt;<br>

#### Exceptions

[InvalidOperationException](https://docs.microsoft.com/en-us/dotnet/api/system.invalidoperationexception)<br>
[Entity](./frent.entity) is dead.

### **TagTypes**

Gets tags the entity has

```csharp
public ImmutableArray<Type> TagTypes { get; }
```

#### Property Value

ImmutableArray&lt;Type&gt;<br>

#### Exceptions

[InvalidOperationException](https://docs.microsoft.com/en-us/dotnet/api/system.invalidoperationexception)<br>
[Entity](./frent.entity) is dead.

## Methods

### **Has&lt;T&gt;()**

Checks to see if this [Entity](./frent.entity) has a component of Type

```csharp
bool Has<T>()
```

#### Type Parameters

`T`<br>
The type of component to check.

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
if the entity has a component of , otherwise .

### **Has(Type)**

Checks to see if this [Entity](./frent.entity) has a component of Type `type`

```csharp
bool Has(Type type)
```

#### Parameters

`type` [Type](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>
The component type to check if this entity has

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
if the entity has a component of `type`, otherwise .

### **Get&lt;T&gt;()**

Gets this [Entity](./frent.entity)'s component of type .

```csharp
T& Get<T>()
```

#### Type Parameters

`T`<br>
The type of component.

#### Returns

T&<br>
A reference to the component in memory.

#### Exceptions

[InvalidOperationException](https://docs.microsoft.com/en-us/dotnet/api/system.invalidoperationexception)<br>
[Entity](./frent.entity) is dead.

[ComponentNotFoundException&lt;T&gt;](./frent.componentnotfoundexception-1)<br>
[Entity](./frent.entity) does not have component of type .

### **Get(Type)**

Gets this [Entity](./frent.entity)'s component of type `type`.

```csharp
object Get(Type type)
```

#### Parameters

`type` [Type](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>
The type of component to get

#### Returns

[Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>
The component of type `type`

#### Exceptions

[InvalidOperationException](https://docs.microsoft.com/en-us/dotnet/api/system.invalidoperationexception)<br>
[Entity](./frent.entity) is dead.

[ComponentNotFoundException&lt;T&gt;](./frent.componentnotfoundexception-1)<br>
[Entity](./frent.entity) does not have component of type `type`.

### **TryGet&lt;T&gt;(Ref`1&)**

Attempts to get a component from an [Entity](./frent.entity).

```csharp
bool TryGet<T>(Ref`1& value)
```

#### Type Parameters

`T`<br>
The type of component.

#### Parameters

`value` Ref`1&<br>
A wrapper over a reference to the component when .

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
if this entity has a component of type , otherwise .

#### Exceptions

[InvalidOperationException](https://docs.microsoft.com/en-us/dotnet/api/system.invalidoperationexception)<br>
[Entity](./frent.entity) is dead.

### **TryGet&lt;T&gt;(Boolean&)**

Attempts to get a component from an [Entity](./frent.entity).

```csharp
T& TryGet<T>(Boolean& exists)
```

#### Type Parameters

`T`<br>
The type of component.

#### Parameters

`exists` [Boolean&](https://docs.microsoft.com/en-us/dotnet/api/system.boolean&)<br>
if this entity has a component of type , otherwise .

#### Returns

T&<br>
Potentially a reference to the component

#### Exceptions

[InvalidOperationException](https://docs.microsoft.com/en-us/dotnet/api/system.invalidoperationexception)<br>
[Entity](./frent.entity) is dead.

### **TryGet(Type, Object&)**

Attempts to get a component from an [Entity](./frent.entity).

```csharp
bool TryGet(Type type, Object& value)
```

#### Parameters

`type` [Type](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>
The type of component to try and get

`value` [Object&](https://docs.microsoft.com/en-us/dotnet/api/system.object&)<br>
A wrapper over a reference to the component when .

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
if this entity has a component of type `type`, otherwise .

#### Exceptions

[InvalidOperationException](https://docs.microsoft.com/en-us/dotnet/api/system.invalidoperationexception)<br>
[Entity](./frent.entity) is dead.

### **Add&lt;T&gt;(T&)**

Adds a component to an [Entity](./frent.entity)

```csharp
void Add<T>(T& component)
```

#### Type Parameters

`T`<br>
The type of component

#### Parameters

`component` T&<br>
The component instance to add

#### Exceptions

[InvalidOperationException](https://docs.microsoft.com/en-us/dotnet/api/system.invalidoperationexception)<br>
[Entity](./frent.entity) is dead.

[ComponentAlreadyExistsException&lt;T&gt;](./frent.componentalreadyexistsexception-1)<br>
[Entity](./frent.entity) already has a component of type

### **Add(Type, Object)**

Add a component to an [Entity](./frent.entity)

```csharp
void Add(Type type, object component)
```

#### Parameters

`type` [Type](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>
The type to add the component as. Note that a component of type DerivedClass and BaseClass are different component types.

`component` [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>
The component to add

### **Remove&lt;T&gt;()**

Removes a component from an [Entity](./frent.entity)

```csharp
void Remove<T>()
```

#### Type Parameters

`T`<br>
The type of component

#### Exceptions

[InvalidOperationException](https://docs.microsoft.com/en-us/dotnet/api/system.invalidoperationexception)<br>
[Entity](./frent.entity) is dead.

[ComponentNotFoundException](./frent.componentnotfoundexception)<br>
[Entity](./frent.entity) does not have component of type .

### **Remove(Type)**

Removes a component from an [Entity](./frent.entity)

```csharp
void Remove(Type type)
```

#### Parameters

`type` [Type](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>
The type of component to remove

#### Exceptions

[InvalidOperationException](https://docs.microsoft.com/en-us/dotnet/api/system.invalidoperationexception)<br>
[Entity](./frent.entity) is dead.

[ComponentNotFoundException](./frent.componentnotfoundexception)<br>
[Entity](./frent.entity) does not have component of type `type`.

### **Tagged&lt;T&gt;()**

Checks whether this [Entity](./frent.entity) has a specific tag, using a generic type parameter to represent the tag.

```csharp
bool Tagged<T>()
```

#### Type Parameters

`T`<br>
The type used as the tag.

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
if the tag of type  has this [Entity](./frent.entity); otherwise, .

#### Exceptions

[InvalidOperationException](https://docs.microsoft.com/en-us/dotnet/api/system.invalidoperationexception)<br>
Thrown if the [Entity](./frent.entity) is not alive.

### **Tagged(TagID)**

Checks whether this [Entity](./frent.entity) has a specific tag, using a [TagID](./frent.core.tagid) to represent the tag.

```csharp
bool Tagged(TagID tagID)
```

#### Parameters

`tagID` [TagID](./frent.core.tagid)<br>
The identifier of the tag to check.

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
if the tag identified by `tagID` has this [Entity](./frent.entity); otherwise, .

#### Exceptions

[InvalidOperationException](https://docs.microsoft.com/en-us/dotnet/api/system.invalidoperationexception)<br>
Thrown if the [Entity](./frent.entity) is not alive.

### **Tagged(Type)**

Checks whether this [Entity](./frent.entity) has a specific tag, using a [Type](https://docs.microsoft.com/en-us/dotnet/api/system.type) to represent the tag.

```csharp
bool Tagged(Type type)
```

#### Parameters

`type` [Type](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>
The [Type](https://docs.microsoft.com/en-us/dotnet/api/system.type) representing the tag to check.

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
if the tag represented by `type` has this [Entity](./frent.entity); otherwise, .

#### Exceptions

[InvalidOperationException](https://docs.microsoft.com/en-us/dotnet/api/system.invalidoperationexception)<br>
Thrown if the [Entity](./frent.entity) not alive.

**Remarks:**

Prefer the [Entity.Tagged(TagID)](./frent.entity#taggedtagid) or [Entity.Tagged&lt;T&gt;()](./frent.entity#taggedt) overloads. Use [Tag&lt;T&gt;.ID](./frent.core.tag-1#id) to get a [TagID](./frent.core.tagid) instance

### **Tag&lt;T&gt;()**

Adds a tag to this [Entity](./frent.entity). Tags are like components but do not take up extra memory.

```csharp
void Tag<T>()
```

#### Type Parameters

`T`<br>
The type to use as the tag.

#### Exceptions

[InvalidOperationException](https://docs.microsoft.com/en-us/dotnet/api/system.invalidoperationexception)<br>
[Entity](./frent.entity) is dead.

### **Tag(Type)**

Adds a tag to this [Entity](./frent.entity). Tags are like components but do not take up extra memory.

```csharp
void Tag(Type type)
```

#### Parameters

`type` [Type](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>
The type to use as a tag

#### Exceptions

[InvalidOperationException](https://docs.microsoft.com/en-us/dotnet/api/system.invalidoperationexception)<br>
[Entity](./frent.entity) is dead.

### **Tag(TagID)**

Adds a tag to this [Entity](./frent.entity). Tags are like components but do not take up extra memory.

```csharp
void Tag(TagID tagID)
```

#### Parameters

`tagID` [TagID](./frent.core.tagid)<br>
The tagID to use as the tag

#### Exceptions

[InvalidOperationException](https://docs.microsoft.com/en-us/dotnet/api/system.invalidoperationexception)<br>
[Entity](./frent.entity) is dead.

**Remarks:**

Prefer the [Entity.Tagged(TagID)](./frent.entity#taggedtagid) or [Entity.Tagged&lt;T&gt;()](./frent.entity#taggedt) overloads. Use [Tag&lt;T&gt;.ID](./frent.core.tag-1#id) to get a [TagID](./frent.core.tagid) instance

### **Detach&lt;T&gt;()**

Removes a tag from this [Entity](./frent.entity). Tags are like components but do not take up extra memory.

```csharp
bool Detach<T>()
```

#### Type Parameters

`T`<br>
The type of tag to remove.

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
if the Tag was removed successfully,  when the [Entity](./frent.entity) doesn't have the component

#### Exceptions

[InvalidOperationException](https://docs.microsoft.com/en-us/dotnet/api/system.invalidoperationexception)<br>
[Entity](./frent.entity) is dead.

### **Detach(Type)**

Removes a tag from this [Entity](./frent.entity). Tags are like components but do not take up extra memory.

```csharp
bool Detach(Type type)
```

#### Parameters

`type` [Type](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>
The type of tag to remove.

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
if the Tag was removed successfully,  when the [Entity](./frent.entity) doesn't have the component

#### Exceptions

[InvalidOperationException](https://docs.microsoft.com/en-us/dotnet/api/system.invalidoperationexception)<br>
[Entity](./frent.entity) is dead.

### **Detach(TagID)**

Removes a tag from this [Entity](./frent.entity). Tags are like components but do not take up extra memory.

```csharp
bool Detach(TagID tagID)
```

#### Parameters

`tagID` [TagID](./frent.core.tagid)<br>
The type of tag to remove.

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
if the Tag was removed successfully,  when the [Entity](./frent.entity) doesn't have the component

#### Exceptions

[InvalidOperationException](https://docs.microsoft.com/en-us/dotnet/api/system.invalidoperationexception)<br>
[Entity](./frent.entity) is dead.

### **Delete()**

Deletes this entity

```csharp
void Delete()
```

#### Exceptions

[InvalidOperationException](https://docs.microsoft.com/en-us/dotnet/api/system.invalidoperationexception)<br>
[Entity](./frent.entity) is dead.

### **IsAlive()**

Checks to see if this [Entity](./frent.entity) is still alive

```csharp
bool IsAlive()
```

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
if this entity is still alive (not deleted), otherwise

### **Equals(Object)**

Determines whether the specified object is equal to the current [Entity](./frent.entity).

```csharp
bool Equals(object obj)
```

#### Parameters

`obj` [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>
The object to compare with the current entity.

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
if the specified object is an [Entity](./frent.entity) and is equal to the current entity; otherwise, .

### **Equals(Entity)**

Determines whether the specified [Entity](./frent.entity) is equal to the current [Entity](./frent.entity).

```csharp
bool Equals(Entity other)
```

#### Parameters

`other` [Entity](./frent.entity)<br>
The entity to compare with the current entity.

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
if the specified entity is equal to the current entity; otherwise, .

### **GetHashCode()**

Serves as the default hash function.

```csharp
int GetHashCode()
```

#### Returns

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
A hash code for the current [Entity](./frent.entity).

---

[`< Back`](./)
