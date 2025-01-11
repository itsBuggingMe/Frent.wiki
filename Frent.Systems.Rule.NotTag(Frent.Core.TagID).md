#### [Frent](index.md 'index')
### [Frent.Systems](Frent.Systems.md 'Frent.Systems').[Rule](Frent.Systems.Rule.md 'Frent.Systems.Rule')

## Rule.NotTag(TagID) Method

Creates a rule that applies when an archetype does not have the specified tag.

```csharp
public static Frent.Systems.Rule NotTag(Frent.Core.TagID tagID);
```
#### Parameters

<a name='Frent.Systems.Rule.NotTag(Frent.Core.TagID).tagID'></a>

`tagID` [TagID](Frent.Core.TagID.md 'Frent.Core.TagID')

The ID of the tag to check for absence.

#### Returns
[Rule](Frent.Systems.Rule.md 'Frent.Systems.Rule')  
A [Rule](Frent.Systems.Rule.md 'Frent.Systems.Rule') that checks for the absence of a tag.