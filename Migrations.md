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

A migration scans every document of its source repository, unless `DocumentsFilter` restricts it to
the ones to rewrite. The filter matches the documents as **stored**, since a migration also addresses
documents the current maps don't shape anymore:

```csharp
new DocumentMigration<Cat, string>(Cats)
{
    DocumentsFilter = new BsonDocument(
        ModelMapSchema.DeprecatedIdElementName,
        new BsonDocument("$exists", true))
}
```

## Registering migrations

Override `DocumentMigrationList` on your [context](DbContext-and-engine):

```csharp
public override IEnumerable<DocumentMigration> DocumentMigrationList =>
[
    new DocumentMigration<Cat, string>(Cats)
];
```

## What a migration run does

Running a db-context migration, under [exclusive access](Exclusive-access), performs three steps:

1. delete old indexes,
2. migrate the documents (each registered `DocumentMigration`),
3. build the new [indexes](Indexes).

A start can add one more kind of document migration to step 2 — the rewrite of the documents left on
a deprecated schema, described below — which runs after the registered ones, inside the same
operation.

The index steps skip the context's [read-only](Read-only-access) repositories, whose indexes belong
to the collection owner. A dry run — described below — skips both index steps entirely and takes no
exclusive access.

Two different locks apply while it runs:

- **[Exclusive access](Exclusive-access)** locks every other flow of this context **in this process**
  out of its collections. Other db contexts are not affected, and neither is the regular collection
  traffic of the other application instances.
- The **[db context lock](Db-context-lock)** is claimed with the operation and kept leased for the
  whole run, so **no other instance** can start a migration or a seeding of the same context
  meanwhile. If that lease is lost, the running steps are cancelled and the operation closes
  *failed*, naming the lost lease as its reason, rather than writing outside its window.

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

## Rewriting the documents left on a deprecated schema

A registered `DocumentMigration` migrates the documents you point it at. The documents whose stored
schema id isn't the active one of their concrete type — written by a previous version of your
application, and readable through a [secondary schema](Versioned-schemas) — are migrated only if one
of your migrations selects them.

`rewriteDeprecatedSchemas` asks the operation to rewrite them all, on every writable repository of
the context — Scrinium's own `_db_ops` collection included: the operations left on a secondary schema
of the library's own operation maps are rewritten like any other document.

```csharp
var op = await db.TryStartMigrationAsync(rewriteDeprecatedSchemas: true);
```

Each selected document is deserialized and written back whole with its current active schema. The
documents carrying their schema id under the deprecated `_m` element are selected too, and the
rewrite stamps `_s` at every level of them — a document nests a schema id as deep as its
sub-documents and its [summaries](References-and-denormalization) go, so renaming the root element
wouldn't be enough.

The rewrite runs inside the same operation as your registered migrations, after them, so one
[exclusive access](Exclusive-access) and one pair of index steps cover both, and the dry run, the
failing-document handling and the operation log work on it exactly as they do on yours.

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
- **Holds the [db context lock](Db-context-lock)** like a real migration, for the whole scan: while
  it runs, no instance can start another migration or a seeding of the same context. Give a long dry
  run a lease duration to match — see below.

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
  [exclusive access](Exclusive-access) is running in this process, or when another owner holds the
  [db context lock](Db-context-lock): a queued or running migration, a dry run, or a seeding, on this
  instance or on any other. Inspect progress with `IsMigrationRunningAsync()`,
  `GetMigrationAsync(id)` and `GetLastMigrationsAsync(page, take)`.
  `ExecuteMigrationAsync(opId, taskId?, throwOnErrors?)` runs one directly when you already hold
  exclusive access (a dry run operation needs none): it resumes the lock claim the start made, and
  closes the operation *cancelled* without migrating when that claim was released or taken over.

Each start claims the db context lock for a `lockLeaseDuration`, defaulted to
`ResourceLock.DefaultLeaseDuration` (10 minutes); choosing it is covered on [[Db context lock]].

### Aborting a migration

An open migration can be aborted, from the dashboard or programmatically:

```csharp
var requested = await db.TryAbortMigrationAsync(op.Id);   // false when not open, or already asked
```

