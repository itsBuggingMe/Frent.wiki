#### [Frent](index.md 'index')
### [Frent](Frent.md 'Frent').[Entity](Frent.Entity.md 'Frent.Entity')

## Entity.Add<T>(T) Method

Adds a component to an [Entity](Frent.Entity.md 'Frent.Entity')

```csharp
public void Add<T>(in T component);
```
#### Type parameters

<a name='Frent.Entity.Add_T_(T).T'></a>

`T`

The type of component
#### Parameters

<a name='Frent.Entity.Add_T_(T).component'></a>

`component` [T](Frent.Entity.Add_T_(T).md#Frent.Entity.Add_T_(T).T 'Frent.Entity.Add<T>(T).T')

The component instance to add

#### Exceptions

[System.InvalidOperationException](https://docs.microsoft.com/en-us/dotnet/api/System.InvalidOperationException 'System.InvalidOperationException')  
[Entity](Frent.Entity.md 'Frent.Entity') is dead.

[Frent.ComponentAlreadyExistsException&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/Frent.ComponentAlreadyExistsException-1 'Frent.ComponentAlreadyExistsException`1')  
[Entity](Frent.Entity.md 'Frent.Entity') already has a component of type [T](Frent.Entity.Add_T_(T).md#Frent.Entity.Add_T_(T).T 'Frent.Entity.Add<T>(T).T')