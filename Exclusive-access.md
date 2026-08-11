Some maintenance operations must run **alone** — no other flow of the application reading or writing
the same collections while they proceed. MongODM provides exclusive access for exactly this, and uses
it internally for [seeding](Database-seeding) and [migrations](Migrations). Exclusive access lives on
the engine, so it binds the flows of **this application process**; other processes on the same
database keep reading and writing normally. Excluding them is the job of the
[db context lock](Db-context-lock), which the same seeding and migrations claim alongside it.

## Running with exclusive access

`RunWithExclusiveAccessAsync` on the [engine](DbContext-and-engine) acquires exclusive access for the
duration of an action:

```csharp
await db.Engine.RunWithExclusiveAccessAsync(async () =>
{
    // this flow runs alone against the engine's collections
}, lockOnRead: true);
```

- `lockOnRead: true` (default) locks out other flows' **reads and writes**; `false` locks out only
  writes.
- While it runs, `Engine.IsExclusiveReadEnabled` / `IsExclusiveWriteEnabled` report the state.

## What other flows see

While a flow holds exclusive access, **any other flow of this process** that writes the engine's
collections — and, when locked on read (the default), any read too — gets an
`UnauthorizedAccessException` (thrown by the internal `LimitedAccessMongoCollection` that wraps them,
index management included). This is why a migration effectively pauses the application's normal
traffic against the affected context — on this instance. Other instances of the same application see
nothing: they are excluded from *starting* a seeding or a migration by the
[db context lock](Db-context-lock), not from their regular traffic. A migration
[dry run](Migrations) takes no exclusive access: it persists nothing, so the application keeps
working while it scans (it holds the db context lock all the same).

The flow that acquired exclusive access keeps working normally. Work that legitimately must continue
**during** a migration — the [[Admin dashboard]]'s migration-status reads, for instance — runs with an
internal exclusive-access *allowance*, so it isn't blocked. This allowance is managed by MongODM; its
handler type is internal, so app code can't create one.

An allowance opens **only the engine that granted it**. It matters when one flow touches more than one
db context, as an HTTP request or a migration processor writing an audit record does: the ambient
state is shared by the whole flow, while the lock is per engine, so holding an allowance on one
context doesn't open another one that somebody else is migrating.

[Dependency-update tasks](Background-tasks) deliberately hold **no** allowance: executed while a flow
holds exclusive access they fail like any other, and the task runner's retry converges them on the
post-exclusive state — background propagation never interleaves with a migration.

## When you'd use it directly

Most of the time exclusive access is machinery behind [seeding](Database-seeding) and
[migrations](Migrations) and you never call it. Reach for `RunWithExclusiveAccessAsync` directly only
for **custom maintenance** that must run without concurrent access to the context's data — and expect
other requests hitting that context to fail with `UnauthorizedAccessException` for the duration, so run
it in a maintenance window.

If the application runs in more than one instance, pair it with the
[db context lock](Db-context-lock): exclusive access alone leaves the other instances free to run the
same maintenance at the same time.

---

Next: [[Db context lock]] for the cross-instance side, or [[Migrations]] and [[Database seeding]], the
built-in users of both.
