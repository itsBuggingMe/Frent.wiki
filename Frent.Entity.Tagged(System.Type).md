#### [Frent](index.md 'index')
### [Frent](Frent.md 'Frent').[Entity](Frent.Entity.md 'Frent.Entity')

## Entity.Tagged(Type) Method

Checks whether this [Entity](Frent.Entity.md 'Frent.Entity') has a specific tag, using a [System.Type](https://docs.microsoft.com/en-us/dotnet/api/System.Type 'System.Type') to represent the tag.

```csharp
public bool Tagged(System.Type type);
```
#### Parameters

<a name='Frent.Entity.Tagged(System.Type).type'></a>

`type` [System.Type](https://docs.microsoft.com/en-us/dotnet/api/System.Type 'System.Type')

The [System.Type](https://docs.microsoft.com/en-us/dotnet/api/System.Type 'System.Type') representing the tag to check.

#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
[true](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool') if the tag represented by [type](Frent.Entity.Tagged(System.Type).md#Frent.Entity.Tagged(System.Type).type 'Frent.Entity.Tagged(System.Type).type') has this [Entity](Frent.Entity.md 'Frent.Entity'); otherwise, [false](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool').

#### Exceptions

[System.InvalidOperationException](https://docs.microsoft.com/en-us/dotnet/api/System.InvalidOperationException 'System.InvalidOperationException')  
Thrown if the [Entity](Frent.Entity.md 'Frent.Entity') not alive.

### Remarks
Prefer the [Tagged(TagID)](Frent.Entity.Tagged(Frent.Core.TagID).md 'Frent.Entity.Tagged(Frent.Core.TagID)') or [Tagged&lt;T&gt;()](Frent.Entity.Tagged_T_().md 'Frent.Entity.Tagged<T>()') overloads. Use [ID](Frent.Core.Tag_T_.ID.md 'Frent.Core.Tag<T>.ID') to get a [TagID](Frent.Core.TagID.md 'Frent.Core.TagID') instance