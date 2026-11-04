This page covers how to register Scrinium in an ASP.NET Core app and every option you can set;
[[First steps]] walks the same ground as a guided example.

## Two ways to register

Scrinium plugs into ASP.NET Core's dependency injection. You pick an entry point depending on how much
of the stack you want wired for you:

| Entry point | Package | What it does |
|---|---|---|
| `AddScriniumWithHangfire(...)` | `Etherna.Scrinium` (meta) | Registers Scrinium **and** configures Hangfire as the task runner and its MongoDB storage. The simple path. |
| `AddScrinium<TTaskRunner>(...)` | `Etherna.Scrinium.AspNetCore` | Registers Scrinium with a task runner **you** choose; you configure the runner yourself. |

Both return an `IScriniumConfiguration` on which you register your database contexts with
`AddDbContext`.

### With Hangfire (recommended)

```csharp
using Etherna.Scrinium.Extensions;
using Hangfire;

builder.Services.AddHangfireServer();

builder.Services.AddScriniumWithHangfire()
    .AddDbContext<ISampleDbContext, SampleDbContext>();
```

`AddScriniumWithHangfire` takes two optional configuration callbacks — one for Hangfire, one for
Scrinium's global options:

```csharp
builder.Services.AddScriniumWithHangfire(
    configureHangfireOptions: hangfire =>
    {
        hangfire.ConnectionString = "mongodb://localhost/myapp-hangfire";
    },
    configureScriniumOptions: scrinium =>
    {
        scrinium.DbMaintenanceQueueName = "maintenance";
    })
    .AddDbContext<ISampleDbContext, SampleDbContext>();
```

### Compose it yourself (another task runner)

Use `Etherna.Scrinium.AspNetCore` directly when you want a different [task runner](Background-tasks), or to
configure Hangfire by hand. `AddScrinium<TTaskRunner>` takes any `TTaskRunner` implementing both
`ITaskRunner` and `ITaskRunnerBuilder`; Scrinium's Hangfire runner is `HangfireTaskRunner` (namespace
`Etherna.Scrinium.HF.Tasks`, from `Etherna.Scrinium.Hangfire`):

```csharp
using Etherna.Scrinium.AspNetCore.Extensions;
using Etherna.Scrinium.HF.Tasks;
using Hangfire;
using Hangfire.Mongo;
using Hangfire.Mongo.Migration.Strategies;
using Hangfire.Mongo.Migration.Strategies.Backup;

builder.Services.AddScrinium<HangfireTaskRunner>()
    .AddDbContext<ISampleDbContext, SampleDbContext>();

// You now own the Hangfire configuration:
builder.Services.AddHangfire(config =>
{
    config.UseScrinium();
    config.UseMongoStorage("mongodb://localhost/myapp-hangfire", new MongoStorageOptions
    {
        MigrationOptions = new MongoMigrationOptions
        {
            MigrationStrategy = new MigrateMongoMigrationStrategy(),
            BackupStrategy = new CollectionMongoBackupStrategy()
        }
    });
});
builder.Services.AddHangfireServer();
```

`config.UseScrinium()` registers the filter that opens a Scrinium execution context for each
performance of a Hangfire job and disposes it when that performance ends; a second performance of
the same job, in the same process or in another, gets a context of its own. See [[Background tasks]]
to implement a custom `ITaskRunner`.

## Registering database contexts

`AddDbContext` adds one [database context](DbContext-and-engine). The common form registers an
interface and its implementation (best for DI and testing):

```csharp
.AddDbContext<ISampleDbContext, SampleDbContext>(options =>
{
    options.ConnectionString = "mongodb://localhost/myapp";
})
```

Overloads let you register without an interface, or build the context from the service provider:

```csharp
.AddDbContext<SampleDbContext>()                                   // no interface
.AddDbContext<ISampleDbContext, SampleDbContext>(sp => new SampleDbContext(/* ... */)) // factory
```

The implementation type must derive from `DbContext`; the parameterless overloads require it to have a
public parameterless constructor (`new()`), which is the default for a context that only declares
repositories. Every overload takes the same optional `Action<DbContextOptions>` to configure that
context.

You can register **more than one** database context — call `AddDbContext` once per context.

> **Warning — DI lifetimes.** A `DbContext` is registered **scoped**. **Never inject a `DbContext`
> into a singleton service** — that captures the scoped context (and its identity map) for the whole
> process; keep every consumer scoped or transient. See [[Best practices and pitfalls]].

## Seeding on startup

Call `SeedDbContexts()` on the built app to run each context's one-time seed logic (see
[[Database seeding]]):

```csharp
var app = builder.Build();
// ... middleware ...
app.SeedDbContexts();
app.Run();
```

It seeds every registered context not already seeded, each one on its own scope and after its child
contexts. Seeding is serialized across application instances by the
[db context lock](Db-context-lock), so a context is seeded once however many instances start
together; the `SeedDbContexts(lockWaitTimeout, lockLeaseDuration)` parameters are documented in
[[Database seeding]].

## Options reference

### ScriniumOptions — global

