#### [Frent](index.md 'index')
### [Frent.Core](Frent.Core.md 'Frent.Core')

## ComponentID Struct

A lightweight struct that represents a component type. Used for fast lookups

```csharp
public readonly struct ComponentID :
System.IEquatable<Frent.Core.ComponentID>
```

Implements [System.IEquatable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.IEquatable-1 'System.IEquatable`1')[ComponentID](Frent.Core.ComponentID.md 'Frent.Core.ComponentID')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.IEquatable-1 'System.IEquatable`1')

| Properties | |
| :--- | :--- |
| [Type](Frent.Core.ComponentID.Type.md 'Frent.Core.ComponentID.Type') | The type of component this component ID represents |

| Methods | |
| :--- | :--- |
| [Equals(ComponentID)](Frent.Core.ComponentID.Equals(Frent.Core.ComponentID).md 'Frent.Core.ComponentID.Equals(Frent.Core.ComponentID)') | Checks if this ComponentID instance represents the same ID as [other](Frent.Core.ComponentID.Equals(Frent.Core.ComponentID).md#Frent.Core.ComponentID.Equals(Frent.Core.ComponentID).other 'Frent.Core.ComponentID.Equals(Frent.Core.ComponentID).other') |
| [Equals(object)](Frent.Core.ComponentID.Equals(object).md 'Frent.Core.ComponentID.Equals(object)') | Checks if this ComponentID instance represents the same ID as [obj](Frent.Core.ComponentID.Equals(object).md#Frent.Core.ComponentID.Equals(object).obj 'Frent.Core.ComponentID.Equals(object).obj') |
| [GetHashCode()](Frent.Core.ComponentID.GetHashCode().md 'Frent.Core.ComponentID.GetHashCode()') | Gets the hash code for this ComponentID |

| Operators | |
| :--- | :--- |
| [operator ==(ComponentID, ComponentID)](Frent.Core.ComponentID.op_Equality(Frent.Core.ComponentID,Frent.Core.ComponentID).md 'Frent.Core.ComponentID.op_Equality(Frent.Core.ComponentID, Frent.Core.ComponentID)') | Checks if two ComponentID instances represent the same ID |
| [operator !=(ComponentID, ComponentID)](Frent.Core.ComponentID.op_Inequality(Frent.Core.ComponentID,Frent.Core.ComponentID).md 'Frent.Core.ComponentID.op_Inequality(Frent.Core.ComponentID, Frent.Core.ComponentID)') | Checks if two ComponentID instances represent different IDs |
