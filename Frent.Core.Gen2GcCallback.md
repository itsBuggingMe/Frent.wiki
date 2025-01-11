#### [Frent](index.md 'index')
### [Frent.Core](Frent.Core.md 'Frent.Core')

## Gen2GcCallback Class

Schedules a callback roughly every gen 2 GC (you may see a Gen 0 an Gen 1 but only once)  
(We can fix this by capturing the Gen 2 count at startup and testing, but I mostly don't care)

```csharp
internal sealed class Gen2GcCallback : System.Runtime.ConstrainedExecution.CriticalFinalizerObject
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [System.Runtime.ConstrainedExecution.CriticalFinalizerObject](https://docs.microsoft.com/en-us/dotnet/api/System.Runtime.ConstrainedExecution.CriticalFinalizerObject 'System.Runtime.ConstrainedExecution.CriticalFinalizerObject') &#129106; Gen2GcCallback

| Methods | |
| :--- | :--- |
| [Register(Func&lt;bool&gt;)](Frent.Core.Gen2GcCallback.Register(System.Func_bool_).md 'Frent.Core.Gen2GcCallback.Register(System.Func<bool>)') | Schedule 'callback' to be called in the next GC.  If the callback returns true it is<br/>rescheduled for the next Gen 2 GC.  Otherwise the callbacks stop. |
| [Register(Func&lt;object,bool&gt;, object)](Frent.Core.Gen2GcCallback.Register(System.Func_object,bool_,object).md 'Frent.Core.Gen2GcCallback.Register(System.Func<object,bool>, object)') | Schedule 'callback' to be called in the next GC.  If the callback returns true it is<br/>rescheduled for the next Gen 2 GC.  Otherwise the callbacks stop.<br/><br/>NOTE: This callback will be kept alive until either the callback function returns false,<br/>or the target object dies. |
