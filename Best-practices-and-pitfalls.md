The rules that keep a Scrinium app correct and fast, each drawn from real-world production use — the good
patterns to copy and the traps to avoid. Most bugs in practice trace back to the **scope model** and
the **identity map**, so start there.

## Scopes and lifetimes

### Never inject a `DbContext` into a singleton
A [`DbContext`](DbContext-and-engine) is **scoped**. A singleton lives for the whole process, so
injecting a context into one pins that scoped instance — and its identity map — forever (a *captive
dependency*): growing memory, stale reads, and changes saved through the wrong context.

> **Real trap.** A singleton that takes a db context in its constructor — say a background monitor
> resolved from the root provider at startup and re-queried by a timer — won't even start under scope
> validation. Several such singletons capturing contexts is the same bug at scale.

**Do** keep every consumer scoped or transient. For a hosted singleton, inject `IServiceScopeFactory`
and open a scope per work cycle — the pattern is on [[DbContext and engine]].

### Don't resolve context-backed services from the root provider
Resolving a service that (transitively) needs a context from `app.ApplicationServices` at startup
captures a context too. Use `app.Services.CreateScope()` for startup work that touches a context
(initializing indexes, warming caches, and the like).

### Fresh data means a new scope
The identity map deduplicates reads **within** a scope, so a second read returns the already-loaded
instance, blind to other scopes' concurrent changes. A [save](Change-tracking-and-saving) refreshes
**just the models it saves** with the returned document state; for everything else, fresh data
requires a new scope. Long-lived loops must open a new scope per iteration.

### Enable scope validation during development
Turn on `ValidateScopes` (and consider it outside Development too, temporarily) to surface captive
dependencies immediately instead of as slow leaks.

## Reads at scale

### Wrap large scans in the no-cache modifier
Every entity a query materializes normally enters the identity map. Over a full-collection scan that's
unbounded growth: read under [no-cache](Querying), which carries the snippet.

> **Real trap.** A reindex job, a garbage collector or a bulk export that forgets the modifier grows
> the identity map one entry per document.

### Scan with transient models scopes when the models must stay tracked
No-cache is for scans that only **read**: under it a model carries no db context, so it can't be
saved. A scan that mutates what it reads needs its models tracked, and bounds its memory with a
**transient models scope** instead:

```csharp
await db.Cats.QueryElementsAsync(async q =>
{
    var processed = 0;
    await foreach (var cat in q.ToAsyncEnumerable())
    {
        using (db.StartTransientModelsScope())
        {
            cat.Rename("renamed");
            await db.SaveChangesAsync();
        }
        processed++;
    }
    return processed;
});
```

`StartTransientModelsScope()` evicts, at its dispose, every model that entered the identity map or
the change tracking while it was open — the scanned model and the summaries it referenced — and keeps
everything that entered before, with the updates it received inside. Close it every document, or every
few documents to let them share what they load. This is what a [migration](Migrations) scan does with
its own configurable interval.

## Writes

### Keep exposed state read-only
**Reading** a member that hands out mutable state flags the model for a save-time diff, like a set
does ([[Change tracking and saving]]). Expose collections as read-only interfaces and keep value
objects immutable, and reads stay free — the exposure rules are on [[Domain models]].

### Preload summary members on performance-sensitive paths
An implicit lazy load is synchronous over the database call: correct, but it degrades the reading
path, and a loop over summaries can silently issue one query per element. Preload explicitly with
`LoadValuesAsync`, and inspect with `IsMemberLoaded` — the batching is on
[[References and denormalization]].

Preload a **page** of summaries, not an unbounded set. A reference array that grows with the data is
the modelling mistake behind those batches — keep the id on the other side and query it paged.

The `ImplicitLazyLoad` [option](Startup-and-configuration) makes the implicit loads observable:
`Warn` (the default) logs each first occurrence per member per scope — your map of the spots worth
preloading — and `Throw` denies them, for code that must never lazy load implicitly. The denial
covers the reads: a write completing a summary it has to persist always loads.

### Save once per unit of work
`SaveChangesAsync` is the synchronization point. Do your mutations, then save once — not after every
change.

### Prefer atomic operations for hot fields
Concurrent changes to the **same** member are last-writer-wins ([[Change tracking and saving]]). For
counters, balances and sets, use an [atomic server-side update](CRUD-operations) and encode the
invariant in the filter — the balance-debit example is on that page.

### Mutating after `CreateAsync` needs no re-read
A just-created instance isn't a proxy, but `CreateAsync` captures its model document, so later
mutations are diffed and saved by the next `SaveChangesAsync` ([[Change tracking and saving]]), and
registers it on the [identity map](DbContext-and-engine), so a re-read in the same scope returns the
created instance itself. The plain instance can't flag its own mutations: every save of the scope
diffs it, and `ChangedModelsList` doesn't list it.

