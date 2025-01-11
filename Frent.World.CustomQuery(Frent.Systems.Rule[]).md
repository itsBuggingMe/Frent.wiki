#### [Frent](index.md 'index')
### [Frent](Frent.md 'Frent').[World](Frent.World.md 'Frent.World')

## World.CustomQuery(Rule[]) Method

Creates a custom query from the given set of rules. For an entity to be queried, all rules must apply

```csharp
public Frent.Systems.Query CustomQuery(params Frent.Systems.Rule[] rules);
```
#### Parameters

<a name='Frent.World.CustomQuery(Frent.Systems.Rule[]).rules'></a>

`rules` [Rule](Frent.Systems.Rule.md 'Frent.Systems.Rule')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')

The rules governing which entities are queried

#### Returns
[Query](Frent.Systems.Query.md 'Frent.Systems.Query')  
A query object representing all the entities that satisfy all the rules