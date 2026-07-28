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

Every repository also exposes `ModelType`, `KeyType`, `Name`, and its `DbContext`.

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
