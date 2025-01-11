#### [Frent](index.md 'index')
### [Frent](Frent.md 'Frent').[Entity](Frent.Entity.md 'Frent.Entity')

## Entity.Tag(Type) Method

Adds a tag to this [Entity](Frent.Entity.md 'Frent.Entity'). Tags are like components but do not take up extra memory.

```csharp
public void Tag(System.Type type);
```
#### Parameters

<a name='Frent.Entity.Tag(System.Type).type'></a>

`type` [System.Type](https://docs.microsoft.com/en-us/dotnet/api/System.Type 'System.Type')

The type to use as a tag

#### Exceptions

[System.InvalidOperationException](https://docs.microsoft.com/en-us/dotnet/api/System.InvalidOperationException 'System.InvalidOperationException')  
[Entity](Frent.Entity.md 'Frent.Entity') is dead.