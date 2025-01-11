#### [Frent](index.md 'index')
### [Frent](Frent.md 'Frent').[Entity](Frent.Entity.md 'Frent.Entity')

## Entity.Tagged(TagID) Method

Checks whether this [Entity](Frent.Entity.md 'Frent.Entity') has a specific tag, using a [TagID](Frent.Core.TagID.md 'Frent.Core.TagID') to represent the tag.

```csharp
public bool Tagged(Frent.Core.TagID tagID);
```
#### Parameters

<a name='Frent.Entity.Tagged(Frent.Core.TagID).tagID'></a>

`tagID` [TagID](Frent.Core.TagID.md 'Frent.Core.TagID')

The identifier of the tag to check.

#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
[true](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool') if the tag identified by [tagID](Frent.Entity.Tagged(Frent.Core.TagID).md#Frent.Entity.Tagged(Frent.Core.TagID).tagID 'Frent.Entity.Tagged(Frent.Core.TagID).tagID') has this [Entity](Frent.Entity.md 'Frent.Entity'); otherwise, [false](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool').

#### Exceptions

[System.InvalidOperationException](https://docs.microsoft.com/en-us/dotnet/api/System.InvalidOperationException 'System.InvalidOperationException')  
Thrown if the [Entity](Frent.Entity.md 'Frent.Entity') is not alive.