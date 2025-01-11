#### [Frent](index.md 'index')
### [Frent](Frent.md 'Frent').[Entity](Frent.Entity.md 'Frent.Entity')

## Entity.TryGet<T>(bool) Method

Attempts to get a component from an [Entity](Frent.Entity.md 'Frent.Entity').

```csharp
public ref T? TryGet<T>(out bool exists);
```
#### Type parameters

<a name='Frent.Entity.TryGet_T_(bool).T'></a>

`T`

The type of component.
#### Parameters

<a name='Frent.Entity.TryGet_T_(bool).exists'></a>

`exists` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')

[true](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool') if this entity has a component of type [T](Frent.Entity.TryGet_T_(bool).md#Frent.Entity.TryGet_T_(bool).T 'Frent.Entity.TryGet<T>(bool).T'), otherwise [false](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool').

#### Returns
[T](Frent.Entity.TryGet_T_(bool).md#Frent.Entity.TryGet_T_(bool).T 'Frent.Entity.TryGet<T>(bool).T')  
Potentially a reference to the component

#### Exceptions

[System.InvalidOperationException](https://docs.microsoft.com/en-us/dotnet/api/System.InvalidOperationException 'System.InvalidOperationException')  
[Entity](Frent.Entity.md 'Frent.Entity') is dead.