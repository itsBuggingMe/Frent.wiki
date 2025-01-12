[`< Back`](./)

---

# IUniformProvider

Namespace: Frent

Defines a uniform provider, which is used by [World](./frent.world) to supply uniforms to components and queries
 e.g., [IUniformUpdateComponent&lt;TUniform&gt;](./frent.components.iuniformupdatecomponent-1)

```csharp
public interface IUniformProvider
```

Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute)

## Methods

### **GetUniform&lt;T&gt;()**

Gets a uniform from this uniform provider

```csharp
T GetUniform<T>()
```

#### Type Parameters

`T`<br>
The type of uniform to retrieve

#### Returns

T<br>
The uniform

---

[`< Back`](./)
