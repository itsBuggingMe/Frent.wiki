#### [Frent](index.md 'index')
### [Frent](Frent.md 'Frent').[Entity](Frent.Entity.md 'Frent.Entity')

## Entity.Tag<T>() Method

Adds a tag to this [Entity](Frent.Entity.md 'Frent.Entity'). Tags are like components but do not take up extra memory.

```csharp
public void Tag<T>();
```
#### Type parameters

<a name='Frent.Entity.Tag_T_().T'></a>

`T`

The type to use as the tag.

#### Exceptions

[System.InvalidOperationException](https://docs.microsoft.com/en-us/dotnet/api/System.InvalidOperationException 'System.InvalidOperationException')  
[Entity](Frent.Entity.md 'Frent.Entity') is dead.