`ExecuteInTransactionAsync` runs a block of repository operations inside one MongoDB transaction: they
all commit together, or all abort if the block throws.

## Usage

```csharp
await db.ExecuteInTransactionAsync(async () =>
{
    var from = await db.Accounts.FindOneAsync(fromId);
    var to   = await db.Accounts.FindOneAsync(toId);

    from.Withdraw(amount);
    to.Deposit(amount);

    await db.SaveChangesAsync();   // enlists in the ambient transaction
});

// Or return a value:
var receipt = await db.ExecuteInTransactionAsync(async () => { /* ... */ return r; });
```

Every operation on **this context's** repositories inside the block — CRUD, LINQ [queries](Querying),
and `SaveChangesAsync` — **enlists automatically** in the transaction (the LINQ3 provider runs through
the collection's `Aggregate*` methods, so queries enlist too). The transaction **commits** when the
block completes and **aborts** if it throws, discarding every enlisted operation. The
[change tracking](Change-tracking-and-saving) of the saves inside the block follows the commit: a saved
model refreshes and leaves the change candidates only when the transaction commits, so after an abort
it is still tracked and still dirty, and the next `SaveChangesAsync` writes its changes again.

## Requirements and limits

- **Needs a deployment supporting transactions** — a replica set, sharded cluster or load-balanced
  topology, detected at runtime from the cluster topology (`context.Engine.SupportsTransactions`); on
  a standalone server transactions aren't available.
- **No automatic retry.** A failed transaction throws to the caller; the saves it rolled back stay
  pending on the db context, so the next `SaveChangesAsync` writes them again — handle the retry
  yourself.
- **Sequential only.** A session can't run concurrent operations; don't `Task.WhenAll` repository calls
  inside the block.
- **Scoped to this context's connection.** Operations on other db contexts — [
  children](DbContext-and-engine) included — don't enlist. Change-stream watches and estimated document counts stay
  session-less (not allowed in transactions). Background [dependency
  updates](References-and-denormalization) enqueued by saves are not transactional; after an abort they converge to the committed
  state.

## Transactions vs implicit saves

You don't need `ExecuteInTransactionAsync` just to make one `SaveChangesAsync` atomic — that already
runs in its own implicit transaction when supported (see [[Change tracking and saving]]). Reach for
`ExecuteInTransactionAsync` when you must group **several** operations (multiple saves, deletes, cross-
repository writes) into one atomic unit. Inside it, `SaveChangesAsync` enlists rather than opening a
nested transaction.

## When to prefer atomic operations

For **single-document** atomicity you don't need a transaction (or a replica set) at all — a server-
side [atomic update](CRUD-operations) (`AccessToCollectionAsync` + `FindOneAndUpdateAsync`, or an
`Upsert*` helper) is simpler and race-free. Use transactions when the atomic unit genuinely spans
multiple documents.

---

Next: [[Change tracking and saving]] for save internals, or [[Exclusive access]] for locking a context
during maintenance.
