[`< Back`](../)

---

# EntityExtensions

Namespace: Frent

```csharp
public static class EntityExtensions
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [EntityExtensions](./frent/entityextensions)<br>
Attributes [ExtensionAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.extensionattribute)

## Methods

### **Deconstruct&lt;T&gt;(Entity&, Ref`1&)**

Deconstructs the constituent components of an entity as reference(s)

```csharp
public static void Deconstruct<T>(Entity& e, Ref`1& comp)
```

#### Type Parameters

`T`<br>
The component type to deconstruct

#### Parameters

`e` [Entity&](./frent/entity&)<br>

`comp` Ref`1&<br>
The reference to the entity's component of type

#### Exceptions

[InvalidOperationException](https://docs.microsoft.com/en-us/dotnet/api/system.invalidoperationexception)<br>
The entity is not alive

[ComponentNotFoundException&lt;T&gt;](./frent/componentnotfoundexception-1)<br>
The entity does not have a component of type

### **Deconstruct&lt;T&gt;(Entity&, T&)**

Deconstructs the constituent components of an entity

```csharp
public static void Deconstruct<T>(Entity& e, T& comp)
```

#### Type Parameters

`T`<br>
The component type to deconstruct

#### Parameters

`e` [Entity&](./frent/entity&)<br>

`comp` T&<br>
The entity's component of type

#### Exceptions

[InvalidOperationException](https://docs.microsoft.com/en-us/dotnet/api/system.invalidoperationexception)<br>
The entity is not alive

[ComponentNotFoundException&lt;T&gt;](./frent/componentnotfoundexception-1)<br>
The entity does not have a component of type

---

[`< Back`](../)
