# World class

Represents a collection of entities that can be updated and queried

```csharp
public class World : IDisposable
```

## Public Members

| name | description |
| --- | --- |
| [World](World/World.md)(…) | Creates a world with zero entities and a uniform provider |
| [CurrentConfig](World/CurrentConfig.md) { get; set; } | The current world config |
| [EntityCount](World/EntityCount.md) { get; } | Gets the current number of entities managed by the world |
| [UniformProvider](World/UniformProvider.md) { get; set; } | The current uniform provider used when updating components/queries with uniforms |
| [Create&lt;T&gt;](World/Create.md)(…) | Creates an [`Entity`](./Entity.md) with the given component |
| [Create&lt;T1,T2&gt;](World/Create.md)(…) | Creates an [`Entity`](./Entity.md) with the given component |
| [Create&lt;T1,T2,T3&gt;](World/Create.md)(…) | Creates an [`Entity`](./Entity.md) with the given component |
| [Create&lt;T1,T2,T3,T4&gt;](World/Create.md)(…) | Creates an [`Entity`](./Entity.md) with the given component |
| [Create&lt;T1,T2,T3,T4,T5&gt;](World/Create.md)(…) | Creates an [`Entity`](./Entity.md) with the given component |
| [Create&lt;T1,T2,T3,T4,T5,T6&gt;](World/Create.md)(…) | Creates an [`Entity`](./Entity.md) with the given component |
| [Create&lt;T1,T2,T3,T4,T5,T6,T7&gt;](World/Create.md)(…) | Creates an [`Entity`](./Entity.md) with the given component |
| [Create&lt;T1,T2,T3,T4,T5,T6,T7,T8&gt;](World/Create.md)(…) | Creates an [`Entity`](./Entity.md) with the given component |
| [Create&lt;T1,T2,T3,T4,T5,T6,T7,T8,T9&gt;](World/Create.md)(…) | Creates an [`Entity`](./Entity.md) with the given component |
| [Create&lt;T1,T2,T3,T4,T5,T6,T7,T8,T9,T10&gt;](World/Create.md)(…) | Creates an [`Entity`](./Entity.md) with the given component |
| [Create&lt;T1,T2,T3,T4,T5,T6,T7,T8,T9,T10,T11&gt;](World/Create.md)(…) | Creates an [`Entity`](./Entity.md) with the given component |
| [Create&lt;T1,T2,T3,T4,T5,T6,T7,T8,T9,T10,T11,T12&gt;](World/Create.md)(…) | Creates an [`Entity`](./Entity.md) with the given component |
| [Create&lt;T1,T2,T3,T4,T5,T6,T7,T8,T9,T10,T11,T12,T13&gt;](World/Create.md)(…) | Creates an [`Entity`](./Entity.md) with the given component |
| [Create&lt;T1,T2,T3,T4,T5,T6,T7,T8,T9,T10,T11,T12,T13,T14&gt;](World/Create.md)(…) | Creates an [`Entity`](./Entity.md) with the given component |
| [Create&lt;T1,T2,T3,T4,T5,T6,T7,T8,T9,T10,T11,T12,T13,T14,T15&gt;](World/Create.md)(…) | Creates an [`Entity`](./Entity.md) with the given component |
| [Create&lt;T1,T2,T3,T4,T5,T6,T7,T8,T9,T10,T11,T12,T13,T14,T15,T16&gt;](World/Create.md)(…) | Creates an [`Entity`](./Entity.md) with the given component |
| [CreateFromObjects](World/CreateFromObjects.md)(…) | Creates an [`Entity`](./Entity.md) |
| [CustomQuery](World/CustomQuery.md)(…) | Creates a custom query from the given set of rules. For an entity to be queried, all rules must apply |
| [Dispose](World/Dispose.md)() | Disposes of the [`World`](./World.md) |
| [EnsureCapacity](World/EnsureCapacity.md)(…) | Allocates memory sufficient to store *componentTypes* entities of a type |
| [EnsureCapacity&lt;T&gt;](World/EnsureCapacity.md)(…) | Allocates enough memory for an entity type internally |
| [EnsureCapacity&lt;T1,T2&gt;](World/EnsureCapacity.md)(…) | Allocates enough memory for an entity type internally |
| [EnsureCapacity&lt;T1,T2,T3&gt;](World/EnsureCapacity.md)(…) | Allocates enough memory for an entity type internally |
| [EnsureCapacity&lt;T1,T2,T3,T4&gt;](World/EnsureCapacity.md)(…) | Allocates enough memory for an entity type internally |
| [EnsureCapacity&lt;T1,T2,T3,T4,T5&gt;](World/EnsureCapacity.md)(…) | Allocates enough memory for an entity type internally |
| [EnsureCapacity&lt;T1,T2,T3,T4,T5,T6&gt;](World/EnsureCapacity.md)(…) | Allocates enough memory for an entity type internally |
| [EnsureCapacity&lt;T1,T2,T3,T4,T5,T6,T7&gt;](World/EnsureCapacity.md)(…) | Allocates enough memory for an entity type internally |
| [EnsureCapacity&lt;T1,T2,T3,T4,T5,T6,T7,T8&gt;](World/EnsureCapacity.md)(…) | Allocates enough memory for an entity type internally |
| [EnsureCapacity&lt;T1,T2,T3,T4,T5,T6,T7,T8,T9&gt;](World/EnsureCapacity.md)(…) | Allocates enough memory for an entity type internally |
| [EnsureCapacity&lt;T1,T2,T3,T4,T5,T6,T7,T8,T9,T10&gt;](World/EnsureCapacity.md)(…) | Allocates enough memory for an entity type internally |
| [EnsureCapacity&lt;T1,T2,T3,T4,T5,T6,T7,T8,T9,T10,T11&gt;](World/EnsureCapacity.md)(…) | Allocates enough memory for an entity type internally |
| [EnsureCapacity&lt;T1,T2,T3,T4,T5,T6,T7,T8,T9,T10,T11,T12&gt;](World/EnsureCapacity.md)(…) | Allocates enough memory for an entity type internally |
| [EnsureCapacity&lt;T1,T2,T3,T4,T5,T6,T7,T8,T9,T10,T11,T12,T13&gt;](World/EnsureCapacity.md)(…) | Allocates enough memory for an entity type internally |
| [EnsureCapacity&lt;T1,T2,T3,T4,T5,T6,T7,T8,T9,T10,T11,T12,T13,T14&gt;](World/EnsureCapacity.md)(…) | Allocates enough memory for an entity type internally |
| [EnsureCapacity&lt;T1,T2,T3,T4,T5,T6,T7,T8,T9,T10,T11,T12,T13,T14,T15&gt;](World/EnsureCapacity.md)(…) | Allocates enough memory for an entity type internally |
| [EnsureCapacity&lt;T1,T2,T3,T4,T5,T6,T7,T8,T9,T10,T11,T12,T13,T14,T15,T16&gt;](World/EnsureCapacity.md)(…) | Allocates enough memory for an entity type internally |
| [Update](World/Update.md)() | Updates all component instances in the world that implement a component interface, e.g., [`IUpdateComponent`](../Frent.Components/IUpdateComponent.md) |

## See Also

* namespace [Frent](../Frent.md)

<!-- DO NOT EDIT: generated by xmldocmd for Frent.dll -->
