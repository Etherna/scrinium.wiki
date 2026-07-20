MongODM tracks what you change on loaded models and, on save, writes back **only the changed members**
atomically. This page explains how tracking works and the exact save semantics — including
concurrency and schema handling.

## How change tracking works

Loaded entities are [proxies](Domain-models). A proxy interceptor watches for mutations and, at the
**first change**, registers the model on its context's `ChangedModelsList`:

- **Property setters** (virtual) are intercepted automatically.
- **Methods** that mutate state must be annotated with `[PropertyAlterer(nameof(Property))]` so the
  interceptor knows which members changed — this is the usual cause of "my update didn't persist" (see
  [[Domain models]]).

Only tracked instances are audited. A **freshly created** instance isn't a tracked proxy until you
re-read it (MODM-83), and models read under the **no-cache** modifier aren't tracked at all — that's
the point of using it for [[Querying|large scans]].

## Saving

```csharp
await db.SaveChangesAsync();               // flush every model in ChangedModelsList
await db.Cats.SaveChangesAsync(oneCat);    // flush a single model
```

`SaveChangesAsync` is the **synchronization point** of the unit of work. Save once per logical
operation rather than after every mutation.

### Member-level updates

Each changed model is persisted with a **single atomic statement** that `$set`s only the changed
members (and `$unset`s members dropped by their serialization options). The update filter also matches
the model's **active schema id** — the guard is inside the filter so it's atomic with the write:
setting members shaped by the active schema into a document written under an older schema would mix
schemas and corrupt it.

A document **on a non-active schema** (or with changed members the active schema doesn't map) can't be
patched safely, so it falls back to a **whole-document replace that migrates it** to the active schema.
You can force whole-document replacement per repository with
`RepositoryOptions.SaveWithDocumentReplace = true`, and [[CRUD operations|`ReplaceAsync`]] always
replaces.

### Save refreshes the model

After the write, MongODM refreshes the saved model in place from the returned document:

- Members you **didn't** change locally pick up **concurrent changes** from other scopes — the save is
  where your in-memory model re-synchronizes.
- A saved **summary upgrades to a full** model.

### Concurrency is per member

Conflict granularity is the **member**: concurrent changes to **disjoint** members all survive;
concurrent changes to the **same** member (arrays included — e.g. two scopes each adding to the same
collection) are **last-writer-wins**. Full protection would require optimistic concurrency, which is
tracked as a separate proposal. For hot fields, prefer an [[CRUD operations|atomic server-side update]].

### Saves and transactions

With `EnableTransactionsWithReplicaSet` (default `true`) and a deployment that supports transactions,
`SaveChangesAsync` flushes its changed models inside an **implicit transaction** of its own — atomic
with no extra code. It's skipped when there are no changes, and when a session is already ambient
(inside [[Transactions|`ExecuteInTransactionAsync`]]) the saves **enlist in it** instead of nesting.
[[DbContext and engine|Child contexts]] save on their own connections, outside both. Standalone
servers use plain saves. See [[Transactions]].

## After the save: denormalized references

When you change a member that other documents denormalized, MongODM enqueues a background
`UpdateDocDependenciesTask` to propagate the new summary to every referencing document. This runs off
the request path via the [[Background tasks|task runner]] and is **not** part of the save transaction
— after an abort it converges to the committed state. See [[References and denormalization]].

---

Next: [[Transactions]] to group multiple operations atomically, or [[References and denormalization]]
for how denormalized copies stay in sync.
