#### [Frent](index.md 'index')
### [Frent](Frent.md 'Frent').[EntityExtensions](Frent.EntityExtensions.md 'Frent.EntityExtensions')

## EntityExtensions.Deconstruct<T>(this Entity, T) Method

Deconstructs the constituent components of an entity

```csharp
public static void Deconstruct<T>(this ref Frent.Entity e, out T comp);
```
#### Type parameters

<a name='Frent.EntityExtensions.Deconstruct_T_(thisFrent.Entity,T).T'></a>

`T`

The component type to deconstruct
#### Parameters

<a name='Frent.EntityExtensions.Deconstruct_T_(thisFrent.Entity,T).e'></a>

`e` [Entity](Frent.Entity.md 'Frent.Entity')

<a name='Frent.EntityExtensions.Deconstruct_T_(thisFrent.Entity,T).comp'></a>

`comp` [T](Frent.EntityExtensions.Deconstruct_T_(thisFrent.Entity,T).md#Frent.EntityExtensions.Deconstruct_T_(thisFrent.Entity,T).T 'Frent.EntityExtensions.Deconstruct<T>(this Frent.Entity, T).T')

The entity's component of type [T](Frent.EntityExtensions.Deconstruct_T_(thisFrent.Entity,T).md#Frent.EntityExtensions.Deconstruct_T_(thisFrent.Entity,T).T 'Frent.EntityExtensions.Deconstruct<T>(this Frent.Entity, T).T')

#### Exceptions

[System.InvalidOperationException](https://docs.microsoft.com/en-us/dotnet/api/System.InvalidOperationException 'System.InvalidOperationException')  
The entity is not alive

[Frent.ComponentNotFoundException&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/Frent.ComponentNotFoundException-1 'Frent.ComponentNotFoundException`1')  
The entity does not have a component of type [T](Frent.EntityExtensions.Deconstruct_T_(thisFrent.Entity,T).md#Frent.EntityExtensions.Deconstruct_T_(thisFrent.Entity,T).T 'Frent.EntityExtensions.Deconstruct<T>(this Frent.Entity, T).T')