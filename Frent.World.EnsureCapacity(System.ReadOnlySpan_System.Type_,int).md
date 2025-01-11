#### [Frent](index.md 'index')
### [Frent](Frent.md 'Frent').[World](Frent.World.md 'Frent.World')

## World.EnsureCapacity(ReadOnlySpan<Type>, int) Method

Allocates memory sufficient to store [componentTypes](Frent.World.EnsureCapacity(System.ReadOnlySpan_System.Type_,int).md#Frent.World.EnsureCapacity(System.ReadOnlySpan_System.Type_,int).componentTypes 'Frent.World.EnsureCapacity(System.ReadOnlySpan<System.Type>, int).componentTypes') entities of a type

```csharp
public void EnsureCapacity(System.ReadOnlySpan<System.Type> componentTypes, int count);
```
#### Parameters

<a name='Frent.World.EnsureCapacity(System.ReadOnlySpan_System.Type_,int).componentTypes'></a>

`componentTypes` [System.ReadOnlySpan&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.ReadOnlySpan-1 'System.ReadOnlySpan`1')[System.Type](https://docs.microsoft.com/en-us/dotnet/api/System.Type 'System.Type')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.ReadOnlySpan-1 'System.ReadOnlySpan`1')

The types of the entity to allocate for

<a name='Frent.World.EnsureCapacity(System.ReadOnlySpan_System.Type_,int).count'></a>

`count` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')

Number of entity spaces to allocate

#### Exceptions

[System.ArgumentException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentException 'System.ArgumentException')  
Thrown when the length of [componentTypes](Frent.World.EnsureCapacity(System.ReadOnlySpan_System.Type_,int).md#Frent.World.EnsureCapacity(System.ReadOnlySpan_System.Type_,int).componentTypes 'Frent.World.EnsureCapacity(System.ReadOnlySpan<System.Type>, int).componentTypes') is > 16.

### Remarks
Use this method when creating a large number of entities