The request is stored on the operation (`AbortRequestedDateTime`), so it reaches the execution
whatever instance runs it: the execution re-reads it every few seconds and stops at its next safe
point — between one document and the next of a scan, between one repository and the next of an index
step. The operation then closes *cancelled*, with the logs of what it did until the stop, and the
[db context lock](Db-context-lock) releases only when the steps have actually stopped. A request on an
operation still queued closes it without running anything. Nothing is rolled back: the documents
already rewritten stay rewritten, and an index build already sent to the server completes there.
`TryAbortReferencesRepairAsync` does the same for a [references repair](Admin-dashboard). A migration
run by a seeding belongs to it, and doesn't observe the request.

Each `DocumentMigration.MigrateAsync` accepts a progress callback (`callbackEveryTotDocuments`,
`callbackAsync`), a `dryRun` and a `stopAtFirstError` flag, an `evictEveryTotDocuments` interval, and
returns a `MigrationResult`: `IsSucceeded`, `MigratedDocuments` (the documents processed without errors),
`ProcessedDocuments` (the whole scan), `DocumentErrors` and `TotDocumentErrors`, plus the `Exception`
that aborted the scan.

### The scan memory

The documents a scan processes between two evictions run inside one **transient models scope**: at its
end everything their flows loaded or tracked leaves the context — the migrated models and the
summaries they referenced — so the scan holds an interval at a time, whatever the size of the
collection. What the context held before the scan stays, which is how the operation keeps logging its
own progress while the scanned models come and go.

The interval is the `MigrationEvictEveryTotDocuments` db context option (100 documents by default,
see [[Startup and configuration]]) and it is independent from `MigrationCallbackEveryTotDocuments`
(500), the progress report interval: one tunes the memory
the scan retains, the other how often it writes the operation document. Raising the eviction interval
holds more memory and lets the documents of an interval share what they load; lowering it does the
opposite. The same bounding is available to your own scans through
`IDbContext.StartTransientModelsScope()` — see [[Best practices and pitfalls]].

## The operation log

Migrations are logged as `DbMigrationOperation` documents in the `_db_ops` collection and driven by the
`DbMigrationManager`. **Any** failure — unhandled exceptions included — marks the operation *failed*
and logs at error level; it's never left on *running*, which would misreport a migration in progress.
An exception is thrown only when the caller asked for errors (`throwOnErrors: true`).

A failed operation records why on `FailureReason`, one line per failed step: the step and its
repository, then the type and message of the exception that failed it — for a documents migration,
the exception aborting the scan, or the count of its failing documents when the scan completed. The
steps are independent: a failed one reports, and the following ones run. A cancellation stops them
instead — an abort, or a lost lease: the step it reaches closes *Interrupted*, and the following ones
never start.

An operation keeps **one document migration log per collection**: the periodic progress replaces it,
carrying the running count of migrated documents, and the ended log replaces it in turn with the
outcome and the failing documents. Each index step keeps one entry per repository, closed with the
step outcome. So the
operation document stays bounded whatever the size of the collections it migrates, and its final
status write always fits the document size limit MongoDB imposes.

An operation closing while a step executes — failed, cancelled, or swept as orphaned — closes the
logs still *Executing* as *Interrupted*, keeping their collection and counters: the history says
which step was running and how far it got. A references repair does the same with its executing
path states, its pending ones staying pending. An execution finding its operation already *Running*
is the job of a worker that died with it in progress, re-executed by the task runner: the
operation closes *failed* naming the re-execution as reason, nothing of that run resumes, and the
job completes instead of failing on the denied start.

`DbMigrationOperation.CurrentStatus` carries one of five values:

| Status | Means |
|---|---|
| *New* | Created by the start, waiting for the [task runner](Background-tasks) to execute it. |
| *Running* | Executing. |
| *Completed* | Every step succeeded. |
| *Failed* | A step failed — a failing document included — the lock lease was lost, the job was re-executed after the worker running it died, or the operation was still *running* when a later start closed it as orphaned by a dead instance. `FailureReason` says which; the orphan sweep names the start that ran it. |
| *Cancelled* | Aborted on request (`AbortRequestedDateTime` says when it was asked), or never executed: its task couldn't resume the [db context lock](Db-context-lock) claim of the start — released, or taken over by another owner — or it was still *new* when a later start closed it as orphaned. |

`CompletedDateTime` is the closing instant of every terminal status. A *cancelled* operation records
no reason.

---

Next: [[Versioned schemas]] for lazy, on-read evolution, [[Database seeding]] for one-time
initialization, or [[Admin dashboard]] to run migrations from a UI.
