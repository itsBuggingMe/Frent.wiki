#### [Frent](index.md 'index')
### [Frent](Frent.md 'Frent').[Entity](Frent.Entity.md 'Frent.Entity')

## Entity.Remove<T>() Method

Removes a component from an [Entity](Frent.Entity.md 'Frent.Entity')

```csharp
public void Remove<T>();
```
#### Type parameters

<a name='Frent.Entity.Remove_T_().T'></a>

`T`

The type of component

#### Exceptions

[System.InvalidOperationException](https://docs.microsoft.com/en-us/dotnet/api/System.InvalidOperationException 'System.InvalidOperationException')  
[Entity](Frent.Entity.md 'Frent.Entity') is dead.

[Frent.ComponentNotFoundException](https://docs.microsoft.com/en-us/dotnet/api/Frent.ComponentNotFoundException 'Frent.ComponentNotFoundException')  
[Entity](Frent.Entity.md 'Frent.Entity') does not have component of type [T](Frent.Entity.Remove_T_().md#Frent.Entity.Remove_T_().T 'Frent.Entity.Remove<T>().T').