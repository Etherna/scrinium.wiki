Your domain classes are plain C# objects, but to be persisted, lazy-loaded and change-tracked by
MongODM they must follow a few rules. This page is the complete contract for a persisted model.

## Two kinds of model

| Kind | Implements | Identity | Mutability |
|---|---|---|---|
| **Entity** | `IEntityModel<TKey>` | Yes — an `Id` of type `TKey` | Mutable through methods |
| **Value object** | `IModel` | No | Immutable after construction; lives only inside an entity or another value object |

Only entities are stored as top-level documents and handled by [[Repositories|repositories]]. Value
objects are serialized inline within their owner.

## The model interfaces

MongODM defines the interfaces; you implement them (usually via your own base classes).

```csharp
public interface IModel
{
    IDictionary<string, object>? ExtraElements { get; }   // MongoDB overflow bag
}

public interface IEntityModel : IModel
{
    DateTime CreationDateTime { get; }
    void DisposeForDelete();
}

public interface IEntityModel<TKey> : IEntityModel
{
    TKey Id { get; }
}
```

- **`ExtraElements`** captures document fields not mapped to a property — essential for
  [[Versioned schemas|schema evolution]] (old fields survive round-trips and can be migrated).
- **`DisposeForDelete()`** is called when the entity is being deleted, to let it release references
  held by other objects. Leave it empty when there's nothing to do.

There is also **`IFileModel : IEntityModel<string>`** (`Length`, `Name`, `Stream`) for GridFS file
storage.

## Recommended base classes

Define two abstract bases and derive your domain from them (as in [[First steps]]):

```csharp
public abstract class ModelBase : IModel
{
    public virtual IDictionary<string, object>? ExtraElements { get; protected set; }
}

public abstract class EntityModelBase<TKey> : ModelBase, IEntityModel<TKey>
{
    protected EntityModelBase() => CreationDateTime = DateTime.Now;

    public virtual TKey Id { get; protected set; }
    public virtual DateTime CreationDateTime { get; protected set; }

    public virtual void DisposeForDelete() { }
}
```

## The rules

### 1. Everything is `virtual`
MongODM subclasses your models with a runtime **proxy** (Castle DynamicProxy) to add lazy loading and
change tracking. Only `virtual` members can be intercepted, so **all** properties and methods must be
`virtual`. A non-virtual member silently loses lazy loading and change tracking.

### 2. A protected parameterless constructor
The serializer needs to create an empty instance before filling it. Provide a `protected` (or
`public`) parameterless constructor alongside your real constructors:

```csharp
public Cat(string name, DateTime birthday) { Name = name; Birthday = birthday; }
protected Cat() { }   // for the serializer
```

### 3. Writable members need a setter — non-public is fine
A member is serialized both ways only if it has a setter. Keep setters `protected` to protect your
invariants; the serializer sets them by reflection. A property **without** a setter (a computed value
like `Age`) is ignored by the serializer by default.

### 4. Encapsulate collections
Back a collection with a private field and expose it as `IEnumerable<T>`, never `null` (empty at
most). This keeps mutation under your control and avoids null checks on load:

```csharp
private List<Kitten> _kittens = [];
public virtual IEnumerable<Kitten> Kittens => _kittens;

[PropertyAlterer(nameof(Kittens))]
public virtual void AddKitten(Kitten kitten) => _kittens.Add(kitten);
```

### 5. Mark mutating methods with `[PropertyAlterer]`
Change tracking must know which properties a **method** alters. Annotate every mutating method with
`[PropertyAlterer(nameof(Property))]` — once per property it changes (the attribute allows multiple):

```csharp
[PropertyAlterer(nameof(Name))]
public virtual void Rename(string name) => Name = name;
```

Without the attribute, the change may not be registered and `SaveChangesAsync` won't persist it. This
is the most common source of "my update didn't save" bugs — see [[Change tracking and saving]].

### 6. Let MongoDB assign the `Id`
Leave `Id` unset on new entities; it's assigned on insert. A common setup stores a `string` id as a
MongoDB `ObjectId` and generates it automatically, configured in the [[Model mapping|model map]]:

```csharp
schema.IdMemberMap.SetSerializer(new StringSerializer(BsonType.ObjectId))
                  .SetIdGenerator(new StringObjectIdGenerator());
```

## A value object

A value object implements only `IModel` and is immutable — no `Id`, no setters exposed, constructed
complete:

```csharp
public class GeoCoordinate : ModelBase   // ModelBase : IModel
{
    public GeoCoordinate(double lat, double lon) { Latitude = lat; Longitude = lon; }
    protected GeoCoordinate() { }

    public virtual double Latitude { get; protected set; }
    public virtual double Longitude { get; protected set; }
}
```

It has no repository of its own; it's serialized inside whichever entity holds it.

---

Next: [[Model mapping]] to declare how these models serialize, [[Repositories]] to store and query
entities, or [[References and denormalization]] to relate them.
