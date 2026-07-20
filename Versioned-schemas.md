MongODM stores a **schema id** in every document, so several versions of a type can live in one
collection at once. When you change a model, you don't migrate all its documents — you register the
old shape as a **secondary schema**, and old documents keep deserializing correctly. This is one of
MongODM's biggest wins over a hand-rolled data layer.

## Active and secondary schemas

- The **active schema** (the one you pass to [[Model mapping|`AddModelMap`]]) serializes new writes and
  is stamped into the documents it produces.
- **Secondary schemas** are **read-only**: they teach MongODM how to deserialize documents written by
  earlier versions. Add them on the builder returned by `AddModelMap`.

A document read through a secondary schema is **upgraded to the active schema the next time it's
saved** (the member-level save falls back to a migrating whole-document replace — see
[[Change tracking and saving]]). So documents drift forward lazily, as they're touched.

## Registering an old version

```csharp
IModelMapBuilder<TModel> AddSecondarySchema(
    string id,
    Action<BsonClassMap<TModel>>? modelMapSchemaInitializer = null,
    string? baseSchemaId = null,
    Func<IDbContext, TModel, Task<TModel>>? fixDeserializedModelFunc = null);
```

### A renamed field

If a property was renamed in code, map it in the secondary schema to its **old element name** so old
documents still bind:

```csharp
dbContextEngine.MapRegistry.AddModelMap<Thumbnail>("d2f…v2", map => map.AutoMap())
    .AddSecondarySchema("a1b…v1", map =>
    {
        map.AutoMap();
        map.GetMemberMap(t => t.BlurHash).SetElementName("Blurhash");   // the pre-rename name
    });
```

### Repairing the model on read — `fixDeserializedModelFunc`

Some evolutions need logic, not just remapping: hoist a value out of `ExtraElements`, split a field,
or recompute a denormalized value. `fixDeserializedModelFunc` runs **after deserialization**, receives
the current [[DbContext and engine|db context scope]] and the loaded model, and returns the repaired
model:

```csharp
.AddSecondarySchema(
    "c3d…v1",
    fixDeserializedModelFunc: (dbContext, video) =>
    {
        // e.g. rebuild TextHistory from a legacy single value kept in ExtraElements
        video.RebuildLegacyState();
        return Task.FromResult(video);
    });
```

Etherna Index uses exactly this: its `VideoManifest` map carries one active plus **five** secondary
schemas, each with a fix function migrating legacy `ExtraElements` and renamed elements into the
current shape.

### Sharing config and subtype changes

- **`baseSchemaId`** lets a schema inherit member-map configuration from another schema, so you don't
  repeat it.
- **`AddSecondarySchema<TOverrideNominal>(...)`** (where `TOverrideNominal : TModel`) handles a member
  whose stored concrete type changed across versions.

## Fallback for unknown ids

Documents with an **unrecognized or missing** schema id (legacy data written before schemas existed)
are handled by a fallback, if you register one:

```csharp
.AddFallbackSchema(map => map.AutoMap())                 // a model map for unknown-id documents
// or
.AddFallbackCustomSerializer(new MyLegacySerializer());  // a custom serializer instead
```

Without a fallback, a [[References and denormalization|referenced]] document with an unknown id
deserializes by reading **only its reference id** (other members lazy-load from the origin). The id
`fallback` is reserved for these schemas and can't be used as a normal schema id.

## Lazy schemas vs eager migrations

Two ways to evolve stored data — use both as needed:

| | Secondary schema | [[Migrations|`DocumentMigration`]] |
|---|---|---|
| When it runs | On read, per document, in memory | Eagerly, rewriting all documents |
| Cost | None up front; documents upgrade as touched | A full pass over the collection |
| Use it when | You just need old documents to keep working | You need **every** document on the new schema now (e.g. for an index or query) |

Etherna Gateway pairs them: `SwarmResource` has secondary schemas with element renames **and** a
`DocumentMigration` to actively rewrite documents when required.

---

Next: [[Migrations]] for eager rewrites, [[Model mapping]] for the mapping basics, or
[[References and denormalization]] for relating documents.
