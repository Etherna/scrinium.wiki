Scrinium needs a bit of **ambient per-flow state** during serialization and lazy loading — for example
to know the current [db context](DbContext-and-engine) when a [
summary reference](References-and-denormalization) lazy-loads its full document. That state is the **execution context**. It's wired
automatically for web requests and Hangfire jobs; you only open one yourself for the few operations
that require an ambient one (below).

## What it is

```csharp
public interface IExecutionContext
{
    IDictionary<object, object?>? Items { get; }
}
```

A per-flow key/value bag. Scrinium stores per-operation handlers in it: the current db context, the
resolved source repository, active [serializer modifiers](Querying), the ambient
[transaction](Transactions) session, the [exclusive-access](Exclusive-access) allowance, the
[dry run](Migrations) marker, and the [resource lock](Resource-locks) leases of the flow. Enabling a
[serializer modifier](Querying) or entering an [exclusive-access](Exclusive-access) flow throws
`ExecutionContextNotFoundException` when `Items` is `null` (no ambient context) — when you must open
one yourself is below.

> **One context, one flow.** An execution context carries the ambient state of a single flow, of
> two kinds. The **db operation state** — the current db context, the source repository of the
> models being materialized, the ambient [transaction](Transactions) session — is local to the
> async flow: a scope opened by a flow applies to the flow itself and to the tasks it starts inside
> the scope, never to a sibling task, and lasts until its disposal, at the latest until the async
> method that opened it returns. Parallel reads inside one web request each resolve their own
> repository. The **other state** — [serializer modifiers](Querying), the
> [exclusive-access](Exclusive-access) allowance, the [dry run](Migrations) marker,
> [resource lock](Resource-locks) leases — is shared by every task of the flow owning the context:
> inside a web request `HttpContext.Items` backs it on every branch, so open those scopes only
> around **sequential** work there. On an async-local-backed flow (a background thread, a Hangfire
> job) give each parallel branch its own context with `InitAsyncLocalContext()` (below).

## It's wired for you

`AddScrinium` registers an `IExecutionContext` that **selects** the right backing store: the current
`HttpContext.Items` for web requests, and an **async-local** context otherwise. Hangfire jobs get their
own async-local context from the filter `AddScriniumWithHangfire` installs. So inside a request or a
Hangfire job, everything just works.

## When you must open one yourself

Ordinary operations — CRUD, queries, lazy loads — never require a pre-opened context: each one
self-creates an isolated context when none is ambient. You open one yourself only for the operations
that must **share** the ambient context across calls:

- enabling a [serializer modifier](Querying) (no-cache, reference `readOnlyId`), whose `using` scope
  must span the reads it modifies;
- [exclusive-access](Exclusive-access) flows — `RunWithExclusiveAccessAsync`, and so
  [seeding](Database-seeding) or [migrations](Migrations) driven by your own code
  (`SeedDbContexts()` opens one per context for you);
- keeping one ambient context across a whole unit of work instead of one per operation.

On a **background thread with no ambient context** — a hosted `BackgroundService` loop, a startup
task — open an isolated one for the duration of the work:

```csharp
using Etherna.Scrinium.Core.ExecContext.AsyncLocal;

using (AsyncLocalContext.Instance.InitAsyncLocalContext())
using (db.Engine.SerializerModifierAccessor.EnableCacheSerializerModifier(noCache: true))
{
    // the modifier requires the ambient execution context opened above
    var cats = await db.Cats.QueryElementsAsync(q => q.ToListAsync());
}
```

`InitAsyncLocalContext()` creates a **new isolated** context (even if one is inherited from an ancestor
flow) and returns a handler; disposing it restores the previous context.

> **Pair it with a scope.** A background service opens a DI scope per work cycle (for a fresh
> [DbContext](DbContext-and-engine)); add `InitAsyncLocalContext()` around the cycle when the work
> uses a serializer modifier or exclusive access — see [[Best practices and pitfalls]].

---

Next: [[Best practices and pitfalls]] for the background-service pattern, or [[Querying]] for the
no-cache modifier that relies on this context.
