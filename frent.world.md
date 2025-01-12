[`< Back`](./)

---

# World

Namespace: Frent

Represents a collection of entities that can be updated and queried

```csharp
public class World : System.IDisposable
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [World](./frent.world)<br>
Implements [IDisposable](https://docs.microsoft.com/en-us/dotnet/api/system.idisposable)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute), [VariadicAttribute](./frent.variadic.generator.variadicattribute), [VariadicAttribute](./frent.variadic.generator.variadicattribute), [VariadicAttribute](./frent.variadic.generator.variadicattribute), [VariadicAttribute](./frent.variadic.generator.variadicattribute)

## Properties

### **UniformProvider**

The current uniform provider used when updating components/queries with uniforms

```csharp
public IUniformProvider UniformProvider { get; set; }
```

#### Property Value

[IUniformProvider](./frent.iuniformprovider)<br>

### **EntityCount**

Gets the current number of entities managed by the world

```csharp
public int EntityCount { get; }
```

#### Property Value

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

### **CurrentConfig**

The current world config

```csharp
public Config CurrentConfig { get; set; }
```

#### Property Value

[Config](./frent.config)<br>

## Constructors

### **World(IUniformProvider, Config)**

Creates a world with zero entities and a uniform provider

```csharp
public World(IUniformProvider uniformProvider, Config config)
```

#### Parameters

`uniformProvider` [IUniformProvider](./frent.iuniformprovider)<br>
The initial uniform provider to be used

`config` [Config](./frent.config)<br>
The inital config to use. If not provided [Config.Singlethreaded](./frent.config#singlethreaded) is used.

## Methods

### **Create&lt;T&gt;(T)**

Creates an [Entity](./frent.entity) with the given component

```csharp
public Entity Create<T>(T comp)
```

#### Type Parameters

`T`<br>
The type of the component

#### Parameters

`comp` T<br>

#### Returns

[Entity](./frent.entity)<br>
An [Entity](./frent.entity) that can be used to acsess the component data

### **EnsureCapacity&lt;T&gt;(Int32)**

Allocates enough memory for an entity type internally

```csharp
public void EnsureCapacity<T>(int entityCount)
```

#### Type Parameters

`T`<br>
The sole component type in the entity type to allocate for

#### Parameters

`entityCount` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
The number of entity slots to allocate for

### **Update()**

Updates all component instances in the world that implement a component interface, e.g., [IUpdateComponent](./frent.components.iupdatecomponent)

```csharp
public void Update()
```

### **Dispose()**

Disposes of the [World](./frent.world)

```csharp
public void Dispose()
```

### **CreateFromObjects(ReadOnlySpan&lt;Object&gt;)**

Creates an [Entity](./frent.entity)

```csharp
public Entity CreateFromObjects(ReadOnlySpan<object> components)
```

#### Parameters

`components` [ReadOnlySpan&lt;Object&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.readonlyspan-1)<br>
The components to use

#### Returns

[Entity](./frent.entity)<br>
The created entity

#### Exceptions

[ArgumentException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentexception)<br>
Thrown when the length of `components` is &gt; 16.

### **EnsureCapacity(ReadOnlySpan&lt;Type&gt;, Int32)**

Allocates memory sufficient to store `componentTypes` entities of a type

```csharp
public void EnsureCapacity(ReadOnlySpan<Type> componentTypes, int count)
```

#### Parameters

`componentTypes` [ReadOnlySpan&lt;Type&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.readonlyspan-1)<br>
The types of the entity to allocate for

`count` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
Number of entity spaces to allocate

#### Exceptions

[ArgumentException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentexception)<br>
Thrown when the length of `componentTypes` is &gt; 16.

**Remarks:**

Use this method when creating a large number of entities

### **CustomQuery(Rule[])**

Creates a custom query from the given set of rules. For an entity to be queried, all rules must apply

```csharp
public Query CustomQuery(Rule[] rules)
```

#### Parameters

`rules` [Rule[]](./frent.systems.rule)<br>
The rules governing which entities are queried

#### Returns

[Query](./frent.systems.query)<br>
A query object representing all the entities that satisfy all the rules

### **Create&lt;T1, T2&gt;(T1, T2)**

Creates an [Entity](./frent.entity) with the given component

```csharp
public Entity Create<T1, T2>(T1 comp1, T2 comp2)
```

#### Type Parameters

`T1`<br>

`T2`<br>

#### Parameters

`comp1` T1<br>

`comp2` T2<br>

#### Returns

[Entity](./frent.entity)<br>
An [Entity](./frent.entity) that can be used to acsess the component data

### **EnsureCapacity&lt;T1, T2&gt;(Int32)**

Allocates enough memory for an entity type internally

```csharp
public void EnsureCapacity<T1, T2>(int entityCount)
```

#### Type Parameters

`T1`<br>

`T2`<br>

#### Parameters

`entityCount` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
The number of entity slots to allocate for

### **Create&lt;T1, T2, T3&gt;(T1, T2, T3)**

Creates an [Entity](./frent.entity) with the given component

```csharp
public Entity Create<T1, T2, T3>(T1 comp1, T2 comp2, T3 comp3)
```

#### Type Parameters

`T1`<br>

`T2`<br>

`T3`<br>

#### Parameters

`comp1` T1<br>

`comp2` T2<br>

`comp3` T3<br>

#### Returns

[Entity](./frent.entity)<br>
An [Entity](./frent.entity) that can be used to acsess the component data

### **EnsureCapacity&lt;T1, T2, T3&gt;(Int32)**

Allocates enough memory for an entity type internally

```csharp
public void EnsureCapacity<T1, T2, T3>(int entityCount)
```

#### Type Parameters

`T1`<br>

`T2`<br>

`T3`<br>

#### Parameters

`entityCount` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
The number of entity slots to allocate for

### **Create&lt;T1, T2, T3, T4&gt;(T1, T2, T3, T4)**

Creates an [Entity](./frent.entity) with the given component

```csharp
public Entity Create<T1, T2, T3, T4>(T1 comp1, T2 comp2, T3 comp3, T4 comp4)
```

#### Type Parameters

`T1`<br>

`T2`<br>

`T3`<br>

`T4`<br>

#### Parameters

`comp1` T1<br>

`comp2` T2<br>

`comp3` T3<br>

`comp4` T4<br>

#### Returns

[Entity](./frent.entity)<br>
An [Entity](./frent.entity) that can be used to acsess the component data

### **EnsureCapacity&lt;T1, T2, T3, T4&gt;(Int32)**

Allocates enough memory for an entity type internally

```csharp
public void EnsureCapacity<T1, T2, T3, T4>(int entityCount)
```

#### Type Parameters

`T1`<br>

`T2`<br>

`T3`<br>

`T4`<br>

#### Parameters

`entityCount` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
The number of entity slots to allocate for

### **Create&lt;T1, T2, T3, T4, T5&gt;(T1, T2, T3, T4, T5)**

Creates an [Entity](./frent.entity) with the given component

```csharp
public Entity Create<T1, T2, T3, T4, T5>(T1 comp1, T2 comp2, T3 comp3, T4 comp4, T5 comp5)
```

#### Type Parameters

`T1`<br>

`T2`<br>

`T3`<br>

`T4`<br>

`T5`<br>

#### Parameters

`comp1` T1<br>

`comp2` T2<br>

`comp3` T3<br>

`comp4` T4<br>

`comp5` T5<br>

#### Returns

[Entity](./frent.entity)<br>
An [Entity](./frent.entity) that can be used to acsess the component data

### **EnsureCapacity&lt;T1, T2, T3, T4, T5&gt;(Int32)**

Allocates enough memory for an entity type internally

```csharp
public void EnsureCapacity<T1, T2, T3, T4, T5>(int entityCount)
```

#### Type Parameters

`T1`<br>

`T2`<br>

`T3`<br>

`T4`<br>

`T5`<br>

#### Parameters

`entityCount` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
The number of entity slots to allocate for

### **Create&lt;T1, T2, T3, T4, T5, T6&gt;(T1, T2, T3, T4, T5, T6)**

Creates an [Entity](./frent.entity) with the given component

```csharp
public Entity Create<T1, T2, T3, T4, T5, T6>(T1 comp1, T2 comp2, T3 comp3, T4 comp4, T5 comp5, T6 comp6)
```

#### Type Parameters

`T1`<br>

`T2`<br>

`T3`<br>

`T4`<br>

`T5`<br>

`T6`<br>

#### Parameters

`comp1` T1<br>

`comp2` T2<br>

`comp3` T3<br>

`comp4` T4<br>

`comp5` T5<br>

`comp6` T6<br>

#### Returns

[Entity](./frent.entity)<br>
An [Entity](./frent.entity) that can be used to acsess the component data

### **EnsureCapacity&lt;T1, T2, T3, T4, T5, T6&gt;(Int32)**

Allocates enough memory for an entity type internally

```csharp
public void EnsureCapacity<T1, T2, T3, T4, T5, T6>(int entityCount)
```

#### Type Parameters

`T1`<br>

`T2`<br>

`T3`<br>

`T4`<br>

`T5`<br>

`T6`<br>

#### Parameters

`entityCount` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
The number of entity slots to allocate for

### **Create&lt;T1, T2, T3, T4, T5, T6, T7&gt;(T1, T2, T3, T4, T5, T6, T7)**

Creates an [Entity](./frent.entity) with the given component

```csharp
public Entity Create<T1, T2, T3, T4, T5, T6, T7>(T1 comp1, T2 comp2, T3 comp3, T4 comp4, T5 comp5, T6 comp6, T7 comp7)
```

#### Type Parameters

`T1`<br>

`T2`<br>

`T3`<br>

`T4`<br>

`T5`<br>

`T6`<br>

`T7`<br>

#### Parameters

`comp1` T1<br>

`comp2` T2<br>

`comp3` T3<br>

`comp4` T4<br>

`comp5` T5<br>

`comp6` T6<br>

`comp7` T7<br>

#### Returns

[Entity](./frent.entity)<br>
An [Entity](./frent.entity) that can be used to acsess the component data

### **EnsureCapacity&lt;T1, T2, T3, T4, T5, T6, T7&gt;(Int32)**

Allocates enough memory for an entity type internally

```csharp
public void EnsureCapacity<T1, T2, T3, T4, T5, T6, T7>(int entityCount)
```

#### Type Parameters

`T1`<br>

`T2`<br>

`T3`<br>

`T4`<br>

`T5`<br>

`T6`<br>

`T7`<br>

#### Parameters

`entityCount` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
The number of entity slots to allocate for

### **Create&lt;T1, T2, T3, T4, T5, T6, T7, T8&gt;(T1, T2, T3, T4, T5, T6, T7, T8)**

Creates an [Entity](./frent.entity) with the given component

```csharp
public Entity Create<T1, T2, T3, T4, T5, T6, T7, T8>(T1 comp1, T2 comp2, T3 comp3, T4 comp4, T5 comp5, T6 comp6, T7 comp7, T8 comp8)
```

#### Type Parameters

`T1`<br>

`T2`<br>

`T3`<br>

`T4`<br>

`T5`<br>

`T6`<br>

`T7`<br>

`T8`<br>

#### Parameters

`comp1` T1<br>

`comp2` T2<br>

`comp3` T3<br>

`comp4` T4<br>

`comp5` T5<br>

`comp6` T6<br>

`comp7` T7<br>

`comp8` T8<br>

#### Returns

[Entity](./frent.entity)<br>
An [Entity](./frent.entity) that can be used to acsess the component data

### **EnsureCapacity&lt;T1, T2, T3, T4, T5, T6, T7, T8&gt;(Int32)**

Allocates enough memory for an entity type internally

```csharp
public void EnsureCapacity<T1, T2, T3, T4, T5, T6, T7, T8>(int entityCount)
```

#### Type Parameters

`T1`<br>

`T2`<br>

`T3`<br>

`T4`<br>

`T5`<br>

`T6`<br>

`T7`<br>

`T8`<br>

#### Parameters

`entityCount` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
The number of entity slots to allocate for

### **Create&lt;T1, T2, T3, T4, T5, T6, T7, T8, T9&gt;(T1, T2, T3, T4, T5, T6, T7, T8, T9)**

Creates an [Entity](./frent.entity) with the given component

```csharp
public Entity Create<T1, T2, T3, T4, T5, T6, T7, T8, T9>(T1 comp1, T2 comp2, T3 comp3, T4 comp4, T5 comp5, T6 comp6, T7 comp7, T8 comp8, T9 comp9)
```

#### Type Parameters

`T1`<br>

`T2`<br>

`T3`<br>

`T4`<br>

`T5`<br>

`T6`<br>

`T7`<br>

`T8`<br>

`T9`<br>

#### Parameters

`comp1` T1<br>

`comp2` T2<br>

`comp3` T3<br>

`comp4` T4<br>

`comp5` T5<br>

`comp6` T6<br>

`comp7` T7<br>

`comp8` T8<br>

`comp9` T9<br>

#### Returns

[Entity](./frent.entity)<br>
An [Entity](./frent.entity) that can be used to acsess the component data

### **EnsureCapacity&lt;T1, T2, T3, T4, T5, T6, T7, T8, T9&gt;(Int32)**

Allocates enough memory for an entity type internally

```csharp
public void EnsureCapacity<T1, T2, T3, T4, T5, T6, T7, T8, T9>(int entityCount)
```

#### Type Parameters

`T1`<br>

`T2`<br>

`T3`<br>

`T4`<br>

`T5`<br>

`T6`<br>

`T7`<br>

`T8`<br>

`T9`<br>

#### Parameters

`entityCount` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
The number of entity slots to allocate for

### **Create&lt;T1, T2, T3, T4, T5, T6, T7, T8, T9, T10&gt;(T1, T2, T3, T4, T5, T6, T7, T8, T9, T10)**

Creates an [Entity](./frent.entity) with the given component

```csharp
public Entity Create<T1, T2, T3, T4, T5, T6, T7, T8, T9, T10>(T1 comp1, T2 comp2, T3 comp3, T4 comp4, T5 comp5, T6 comp6, T7 comp7, T8 comp8, T9 comp9, T10 comp10)
```

#### Type Parameters

`T1`<br>

`T2`<br>

`T3`<br>

`T4`<br>

`T5`<br>

`T6`<br>

`T7`<br>

`T8`<br>

`T9`<br>

`T10`<br>

#### Parameters

`comp1` T1<br>

`comp2` T2<br>

`comp3` T3<br>

`comp4` T4<br>

`comp5` T5<br>

`comp6` T6<br>

`comp7` T7<br>

`comp8` T8<br>

`comp9` T9<br>

`comp10` T10<br>

#### Returns

[Entity](./frent.entity)<br>
An [Entity](./frent.entity) that can be used to acsess the component data

### **EnsureCapacity&lt;T1, T2, T3, T4, T5, T6, T7, T8, T9, T10&gt;(Int32)**

Allocates enough memory for an entity type internally

```csharp
public void EnsureCapacity<T1, T2, T3, T4, T5, T6, T7, T8, T9, T10>(int entityCount)
```

#### Type Parameters

`T1`<br>

`T2`<br>

`T3`<br>

`T4`<br>

`T5`<br>

`T6`<br>

`T7`<br>

`T8`<br>

`T9`<br>

`T10`<br>

#### Parameters

`entityCount` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
The number of entity slots to allocate for

### **Create&lt;T1, T2, T3, T4, T5, T6, T7, T8, T9, T10, T11&gt;(T1, T2, T3, T4, T5, T6, T7, T8, T9, T10, T11)**

Creates an [Entity](./frent.entity) with the given component

```csharp
public Entity Create<T1, T2, T3, T4, T5, T6, T7, T8, T9, T10, T11>(T1 comp1, T2 comp2, T3 comp3, T4 comp4, T5 comp5, T6 comp6, T7 comp7, T8 comp8, T9 comp9, T10 comp10, T11 comp11)
```

#### Type Parameters

`T1`<br>

`T2`<br>

`T3`<br>

`T4`<br>

`T5`<br>

`T6`<br>

`T7`<br>

`T8`<br>

`T9`<br>

`T10`<br>

`T11`<br>

#### Parameters

`comp1` T1<br>

`comp2` T2<br>

`comp3` T3<br>

`comp4` T4<br>

`comp5` T5<br>

`comp6` T6<br>

`comp7` T7<br>

`comp8` T8<br>

`comp9` T9<br>

`comp10` T10<br>

`comp11` T11<br>

#### Returns

[Entity](./frent.entity)<br>
An [Entity](./frent.entity) that can be used to acsess the component data

### **EnsureCapacity&lt;T1, T2, T3, T4, T5, T6, T7, T8, T9, T10, T11&gt;(Int32)**

Allocates enough memory for an entity type internally

```csharp
public void EnsureCapacity<T1, T2, T3, T4, T5, T6, T7, T8, T9, T10, T11>(int entityCount)
```

#### Type Parameters

`T1`<br>

`T2`<br>

`T3`<br>

`T4`<br>

`T5`<br>

`T6`<br>

`T7`<br>

`T8`<br>

`T9`<br>

`T10`<br>

`T11`<br>

#### Parameters

`entityCount` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
The number of entity slots to allocate for

### **Create&lt;T1, T2, T3, T4, T5, T6, T7, T8, T9, T10, T11, T12&gt;(T1, T2, T3, T4, T5, T6, T7, T8, T9, T10, T11, T12)**

Creates an [Entity](./frent.entity) with the given component

```csharp
public Entity Create<T1, T2, T3, T4, T5, T6, T7, T8, T9, T10, T11, T12>(T1 comp1, T2 comp2, T3 comp3, T4 comp4, T5 comp5, T6 comp6, T7 comp7, T8 comp8, T9 comp9, T10 comp10, T11 comp11, T12 comp12)
```

#### Type Parameters

`T1`<br>

`T2`<br>

`T3`<br>

`T4`<br>

`T5`<br>

`T6`<br>

`T7`<br>

`T8`<br>

`T9`<br>

`T10`<br>

`T11`<br>

`T12`<br>

#### Parameters

`comp1` T1<br>

`comp2` T2<br>

`comp3` T3<br>

`comp4` T4<br>

`comp5` T5<br>

`comp6` T6<br>

`comp7` T7<br>

`comp8` T8<br>

`comp9` T9<br>

`comp10` T10<br>

`comp11` T11<br>

`comp12` T12<br>

#### Returns

[Entity](./frent.entity)<br>
An [Entity](./frent.entity) that can be used to acsess the component data

### **EnsureCapacity&lt;T1, T2, T3, T4, T5, T6, T7, T8, T9, T10, T11, T12&gt;(Int32)**

Allocates enough memory for an entity type internally

```csharp
public void EnsureCapacity<T1, T2, T3, T4, T5, T6, T7, T8, T9, T10, T11, T12>(int entityCount)
```

#### Type Parameters

`T1`<br>

`T2`<br>

`T3`<br>

`T4`<br>

`T5`<br>

`T6`<br>

`T7`<br>

`T8`<br>

`T9`<br>

`T10`<br>

`T11`<br>

`T12`<br>

#### Parameters

`entityCount` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
The number of entity slots to allocate for

### **Create&lt;T1, T2, T3, T4, T5, T6, T7, T8, T9, T10, T11, T12, T13&gt;(T1, T2, T3, T4, T5, T6, T7, T8, T9, T10, T11, T12, T13)**

Creates an [Entity](./frent.entity) with the given component

```csharp
public Entity Create<T1, T2, T3, T4, T5, T6, T7, T8, T9, T10, T11, T12, T13>(T1 comp1, T2 comp2, T3 comp3, T4 comp4, T5 comp5, T6 comp6, T7 comp7, T8 comp8, T9 comp9, T10 comp10, T11 comp11, T12 comp12, T13 comp13)
```

#### Type Parameters

`T1`<br>

`T2`<br>

`T3`<br>

`T4`<br>

`T5`<br>

`T6`<br>

`T7`<br>

`T8`<br>

`T9`<br>

`T10`<br>

`T11`<br>

`T12`<br>

`T13`<br>

#### Parameters

`comp1` T1<br>

`comp2` T2<br>

`comp3` T3<br>

`comp4` T4<br>

`comp5` T5<br>

`comp6` T6<br>

`comp7` T7<br>

`comp8` T8<br>

`comp9` T9<br>

`comp10` T10<br>

`comp11` T11<br>

`comp12` T12<br>

`comp13` T13<br>

#### Returns

[Entity](./frent.entity)<br>
An [Entity](./frent.entity) that can be used to acsess the component data

### **EnsureCapacity&lt;T1, T2, T3, T4, T5, T6, T7, T8, T9, T10, T11, T12, T13&gt;(Int32)**

Allocates enough memory for an entity type internally

```csharp
public void EnsureCapacity<T1, T2, T3, T4, T5, T6, T7, T8, T9, T10, T11, T12, T13>(int entityCount)
```

#### Type Parameters

`T1`<br>

`T2`<br>

`T3`<br>

`T4`<br>

`T5`<br>

`T6`<br>

`T7`<br>

`T8`<br>

`T9`<br>

`T10`<br>

`T11`<br>

`T12`<br>

`T13`<br>

#### Parameters

`entityCount` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
The number of entity slots to allocate for

### **Create&lt;T1, T2, T3, T4, T5, T6, T7, T8, T9, T10, T11, T12, T13, T14&gt;(T1, T2, T3, T4, T5, T6, T7, T8, T9, T10, T11, T12, T13, T14)**

Creates an [Entity](./frent.entity) with the given component

```csharp
public Entity Create<T1, T2, T3, T4, T5, T6, T7, T8, T9, T10, T11, T12, T13, T14>(T1 comp1, T2 comp2, T3 comp3, T4 comp4, T5 comp5, T6 comp6, T7 comp7, T8 comp8, T9 comp9, T10 comp10, T11 comp11, T12 comp12, T13 comp13, T14 comp14)
```

#### Type Parameters

`T1`<br>

`T2`<br>

`T3`<br>

`T4`<br>

`T5`<br>

`T6`<br>

`T7`<br>

`T8`<br>

`T9`<br>

`T10`<br>

`T11`<br>

`T12`<br>

`T13`<br>

`T14`<br>

#### Parameters

`comp1` T1<br>

`comp2` T2<br>

`comp3` T3<br>

`comp4` T4<br>

`comp5` T5<br>

`comp6` T6<br>

`comp7` T7<br>

`comp8` T8<br>

`comp9` T9<br>

`comp10` T10<br>

`comp11` T11<br>

`comp12` T12<br>

`comp13` T13<br>

`comp14` T14<br>

#### Returns

[Entity](./frent.entity)<br>
An [Entity](./frent.entity) that can be used to acsess the component data

### **EnsureCapacity&lt;T1, T2, T3, T4, T5, T6, T7, T8, T9, T10, T11, T12, T13, T14&gt;(Int32)**

Allocates enough memory for an entity type internally

```csharp
public void EnsureCapacity<T1, T2, T3, T4, T5, T6, T7, T8, T9, T10, T11, T12, T13, T14>(int entityCount)
```

#### Type Parameters

`T1`<br>

`T2`<br>

`T3`<br>

`T4`<br>

`T5`<br>

`T6`<br>

`T7`<br>

`T8`<br>

`T9`<br>

`T10`<br>

`T11`<br>

`T12`<br>

`T13`<br>

`T14`<br>

#### Parameters

`entityCount` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
The number of entity slots to allocate for

### **Create&lt;T1, T2, T3, T4, T5, T6, T7, T8, T9, T10, T11, T12, T13, T14, T15&gt;(T1, T2, T3, T4, T5, T6, T7, T8, T9, T10, T11, T12, T13, T14, T15)**

Creates an [Entity](./frent.entity) with the given component

```csharp
public Entity Create<T1, T2, T3, T4, T5, T6, T7, T8, T9, T10, T11, T12, T13, T14, T15>(T1 comp1, T2 comp2, T3 comp3, T4 comp4, T5 comp5, T6 comp6, T7 comp7, T8 comp8, T9 comp9, T10 comp10, T11 comp11, T12 comp12, T13 comp13, T14 comp14, T15 comp15)
```

#### Type Parameters

`T1`<br>

`T2`<br>

`T3`<br>

`T4`<br>

`T5`<br>

`T6`<br>

`T7`<br>

`T8`<br>

`T9`<br>

`T10`<br>

`T11`<br>

`T12`<br>

`T13`<br>

`T14`<br>

`T15`<br>

#### Parameters

`comp1` T1<br>

`comp2` T2<br>

`comp3` T3<br>

`comp4` T4<br>

`comp5` T5<br>

`comp6` T6<br>

`comp7` T7<br>

`comp8` T8<br>

`comp9` T9<br>

`comp10` T10<br>

`comp11` T11<br>

`comp12` T12<br>

`comp13` T13<br>

`comp14` T14<br>

`comp15` T15<br>

#### Returns

[Entity](./frent.entity)<br>
An [Entity](./frent.entity) that can be used to acsess the component data

### **EnsureCapacity&lt;T1, T2, T3, T4, T5, T6, T7, T8, T9, T10, T11, T12, T13, T14, T15&gt;(Int32)**

Allocates enough memory for an entity type internally

```csharp
public void EnsureCapacity<T1, T2, T3, T4, T5, T6, T7, T8, T9, T10, T11, T12, T13, T14, T15>(int entityCount)
```

#### Type Parameters

`T1`<br>

`T2`<br>

`T3`<br>

`T4`<br>

`T5`<br>

`T6`<br>

`T7`<br>

`T8`<br>

`T9`<br>

`T10`<br>

`T11`<br>

`T12`<br>

`T13`<br>

`T14`<br>

`T15`<br>

#### Parameters

`entityCount` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
The number of entity slots to allocate for

### **Create&lt;T1, T2, T3, T4, T5, T6, T7, T8, T9, T10, T11, T12, T13, T14, T15, T16&gt;(T1, T2, T3, T4, T5, T6, T7, T8, T9, T10, T11, T12, T13, T14, T15, T16)**

Creates an [Entity](./frent.entity) with the given component

```csharp
public Entity Create<T1, T2, T3, T4, T5, T6, T7, T8, T9, T10, T11, T12, T13, T14, T15, T16>(T1 comp1, T2 comp2, T3 comp3, T4 comp4, T5 comp5, T6 comp6, T7 comp7, T8 comp8, T9 comp9, T10 comp10, T11 comp11, T12 comp12, T13 comp13, T14 comp14, T15 comp15, T16 comp16)
```

#### Type Parameters

`T1`<br>

`T2`<br>

`T3`<br>

`T4`<br>

`T5`<br>

`T6`<br>

`T7`<br>

`T8`<br>

`T9`<br>

`T10`<br>

`T11`<br>

`T12`<br>

`T13`<br>

`T14`<br>

`T15`<br>

`T16`<br>

#### Parameters

`comp1` T1<br>

`comp2` T2<br>

`comp3` T3<br>

`comp4` T4<br>

`comp5` T5<br>

`comp6` T6<br>

`comp7` T7<br>

`comp8` T8<br>

`comp9` T9<br>

`comp10` T10<br>

`comp11` T11<br>

`comp12` T12<br>

`comp13` T13<br>

`comp14` T14<br>

`comp15` T15<br>

`comp16` T16<br>

#### Returns

[Entity](./frent.entity)<br>
An [Entity](./frent.entity) that can be used to acsess the component data

### **EnsureCapacity&lt;T1, T2, T3, T4, T5, T6, T7, T8, T9, T10, T11, T12, T13, T14, T15, T16&gt;(Int32)**

Allocates enough memory for an entity type internally

```csharp
public void EnsureCapacity<T1, T2, T3, T4, T5, T6, T7, T8, T9, T10, T11, T12, T13, T14, T15, T16>(int entityCount)
```

#### Type Parameters

`T1`<br>

`T2`<br>

`T3`<br>

`T4`<br>

`T5`<br>

`T6`<br>

`T7`<br>

`T8`<br>

`T9`<br>

`T10`<br>

`T11`<br>

`T12`<br>

`T13`<br>

`T14`<br>

`T15`<br>

`T16`<br>

#### Parameters

`entityCount` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
The number of entity slots to allocate for

---

[`< Back`](./)
