A **model map** tells MongODM how a type is serialized to and from a document. You register maps in
`IModelMapsCollector`s and, from there, on the engine's `MapRegistry`. Customization uses the MongoDB
driver's `BsonClassMap`, so if you know driver class mapping you already know most of this.

## Collectors

Implement `IModelMapsCollector` and register maps in `Register`, which receives the
[[DbContext and engine|engine]]:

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
> by hand — the Etherna services do this. One collector per aggregate keeps maps organized.

## AddModelMap

```csharp
IModelMapBuilder<TModel> AddModelMap<TModel>(
    string activeModelMapSchemaId,
    Action<BsonClassMap<TModel>>? activeModelMapSchemaInitializer = null);
```

- **`activeModelMapSchemaId`** — an immutable, unique string stamped into every document this map
  writes, identifying the schema that produced it. Any non-empty string works; GUIDs are convenient.
  This is what makes [[Versioned schemas]] possible.
- **The initializer** receives a `BsonClassMap<TModel>` (the driver's class map). Without it, MongODM
  applies `AutoMap()`.

The returned `IModelMapBuilder<TModel>` is where you add [[Versioned schemas|secondary and fallback
schemas]].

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
`.SetDefaultValue(...)`, `.SetIgnoreIfNull(true)`. To attach a [[References and denormalization|
reference serializer]] to a member, set it with `SetSerializer` here.

> **Note.** The sample names the initializer parameter `schema`; it is a `BsonClassMap<TModel>`. We use
> `map` here to avoid confusion with a *schema* (a versioned map — see below).

## Schema id rules

Schema ids must be **unique across the whole database context**, not just within one map. The id
`fallback` is reserved for [[Versioned schemas|fallback schemas]]. A duplicate id fails fast at engine
build with a detailed `MongodmDuplicateSchemaIdException`, so collisions surface at startup, never in
production data. ([[References and denormalization|Reference serializer]] configurations are separate id
spaces and aren't part of this check.)

## Custom serializer maps

For a value type you'd rather serialize with your own `IBsonSerializer` (money as `Decimal128`, an
encrypted string, a domain primitive), register it with `AddCustomSerializerMap` instead of a class
map:

```csharp
dbContextEngine.MapRegistry.AddCustomSerializerMap(new EthAddressSerializer());
```

See [[Custom serializers]] for what MongODM provides and how to write your own.

---

Next: [[Versioned schemas]] to evolve a type over time, [[References and denormalization]] to relate
documents, or [[Custom serializers]] for member-level serialization.
