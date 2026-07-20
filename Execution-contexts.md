MongODM needs a bit of **ambient per-flow state** during serialization and lazy loading — for example
to know the current [db context](DbContext-and-engine) when a [
summary reference](References-and-denormalization) lazy-loads its full document. That state is the **execution context**. It's wired
automatically for web requests and Hangfire jobs; you only touch it on threads that have neither.

## What it is

```csharp
public interface IExecutionContext
{
    IDictionary<object, object?>? Items { get; }
}
```

A per-flow key/value bag. MongODM stores per-operation handlers in it (the current db context, the
resolved source repository, active [serializer modifiers](Querying), the [
exclusive-access](Exclusive-access) allowance). Operations that need one throw `ExecutionContextNotFoundException` when
`Items` is `null` (no ambient context).

## It's wired for you

`AddMongODM` registers an `IExecutionContext` that **selects** the right backing store: the current
`HttpContext.Items` for web requests, and an **async-local** context otherwise. Hangfire jobs get their
own async-local context from the filter `AddMongODMWithHangfire` installs. So inside a request or a
Hangfire job, everything just works.

## When you must open one yourself

On a **background thread with no ambient context** — a hosted `BackgroundService` loop, a cache
callback that runs off the request thread, startup enumeration — MongODM operations (and the no-cache
modifier) have no context to attach to. Open an isolated one for the duration of the work:

```csharp
using Etherna.MongODM.Core.ExecContext.AsyncLocal;

using (AsyncLocalContext.Instance.InitAsyncLocalContext())
{
    // MongODM operations here have an ambient execution context
    var user = await db.Users.FindOneAsync(id);
    _ = user.Profile.DisplayName;   // lazy-load needs the context
}
```

`InitAsyncLocalContext()` creates a **new isolated** context (even if one is inherited from an ancestor
flow) and returns a handler; disposing it restores the previous context. Etherna SSO's `ClientAppStore`
does exactly this: it runs on non-request threads where reading a summary reference's field lazy-loads
the full user, which needs the context.

> **Pair it with a scope.** A background service should open both a DI scope (for a fresh
> [DbContext](DbContext-and-engine)) and an execution context per work cycle — see
> [[Best practices and pitfalls]].

---

Next: [[Best practices and pitfalls]] for the background-service pattern, or [[Querying]] for the
no-cache modifier that relies on this context.
