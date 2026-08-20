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
| **Missing origin references** | `FindMissingOriginReferencesAsync()`, `RemoveMissingOriginReferencesAsync()` | below |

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

## Missing origin references

A [reference](References-and-denormalization) whose origin document doesn't exist anymore has
nothing to load (see the missing origin documents section of that page). Domain deletes repair their
own references in background, per the origin delete policy each reference declares: what dangles
comes from raw bulk deletes, deletes by other applications (whose propagation never reaches this
application's documents), and paths the propagation can't address — and this scan is the tool
covering them.
`FindMissingOriginReferencesAsync` scans the collection: for every reference element
path of the registered schemas — secondary ones included, since a reference written by a deprecated
schema still points to its origin document — it reads the **distinct referenced ids** server side and
verifies them, as stored, against the origin repository of the reference:

```csharp
var report = await Cats.FindMissingOriginReferencesAsync();
foreach (var pathReport in report.PathReports)
    Console.WriteLine(
        $"{pathReport.ElementPath} -> {string.Join(", ", pathReport.OriginRepositoryNames)}: " +
        $"{pathReport.MissingOriginIdsCount} missing origins, " +
        $"{pathReport.ReferencingDocumentsCount} documents affected");
```

Each `MissingOriginReferencesPathReport` carries the reference element path, the origin repositories
the ids were verified against — a source declared on a child db context resolves like a lazy load
would — the full count of the missing origin ids with a listing capped at
`MissingOriginReferencesPathReport.MaxTrackedMissingOriginIds` entries (100), and the count of the
documents referencing the listed ids, a lower bound when the cap drops some. Null references are not
reported: they address no origin document. `UnverifiableElementPaths` lists apart the reference paths
the scan can't verify — a dictionary written with its keys as element names, a fixed array position in
the path (an `ArrayOfArrays` dictionary value), or an origin repository that doesn't resolve on the
current scope.

`RemoveMissingOriginReferencesAsync` runs the same scan and **removes** what it verifies: a reference
hosted as an array item is pulled out of its array, any other one is set to null — reading as a null
reference from then on — and unverifiable paths stay untouched. Every update matches the missing
origin id itself, so a reference concurrently rewritten to another document is left alone. This is a
raw bulk repair: it writes server side without loading models, deletes no document, and doesn't touch
the tracked models of any scope.

```csharp
var removal = await Cats.RemoveMissingOriginReferencesAsync();
foreach (var pathRemoval in removal.PathRemovals)
    Console.WriteLine(
        $"{pathRemoval.ElementPath}: removed the references to " +
        $"{pathRemoval.MissingOriginIdsCount} missing origin documents");
```

The find works on [read-only](Read-only-access) repositories and db contexts — scanning is a read —
while the removal throws `UnauthorizedAccessException` there, like every write.

> **Warning.** The scan reads every referenced id of the collection — one aggregation per reference
> path, plus chunked existence reads on the origin collections — so its cost grows with the collection
> and its references. Size the collection with `EstimatedDocumentCountAsync` before scanning a large
> one. The [[Admin dashboard]] exposes both find and removal, one collection per request.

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
