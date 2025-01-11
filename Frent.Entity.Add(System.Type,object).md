#### [Frent](index.md 'index')
### [Frent](Frent.md 'Frent').[Entity](Frent.Entity.md 'Frent.Entity')

## Entity.Add(Type, object) Method

Add a component to an [Entity](Frent.Entity.md 'Frent.Entity')

```csharp
public void Add(System.Type type, object component);
```
#### Parameters

<a name='Frent.Entity.Add(System.Type,object).type'></a>

`type` [System.Type](https://docs.microsoft.com/en-us/dotnet/api/System.Type 'System.Type')

The type to add the component as. Note that a component of type DerivedClass and BaseClass are different component types.

<a name='Frent.Entity.Add(System.Type,object).component'></a>

`component` [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')

The component to add