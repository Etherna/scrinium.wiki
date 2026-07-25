MongODM offloads two kinds of maintenance work to a **task runner** so it runs off the request path:
propagating denormalized [reference](References-and-denormalization) updates, and running
[migrations](Migrations). By default that runner is [Hangfire](https://www.hangfire.io/); you can plug
in your own.

## The two tasks

A task runner implements `ITaskRunner`, which schedules exactly two jobs:

```csharp
public interface ITaskRunner
{
    void RunMigrateDbTask(Type dbContextType, string dbMigrationOpId);
    void RunUpdateDocDependenciesTask(
        Type dbContextType,
        string referenceRepositoryName,
        object modelId,
        IEnumerable<string> idMemberMapIdentifiers);
}
```

- **`UpdateDocDependenciesTask`** — enqueued by `SaveChangesAsync` when you change a member that other
  documents denormalized; it propagates the new summary to every referencing document. This is what
  keeps denormalized copies in sync (see [[References and denormalization]]).
- **`MigrateDbContextTask`** — runs a db-context [migration](Migrations) under
  [exclusive access](Exclusive-access).

## With Hangfire (default)

`AddMongODMWithHangfire` registers `HangfireTaskRunner` and wires Hangfire's MongoDB storage. You only
need a running Hangfire server to process the jobs:

```csharp
builder.Services.AddHangfireServer();
builder.Services.AddMongODMWithHangfire()
    .AddDbContext<ISampleDbContext, SampleDbContext>();
```

Maintenance jobs are enqueued on the queue named by `MongODMOptions.DbMaintenanceQueueName`
(default `"default"`). Point it at a dedicated queue to isolate maintenance load:

```csharp
builder.Services.AddMongODMWithHangfire(
    configureMongODMOptions: o => o.DbMaintenanceQueueName = "mongodm-maintenance");
```

Each Hangfire job runs in its own DI scope (a fresh [DbContext](DbContext-and-engine)) with its own
async-local [execution context](Execution-contexts), set up by the filter `AddMongODMWithHangfire`
registers — nothing to wire yourself.

## A custom task runner

To use another scheduler, implement `ITaskRunner` **and** `ITaskRunnerBuilder`, then register MongODM
with `AddMongODM<TTaskRunner>` (from `MongODM.AspNetCore`) instead of the Hangfire helper:

```csharp
public sealed class MyTaskRunner : ITaskRunner, ITaskRunnerBuilder
{
    public void SetMongODMOptions(MongODMOptions options) { /* receive options at build */ }

    public void RunMigrateDbTask(Type dbContextType, string dbMigrationOpId) { /* schedule it */ }

    public void RunUpdateDocDependenciesTask(
        Type dbContextType, string referenceRepositoryName, object modelId,
        IEnumerable<string> idMemberMapIdentifiers) { /* schedule it */ }
}
```

```csharp
builder.Services.AddMongODM<MyTaskRunner>()
    .AddDbContext<ISampleDbContext, SampleDbContext>();
```

Your runner is responsible for **scheduling** each call onto its own worker; the actual task bodies
(`IUpdateDocDependenciesTask`, `IMigrateDbContextTask`) are provided by MongODM and resolved per job.
Give each job a fresh DI scope and an [execution context](Execution-contexts), as the Hangfire runner
does — and **retry failed jobs**, as Hangfire does automatically: a dependency update executed while a
flow holds [exclusive access](Exclusive-access) fails by design, and converges through the retry.

---

Next: [[References and denormalization]] for what the dependency-update task keeps in sync,
[[Migrations]] for the migration task, or [[Startup and configuration]] for registration.
