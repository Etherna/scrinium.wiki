A repository gives typed access to one collection of entities. You declare repositories on your
[DbContext](DbContext-and-engine); every read and write goes through them.

## Declaring a repository

Construct a `Repository<TModel, TKey>` with the collection name and expose it (behind an interface):

```csharp
public interface ISampleDbContext : IDbContext
{
    IRepository<Cat, string> Cats { get; }
}

public class SampleDbContext : DbContext, ISampleDbContext
{
    public IRepository<Cat, string> Cats { get; } = new Repository<Cat, string>("cats");
    // ...
}
```

`TModel` must be an entity (`IEntityModel<TKey>`); `TKey` is its id type. To configure **indexes**,
opt into whole-document saves, or deny writes on the collection, build it from a
`RepositoryOptions<TModel>` instead of a bare name:

```csharp
public IRepository<Cat, string> Cats { get; } = new Repository<Cat, string>(
    new RepositoryOptions<Cat>("cats")
    {
        IndexBuilders =
        [
            (Builders<Cat>.IndexKeys.Ascending(c => c.Name), new CreateIndexOptions<Cat> { Unique = true })
        ],
        SaveWithDocumentReplace = false   // default: save only changed members
    });
```

See [[Indexes]] for index configuration, [[Change tracking and saving]] for `SaveWithDocumentReplace`,
and [[Read-only access]] for the `IsReadOnly` option.

You can declare **more than one repository over the same model type** (or over a type hierarchy); when
you do, references to that type need to know which repository is their origin — see
[[References and denormalization]].

## What a repository exposes

| Category | Members | Page |
|---|---|---|
| **Create** | `CreateAsync(model)`, `CreateAsync(models)` | [[CRUD operations]] |
| **Read one** | `FindOneAsync(id\|predicate)`, `TryFindOneAsync(id\|predicate)` | [[CRUD operations]] |
| **Query** | `QueryElementsAsync(...)`, `QueryPaginatedElementsAsync(...)`, `FindAsync(...)` | [[Querying]] |
| **Update (tracked)** | mutate a tracked model, then `SaveChangesAsync` | [[Change tracking and saving]] |
| **Update (atomic)** | `AccessToCollectionAsync`, `TryFindOneAndUpdateAsync`, `UpdateManyAsync`, `Upsert*` | [[CRUD operations]] |
| **Replace** | `ReplaceAsync(model)` | [[CRUD operations]] |
| **Delete** | `DeleteAsync(id\|model)`, `DeleteManyAsync(filter)` | [[CRUD operations]] |
| **Indexes** | `RepositoryOptions.IndexBuilders`, `BuildNewIndexesAsync`, `DeleteOldIndexesAsync` | [[Indexes]] |
| **Counts** | `EstimatedDocumentCountAsync()`, `CountDocumentsBySchemaIdAsync()` | below |

Every repository also exposes `ModelType`, `KeyType`, `Name`, and its `DbContext`.

## Counting documents

`EstimatedDocumentCountAsync` reads the collection size from its metadata, at a constant cost whatever
the collection holds. The number is an estimate: it can drift after an unclean shutdown, and on a
sharded cluster it includes orphaned documents.

```csharp
var estimatedCount = await Cats.EstimatedDocumentCountAsync();
```

`CountDocumentsBySchemaIdAsync` groups the documents by the [model map schema id](Versioned-schemas)
they carry, resolved from the configured element name or from one of its read fallback names (see the
`ModelMapSchemaId` row in [[Startup and configuration]]). Documents carrying no schema id element are
counted aside, and schema ids that no map declares are reported too — together, they are the documents
a [migration](Migrations) has to rewrite:

```csharp
var (documentsBySchemaId, documentsWithoutSchemaId) = await Cats.CountDocumentsBySchemaIdAsync();
foreach (var (schemaId, documentsCount) in documentsBySchemaId)
    Console.WriteLine($"{schemaId}: {documentsCount}");
```

> **Warning.** MongoDB serves this grouping with a full collection scan — indexing the schema id
> element does not change that — so the cost grows with the collection. Size the collection with
> `EstimatedDocumentCountAsync` before counting a large one. The [[Admin dashboard]] exposes both,
> counting one collection per request.

Both work on [read-only](Read-only-access) repositories and db contexts: counting is a read.

## The collection escape hatch

`AccessToCollectionAsync` hands you the driver `IMongoCollection<TModel>` surface — guarded by the
engine's access limitations — for operations MongODM doesn't wrap; most usefully **atomic server-side
updates** (see the balance example in [[CRUD operations]]):

```csharp
var count = await Cats.AccessToCollectionAsync(collection =>
    collection.CountDocumentsAsync(Builders<Cat>.Filter.Empty));
```

By default (`handleImplicitDbExecutionContext: true`) it opens a db execution context around the
operation, so documents materialized inside it register on the current scope (identity map and change
tracking). Enlistment in an ambient [transaction](Transactions) is automatic for every operation on
the context's collections, with or without the flag.

---

Next: [[CRUD operations]] to write data, [[Querying]] to read it.
