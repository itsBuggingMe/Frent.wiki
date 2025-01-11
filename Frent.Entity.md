#### [Frent](index.md 'index')
### [Frent](Frent.md 'Frent')

## Entity Struct

Represents an Entity; a collection of components of unqiue type

```csharp
public struct Entity :
System.IEquatable<Frent.Entity>
```

Implements [System.IEquatable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.IEquatable-1 'System.IEquatable`1')[Entity](Frent.Entity.md 'Frent.Entity')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.IEquatable-1 'System.IEquatable`1')

| Properties | |
| :--- | :--- |
| [ComponentTypes](Frent.Entity.ComponentTypes.md 'Frent.Entity.ComponentTypes') | Gets the component types for this entity, ordered in update order |
| [IsNull](Frent.Entity.IsNull.md 'Frent.Entity.IsNull') | Checks to see if this [Entity](Frent.Entity.md 'Frent.Entity') instance is the null entity: [default](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/default 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/default')([Entity](Frent.Entity.md 'Frent.Entity')) |
| [TagTypes](Frent.Entity.TagTypes.md 'Frent.Entity.TagTypes') | Gets tags the entity has |
| [World](Frent.Entity.World.md 'Frent.Entity.World') | Gets the world this entity belongs to |

| Methods | |
| :--- | :--- |
| [Add(Type, object)](Frent.Entity.Add(System.Type,object).md 'Frent.Entity.Add(System.Type, object)') | Add a component to an [Entity](Frent.Entity.md 'Frent.Entity') |
| [Add&lt;T&gt;(T)](Frent.Entity.Add_T_(T).md 'Frent.Entity.Add<T>(T)') | Adds a component to an [Entity](Frent.Entity.md 'Frent.Entity') |
| [Delete()](Frent.Entity.Delete().md 'Frent.Entity.Delete()') | Deletes this entity |
| [Detach(TagID)](Frent.Entity.Detach(Frent.Core.TagID).md 'Frent.Entity.Detach(Frent.Core.TagID)') | Removes a tag from this [Entity](Frent.Entity.md 'Frent.Entity'). Tags are like components but do not take up extra memory. |
| [Detach(Type)](Frent.Entity.Detach(System.Type).md 'Frent.Entity.Detach(System.Type)') | Removes a tag from this [Entity](Frent.Entity.md 'Frent.Entity'). Tags are like components but do not take up extra memory. |
| [Detach&lt;T&gt;()](Frent.Entity.Detach_T_().md 'Frent.Entity.Detach<T>()') | Removes a tag from this [Entity](Frent.Entity.md 'Frent.Entity'). Tags are like components but do not take up extra memory. |
| [Equals(Entity)](Frent.Entity.Equals(Frent.Entity).md 'Frent.Entity.Equals(Frent.Entity)') | Determines whether the specified [Entity](Frent.Entity.md 'Frent.Entity') is equal to the current [Entity](Frent.Entity.md 'Frent.Entity'). |
| [Equals(object)](Frent.Entity.Equals(object).md 'Frent.Entity.Equals(object)') | Determines whether the specified object is equal to the current [Entity](Frent.Entity.md 'Frent.Entity'). |
| [Get(Type)](Frent.Entity.Get(System.Type).md 'Frent.Entity.Get(System.Type)') | Gets this [Entity](Frent.Entity.md 'Frent.Entity')'s component of type [type](Frent.Entity.Get(System.Type).md#Frent.Entity.Get(System.Type).type 'Frent.Entity.Get(System.Type).type'). |
| [Get&lt;T&gt;()](Frent.Entity.Get_T_().md 'Frent.Entity.Get<T>()') | Gets this [Entity](Frent.Entity.md 'Frent.Entity')'s component of type [T](Frent.Entity.Get_T_().md#Frent.Entity.Get_T_().T 'Frent.Entity.Get<T>().T'). |
| [GetHashCode()](Frent.Entity.GetHashCode().md 'Frent.Entity.GetHashCode()') | Serves as the default hash function. |
| [Has(Type)](Frent.Entity.Has(System.Type).md 'Frent.Entity.Has(System.Type)') | Checks to see if this [Entity](Frent.Entity.md 'Frent.Entity') has a component of Type [type](Frent.Entity.Has(System.Type).md#Frent.Entity.Has(System.Type).type 'Frent.Entity.Has(System.Type).type') |
| [Has&lt;T&gt;()](Frent.Entity.Has_T_().md 'Frent.Entity.Has<T>()') | Checks to see if this [Entity](Frent.Entity.md 'Frent.Entity') has a component of Type [T](Frent.Entity.Has_T_().md#Frent.Entity.Has_T_().T 'Frent.Entity.Has<T>().T') |
| [IsAlive()](Frent.Entity.IsAlive().md 'Frent.Entity.IsAlive()') | Checks to see if this [Entity](Frent.Entity.md 'Frent.Entity') is still alive |
| [Remove(Type)](Frent.Entity.Remove(System.Type).md 'Frent.Entity.Remove(System.Type)') | Removes a component from an [Entity](Frent.Entity.md 'Frent.Entity') |
| [Remove&lt;T&gt;()](Frent.Entity.Remove_T_().md 'Frent.Entity.Remove<T>()') | Removes a component from an [Entity](Frent.Entity.md 'Frent.Entity') |
| [Tag(TagID)](Frent.Entity.Tag(Frent.Core.TagID).md 'Frent.Entity.Tag(Frent.Core.TagID)') | Adds a tag to this [Entity](Frent.Entity.md 'Frent.Entity'). Tags are like components but do not take up extra memory. |
| [Tag(Type)](Frent.Entity.Tag(System.Type).md 'Frent.Entity.Tag(System.Type)') | Adds a tag to this [Entity](Frent.Entity.md 'Frent.Entity'). Tags are like components but do not take up extra memory. |
| [Tag&lt;T&gt;()](Frent.Entity.Tag_T_().md 'Frent.Entity.Tag<T>()') | Adds a tag to this [Entity](Frent.Entity.md 'Frent.Entity'). Tags are like components but do not take up extra memory. |
| [Tagged(TagID)](Frent.Entity.Tagged(Frent.Core.TagID).md 'Frent.Entity.Tagged(Frent.Core.TagID)') | Checks whether this [Entity](Frent.Entity.md 'Frent.Entity') has a specific tag, using a [TagID](Frent.Core.TagID.md 'Frent.Core.TagID') to represent the tag. |
| [Tagged(Type)](Frent.Entity.Tagged(System.Type).md 'Frent.Entity.Tagged(System.Type)') | Checks whether this [Entity](Frent.Entity.md 'Frent.Entity') has a specific tag, using a [System.Type](https://docs.microsoft.com/en-us/dotnet/api/System.Type 'System.Type') to represent the tag. |
| [Tagged&lt;T&gt;()](Frent.Entity.Tagged_T_().md 'Frent.Entity.Tagged<T>()') | Checks whether this [Entity](Frent.Entity.md 'Frent.Entity') has a specific tag, using a generic type parameter to represent the tag. |
| [TryGet(Type, object)](Frent.Entity.TryGet(System.Type,object).md 'Frent.Entity.TryGet(System.Type, object)') | Attempts to get a component from an [Entity](Frent.Entity.md 'Frent.Entity'). |
| [TryGet&lt;T&gt;(bool)](Frent.Entity.TryGet_T_(bool).md 'Frent.Entity.TryGet<T>(bool)') | Attempts to get a component from an [Entity](Frent.Entity.md 'Frent.Entity'). |
| [TryGet&lt;T&gt;(Ref&lt;T&gt;)](Frent.Entity.TryGet_T_(Frent.Core.Ref_T_).md 'Frent.Entity.TryGet<T>(Frent.Core.Ref<T>)') | Attempts to get a component from an [Entity](Frent.Entity.md 'Frent.Entity'). |

| Operators | |
| :--- | :--- |
| [operator ==(Entity, Entity)](Frent.Entity.op_Equality(Frent.Entity,Frent.Entity).md 'Frent.Entity.op_Equality(Frent.Entity, Frent.Entity)') | Checks if two [Entity](Frent.Entity.md 'Frent.Entity') structs refer to the same entity. |
| [operator !=(Entity, Entity)](Frent.Entity.op_Inequality(Frent.Entity,Frent.Entity).md 'Frent.Entity.op_Inequality(Frent.Entity, Frent.Entity)') | Checks if two [Entity](Frent.Entity.md 'Frent.Entity') structs do not refer to the same entity. |
