#### [Frent](index.md 'index')
### [Frent.Core](Frent.Core.md 'Frent.Core').[EntityType](Frent.Core.EntityType.md 'Frent.Core.EntityType')

## EntityType.HasComponent(ComponentID) Method

Checks if this [EntityType](Frent.Core.EntityType.md 'Frent.Core.EntityType') has a component represented by a [ComponentID](Frent.Core.ComponentID.md 'Frent.Core.ComponentID')

```csharp
public bool HasComponent(Frent.Core.ComponentID componentID);
```
#### Parameters

<a name='Frent.Core.EntityType.HasComponent(Frent.Core.ComponentID).componentID'></a>

`componentID` [ComponentID](Frent.Core.ComponentID.md 'Frent.Core.ComponentID')

The ID of the component type to check if this [EntityType](Frent.Core.EntityType.md 'Frent.Core.EntityType') has

#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
[true](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool') if this Entity type has a component of the specified component ID, [false](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool') otherwise