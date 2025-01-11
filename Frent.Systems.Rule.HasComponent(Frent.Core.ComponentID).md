#### [Frent](index.md 'index')
### [Frent.Systems](Frent.Systems.md 'Frent.Systems').[Rule](Frent.Systems.Rule.md 'Frent.Systems.Rule')

## Rule.HasComponent(ComponentID) Method

Creates a rule that applies when an archetype has the specified component.

```csharp
public static Frent.Systems.Rule HasComponent(Frent.Core.ComponentID compID);
```
#### Parameters

<a name='Frent.Systems.Rule.HasComponent(Frent.Core.ComponentID).compID'></a>

`compID` [ComponentID](Frent.Core.ComponentID.md 'Frent.Core.ComponentID')

The ID of the component to check for.

#### Returns
[Rule](Frent.Systems.Rule.md 'Frent.Systems.Rule')  
A [Rule](Frent.Systems.Rule.md 'Frent.Systems.Rule') that checks for the presence of a component.