Configured via the `configureScriniumOptions` callback of `AddScriniumWithHangfire`, or the
`configureOptions` argument of `AddScrinium`.

| Property | Default | Meaning |
|---|---|---|
| `DbMaintenanceQueueName` | `"default"` | Name of the task-runner queue used for database maintenance tasks (e.g. dependency updates, migrations). |

### DbContextOptions — per context

Configured via the `Action<DbContextOptions>` passed to `AddDbContext`.

| Property | Default | Meaning |
|---|---|---|
| `ConnectionString` | `"mongodb://localhost/localDb"` | MongoDB connection string; its path segment names the database used, and one without it is rejected when the context first initializes (at startup, when `SeedDbContexts` runs). |
| `DbLockCollectionName` | `"_db_lock"` | Collection holding the [db context lock](Db-context-lock) lease that serializes seeding and migrations across application instances, and the application's [resource locks](Resource-locks). Instances that must exclude each other need the same name. |
| `DbName` | *(derived)* | Read-only: the database name the driver parses out of `ConnectionString`. A connection string declaring none fails fast with a detailed `InvalidOperationException` that never quotes the connection string (its user-info section can carry credentials); the parsed name is what reaches log lines, as a structured field. |
| `DbOperationsCollectionName` | `"_db_ops"` | Collection where Scrinium logs its own operations (seeding, migrations). |
| `EnableTransactionsWithReplicaSet` | `true` | When the deployment supports transactions (replica set, sharded cluster or load-balanced topology, detected at runtime), `SaveChangesAsync` flushes its changes inside an implicit transaction. Set `false` to opt out. Standalone servers always use plain saves. See [[Transactions]]. |
| `ExclusiveAccessDrainTimeout` | 5 minutes | How long an [exclusive access](Exclusive-access) window (seeding, migrations) waits for the operations admitted before it opened to complete, before starting its action. Past it the window is denied with a `TimeoutException`: the action never runs beside an operation still in flight. |
| `Identifier` | `null` | Identifies this context in its logged operations and as the [db context lock](Db-context-lock) key; when `null`, the context's type name is used. |
| `ImplicitLazyLoad` | `Warn` | How the context reacts when a member of a [summary reference](References-and-denormalization) is read without being loaded: `Warn` loads logging a warning (once per member, per scope), `Silent` loads quietly, `Throw` denies the load with a `ScriniumLazyLoadingException`. The modes govern the reads: a load completing a summary that a [reference write](References-and-denormalization) is serializing always runs, reported by a warning of its own. Prefer explicit preloads with `LoadValuesAsync` on performance-sensitive paths. |
| `IsReadOnly` | `false` | Denies any write on the database from this context — document writes, index management, seeding and migrations; reads keep working. See [[Read-only access]]. |
| `MigrationCallbackEveryTotDocuments` | `500` | Documents a [migration](Migrations) scan processes between two progress reports on its operation log. Reporting more often costs a write of the operation document each time. |
| `MigrationEvictEveryTotDocuments` | `100` | Documents a [migration](Migrations) scan processes between two evictions of what it loaded and tracked. It bounds the scan memory to the documents of an interval, with their referenced summaries; a longer interval evicts less often and lets those documents share what they load. |
| `NotPropagatedReferences` | `Warn` | How the engine build reacts to reference paths the [dependency updates](References-and-denormalization) can't address — an unknown document key in the path, from a dictionary serialized in document representation, whose summaries go stale when their origin changes: `Warn` logs a warning per element path, `Silent` tolerates, `Throw` denies the build with a `ScriniumNotPropagatedReferenceException`. |
| `TransactionRetryTimeout` | 2 minutes | How long a [transaction](Transactions) keeps retrying after its transient failures (a write conflict with a concurrent transaction, a primary election), measured from its first start; the implicit transactions of `SaveChangesAsync` and of the creates retry under the same budget. Past it the failure throws to the caller. Zero disables the retries. |

`DbContextOptions` also exposes `ParentFor<TChildDbContext>()` to declare a **child context**
relationship: it cascades this context's `SaveChangesAsync` to the child, [seeds](Database-seeding)
the child before this context, and makes the child's repositories available as sources for
[cross-context references](References-and-denormalization) — see [[DbContext and engine]].

### HangfireOptions

Configured via the `configureHangfireOptions` callback of `AddScriniumWithHangfire`. It wraps the
[Hangfire.Mongo](https://github.com/sergeyzwezdin/Hangfire.Mongo) storage configuration.

| Property | Default | Meaning |
|---|---|---|
| `ConnectionString` | `"mongodb://localhost/hangfire"` | MongoDB connection string for Hangfire's own storage. |
| `StorageOptions` | *(migrate + backup strategy)* | `MongoStorageOptions` for Hangfire.Mongo. |

## Execution context

`AddScrinium` also wires an ambient **execution context** (`AddExecutionContext`), which associates
each database operation with its request or background flow. It combines an HTTP-request context and
an async-local context automatically — you rarely touch it directly. See [[Execution contexts]].

---

Next: [[Architecture overview]] for how these pieces fit together, or [[DbContext and engine]] for the
context lifecycle and identity map.
