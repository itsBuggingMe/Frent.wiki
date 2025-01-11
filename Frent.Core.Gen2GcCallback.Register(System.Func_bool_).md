#### [Frent](index.md 'index')
### [Frent.Core](Frent.Core.md 'Frent.Core').[Gen2GcCallback](Frent.Core.Gen2GcCallback.md 'Frent.Core.Gen2GcCallback')

## Gen2GcCallback.Register(Func<bool>) Method

Schedule 'callback' to be called in the next GC.  If the callback returns true it is  
rescheduled for the next Gen 2 GC.  Otherwise the callbacks stop.

```csharp
public static void Register(System.Func<bool> callback);
```
#### Parameters

<a name='Frent.Core.Gen2GcCallback.Register(System.Func_bool_).callback'></a>

`callback` [System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-1 'System.Func`1')[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-1 'System.Func`1')