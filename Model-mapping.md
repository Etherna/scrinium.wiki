A **model map** tells MongODM how a type is serialized to and from a document. You register maps in
`IModelMapsCollector`s and, from there, on the engine's `MapRegistry`. Customization uses the MongoDB
driver's `BsonClassMap`, so if you know driver class mapping you already know most of this.

## Collectors

Implement `IModelMapsCollector` and register maps in `Register`, which receives the
[engine](DbContext-and-engine):

```csharp
using Etherna.MongODM.Core;
using Etherna.MongODM.Core.Serialization;

class CatMap : IModelMapsCollector
{
    public void Register(IDbContextEngine dbContextEngine)
    {
        dbContextEngine.MapRegistry.AddModelMap<Cat>("cd37bafa-a36d-4b1f-815a-deb50c49d030");
    }
}
```

List your collectors on the context so they're registered at build:

```csharp
protected override IEnumerable<IModelMapsCollector> ModelMapsCollectors =>
    [new ModelBaseMap(), new CatMap()];
```

> **Tip.** With many models, discover collectors by reflection over a namespace instead of listing them
> by hand. One collector per aggregate keeps maps organized.

## AddModelMap

```csharp
IModelMapBuilder<TModel> AddModelMap<TModel>(
    string activeModelMapSchemaId,
    Action<BsonClassMap<TModel>>? activeModelMapSchemaInitializer = null);
```

- **`activeModelMapSchemaId`** — an immutable, unique string stamped into every document this map
  writes, identifying the schema that produced it. Any non-empty string works, except the reserved
  `fallback` (see [[Versioned schemas]]); GUIDs are convenient.
  This is what makes [[Versioned schemas]] possible.
- **The initializer** receives a `BsonClassMap<TModel>` (the driver's class map). Without it, MongODM
  applies `AutoMap()`.

The returned `IModelMapBuilder<TModel>` is where you add [secondary and fallback
schemas](Versioned-schemas).

## Customizing with BsonClassMap

Inside the initializer you use the standard driver
[class-mapping API](https://www.mongodb.com/docs/drivers/csharp/current/fundamentals/serialization/class-mapping/):

```csharp
dbContextEngine.MapRegistry.AddModelMap<EntityModelBase<string>>(
    "81dd8b35-a0af-44d9-80b4-ab7ae9844eb5",
    map =>
    {
        map.AutoMap();

        // store a string Id as an ObjectId, generated on insert
        map.IdMemberMap.SetSerializer(new StringSerializer(BsonType.ObjectId))
                       .SetIdGenerator(new StringObjectIdGenerator());
    });
```

Common customizations: `AutoMap()`, `MapMember(x => x.Prop)` / `UnmapMember(...)`,
`GetMemberMap(x => x.Prop).SetElementName("db_name")`, `.SetSerializer(...)`,
`.SetDefaultValue(...)`, `.SetIgnoreIfNull(true)`. To attach a [
reference serializer](References-and-denormalization) to a member, set it with `SetSerializer` here.
**Dates**: model dates are `DateTimeOffset` UTC instants; on each persisted date member set
`map.GetMemberMap(x => x.SomeDate).SetSerializer(new DateTimeOffsetSerializer(BsonType.DateTime))`
to store a plain, indexable BSON Date — with no configuration the driver default writes a
`{DateTime, Ticks, Offset}` document. For creation instants of `ObjectId`-keyed entities, prefer
deriving from the id (`ObjectId.CreationTime`) over persisting a member.

> **Note.** The sample names the initializer parameter `schema`; it is a `BsonClassMap<TModel>`. We use
> `map` here to avoid confusion with a *schema* (a versioned map — see below).

## Schema id rules

Schema ids must be **unique across the whole database context**, not just within one map. The id
`fallback` is reserved for [fallback schemas](Versioned-schemas). A duplicate id fails fast at engine
build with a detailed `MongodmDuplicateSchemaIdException`, so collisions surface at startup, never in
production data. ([Reference serializer](References-and-denormalization) configurations are separate id
spaces and aren't part of this check.)

## Custom serializer maps

For a value type you'd rather serialize with your own `IBsonSerializer` (money as `Decimal128`, an
encrypted string, a domain primitive), register it with `AddCustomSerializerMap` instead of a class
map:

```csharp
dbContextEngine.MapRegistry.AddCustomSerializerMap(new EthAddressSerializer());
```

A custom serialized type can also key an entity, serving its `Id`: register the custom serializer map
**before** the model maps of the entities it keys — `AddCustomSerializerMap` claims the serializer of
its type when invoked. See [[Custom serializers]] for what MongODM provides, how to write your own,
and custom serialized entity ids.

---

Next: [[Versioned schemas]] to evolve a type over time, [[References and denormalization]] to relate
documents, or [[Custom serializers]] for member-level serialization.
