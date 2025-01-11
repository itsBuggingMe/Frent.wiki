#### [Frent](index.md 'index')
### [Frent](Frent.md 'Frent').[Entity](Frent.Entity.md 'Frent.Entity')

## Entity.Tagged<T>() Method

Checks whether this [Entity](Frent.Entity.md 'Frent.Entity') has a specific tag, using a generic type parameter to represent the tag.

```csharp
public bool Tagged<T>();
```
#### Type parameters

<a name='Frent.Entity.Tagged_T_().T'></a>

`T`

The type used as the tag.

#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
[true](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool') if the tag of type [T](Frent.Entity.Tagged_T_().md#Frent.Entity.Tagged_T_().T 'Frent.Entity.Tagged<T>().T') has this [Entity](Frent.Entity.md 'Frent.Entity'); otherwise, [false](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool').

#### Exceptions

[System.InvalidOperationException](https://docs.microsoft.com/en-us/dotnet/api/System.InvalidOperationException 'System.InvalidOperationException')  
Thrown if the [Entity](Frent.Entity.md 'Frent.Entity') is not alive.