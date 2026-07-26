MongODM's own exceptions carry the `Mongodm` prefix and live in
`Etherna.MongODM.Core.Exceptions`. Most surface **at engine build (startup)**, so misconfigurations
fail fast rather than corrupting data. This page lists what throws each one.

## Startup / configuration

These fire while MongODM builds the [engine](DbContext-and-engine), validating your maps and
references — fix them before the app can start.

| Exception | Thrown when |
|---|---|
| `MongodmDuplicateSchemaIdException` | Two [schema ids](Model-mapping) collide across the db context (ids must be unique context-wide; `fallback` is reserved). |
| `MongodmAmbiguousRepositoryException` | A [reference serializer](References-and-denormalization) without a declared source has **more than one** compatible repository — declare its `sourceRepository`. |
| `MongodmInvalidEntityTypeException` | A declared source repository doesn't host the reference's model type, or has a different key type. |
| `MongodmInvalidIdMemberException` | An entity model map (reference configurations included) maps as its document id a member that isn't the implicit `IEntityModel<TKey>.Id` implementation — the typed id contract and the persisted identity must be the same member. |

## Runtime

| Exception | Thrown when |
|---|---|
| `MongodmEntityNotFoundException` | `FindOneAsync` finds no document (use [`TryFindOneAsync`](CRUD-operations) to get `null` instead). |
| `MongodmLazyLoadingException` | An implicit lazy load runs while the `ImplicitLazyLoad` [option](Startup-and-configuration) denies them (`Throw`) — preload with `LoadValuesAsync` instead. |
| `MongodmOutdatedModelTypeException` | Interacting with a loaded instance whose document [changed type](References-and-denormalization) after the load — its runtime type can't upgrade; reload the model from its repository. |
| `MongodmDbMigrationException` | A [migration](Migrations) operation fails. |
| `MongodmDbSeedingException` | [Seeding](Database-seeding) fails. |
| `MongodmIndexBuildingException` | Building an [index](Indexes) fails. |
| `MongodmElementPathRenderingException` | A member/element path can't be rendered (e.g. an invalid path in a filter or projection). |

## From the execution and access layers

These come from the surrounding infrastructure rather than the `Mongodm*` family:

| Exception | Thrown when |
|---|---|
| `ExecutionContextNotFoundException` | A MongODM operation runs with **no ambient [execution context](Execution-contexts)** (typically a background thread — open one with `InitAsyncLocalContext`). |
| `UnauthorizedAccessException` | A flow reads/writes a context's collections while another holds [exclusive access](Exclusive-access) (e.g. during a migration), or writes a [read-only](Read-only-access) collection — index management included. |

---

Next: [[Best practices and pitfalls]] to avoid the situations that trigger these.
