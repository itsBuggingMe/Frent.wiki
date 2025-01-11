#### [Frent](index.md 'index')
### [Frent](Frent.md 'Frent')

## World Class

Represents a collection of entities that can be updated and queried

```csharp
public class World :
System.IDisposable
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; World

Implements [System.IDisposable](https://docs.microsoft.com/en-us/dotnet/api/System.IDisposable 'System.IDisposable')

| Constructors | |
| :--- | :--- |
| [World(IUniformProvider, Config)](Frent.World.World(Frent.IUniformProvider,Frent.Config).md 'Frent.World.World(Frent.IUniformProvider, Frent.Config)') | Creates a world with zero entities and a uniform provider |

| Properties | |
| :--- | :--- |
| [CurrentConfig](Frent.World.CurrentConfig.md 'Frent.World.CurrentConfig') | The current world config |
| [EntityCount](Frent.World.EntityCount.md 'Frent.World.EntityCount') | Gets the current number of entities managed by the world |
| [UniformProvider](Frent.World.UniformProvider.md 'Frent.World.UniformProvider') | The current uniform provider used when updating components/queries with uniforms |

| Methods | |
| :--- | :--- |
| [Create&lt;T&gt;(T)](Frent.World.Create_T_(T).md 'Frent.World.Create<T>(T)') | Creates an [Entity](Frent.Entity.md 'Frent.Entity') with the given component |
| [Create&lt;T1,T2,T3,T4,T5,T6,T7,T8,T9,T10,T11,T12,T13,T14,T15,T16&gt;(T1, T2, T3, T4, T5, T6, T7, T8, T9, T10, T11, T12, T13, T14, T15, T16)](Frent.World.Create_T1,T2,T3,T4,T5,T6,T7,T8,T9,T10,T11,T12,T13,T14,T15,T16_(T1,T2,T3,T4,T5,T6,T7,T8,T9,T10,T11,T12,T13,T14,T15,T16).md 'Frent.World.Create<T1,T2,T3,T4,T5,T6,T7,T8,T9,T10,T11,T12,T13,T14,T15,T16>(T1, T2, T3, T4, T5, T6, T7, T8, T9, T10, T11, T12, T13, T14, T15, T16)') | Creates an [Entity](Frent.Entity.md 'Frent.Entity') with the given component |
| [Create&lt;T1,T2,T3,T4,T5,T6,T7,T8,T9,T10,T11,T12,T13,T14,T15&gt;(T1, T2, T3, T4, T5, T6, T7, T8, T9, T10, T11, T12, T13, T14, T15)](Frent.World.Create_T1,T2,T3,T4,T5,T6,T7,T8,T9,T10,T11,T12,T13,T14,T15_(T1,T2,T3,T4,T5,T6,T7,T8,T9,T10,T11,T12,T13,T14,T15).md 'Frent.World.Create<T1,T2,T3,T4,T5,T6,T7,T8,T9,T10,T11,T12,T13,T14,T15>(T1, T2, T3, T4, T5, T6, T7, T8, T9, T10, T11, T12, T13, T14, T15)') | Creates an [Entity](Frent.Entity.md 'Frent.Entity') with the given component |
| [Create&lt;T1,T2,T3,T4,T5,T6,T7,T8,T9,T10,T11,T12,T13,T14&gt;(T1, T2, T3, T4, T5, T6, T7, T8, T9, T10, T11, T12, T13, T14)](Frent.World.Create_T1,T2,T3,T4,T5,T6,T7,T8,T9,T10,T11,T12,T13,T14_(T1,T2,T3,T4,T5,T6,T7,T8,T9,T10,T11,T12,T13,T14).md 'Frent.World.Create<T1,T2,T3,T4,T5,T6,T7,T8,T9,T10,T11,T12,T13,T14>(T1, T2, T3, T4, T5, T6, T7, T8, T9, T10, T11, T12, T13, T14)') | Creates an [Entity](Frent.Entity.md 'Frent.Entity') with the given component |
| [Create&lt;T1,T2,T3,T4,T5,T6,T7,T8,T9,T10,T11,T12,T13&gt;(T1, T2, T3, T4, T5, T6, T7, T8, T9, T10, T11, T12, T13)](Frent.World.Create_T1,T2,T3,T4,T5,T6,T7,T8,T9,T10,T11,T12,T13_(T1,T2,T3,T4,T5,T6,T7,T8,T9,T10,T11,T12,T13).md 'Frent.World.Create<T1,T2,T3,T4,T5,T6,T7,T8,T9,T10,T11,T12,T13>(T1, T2, T3, T4, T5, T6, T7, T8, T9, T10, T11, T12, T13)') | Creates an [Entity](Frent.Entity.md 'Frent.Entity') with the given component |
| [Create&lt;T1,T2,T3,T4,T5,T6,T7,T8,T9,T10,T11,T12&gt;(T1, T2, T3, T4, T5, T6, T7, T8, T9, T10, T11, T12)](Frent.World.Create_T1,T2,T3,T4,T5,T6,T7,T8,T9,T10,T11,T12_(T1,T2,T3,T4,T5,T6,T7,T8,T9,T10,T11,T12).md 'Frent.World.Create<T1,T2,T3,T4,T5,T6,T7,T8,T9,T10,T11,T12>(T1, T2, T3, T4, T5, T6, T7, T8, T9, T10, T11, T12)') | Creates an [Entity](Frent.Entity.md 'Frent.Entity') with the given component |
| [Create&lt;T1,T2,T3,T4,T5,T6,T7,T8,T9,T10,T11&gt;(T1, T2, T3, T4, T5, T6, T7, T8, T9, T10, T11)](Frent.World.Create_T1,T2,T3,T4,T5,T6,T7,T8,T9,T10,T11_(T1,T2,T3,T4,T5,T6,T7,T8,T9,T10,T11).md 'Frent.World.Create<T1,T2,T3,T4,T5,T6,T7,T8,T9,T10,T11>(T1, T2, T3, T4, T5, T6, T7, T8, T9, T10, T11)') | Creates an [Entity](Frent.Entity.md 'Frent.Entity') with the given component |
| [Create&lt;T1,T2,T3,T4,T5,T6,T7,T8,T9,T10&gt;(T1, T2, T3, T4, T5, T6, T7, T8, T9, T10)](Frent.World.Create_T1,T2,T3,T4,T5,T6,T7,T8,T9,T10_(T1,T2,T3,T4,T5,T6,T7,T8,T9,T10).md 'Frent.World.Create<T1,T2,T3,T4,T5,T6,T7,T8,T9,T10>(T1, T2, T3, T4, T5, T6, T7, T8, T9, T10)') | Creates an [Entity](Frent.Entity.md 'Frent.Entity') with the given component |
| [Create&lt;T1,T2,T3,T4,T5,T6,T7,T8,T9&gt;(T1, T2, T3, T4, T5, T6, T7, T8, T9)](Frent.World.Create_T1,T2,T3,T4,T5,T6,T7,T8,T9_(T1,T2,T3,T4,T5,T6,T7,T8,T9).md 'Frent.World.Create<T1,T2,T3,T4,T5,T6,T7,T8,T9>(T1, T2, T3, T4, T5, T6, T7, T8, T9)') | Creates an [Entity](Frent.Entity.md 'Frent.Entity') with the given component |
| [Create&lt;T1,T2,T3,T4,T5,T6,T7,T8&gt;(T1, T2, T3, T4, T5, T6, T7, T8)](Frent.World.Create_T1,T2,T3,T4,T5,T6,T7,T8_(T1,T2,T3,T4,T5,T6,T7,T8).md 'Frent.World.Create<T1,T2,T3,T4,T5,T6,T7,T8>(T1, T2, T3, T4, T5, T6, T7, T8)') | Creates an [Entity](Frent.Entity.md 'Frent.Entity') with the given component |
| [Create&lt;T1,T2,T3,T4,T5,T6,T7&gt;(T1, T2, T3, T4, T5, T6, T7)](Frent.World.Create_T1,T2,T3,T4,T5,T6,T7_(T1,T2,T3,T4,T5,T6,T7).md 'Frent.World.Create<T1,T2,T3,T4,T5,T6,T7>(T1, T2, T3, T4, T5, T6, T7)') | Creates an [Entity](Frent.Entity.md 'Frent.Entity') with the given component |
| [Create&lt;T1,T2,T3,T4,T5,T6&gt;(T1, T2, T3, T4, T5, T6)](Frent.World.Create_T1,T2,T3,T4,T5,T6_(T1,T2,T3,T4,T5,T6).md 'Frent.World.Create<T1,T2,T3,T4,T5,T6>(T1, T2, T3, T4, T5, T6)') | Creates an [Entity](Frent.Entity.md 'Frent.Entity') with the given component |
| [Create&lt;T1,T2,T3,T4,T5&gt;(T1, T2, T3, T4, T5)](Frent.World.Create_T1,T2,T3,T4,T5_(T1,T2,T3,T4,T5).md 'Frent.World.Create<T1,T2,T3,T4,T5>(T1, T2, T3, T4, T5)') | Creates an [Entity](Frent.Entity.md 'Frent.Entity') with the given component |
| [Create&lt;T1,T2,T3,T4&gt;(T1, T2, T3, T4)](Frent.World.Create_T1,T2,T3,T4_(T1,T2,T3,T4).md 'Frent.World.Create<T1,T2,T3,T4>(T1, T2, T3, T4)') | Creates an [Entity](Frent.Entity.md 'Frent.Entity') with the given component |
| [Create&lt;T1,T2,T3&gt;(T1, T2, T3)](Frent.World.Create_T1,T2,T3_(T1,T2,T3).md 'Frent.World.Create<T1,T2,T3>(T1, T2, T3)') | Creates an [Entity](Frent.Entity.md 'Frent.Entity') with the given component |
| [Create&lt;T1,T2&gt;(T1, T2)](Frent.World.Create_T1,T2_(T1,T2).md 'Frent.World.Create<T1,T2>(T1, T2)') | Creates an [Entity](Frent.Entity.md 'Frent.Entity') with the given component |
| [CreateFromObjects(ReadOnlySpan&lt;object&gt;)](Frent.World.CreateFromObjects(System.ReadOnlySpan_object_).md 'Frent.World.CreateFromObjects(System.ReadOnlySpan<object>)') | Creates an [Entity](Frent.Entity.md 'Frent.Entity') |
| [CustomQuery(Rule[])](Frent.World.CustomQuery(Frent.Systems.Rule[]).md 'Frent.World.CustomQuery(Frent.Systems.Rule[])') | Creates a custom query from the given set of rules. For an entity to be queried, all rules must apply |
| [Dispose()](Frent.World.Dispose().md 'Frent.World.Dispose()') | Disposes of the [World](Frent.World.md 'Frent.World') |
| [EnsureCapacity(ReadOnlySpan&lt;Type&gt;, int)](Frent.World.EnsureCapacity(System.ReadOnlySpan_System.Type_,int).md 'Frent.World.EnsureCapacity(System.ReadOnlySpan<System.Type>, int)') | Allocates memory sufficient to store [componentTypes](Frent.World.EnsureCapacity(System.ReadOnlySpan_System.Type_,int).md#Frent.World.EnsureCapacity(System.ReadOnlySpan_System.Type_,int).componentTypes 'Frent.World.EnsureCapacity(System.ReadOnlySpan<System.Type>, int).componentTypes') entities of a type |
| [EnsureCapacity&lt;T&gt;(int)](Frent.World.EnsureCapacity_T_(int).md 'Frent.World.EnsureCapacity<T>(int)') | Allocates enough memory for an entity type internally |
| [EnsureCapacity&lt;T1,T2,T3,T4,T5,T6,T7,T8,T9,T10,T11,T12,T13,T14,T15,T16&gt;(int)](Frent.World.EnsureCapacity_T1,T2,T3,T4,T5,T6,T7,T8,T9,T10,T11,T12,T13,T14,T15,T16_(int).md 'Frent.World.EnsureCapacity<T1,T2,T3,T4,T5,T6,T7,T8,T9,T10,T11,T12,T13,T14,T15,T16>(int)') | Allocates enough memory for an entity type internally |
| [EnsureCapacity&lt;T1,T2,T3,T4,T5,T6,T7,T8,T9,T10,T11,T12,T13,T14,T15&gt;(int)](Frent.World.EnsureCapacity_T1,T2,T3,T4,T5,T6,T7,T8,T9,T10,T11,T12,T13,T14,T15_(int).md 'Frent.World.EnsureCapacity<T1,T2,T3,T4,T5,T6,T7,T8,T9,T10,T11,T12,T13,T14,T15>(int)') | Allocates enough memory for an entity type internally |
| [EnsureCapacity&lt;T1,T2,T3,T4,T5,T6,T7,T8,T9,T10,T11,T12,T13,T14&gt;(int)](Frent.World.EnsureCapacity_T1,T2,T3,T4,T5,T6,T7,T8,T9,T10,T11,T12,T13,T14_(int).md 'Frent.World.EnsureCapacity<T1,T2,T3,T4,T5,T6,T7,T8,T9,T10,T11,T12,T13,T14>(int)') | Allocates enough memory for an entity type internally |
| [EnsureCapacity&lt;T1,T2,T3,T4,T5,T6,T7,T8,T9,T10,T11,T12,T13&gt;(int)](Frent.World.EnsureCapacity_T1,T2,T3,T4,T5,T6,T7,T8,T9,T10,T11,T12,T13_(int).md 'Frent.World.EnsureCapacity<T1,T2,T3,T4,T5,T6,T7,T8,T9,T10,T11,T12,T13>(int)') | Allocates enough memory for an entity type internally |
| [EnsureCapacity&lt;T1,T2,T3,T4,T5,T6,T7,T8,T9,T10,T11,T12&gt;(int)](Frent.World.EnsureCapacity_T1,T2,T3,T4,T5,T6,T7,T8,T9,T10,T11,T12_(int).md 'Frent.World.EnsureCapacity<T1,T2,T3,T4,T5,T6,T7,T8,T9,T10,T11,T12>(int)') | Allocates enough memory for an entity type internally |
| [EnsureCapacity&lt;T1,T2,T3,T4,T5,T6,T7,T8,T9,T10,T11&gt;(int)](Frent.World.EnsureCapacity_T1,T2,T3,T4,T5,T6,T7,T8,T9,T10,T11_(int).md 'Frent.World.EnsureCapacity<T1,T2,T3,T4,T5,T6,T7,T8,T9,T10,T11>(int)') | Allocates enough memory for an entity type internally |
| [EnsureCapacity&lt;T1,T2,T3,T4,T5,T6,T7,T8,T9,T10&gt;(int)](Frent.World.EnsureCapacity_T1,T2,T3,T4,T5,T6,T7,T8,T9,T10_(int).md 'Frent.World.EnsureCapacity<T1,T2,T3,T4,T5,T6,T7,T8,T9,T10>(int)') | Allocates enough memory for an entity type internally |
| [EnsureCapacity&lt;T1,T2,T3,T4,T5,T6,T7,T8,T9&gt;(int)](Frent.World.EnsureCapacity_T1,T2,T3,T4,T5,T6,T7,T8,T9_(int).md 'Frent.World.EnsureCapacity<T1,T2,T3,T4,T5,T6,T7,T8,T9>(int)') | Allocates enough memory for an entity type internally |
| [EnsureCapacity&lt;T1,T2,T3,T4,T5,T6,T7,T8&gt;(int)](Frent.World.EnsureCapacity_T1,T2,T3,T4,T5,T6,T7,T8_(int).md 'Frent.World.EnsureCapacity<T1,T2,T3,T4,T5,T6,T7,T8>(int)') | Allocates enough memory for an entity type internally |
| [EnsureCapacity&lt;T1,T2,T3,T4,T5,T6,T7&gt;(int)](Frent.World.EnsureCapacity_T1,T2,T3,T4,T5,T6,T7_(int).md 'Frent.World.EnsureCapacity<T1,T2,T3,T4,T5,T6,T7>(int)') | Allocates enough memory for an entity type internally |
| [EnsureCapacity&lt;T1,T2,T3,T4,T5,T6&gt;(int)](Frent.World.EnsureCapacity_T1,T2,T3,T4,T5,T6_(int).md 'Frent.World.EnsureCapacity<T1,T2,T3,T4,T5,T6>(int)') | Allocates enough memory for an entity type internally |
| [EnsureCapacity&lt;T1,T2,T3,T4,T5&gt;(int)](Frent.World.EnsureCapacity_T1,T2,T3,T4,T5_(int).md 'Frent.World.EnsureCapacity<T1,T2,T3,T4,T5>(int)') | Allocates enough memory for an entity type internally |
| [EnsureCapacity&lt;T1,T2,T3,T4&gt;(int)](Frent.World.EnsureCapacity_T1,T2,T3,T4_(int).md 'Frent.World.EnsureCapacity<T1,T2,T3,T4>(int)') | Allocates enough memory for an entity type internally |
| [EnsureCapacity&lt;T1,T2,T3&gt;(int)](Frent.World.EnsureCapacity_T1,T2,T3_(int).md 'Frent.World.EnsureCapacity<T1,T2,T3>(int)') | Allocates enough memory for an entity type internally |
| [EnsureCapacity&lt;T1,T2&gt;(int)](Frent.World.EnsureCapacity_T1,T2_(int).md 'Frent.World.EnsureCapacity<T1,T2>(int)') | Allocates enough memory for an entity type internally |
| [Update()](Frent.World.Update().md 'Frent.World.Update()') | Updates all component instances in the world that implement a component interface, e.g., [Frent.Components.IUpdateComponent](https://docs.microsoft.com/en-us/dotnet/api/Frent.Components.IUpdateComponent 'Frent.Components.IUpdateComponent') |
