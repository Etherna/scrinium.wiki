Seeding initializes a database context **once** — to create default data, an admin account, initial
configuration. MongODM tracks whether a context has been seeded and skips it on subsequent starts.

## Override `SeedAsync`

Put your initialization in a `SeedAsync` override on the [context](DbContext-and-engine). Use its
repositories as usual:

```csharp
public class SampleDbContext : DbContext, ISampleDbContext
{
    public IRepository<Cat, string> Cats { get; } = new Repository<Cat, string>("cats");

    protected override async Task SeedAsync()
    {
        await Cats.CreateAsync(new Cat("Adam", new DateTime(2020, 1, 1)));
        await SaveChangesAsync();
    }
    // ...
}
```

The default `SeedAsync` does nothing, so override it only when you have data to seed.

## Trigger it at startup

Call `SeedDbContexts()` on the built app. It resolves every registered context in a dedicated scope,
gives each one its own [execution context](Execution-contexts), and runs their seeds in parallel,
each **only if not already seeded**:

```csharp
var app = builder.Build();
// ... middleware ...
app.SeedDbContexts();
app.Run();
```

You can also trigger a single context directly with `SeedIfNeededAsync()`.

## Once-only semantics

- `SeedIfNeededAsync()` checks `IsSeeded`, and under a lock (double-checked) runs `SeedAsync` **under
  [exclusive access](Exclusive-access)**, first executing a full db-context [migration](Migrations)
  (a new operation — on a fresh database this is what builds the [indexes](Indexes)). On success it
  marks the context seeded (cached on the engine as `IsSeededCache`) and logs a `SeedOperation` in the
  `_db_ops` collection.
- `IsSeeded` reflects that state: the lock is per process, and the persisted `SeedOperation` prevents
  reseeding across restarts. (Two app instances first-starting concurrently against the same database
  can still race to seed — bring one up first.)
- On a [read-only](Read-only-access) context, `SeedIfNeededAsync` logs and returns `false` without
  touching the database: its lifecycle belongs to the owner application.

Because it runs under exclusive access, every other flow of this context — in this process — is locked
out of its collections while seeding proceeds — keep seed logic focused.

> **Tip.** Seeding runs in its own scope. If your application raises its own domain events on
> create/save and you don't want them firing during seed, disable that dispatch inside `SeedAsync` —
> MongODM itself has no event facility to turn off. Seed logic runs once, so it needn't be
> idempotent — but writing it defensively doesn't hurt.

---

Next: [[Migrations]] for evolving existing data, or [[Startup and configuration]] for where
`SeedDbContexts` fits in the pipeline.
