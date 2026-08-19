How to create, read, update and delete documents through a [repository](Repositories). Reads that
return many documents (LINQ, pagination) are on [[Querying]]; the save semantics behind change
tracking are on [[Change tracking and saving]].

## Create

```csharp
var cat = new Cat("Milo", new DateTime(2021, 4, 1));
await db.Cats.CreateAsync(cat);              // inserts, assigns the Id

await db.Cats.CreateAsync([cat1, cat2]);     // batch insert
```

> **Note.** A just-created instance is not a proxy, but it **is** tracked: `CreateAsync` captures its
> model document, so mutations made after the create persist on the next
> `SaveChangesAsync` — no re-read needed. See [[Change tracking and saving]].

New [referred models](References-and-denormalization) linked to the creating instance — models whose
id is still `null` — are **created too**, into their own repositories, before the insert serializes
the references.

## Read one

`FindOneAsync` returns the entity and **throws** `MongodmEntityNotFoundException` if it's missing;
`TryFindOneAsync` returns `null` instead. Both accept an id or a predicate:

```csharp
Cat cat  = await db.Cats.FindOneAsync(id);
Cat? one = await db.Cats.TryFindOneAsync(id);
Cat byName = await db.Cats.FindOneAsync(c => c.Name == "Milo");
```

Within a scope, a find by id is served from the [identity map](DbContext-and-engine) — no database
round trip — when a **full** instance is already loaded. A loaded
[summary](References-and-denormalization) still hits the database, to be upgraded in place to the
full document.

## Update — mutate and save

MongODM has **no `UpdateAsync`**. You load a tracked entity, mutate it (directly or through its
domain methods — see [[Domain models]]), and flush the unit of work:

```csharp
var cat = await db.Cats.FindOneAsync(id);
cat.Rename("Miloh");
await db.SaveChangesAsync();     // persists every changed model of this context
```

`db.SaveChangesAsync()` saves all tracked changes; `repository.SaveChangesAsync(model)` saves one
specific model. By default only the **changed members** are written, atomically. Full semantics —
member-level updates, concurrency, schema guarding — are on [[Change tracking and saving]].

## Replace

`ReplaceAsync` writes the **whole document**, regardless of change tracking. Use it as an explicit
escape hatch (e.g. after a heavy rebuild). It refreshes denormalized [
references](References-and-denormalization) by default:

```csharp
await db.Cats.ReplaceAsync(cat);                              // whole-document replace
await db.Cats.ReplaceAsync(cat, updateDependentDocuments: false);
```

The instance doesn't need to be the tracked one you loaded: replacing with a **brand-new instance**
carrying the same id works too — including one of a **different type** of the repository's model
hierarchy, which upgrades the stored document to the new type in place.

## Delete

```csharp
await db.Cats.DeleteAsync(id);      // by id
await db.Cats.DeleteAsync(cat);     // by instance (evicts from identity map)
```

A domain delete also **propagates in background** to the documents referencing the deleted model,
applying the origin delete policy each [reference](References-and-denormalization) declares: by
default the reference is removed — single members set to null, array items pulled — so a delete
through the repository never leaves its own references dangling.

`DeleteManyAsync` is a **raw bulk delete** by filter — fast, but it skips the delete propagation and
does **not** touch any scope's identity map:

```csharp
long removed = await db.Cats.DeleteManyAsync(c => c.Birthday < cutoff);
```

> **Warning.** After `DeleteManyAsync`, instances already loaded in a scope keep being returned by
> finds on that scope (use `UnregisterLoadedModel` if that matters). Saving their changes won't
> recreate the deleted documents. The references pointing at the deleted documents stay dangling
> too: the missing origin references scan (see [[Repositories]]) finds and removes them.

## Atomic server-side updates

For concurrency-safe counters, sets and conditional updates, operate on the server atomically instead
of load-mutate-save. Reach the driver collection with `AccessToCollectionAsync`, or use the built-in
atomic helpers.

The strongest pattern encodes the **invariant in the filter**, so the update can't race. A balance
debit is the classic example — an overdraw simply matches no document:

```csharp
// amount < 0 for a debit; the filter guarantees the balance never goes negative.
await db.Wallets.AccessToCollectionAsync(collection =>
    collection.FindOneAndUpdateAsync(
        Builders<Wallet>.Filter.And(
            Builders<Wallet>.Filter.Eq(w => w.Id, walletId),
            Builders<Wallet>.Filter.Gte(w => w.Balance, -amount)),
        Builders<Wallet>.Update.Inc(w => w.Balance, amount)));
```

Built-in helpers cover the common shapes without dropping to the raw collection:

| Method | Does |
|---|---|
| `TryFindOneAndUpdateAsync(filter, update, options)` | Atomic find-and-update, returns the pre/post model. |
| `TryFindOneAndSetFieldAsync` / `TryFindOneAndAddToSetAsync` | Set a field / add to a set atomically. |
| `UpdateManyAsync(filter, update)` | Bulk `$set`/`$inc`/… over matching documents. |
| `UpsertAsync` / `UpsertSetFieldAsync` / `UpsertIncrementAsync` / `UpsertAddToSetAsync` | Find-and-modify with insert of `onInsertModel` when absent. |

> **Warning.** Atomic operations bypass change tracking and the identity map. A model already loaded
> in the same scope won't reflect a server-side change you make this way — read it fresh in a new
> [scope](DbContext-and-engine) when you need the updated value. This is intended: use atomic ops
> precisely where you want to skip the unit of work. The upsert helpers also skip the
> [auto-creation of new referred models](References-and-denormalization): an `onInsertModel`
> referencing a model without id throws instead of persisting a broken reference.

The upsert helpers write the `onInsertModel` through update instructions, one per top level element
of its serialized form (its id and the fields the update itself touches excluded). Update field names
are **paths**, so a model serializing an element whose name contains a `.` — a member mapped onto a
legacy field named that way, a custom serializer naming elements from data — can't be written that
way: the field would land nested instead of literal, a different document from the one an insert
writes, so the upsert refuses it with a detailed `InvalidOperationException`. Keep such a member out
of the `onInsertModel`, or write it with `CreateAsync`.

---

Next: [[Querying]] for reads that return many documents, [[Change tracking and saving]] for save
internals, or [[Transactions]] to group writes atomically.
