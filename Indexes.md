You declare a repository's indexes on its `RepositoryOptions`; MongODM builds them at initialization
and rebuilds them during a [[Migrations|migration]] (drop old → migrate → build new).

## Declaring indexes

Build the repository from a `RepositoryOptions<TModel>` and set `IndexBuilders` — a list of
`(keys, options)` pairs using the driver's `Builders<TModel>.IndexKeys` and `CreateIndexOptions<TModel>`:

```csharp
public IRepository<Vote, string> Votes { get; } = new Repository<Vote, string>(
    new RepositoryOptions<Vote>("votes")
    {
        IndexBuilders =
        [
            // one vote per (owner, video)
            (Builders<Vote>.IndexKeys.Ascending(v => v.Owner).Ascending(v => v.Video),
             new CreateIndexOptions<Vote> { Unique = true }),
        ]
    });
```

## Common shapes

Straight from the Etherna services:

```csharp
// Unique single-field
(Builders<User>.IndexKeys.Ascending(u => u.SharedInfoId),
 new CreateIndexOptions<User> { Unique = true })

// Unique + sparse (only index documents that have the field)
(Builders<User>.IndexKeys.Ascending(u => u.Email),
 new CreateIndexOptions<User> { Unique = true, Sparse = true })

// TTL — expire documents at a per-document time (ExpireAfter = zero from the indexed date)
(Builders<Fido2Challenge>.IndexKeys.Ascending(c => c.ExpiresAt),
 new CreateIndexOptions<Fido2Challenge> { ExpireAfter = TimeSpan.Zero })

// Keys on a subtype member (cast in the key selector)
(Builders<UserBase>.IndexKeys.Ascending(u => ((UserWeb2)u).EtherLoginAddress),
 new CreateIndexOptions<UserBase> { Unique = true, Sparse = true })
```

## Geospatial indexes

Pair a `2dsphere` index with the [[Custom serializers|`GeoPointSerializer`]], which stores a model's
lon/lat as a GeoJSON point:

```csharp
(Builders<Place>.IndexKeys.Geo2DSphere(p => p.Location),
 new CreateIndexOptions<Place>())
```

## Building and inspecting

Indexes are created when the context initializes and rebuilt by a migration. You can also drive them
directly on a repository:

| Member | Does |
|---|---|
| `GetDefinedIndexModelsAsync()` | The `CreateIndexModel`s derived from `IndexBuilders`. |
| `BuildNewIndexesAsync()` | Create the defined indexes. |
| `DeleteOldIndexesAsync()` | Drop indexes no longer defined. |

A [[Migrations|migration]] runs these as its first and last steps, so changing `IndexBuilders` and
migrating brings the collection's indexes in line with the definition.

---

Next: [[Repositories]] for the rest of `RepositoryOptions`, or [[Migrations]] for when indexes are
rebuilt.
