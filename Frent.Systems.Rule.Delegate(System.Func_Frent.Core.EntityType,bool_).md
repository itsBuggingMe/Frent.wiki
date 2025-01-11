#### [Frent](index.md 'index')
### [Frent.Systems](Frent.Systems.md 'Frent.Systems').[Rule](Frent.Systems.Rule.md 'Frent.Systems.Rule')

## Rule.Delegate(Func<EntityType,bool>) Method

Creates a custom delegate-based rule.

```csharp
public static Frent.Systems.Rule Delegate(System.Func<Frent.Core.EntityType,bool> rule);
```
#### Parameters

<a name='Frent.Systems.Rule.Delegate(System.Func_Frent.Core.EntityType,bool_).rule'></a>

`rule` [System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[EntityType](Frent.Core.EntityType.md 'Frent.Core.EntityType')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')

The custom delegate to determine rule applicability.

#### Returns
[Rule](Frent.Systems.Rule.md 'Frent.Systems.Rule')  
A [Rule](Frent.Systems.Rule.md 'Frent.Systems.Rule') configured with the custom delegate.