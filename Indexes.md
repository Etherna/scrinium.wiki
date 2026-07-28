You declare a repository's indexes on its `RepositoryOptions`; MongODM builds and rebuilds them during
a [migration](Migrations) run (drop old → migrate → build new) — the first
[seeding](Database-seeding) executes one, which is what creates the indexes on a fresh database.

## Declaring indexes

Build the repository from a `RepositoryOptions<TModel>` and set `IndexBuilders` — a list of
`(keys, options)` pairs using the driver's `Builders<TModel>.IndexKeys` and `CreateIndexOptions<TModel>`:

```csharp
public IRepository<Vote, string> Votes { get; } = new Repository<Vote, string>(
    new RepositoryOptions<Vote>("votes")
    {
        IndexBuilders =
        [
            // one vote per (owner, subject)
            (Builders<Vote>.IndexKeys.Ascending(v => v.Owner).Ascending(v => v.Subject),
             new CreateIndexOptions<Vote> { Unique = true }),
        ]
    });
```

## Common shapes

A few common shapes:

```csharp
// Unique single-field
(Builders<User>.IndexKeys.Ascending(u => u.ExternalId),
 new CreateIndexOptions<User> { Unique = true })

// Unique + sparse (only index documents that have the field)
(Builders<User>.IndexKeys.Ascending(u => u.Email),
 new CreateIndexOptions<User> { Unique = true, Sparse = true })

// TTL — expire documents at a per-document time (ExpireAfter = zero from the indexed date)
(Builders<Session>.IndexKeys.Ascending(s => s.ExpiresAt),
 new CreateIndexOptions<Session> { ExpireAfter = TimeSpan.Zero })

// Keys on a subtype member (cast in the key selector)
(Builders<User>.IndexKeys.Ascending(u => ((PremiumUser)u).SubscriptionId),
 new CreateIndexOptions<User> { Unique = true, Sparse = true })
```

## Geospatial indexes

Pair a `2dsphere` index with the [`GeoPointSerializer`](Custom-serializers), which stores a model's
lon/lat as a GeoJSON point:

```csharp
(Builders<Place>.IndexKeys.Geo2DSphere(p => p.Location),
 new CreateIndexOptions<Place>())
```

## Building and inspecting

Indexes are created by the migration run of the first [seeding](Database-seeding) and rebuilt by every
later [migration](Migrations) — on an already-seeded database, a change to `IndexBuilders` takes
effect at the next migration. You can also drive them directly on a repository:

| Member | Does |
|---|---|
| `GetDefinedIndexModelsAsync()` | The `CreateIndexModel`s derived from `IndexBuilders`, plus an automatic sparse ascending `ref_<path>` index for each entity-reference id path of the model map. |
| `BuildNewIndexesAsync()` | Create the defined indexes. |
| `DeleteOldIndexesAsync()` | Drop indexes no longer among the defined ones (`_id_` is kept). |

A [migration](Migrations) runs these as its first and last steps, so changing `IndexBuilders` and
migrating brings the collection's indexes in line with the definition.

> **Note.** On a [read-only](Read-only-access) repository or context, index management is denied like
> any other write (listing stays available), and migrations skip the repository's index steps: the
> indexes of a shared collection belong to the collection owner.

---

Next: [[Repositories]] for the rest of `RepositoryOptions`, or [[Migrations]] for when indexes are
rebuilt.
