#### [Frent](index.md 'index')
### [Frent](Frent.md 'Frent').[Entity](Frent.Entity.md 'Frent.Entity')

## Entity.Get<T>() Method

Gets this [Entity](Frent.Entity.md 'Frent.Entity')'s component of type [T](Frent.Entity.Get_T_().md#Frent.Entity.Get_T_().T 'Frent.Entity.Get<T>().T').

```csharp
public ref T Get<T>();
```
#### Type parameters

<a name='Frent.Entity.Get_T_().T'></a>

`T`

The type of component.

#### Returns
[T](Frent.Entity.Get_T_().md#Frent.Entity.Get_T_().T 'Frent.Entity.Get<T>().T')  
A reference to the component in memory.

#### Exceptions

[System.InvalidOperationException](https://docs.microsoft.com/en-us/dotnet/api/System.InvalidOperationException 'System.InvalidOperationException')  
[Entity](Frent.Entity.md 'Frent.Entity') is dead.

[Frent.ComponentNotFoundException&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/Frent.ComponentNotFoundException-1 'Frent.ComponentNotFoundException`1')  
[Entity](Frent.Entity.md 'Frent.Entity') does not have component of type [T](Frent.Entity.Get_T_().md#Frent.Entity.Get_T_().T 'Frent.Entity.Get<T>().T').