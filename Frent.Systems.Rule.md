#### [Frent](index.md 'index')
### [Frent.Systems](Frent.Systems.md 'Frent.Systems')

## Rule Struct

Encapsulates a check for an entity, used to filter queries

```csharp
public struct Rule :
System.IEquatable<Frent.Systems.Rule>
```

Implements [System.IEquatable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.IEquatable-1 'System.IEquatable`1')[Rule](Frent.Systems.Rule.md 'Frent.Systems.Rule')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.IEquatable-1 'System.IEquatable`1')

| Methods | |
| :--- | :--- |
| [Delegate(Func&lt;EntityType,bool&gt;)](Frent.Systems.Rule.Delegate(System.Func_Frent.Core.EntityType,bool_).md 'Frent.Systems.Rule.Delegate(System.Func<Frent.Core.EntityType,bool>)') | Creates a custom delegate-based rule. |
| [Equals(Rule)](Frent.Systems.Rule.Equals(Frent.Systems.Rule).md 'Frent.Systems.Rule.Equals(Frent.Systems.Rule)') | Determines whether this [Rule](Frent.Systems.Rule.md 'Frent.Systems.Rule') is equal to another [Rule](Frent.Systems.Rule.md 'Frent.Systems.Rule'). |
| [Equals(object)](Frent.Systems.Rule.Equals(object).md 'Frent.Systems.Rule.Equals(object)') | Determines whether this [Rule](Frent.Systems.Rule.md 'Frent.Systems.Rule') is equal to an object. |
| [GetHashCode()](Frent.Systems.Rule.GetHashCode().md 'Frent.Systems.Rule.GetHashCode()') | Gets a hash code for this [Rule](Frent.Systems.Rule.md 'Frent.Systems.Rule'). |
| [HasComponent(ComponentID)](Frent.Systems.Rule.HasComponent(Frent.Core.ComponentID).md 'Frent.Systems.Rule.HasComponent(Frent.Core.ComponentID)') | Creates a rule that applies when an archetype has the specified component. |
| [HasTag(TagID)](Frent.Systems.Rule.HasTag(Frent.Core.TagID).md 'Frent.Systems.Rule.HasTag(Frent.Core.TagID)') | Creates a rule that applies when an archetype has the specified tag. |
| [NotComponent(ComponentID)](Frent.Systems.Rule.NotComponent(Frent.Core.ComponentID).md 'Frent.Systems.Rule.NotComponent(Frent.Core.ComponentID)') | Creates a rule that applies when an archetype does not have the specified component. |
| [NotTag(TagID)](Frent.Systems.Rule.NotTag(Frent.Core.TagID).md 'Frent.Systems.Rule.NotTag(Frent.Core.TagID)') | Creates a rule that applies when an archetype does not have the specified tag. |

| Operators | |
| :--- | :--- |
| [operator ==(Rule, Rule)](Frent.Systems.Rule.op_Equality(Frent.Systems.Rule,Frent.Systems.Rule).md 'Frent.Systems.Rule.op_Equality(Frent.Systems.Rule, Frent.Systems.Rule)') | Determines whether two [Rule](Frent.Systems.Rule.md 'Frent.Systems.Rule') instances are equal. |
| [operator !=(Rule, Rule)](Frent.Systems.Rule.op_Inequality(Frent.Systems.Rule,Frent.Systems.Rule).md 'Frent.Systems.Rule.op_Inequality(Frent.Systems.Rule, Frent.Systems.Rule)') | Determines whether two [Rule](Frent.Systems.Rule.md 'Frent.Systems.Rule') instances are not equal. |
