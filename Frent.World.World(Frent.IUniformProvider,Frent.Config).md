#### [Frent](index.md 'index')
### [Frent](Frent.md 'Frent').[World](Frent.World.md 'Frent.World')

## World(IUniformProvider, Config) Constructor

Creates a world with zero entities and a uniform provider

```csharp
public World(Frent.IUniformProvider? uniformProvider=null, Frent.Config? config=null);
```
#### Parameters

<a name='Frent.World.World(Frent.IUniformProvider,Frent.Config).uniformProvider'></a>

`uniformProvider` [IUniformProvider](Frent.IUniformProvider.md 'Frent.IUniformProvider')

The initial uniform provider to be used

<a name='Frent.World.World(Frent.IUniformProvider,Frent.Config).config'></a>

`config` [Config](Frent.Config.md 'Frent.Config')

The inital config to use. If not provided [Singlethreaded](Frent.Config.Singlethreaded.md 'Frent.Config.Singlethreaded') is used.