#### [Frent](index.md 'index')
### [Frent](Frent.md 'Frent').[Entity](Frent.Entity.md 'Frent.Entity')

## Entity.TryGet<T>(Ref<T>) Method

Attempts to get a component from an [Entity](Frent.Entity.md 'Frent.Entity').

```csharp
public bool TryGet<T>(out Frent.Core.Ref<T> value);
```
#### Type parameters

<a name='Frent.Entity.TryGet_T_(Frent.Core.Ref_T_).T'></a>

`T`

The type of component.
#### Parameters

<a name='Frent.Entity.TryGet_T_(Frent.Core.Ref_T_).value'></a>

`value` [Frent.Core.Ref&lt;](Frent.Core.Ref_T_.md 'Frent.Core.Ref<T>')[T](Frent.Entity.TryGet_T_(Frent.Core.Ref_T_).md#Frent.Entity.TryGet_T_(Frent.Core.Ref_T_).T 'Frent.Entity.TryGet<T>(Frent.Core.Ref<T>).T')[&gt;](Frent.Core.Ref_T_.md 'Frent.Core.Ref<T>')

A wrapper over a reference to the component when [true](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool').

#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
[true](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool') if this entity has a component of type [T](Frent.Entity.TryGet_T_(Frent.Core.Ref_T_).md#Frent.Entity.TryGet_T_(Frent.Core.Ref_T_).T 'Frent.Entity.TryGet<T>(Frent.Core.Ref<T>).T'), otherwise [false](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool').

#### Exceptions

[System.InvalidOperationException](https://docs.microsoft.com/en-us/dotnet/api/System.InvalidOperationException 'System.InvalidOperationException')  
[Entity](Frent.Entity.md 'Frent.Entity') is dead.