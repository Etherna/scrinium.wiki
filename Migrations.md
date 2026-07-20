A **document migration** rewrites the documents of a collection — typically to bring every document
onto the active [[Versioned schemas|schema]]. It's the *eager* counterpart to secondary schemas: use
secondary schemas so old documents keep working, and a migration when you need them all physically on
the new shape (for a new index or query).

## Defining a migration

A migration is a `DocumentMigration<TModel, TKey>`. The simplest form rewrites every document of a
repository in place, upgrading each to the active schema (it replaces the document, and a replace
serializes with the active schema):

```csharp
new DocumentMigration<VideoManifest, string>(videoManifestsRepository)
```

Other constructors give you more control:

| Constructor | Does |
|---|---|
| `(repository)` | Replace every document in place, migrating it to the active schema. |
| `(sourceRepository, Func<TModel, Task> processAsync)` | Run your own async processor per document. |
| `(sourceRepository, destinationRepository, Func<TModel, object> convert)` | Convert and insert each document into another collection. |
| `(sourceRepository, Func<TModel, IRepository?> destinationSelector, convert)` | Per-document destination; return `null` to skip a document. |

## Registering migrations

Override `DocumentMigrationList` on your [[DbContext and engine|context]]:

```csharp
public override IEnumerable<DocumentMigration> DocumentMigrationList =>
[
    new DocumentMigration<VideoManifest, string>(VideoManifests)
];
```

Etherna Index registers a `DocumentMigration<VideoManifest, string>` this way; Etherna Gateway does the
same for `SwarmResource`, alongside its secondary schemas.

## What a migration run does

Running a db-context migration, under [[Exclusive access|exclusive access]], performs three steps:

1. delete old indexes,
2. migrate the documents (each registered `DocumentMigration`),
3. build the new [[Indexes|indexes]].

Because it holds exclusive access, other contexts can't read or write the affected collections while it
runs (anything that must keep working — like the dashboard's status reads — takes its own exclusive-
access allowance).

## Running a migration

- **From the [[Admin dashboard]].** Start a migration for a context from the dashboard UI.
- **Programmatically.** Queue one and let the [[Background tasks|task runner]] execute it:

  ```csharp
  var op = await db.TryStartMigrationAsync();   // null if one is already queued or running
  ```

  Inspect progress with `IsMigrationRunningAsync()`, `GetMigrationAsync(id)` and
  `GetLastMigrationsAsync(page, take)`. `ExecuteMigrationAsync(opId, taskId?, throwOnErrors?)` runs one
  directly when you already hold exclusive access.

Each `DocumentMigration.MigrateAsync` returns a `MigrationResult` (`Succeded`, `MigratedDocuments`,
`Exception`) and accepts a progress callback (`callbackEveryTotDocuments`, `callbackAsync`).

## The operation log

Migrations are logged as `DbMigrationOperation` documents in the `_db_ops` collection and driven by the
`DbMigrationManager`. **Any** failure — unhandled exceptions included — marks the operation *failed*
and logs at error level; it's never left on *running*, which would block every future migration. An
exception is thrown only when the caller asked for errors (`throwOnErrors: true`).

---

Next: [[Versioned schemas]] for lazy, on-read evolution, [[Database seeding]] for one-time
initialization, or [[Admin dashboard]] to run migrations from a UI.
