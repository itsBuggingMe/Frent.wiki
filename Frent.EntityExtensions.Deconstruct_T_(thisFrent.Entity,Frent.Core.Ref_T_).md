#### [Frent](index.md 'index')
### [Frent](Frent.md 'Frent').[EntityExtensions](Frent.EntityExtensions.md 'Frent.EntityExtensions')

## EntityExtensions.Deconstruct<T>(this Entity, Ref<T>) Method

Deconstructs the constituent components of an entity as reference(s)

```csharp
public static void Deconstruct<T>(this ref Frent.Entity e, out Frent.Core.Ref<T> comp);
```
#### Type parameters

<a name='Frent.EntityExtensions.Deconstruct_T_(thisFrent.Entity,Frent.Core.Ref_T_).T'></a>

`T`

The component type to deconstruct
#### Parameters

<a name='Frent.EntityExtensions.Deconstruct_T_(thisFrent.Entity,Frent.Core.Ref_T_).e'></a>

`e` [Entity](Frent.Entity.md 'Frent.Entity')

<a name='Frent.EntityExtensions.Deconstruct_T_(thisFrent.Entity,Frent.Core.Ref_T_).comp'></a>

`comp` [Frent.Core.Ref&lt;](Frent.Core.Ref_T_.md 'Frent.Core.Ref<T>')[T](Frent.EntityExtensions.Deconstruct_T_(thisFrent.Entity,Frent.Core.Ref_T_).md#Frent.EntityExtensions.Deconstruct_T_(thisFrent.Entity,Frent.Core.Ref_T_).T 'Frent.EntityExtensions.Deconstruct<T>(this Frent.Entity, Frent.Core.Ref<T>).T')[&gt;](Frent.Core.Ref_T_.md 'Frent.Core.Ref<T>')

The reference to the entity's component of type [T](Frent.EntityExtensions.Deconstruct_T_(thisFrent.Entity,Frent.Core.Ref_T_).md#Frent.EntityExtensions.Deconstruct_T_(thisFrent.Entity,Frent.Core.Ref_T_).T 'Frent.EntityExtensions.Deconstruct<T>(this Frent.Entity, Frent.Core.Ref<T>).T')

#### Exceptions

[System.InvalidOperationException](https://docs.microsoft.com/en-us/dotnet/api/System.InvalidOperationException 'System.InvalidOperationException')  
The entity is not alive

[Frent.ComponentNotFoundException&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/Frent.ComponentNotFoundException-1 'Frent.ComponentNotFoundException`1')  
The entity does not have a component of type [T](Frent.EntityExtensions.Deconstruct_T_(thisFrent.Entity,Frent.Core.Ref_T_).md#Frent.EntityExtensions.Deconstruct_T_(thisFrent.Entity,Frent.Core.Ref_T_).T 'Frent.EntityExtensions.Deconstruct<T>(this Frent.Entity, Frent.Core.Ref<T>).T')