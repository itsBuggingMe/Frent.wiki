#### [Frent](index.md 'index')
### [Frent](Frent.md 'Frent').[Entity](Frent.Entity.md 'Frent.Entity')

## Entity.Detach(TagID) Method

Removes a tag from this [Entity](Frent.Entity.md 'Frent.Entity'). Tags are like components but do not take up extra memory.

```csharp
public bool Detach(Frent.Core.TagID tagID);
```
#### Parameters

<a name='Frent.Entity.Detach(Frent.Core.TagID).tagID'></a>

`tagID` [TagID](Frent.Core.TagID.md 'Frent.Core.TagID')

The type of tag to remove.

#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
[true](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool') if the Tag was removed successfully, [false](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool') when the [Entity](Frent.Entity.md 'Frent.Entity') doesn't have the component

#### Exceptions

[System.InvalidOperationException](https://docs.microsoft.com/en-us/dotnet/api/System.InvalidOperationException 'System.InvalidOperationException')  
[Entity](Frent.Entity.md 'Frent.Entity') is dead.