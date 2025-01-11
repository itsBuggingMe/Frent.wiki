#### [Frent](index.md 'index')

## Frent.Core Namespace

| Classes | |
| :--- | :--- |
| [Component](Frent.Core.Component.md 'Frent.Core.Component') | Class for registering components |
| [Component&lt;T&gt;](Frent.Core.Component_T_.md 'Frent.Core.Component<T>') | Used to quickly get the component ID of a given type |
| [Gen2GcCallback](Frent.Core.Gen2GcCallback.md 'Frent.Core.Gen2GcCallback') | Schedules a callback roughly every gen 2 GC (you may see a Gen 0 an Gen 1 but only once)<br/>(We can fix this by capturing the Gen 2 count at startup and testing, but I mostly don't care) |
| [Tag&lt;T&gt;](Frent.Core.Tag_T_.md 'Frent.Core.Tag<T>') | Holds the static [TagID](Frent.Core.TagID.md 'Frent.Core.TagID') instance for the type [T](Frent.Core.Tag_T_.md#Frent.Core.Tag_T_.T 'Frent.Core.Tag<T>.T') |

| Structs | |
| :--- | :--- |
| [ComponentID](Frent.Core.ComponentID.md 'Frent.Core.ComponentID') | A lightweight struct that represents a component type. Used for fast lookups |
| [EntityType](Frent.Core.EntityType.md 'Frent.Core.EntityType') | Represents an entity's type, or set of component and tag types that make it up |
| [Ref&lt;T&gt;](Frent.Core.Ref_T_.md 'Frent.Core.Ref<T>') | A wrapper ref struct over a reference to a [T](Frent.Core.Ref_T_.md#Frent.Core.Ref_T_.T 'Frent.Core.Ref<T>.T') |
| [TagID](Frent.Core.TagID.md 'Frent.Core.TagID') | Represents a specific type as a tag, and can be used for tag related queries |
