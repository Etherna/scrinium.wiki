Seeding initializes a database context **once** — to create default data, an admin account, baseline
configuration. MongODM tracks whether a context has been seeded and skips it on subsequent starts.

## Override `SeedAsync`

Put your initialization in a `SeedAsync` override on the [[DbContext and engine|context]]. Use its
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
sets up an [[Execution contexts|execution context]], and runs each one's seed **only if not already
seeded**:

```csharp
var app = builder.Build();
// ... middleware ...
app.SeedDbContexts();
app.Run();
```

You can also trigger a single context directly with `SeedIfNeededAsync()`.

## Once-only semantics

- `SeedIfNeededAsync()` checks `IsSeeded`, and under a lock (double-checked) runs `SeedAsync` **under
  [[Exclusive access|exclusive access]]**, applying any pending [[Migrations|migration]] first. On
  success it marks the context seeded (cached on the engine as `IsSeededCache`) and logs a
  `SeedOperation` in the `_db_ops` collection.
- `IsSeeded` reflects that state, so seeding never runs twice for the same database.

Because it runs under exclusive access, other contexts are locked out of the affected collections while
seeding proceeds — keep seed logic focused.

> **Tip.** Seeding runs in its own scope. If your models raise domain events on create/save and you
> don't want those firing during seed, disable event dispatch inside `SeedAsync` (Etherna SSO does
> this). Seed logic runs once, so it needn't be idempotent — but writing it defensively doesn't hurt.

---

Next: [[Migrations]] for evolving existing data, or [[Startup and configuration]] for where
`SeedDbContexts` fits in the pipeline.
