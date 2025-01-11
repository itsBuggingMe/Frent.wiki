#### [Frent](index.md 'index')
### [Frent](Frent.md 'Frent').[Entity](Frent.Entity.md 'Frent.Entity')

## Entity.Tag(TagID) Method

Adds a tag to this [Entity](Frent.Entity.md 'Frent.Entity'). Tags are like components but do not take up extra memory.

```csharp
public void Tag(Frent.Core.TagID tagID);
```
#### Parameters

<a name='Frent.Entity.Tag(Frent.Core.TagID).tagID'></a>

`tagID` [TagID](Frent.Core.TagID.md 'Frent.Core.TagID')

The tagID to use as the tag

#### Exceptions

[System.InvalidOperationException](https://docs.microsoft.com/en-us/dotnet/api/System.InvalidOperationException 'System.InvalidOperationException')  
[Entity](Frent.Entity.md 'Frent.Entity') is dead.

### Remarks
Prefer the [Tag(TagID)](Frent.Entity.Tag(Frent.Core.TagID).md 'Frent.Entity.Tag(Frent.Core.TagID)') or [Tag&lt;T&gt;()](Frent.Entity.Tag_T_().md 'Frent.Entity.Tag<T>()') overloads. Use [ID](Frent.Core.Tag_T_.ID.md 'Frent.Core.Tag<T>.ID') to get a [TagID](Frent.Core.TagID.md 'Frent.Core.TagID') instance