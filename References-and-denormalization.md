This is MongODM's flagship feature. You store a related entity as a compact **summary** embedded in
the referencing document (so you read the aggregate in one query, no joins), **lazy-load** any member
you didn't denormalize, and MongODM keeps every denormalized copy **in sync automatically** when the
origin changes. You get denormalized-document speed without the usual maintenance cost.

## Reference, don't embed

An entity is stored **once**, in its own collection. Everywhere else you *reference* it: the reference
stores the entity's id plus whichever members you chose to denormalize (the **summary**), inline in the
owner document. On read you get a **summary instance**; touching a member you didn't denormalize
lazy-loads the full document from the entity's origin [[Repositories|repository]].

> Entity models must be **referenced**, not embedded as full documents — embedding an entity as a full
> document is unsupported. (Value objects, by contrast, are always embedded — see [[Domain models]].)

## Defining a reference serializer

A reference is a member serialized by a `ReferenceSerializer<TModelBase, TKey>`. Its configuration is a
[[Model mapping|model map]] (its own schema-id space) that maps **only the summary members**. The
common case — one repository per referenced type — needs no source declaration:

```csharp
using Etherna.MongODM.Core.Serialization.Serializers;

// Summary of a User: its id plus one denormalized field.
public static ReferenceSerializer<User, string> UserReference(IDbContextEngine engine) =>
    new(engine, config => config.AddModelMap<User>(
        "3f2c…user-summary",
        map =>
        {
            map.MapIdMember(u => u.Id);
            map.MapMember(u => u.SharedInfoId);   // denormalized into every reference
        }));
```

Apply it to a referencing member in the **owner's** map with `SetSerializer`:

```csharp
dbContextEngine.MapRegistry.AddModelMap<PostageBatch>("…batch", map =>
{
    map.AutoMap();
    map.GetMemberMap(b => b.Owner).SetSerializer(UserReference(dbContextEngine));
});
```

For a **collection** of references, wrap the reference serializer in an
[[Custom serializers|`EnumerableSerializer`]]. Etherna Gateway denormalizes a `User` summary onto
`PostageBatch.Owner` and, as a list, onto `SwarmResource.OfferingUsers`.

## Source repositories

The **source repository** is the origin a reference lazy-loads from (and the key for the
[[DbContext and engine|identity map]]). MongODM resolves it for you when it's unambiguous, and lets you
declare it when it isn't:

- **Implicit (default).** With no declaration, it resolves at engine build to the single db-context
  repository compatible by model and key type. Ambiguity — several repositories over the same type or
  hierarchy — fails fast at startup with `MongodmAmbiguousRepositoryException`.
- **Declared.** When there are multiple candidates, name the source with the typed factory; the
  generic arguments are inferred from the selector and compatibility is checked at compile time:

  ```csharp
  ReferenceSerializer.Create<IGatewayDbContext, User, string>(
      dbContextEngine,
      config => config.AddModelMap<User>("…user-summary", map => { map.MapIdMember(u => u.Id); }),
      sourceRepository: dbContext => dbContext.Users);
  ```

  The untyped constructor parameter (`sourceRepository: dbContext => ((IMyDbContext)dbContext).Repo`)
  stays as an escape hatch for the one case invariance can't express — a base-typed repository sourcing
  derived-typed references.
- **Cross-context (MODM-101).** A reference to an entity owned by **another** db context can't be bound
  yet, so it stays unresolved: store just the id and resolve it by hand against the other context (this
  is what the Etherna services do for `UserSharedInfo`).

## Summary members and lazy loading

Denormalize the members you read together with the owner; leave the rest to lazy-load. On the identity
map:

- a full load **upgrades** an already-loaded summary in place;
- a freshly deserialized summary **merges** its denormalized members into an instance already loaded as
  a summary — so you accumulate denormalized data rather than lose it.

Read [[Querying|under the no-cache modifier]] (`EnableReferenceSerializerModifier(readOnlyId: true)`)
when you only need reference ids and want to skip lazy-load resolution entirely.

## Automatic dependency updates

When you change a member that other documents denormalized, `SaveChangesAsync` enqueues a background
`UpdateDocDependenciesTask` that propagates the new summary to **every** document referencing it. This
runs off the request path via the [[Background tasks|task runner]] and converges even after a
[[Transactions|transaction]] abort (it's not part of the save transaction). This is the machinery that
keeps denormalized copies correct — see [[Change tracking and saving]].

## Unknown schema ids

A reference document whose schema id isn't recognized (or is missing) deserializes by reading **only
its id**; every other member lazy-loads from the origin. You can override this per reference with a
[[Versioned schemas|fallback schema or serializer]] on the reference's own model map.

## Real-world shapes

- **Etherna Index** defines three summary tiers for a referenced entity (preview / reference /
  information), picking a heavier or lighter summary per member.
- **Etherna Credit** uses an **id-only** summary (empty body ⇒ only `_id` persisted) — pure reference,
  everything lazy-loaded.
- **Etherna SSO** denormalizes a role's `NormalizedName` into its references, so a common lookup never
  touches the roles collection.

---

Next: [[Custom serializers]] for `EnumerableSerializer` and friends, [[Background tasks]] for the
dependency-update task, or [[Migrations]] to rewrite documents.
