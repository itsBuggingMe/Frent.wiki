#### [Frent](index.md 'index')
### [Frent.Core](Frent.Core.md 'Frent.Core')

## EntityType Struct

Represents an entity's type, or set of component and tag types that make it up

```csharp
public struct EntityType :
System.IEquatable<Frent.Core.EntityType>
```

Implements [System.IEquatable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.IEquatable-1 'System.IEquatable`1')[EntityType](Frent.Core.EntityType.md 'Frent.Core.EntityType')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.IEquatable-1 'System.IEquatable`1')

| Properties | |
| :--- | :--- |
| [Tags](Frent.Core.EntityType.Tags.md 'Frent.Core.EntityType.Tags') | The tag types |
| [Types](Frent.Core.EntityType.Types.md 'Frent.Core.EntityType.Types') | The component types |

| Methods | |
| :--- | :--- |
| [Equals(EntityType)](Frent.Core.EntityType.Equals(Frent.Core.EntityType).md 'Frent.Core.EntityType.Equals(Frent.Core.EntityType)') | Checks if this [EntityType](Frent.Core.EntityType.md 'Frent.Core.EntityType') represents the same ID as [other](Frent.Core.EntityType.Equals(Frent.Core.EntityType).md#Frent.Core.EntityType.Equals(Frent.Core.EntityType).other 'Frent.Core.EntityType.Equals(Frent.Core.EntityType).other') |
| [Equals(object)](Frent.Core.EntityType.Equals(object).md 'Frent.Core.EntityType.Equals(object)') | Checks if this [EntityType](Frent.Core.EntityType.md 'Frent.Core.EntityType') represents the same ID as [obj](Frent.Core.EntityType.Equals(object).md#Frent.Core.EntityType.Equals(object).obj 'Frent.Core.EntityType.Equals(object).obj') |
| [GetHashCode()](Frent.Core.EntityType.GetHashCode().md 'Frent.Core.EntityType.GetHashCode()') | Gets the hash code for this [EntityType](Frent.Core.EntityType.md 'Frent.Core.EntityType') |
| [HasComponent(ComponentID)](Frent.Core.EntityType.HasComponent(Frent.Core.ComponentID).md 'Frent.Core.EntityType.HasComponent(Frent.Core.ComponentID)') | Checks if this [EntityType](Frent.Core.EntityType.md 'Frent.Core.EntityType') has a component represented by a [ComponentID](Frent.Core.ComponentID.md 'Frent.Core.ComponentID') |
| [HasTag(TagID)](Frent.Core.EntityType.HasTag(Frent.Core.TagID).md 'Frent.Core.EntityType.HasTag(Frent.Core.TagID)') | Checks if this [EntityType](Frent.Core.EntityType.md 'Frent.Core.EntityType') has a tag represented by a [TagID](Frent.Core.TagID.md 'Frent.Core.TagID') |

| Operators | |
| :--- | :--- |
| [operator ==(EntityType, EntityType)](Frent.Core.EntityType.op_Equality(Frent.Core.EntityType,Frent.Core.EntityType).md 'Frent.Core.EntityType.op_Equality(Frent.Core.EntityType, Frent.Core.EntityType)') | Checks if two [EntityType](Frent.Core.EntityType.md 'Frent.Core.EntityType') instances represent the same ID |
| [operator !=(EntityType, EntityType)](Frent.Core.EntityType.op_Inequality(Frent.Core.EntityType,Frent.Core.EntityType).md 'Frent.Core.EntityType.op_Inequality(Frent.Core.EntityType, Frent.Core.EntityType)') | Checks if two [EntityType](Frent.Core.EntityType.md 'Frent.Core.EntityType') instances represent different IDs |
