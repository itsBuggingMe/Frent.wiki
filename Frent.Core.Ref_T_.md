#### [Frent](index.md 'index')
### [Frent.Core](Frent.Core.md 'Frent.Core')

## Ref<T> Struct

A wrapper ref struct over a reference to a [T](Frent.Core.Ref_T_.md#Frent.Core.Ref_T_.T 'Frent.Core.Ref<T>.T')

```csharp
public ref struct Ref<T>
```
#### Type parameters

<a name='Frent.Core.Ref_T_.T'></a>

`T`

The type this [Ref&lt;T&gt;](Frent.Core.Ref_T_.md 'Frent.Core.Ref<T>') wraps over

| Properties | |
| :--- | :--- |
| [Component](Frent.Core.Ref_T_.Component.md 'Frent.Core.Ref<T>.Component') | The wrapped reference to [T](Frent.Core.Ref_T_.md#Frent.Core.Ref_T_.T 'Frent.Core.Ref<T>.T') |

| Methods | |
| :--- | :--- |
| [ToString()](Frent.Core.Ref_T_.ToString().md 'Frent.Core.Ref<T>.ToString()') | Calls the wrapped [T](Frent.Core.Ref_T_.md#Frent.Core.Ref_T_.T 'Frent.Core.Ref<T>.T')'s ToString() function, or returns null. |

| Operators | |
| :--- | :--- |
| [implicit operator T(Ref&lt;T&gt;)](Frent.Core.Ref_T_.op_ImplicitT(Frent.Core.Ref_T_).md 'Frent.Core.Ref<T>.op_Implicit T(Frent.Core.Ref<T>)') | Extracts the wrapped [T](Frent.Core.Ref_T_.md#Frent.Core.Ref_T_.T 'Frent.Core.Ref<T>.T') from this [Ref&lt;T&gt;](Frent.Core.Ref_T_.md 'Frent.Core.Ref<T>') |
