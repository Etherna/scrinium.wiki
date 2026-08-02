A **document migration** rewrites the documents of a collection — typically to bring every document
onto the active [schema](Versioned-schemas). It's the *eager* counterpart to secondary schemas: use
secondary schemas so old documents keep working, and a migration when you need them all physically on
the new shape (for a new index or query).

## Defining a migration

A migration is a `DocumentMigration<TModel, TKey>`. The simplest form rewrites every document of a
repository in place, upgrading each to the active schema (it replaces the document, and a replace
serializes with the active schema):

```csharp
new DocumentMigration<Cat, string>(catsRepository)
```

Other constructors give you more control:

| Constructor | Does |
|---|---|
| `(repository)` | Replace every document in place, migrating it to the active schema. |
| `(sourceRepository, Func<TModel, Task> processAsync)` | Run your own async processor per document. |
| `(sourceRepository, destinationRepository, Func<TModel, object> convert)` | Convert and insert each document into another collection. |
| `(sourceRepository, Func<TModel, IRepository?> destinationSelector, convert)` | Per-document destination; return `null` to skip a document. |

## Registering migrations

Override `DocumentMigrationList` on your [context](DbContext-and-engine):

```csharp
public override IEnumerable<DocumentMigration> DocumentMigrationList =>
[
    new DocumentMigration<Cat, string>(Cats)
];
```

A migration commonly runs alongside [secondary schemas](Versioned-schemas): schemas keep old documents
readable, and the migration rewrites them when every document must be on the new shape.

## What a migration run does

Running a db-context migration, under [exclusive access](Exclusive-access), performs three steps:

1. delete old indexes,
2. migrate the documents (each registered `DocumentMigration`),
3. build the new [indexes](Indexes).

The index steps skip the context's [read-only](Read-only-access) repositories, whose indexes belong
to the collection owner. A dry run — described below — skips both index steps entirely and takes no
exclusive access.

Because it holds exclusive access, every other flow of this context — in this process — is locked out
of its collections while it runs (anything that must keep working — like the dashboard's status reads —
takes its own exclusive-access allowance). Other db contexts, and other processes, are not blocked.

## Failing documents

A migration scans its collection raw and deserializes each document apart, so a document that fails —
deserialization, your processor, or serialization — doesn't stop the run: it is skipped, keeping its
current content on disk, and recorded with its id and error, while every other document migrates. The
recorded detail is capped at `DocumentMigration.MaxTrackedDocumentErrors` (100) entries per migration;
the full count is reported beside it.

Ask for the opposite with `stopAtFirstError`: the documents migration aborts at its first failing
document, which is recorded like the others.

```csharp
var op = await db.TryStartMigrationAsync(stopAtFirstError: true);
```

The choice is per run and is carried by the operation
(`DbMigrationOperation.IsStopAtFirstErrorEnabled`); it applies to a dry run too. Aborting a documents
migration doesn't skip the rest of the operation: the remaining migrations and the index steps run,
and the operation closes *failed* — as it does whenever a document failed, with the complete report on
the document migration log (`DocumentMigrationLog.Errors` and `TotErrorDocs`), rendered by the
[[Admin dashboard]].

## Dry run

A migration can run as a **dry run**: it simulates the document migrations without persisting
anything. Use it to test a migration against real data before the real run.

```csharp
var op = await db.TryStartMigrationAsync(dryRun: true);   // null when denied, as for a real start
```

A dry run:

- **Persists nothing to the migrated collections.** Every write the migration performs — the
  built-in document replace, or any repository write of a custom processor — executes only its
  client side: filters and updates render, documents serialize, and the operation returns a
  simulated acknowledged result without reaching the server. No
  [dependency-update task](Background-tasks) is enqueued by the simulated writes.
- **Handles failing documents like a real migration**, running the same scan: a failing document is
  skipped and recorded, or aborts the migration when the run asks to stop at the first error.
- **Skips both index steps**: index management has no simulation. For the same reason, index
  management or an aggregate-to-collection performed by a custom processor throws, and the failure
  lands in the error report of the documents that reached it.
- **Takes no [exclusive access](Exclusive-access).** The context stays fully available while the dry
  run scans, so it can run on live data.

The operation and its logs persist like for a real migration, marked as dry run
(`DbMigrationOperation.IsDryRun`). A dry run that finds failing documents closes *failed*: the real
migration would fail on those documents.

## Running a migration

- **From the [[Admin dashboard]].** Start a migration — or a dry run, with or without stopping at the
  first error — for a context from the dashboard UI.
- **Programmatically.** Queue one and let the [task runner](Background-tasks) execute it:

  ```csharp
  var op = await db.TryStartMigrationAsync();   // null when denied
  ```

  A start is denied — returning `null` — on a [read-only](Read-only-access) context, while an
  [exclusive access](Exclusive-access) is locking the context, or when another migration is already
  queued or running. Inspect progress with
  `IsMigrationRunningAsync()`, `GetMigrationAsync(id)` and `GetLastMigrationsAsync(page, take)`.
  `ExecuteMigrationAsync(opId, taskId?, throwOnErrors?)` runs one directly when you already hold
  exclusive access (a dry run operation needs none).

Each `DocumentMigration.MigrateAsync` accepts a progress callback (`callbackEveryTotDocuments`,
`callbackAsync`), a `dryRun` and a `stopAtFirstError` flag, and returns a `MigrationResult`:
`Succeded`, `MigratedDocuments` (the documents processed without errors), `ProcessedDocuments` (the
whole scan), `DocumentErrors` and `TotDocumentErrors`, plus the `Exception` that aborted the scan.

## The operation log

Migrations are logged as `DbMigrationOperation` documents in the `_db_ops` collection and driven by the
`DbMigrationManager`. **Any** failure — unhandled exceptions included — marks the operation *failed*
and logs at error level; it's never left on *running*, which would block every future migration. An
exception is thrown only when the caller asked for errors (`throwOnErrors: true`).

---

Next: [[Versioned schemas]] for lazy, on-read evolution, [[Database seeding]] for one-time
initialization, or [[Admin dashboard]] to run migrations from a UI.