### Deletes that don't propagate leave references dangling
A domain delete repairs its own references in background: each
[reference](References-and-denormalization) declares an **origin delete policy**, applied when the
referred model is deleted through its repository — by default the reference is removed. What dangles
comes from the deletes that don't propagate: raw bulk deletes (`DeleteManyAsync`), deletes by other
applications, and `KeepReference` references. Those summaries react per the reference's
`MissingOriginDocument` mode — the default `Warn` logs and degrades the summary on a read, `Throw`
denies that read, and a save that denormalizes one of those members fails whatever the mode declares.
Find and repair what dangles with the missing origin references scan ([[Repositories]]).

## Comparing entities

### Compare by `Id`, not by reference
`EntityModelBase<TKey>` overrides `Equals` with id-based equality — same concrete runtime type and a
non-default id — but not `==`: `a == b` is reference equality, which only holds for two instances
from the **same** identity map. Across scopes or contexts it wrongly reports "different", and the
runtime-type condition makes even `Equals` reject a proxy against a non-proxy of the same model.

> **Real trap.** Comparing `entity.Owner != user` where `Owner` and `user` came from different
> contexts rejected the real owner — reference equality holds only within one identity map. Compare
> `a.Id == b.Id`.

## References across contexts

### Declare a cross-context reference, don't hand-roll the id
A [reference](References-and-denormalization) to an entity owned by **another** db context resolves
once you name that context in the typed factory and declare it a [child](DbContext-and-engine) with
`ParentFor<TChild>()`. Storing a bare id string and resolving it by hand against the other context
costs you binding, lazy loading and the identity map, and spreads manual lookups across the codebase.

> **Denormalize across contexts only where every writer runs the propagation.**
> [Dependency updates](Background-tasks) cross the parent–child boundary within one application, but
> never cross applications: a process that doesn't host the referencing context leaves its summaries
> stale. Denormalize members from a child context only when every application writing the child's
> collections also hosts the referencing context; keep the summary id-only otherwise, unless a stale
> copy is acceptable.

## Background threads

### Only modifiers and exclusive access need an execution context opened
Off the request/job thread there's no ambient [execution context](Execution-contexts), but ordinary
operations — CRUD, queries, lazy loads — self-create one per call. Open one explicitly with
`AsyncLocalContext.Instance.InitAsyncLocalContext()` only around work that shares ambient state
across calls: a [serializer modifier](Querying) scope, or [exclusive access](Exclusive-access)
(seeding, migrations).

## Operations

### Size the lock lease for your deployment, not for the work
Seeding and migrations claim the [db context lock](Db-context-lock) for a lease duration that keeps
being renewed while they run — so it never has to cover the work itself. What it does decide is how
long the context stays locked **to every instance** when the one working dies, and how long a queued
migration survives before its worker picks it up. Raise `TryStartMigrationAsync(lockLeaseDuration)`
when your [task runner](Background-tasks) is slow to pick jobs up; raise
`SeedIfNeededAsync(lockWaitTimeout)` — or the same argument on `SeedDbContexts` — when a rolling
deploy can start an instance while a long migration or dry run is running elsewhere, since a starting
instance waits for it and fails when the wait elapses.

> **Real trap.** A migration whose lease is shorter than the queue's pickup delay sits in the queue
> with an expired claim: any other start then takes the lock, and the job closes its operation
> *cancelled* without migrating a document.

### Dispose a lock lease you hold yourself
If you claim the [db context lock](Db-context-lock) directly, or acquire a
[resource lock](Resource-locks), put the lease in an `await using`. Its background renewals keep it
alive for as long as the object lives, so a leaked lease holds its lock against every instance —
denying every seeding and migration of the context, or every acquirer of the resource — until this
process exits.

### Sharing the driver with another consumer, in the same process
The MongoDB driver resolves discriminators and serializers through **process wide** static entry
points, so `AddScrinium` configures them: Scrinium has no other way to be found by the driver internals.
Their effect on other code using `Etherna.MongoDB.Driver` directly in the same process is bounded —
outside a Scrinium operation types resolve with the driver's own conventions, and enums persist as
strings only in the maps of your db contexts — with one exception worth knowing.

Inside a Scrinium operation every static serializer lookup answers from the registry of the ambient db
context engine. A foreign type whose class map has its member serializers resolved *there first* keeps
them for the life of the process, because class maps are cached. If another library shares the process
with Scrinium, serialize its types once outside a db operation — at startup, for instance — so they
bind to the driver serializers.

### Don't expose the dashboard with a permit-all filter
The [[Admin dashboard]] can start migrations and remove missing origin references: if you widen its
`AuthFilters` beyond the local-only default, gate it behind real authentication — the filter model
and the reverse-proxy caveat are on its page.

### Evolve schemas lazily, migrate eagerly only when needed
Use [secondary schemas](Versioned-schemas) so old documents keep working with no upfront cost; run a
[`DocumentMigration`](Migrations) only when you need every document physically on the new shape (for a
new index or query).

---

Back to [[Home]], or dig into [[DbContext and engine]] and [[Change tracking and saving]] for the
mechanics behind these rules.
