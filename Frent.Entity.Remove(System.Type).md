#### [Frent](index.md 'index')
### [Frent](Frent.md 'Frent').[Entity](Frent.Entity.md 'Frent.Entity')

## Entity.Remove(Type) Method

Removes a component from an [Entity](Frent.Entity.md 'Frent.Entity')

```csharp
public void Remove(System.Type type);
```
#### Parameters

<a name='Frent.Entity.Remove(System.Type).type'></a>

`type` [System.Type](https://docs.microsoft.com/en-us/dotnet/api/System.Type 'System.Type')

The type of component to remove

#### Exceptions

[System.InvalidOperationException](https://docs.microsoft.com/en-us/dotnet/api/System.InvalidOperationException 'System.InvalidOperationException')  
[Entity](Frent.Entity.md 'Frent.Entity') is dead.

[Frent.ComponentNotFoundException](https://docs.microsoft.com/en-us/dotnet/api/Frent.ComponentNotFoundException 'Frent.ComponentNotFoundException')  
[Entity](Frent.Entity.md 'Frent.Entity') does not have component of type [type](Frent.Entity.Remove(System.Type).md#Frent.Entity.Remove(System.Type).type 'Frent.Entity.Remove(System.Type).type').