#### [Frent](index.md 'index')
### [Frent](Frent.md 'Frent').[World](Frent.World.md 'Frent.World')

## World.CreateFromObjects(ReadOnlySpan<object>) Method

Creates an [Entity](Frent.Entity.md 'Frent.Entity')

```csharp
public Frent.Entity CreateFromObjects(System.ReadOnlySpan<object> components);
```
#### Parameters

<a name='Frent.World.CreateFromObjects(System.ReadOnlySpan_object_).components'></a>

`components` [System.ReadOnlySpan&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.ReadOnlySpan-1 'System.ReadOnlySpan`1')[System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.ReadOnlySpan-1 'System.ReadOnlySpan`1')

The components to use

#### Returns
[Entity](Frent.Entity.md 'Frent.Entity')  
The created entity

#### Exceptions

[System.ArgumentException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentException 'System.ArgumentException')  
Thrown when the length of [components](Frent.World.CreateFromObjects(System.ReadOnlySpan_object_).md#Frent.World.CreateFromObjects(System.ReadOnlySpan_object_).components 'Frent.World.CreateFromObjects(System.ReadOnlySpan<object>).components') is > 16.