#### [Frent](index.md 'index')
### [Frent](Frent.md 'Frent').[Entity](Frent.Entity.md 'Frent.Entity')

## Entity.Get(Type) Method

Gets this [Entity](Frent.Entity.md 'Frent.Entity')'s component of type [type](Frent.Entity.Get(System.Type).md#Frent.Entity.Get(System.Type).type 'Frent.Entity.Get(System.Type).type').

```csharp
public object Get(System.Type type);
```
#### Parameters

<a name='Frent.Entity.Get(System.Type).type'></a>

`type` [System.Type](https://docs.microsoft.com/en-us/dotnet/api/System.Type 'System.Type')

The type of component to get

#### Returns
[System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')  
The component of type [type](Frent.Entity.Get(System.Type).md#Frent.Entity.Get(System.Type).type 'Frent.Entity.Get(System.Type).type')

#### Exceptions

[System.InvalidOperationException](https://docs.microsoft.com/en-us/dotnet/api/System.InvalidOperationException 'System.InvalidOperationException')  
[Entity](Frent.Entity.md 'Frent.Entity') is dead.

[Frent.ComponentNotFoundException&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/Frent.ComponentNotFoundException-1 'Frent.ComponentNotFoundException`1')  
[Entity](Frent.Entity.md 'Frent.Entity') does not have component of type [type](Frent.Entity.Get(System.Type).md#Frent.Entity.Get(System.Type).type 'Frent.Entity.Get(System.Type).type').