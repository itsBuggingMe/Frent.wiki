#### [Frent](index.md 'index')
### [Frent.Core](Frent.Core.md 'Frent.Core').[Gen2GcCallback](Frent.Core.Gen2GcCallback.md 'Frent.Core.Gen2GcCallback')

## Gen2GcCallback.Register(Func<object,bool>, object) Method

Schedule 'callback' to be called in the next GC.  If the callback returns true it is  
rescheduled for the next Gen 2 GC.  Otherwise the callbacks stop.  
  
NOTE: This callback will be kept alive until either the callback function returns false,  
or the target object dies.

```csharp
public static void Register(System.Func<object,bool> callback, object targetObj);
```
#### Parameters

<a name='Frent.Core.Gen2GcCallback.Register(System.Func_object,bool_,object).callback'></a>

`callback` [System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')

<a name='Frent.Core.Gen2GcCallback.Register(System.Func_object,bool_,object).targetObj'></a>

`targetObj` [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')