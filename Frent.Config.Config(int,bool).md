#### [Frent](index.md 'index')
### [Frent](Frent.md 'Frent').[Config](Frent.Config.md 'Frent.Config')

## Config(int, bool) Constructor

Config information for a [World](Frent.World.md 'Frent.World')

```csharp
public Config(int threadCount, bool multiThreadedUpdate);
```
#### Parameters

<a name='Frent.Config.Config(int,bool).threadCount'></a>

`threadCount` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')

The number of threads to use when multithreading

<a name='Frent.Config.Config(int,bool).multiThreadedUpdate'></a>

`multiThreadedUpdate` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')

Whether or not to multithread [Update()](Frent.World.Update().md 'Frent.World.Update()')