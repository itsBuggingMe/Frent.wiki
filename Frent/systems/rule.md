[`< Back`](../../)

---

# Rule

Namespace: Frent.Systems

Encapsulates a check for an entity, used to filter queries

```csharp
public struct Rule
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [ValueType](https://docs.microsoft.com/en-us/dotnet/api/system.valuetype) → [Rule](./frent/systems/rule)<br>
Implements [IEquatable&lt;Rule&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.iequatable-1)

## Methods

### **Delegate(Func&lt;EntityType, Boolean&gt;)**

Creates a custom delegate-based rule.

```csharp
Rule Delegate(Func<EntityType, bool> rule)
```

#### Parameters

`rule` [Func&lt;EntityType, Boolean&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.func-2)<br>
The custom delegate to determine rule applicability.

#### Returns

[Rule](./frent/systems/rule)<br>
A [Rule](./frent/systems/rule) configured with the custom delegate.

### **HasComponent(ComponentID)**

Creates a rule that applies when an archetype has the specified component.

```csharp
Rule HasComponent(ComponentID compID)
```

#### Parameters

`compID` [ComponentID](./frent/core/componentid)<br>
The ID of the component to check for.

#### Returns

[Rule](./frent/systems/rule)<br>
A [Rule](./frent/systems/rule) that checks for the presence of a component.

### **NotComponent(ComponentID)**

Creates a rule that applies when an archetype does not have the specified component.

```csharp
Rule NotComponent(ComponentID compID)
```

#### Parameters

`compID` [ComponentID](./frent/core/componentid)<br>
The ID of the component to check for absence.

#### Returns

[Rule](./frent/systems/rule)<br>
A [Rule](./frent/systems/rule) that checks for the absence of a component.

### **HasTag(TagID)**

Creates a rule that applies when an archetype has the specified tag.

```csharp
Rule HasTag(TagID tagID)
```

#### Parameters

`tagID` [TagID](./frent/core/tagid)<br>
The ID of the tag to check for.

#### Returns

[Rule](./frent/systems/rule)<br>
A [Rule](./frent/systems/rule) that checks for the presence of a tag.

### **NotTag(TagID)**

Creates a rule that applies when an archetype does not have the specified tag.

```csharp
Rule NotTag(TagID tagID)
```

#### Parameters

`tagID` [TagID](./frent/core/tagid)<br>
The ID of the tag to check for absence.

#### Returns

[Rule](./frent/systems/rule)<br>
A [Rule](./frent/systems/rule) that checks for the absence of a tag.

### **Equals(Rule)**

Determines whether this [Rule](./frent/systems/rule) is equal to another [Rule](./frent/systems/rule).

```csharp
bool Equals(Rule other)
```

#### Parameters

`other` [Rule](./frent/systems/rule)<br>
The [Rule](./frent/systems/rule) to compare against.

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
if the rules are equal,  otherwise.

### **Equals(Object)**

Determines whether this [Rule](./frent/systems/rule) is equal to an object.

```csharp
bool Equals(object obj)
```

#### Parameters

`obj` [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>
The object to compare against.

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
if the object is a [Rule](./frent/systems/rule) and they are equal,  otherwise.

### **GetHashCode()**

Gets a hash code for this [Rule](./frent/systems/rule).

```csharp
int GetHashCode()
```

#### Returns

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
A hash code representing this [Rule](./frent/systems/rule).

---

[`< Back`](../../)
