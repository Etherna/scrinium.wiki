Scrinium's own exceptions carry the `Scrinium` prefix and live in
`Etherna.Scrinium.Core.Exceptions`. The configuration family surfaces **at engine build (startup)**,
so misconfigurations fail fast rather than corrupting data; the others surface at runtime. This page
lists what throws each one.

## Startup / configuration

Validation of your maps and references — fix these before the app can start.

| Exception | Thrown when |
|---|---|
| `ScriniumDuplicateSchemaIdException` | Two [schema ids](Model-mapping) collide across the db context (ids must be unique context-wide; `fallback` is reserved). |
| `ScriniumDuplicateDiscriminatorException` | Two model types share a document discriminator — the `_t` value, defaulting to the simple type name, so homonymous types in different namespaces collide on it. A shared discriminator can't resolve its model type at read: set a distinct one with `BsonClassMap.SetDiscriminator`. A discriminator shared **only by abstract types** is exempt: never being the concrete type of a serialized instance, it is never written nor looked up. |
| `ScriniumAmbiguousRepositoryException` | A [reference serializer](References-and-denormalization) without a declared source finds **more than one** compatible repository — or only key-incompatible ones — at the nearest hierarchy level (declare its `sourceRepository`). Also thrown at runtime when resolving the repository of a model type that several repositories handle. |
| `ScriniumInvalidEntityTypeException` | A declared source repository doesn't host the reference's model type, or has a different key type. Also thrown at runtime when a model of the wrong type is passed to a repository operation (`DeleteAsync`, `SaveChangesAsync`). |
| `ScriniumInvalidIdMemberException` | An entity model map (reference configurations included) maps an invalid document id member: one that isn't the implicit `IEntityModel<TKey>.Id` implementation (the typed id contract and the persisted identity must be the same member), or one that doesn't serialize to a value of a committed type — a composite id, or an `object` id without a mapped serializer of its own ([[Domain models]]). |
| `ScriniumEmbeddedEntityModelException` | A member serializes an [entity model](Domain-models) through its class map instead of a [reference serializer](References-and-denormalization) — entity models can't embed as full documents (reference configurations included; a [custom serializer](Custom-serializers) on the member or type opts out). |
| `ScriniumNotPropagatedReferenceException` | A reference id element path contains an **unknown document key** — a dictionary serialized in document representation — that the [dependency updates](References-and-denormalization) can't address, so its summaries would go stale, and the `NotPropagatedReferences` [option](Startup-and-configuration) declares `Throw` (the default `Warn` reports each path with a warning instead). |

A reference serializer whose source can't be resolved at all fails the build with a plain
`InvalidOperationException`: no compatible repository exists on the context (add one, or declare a
[cross-context source](References-and-denormalization)), or a declared source names a db context type
this context doesn't implement and that isn't reachable through **exactly one** declared child —
missing or ambiguous.

Before any engine builds, the `AddDbContext` call closing a cycle of
[child context](DbContext-and-engine) declarations throws a plain `InvalidOperationException` too.

## Runtime

| Exception | Thrown when |
|---|---|
| `ScriniumEntityNotFoundException` | `FindOneAsync` finds no document (use [`TryFindOneAsync`](CRUD-operations) to get `null` instead). |
| `ScriniumLazyLoadingException` | A read triggers an implicit lazy load while the `ImplicitLazyLoad` [option](Startup-and-configuration) denies them (`Throw`) — preload with `LoadValuesAsync` instead. The denial covers the reads: a load completing a summary that a [reference write](References-and-denormalization) is serializing always runs. |
| `ScriniumMissingOriginDocumentException` | A summary's full load finds no origin document — the referred document doesn't exist on its collection anymore — and its [reference](References-and-denormalization) declares the `Throw` missing origin document mode, the strict opt-in (the default `Warn` degrades the summary with a warning instead). A write serializing that reference throws it whatever the mode declares: the write can't complete the summary it has to persist, and the not loaded members would land in the denormalized copy at their default values. Fix the inconsistency — every repository finds and removes such references, also from the [Admin dashboard](Admin-dashboard); see [[Repositories]] — or reconsider the mode of that reference. |
| `ScriniumOutdatedModelTypeException` | Interacting with a loaded instance whose document [changed type](References-and-denormalization) after the load — its runtime type can't upgrade; reload the model from its repository. |
| `ScriniumDbMigrationException` | A [migration](Migrations) execution **asked to throw on errors** (`throwOnErrors: true` — the seeding-driven migration is one) completes with errors, or can't resume the [db context lock](Db-context-lock) claim its start made, or finds its operation already running — the job re-executed after the worker running it died, or is aborted on request; any other execution records the failure on the operation and logs it, without throwing. Its inner `AggregateException` carries a `ScriniumDbMigrationException` per failed step, naming the step and carrying the exception that failed it inner, plus any exception escaping the steps as is. |
| `ScriniumDbSeedingException` | [Seeding](Database-seeding) fails, another owner held the [db context lock](Db-context-lock) for the whole `lockWaitTimeout`, or `SeedDbContexts` doesn't seed a context because the seeding of one of its child contexts failed. |
| `ScriniumIndexBuildingException` | A custom [index](Indexes) definition can't render its keys against the collection serializers. (Server-side index failures during a migration land on the operation — see `ScriniumDbMigrationException`.) |
| `ScriniumElementPathRenderingException` | A reference member's element path can't be rendered (field names or member-map filters), during the [dependencies propagation](Background-tasks) or the [missing origin references](Repositories) removal. |

## From the execution and access layers

These come from the surrounding infrastructure rather than the `Scrinium*` family:

| Exception | Thrown when |
|---|---|
| `ExecutionContextNotFoundException` | A [serializer modifier](Querying) is enabled, or an [exclusive-access](Exclusive-access) flow starts, with **no ambient [execution context](Execution-contexts)** — open one with `InitAsyncLocalContext`. Ordinary operations self-create a context and never throw this. |
| `UnauthorizedAccessException` | A flow writes a context's collections — or reads them, when the holder locked on read — while another holds [exclusive access](Exclusive-access) (e.g. during a migration); or a flow writes a [read-only](Read-only-access) collection — index management included. |
| `TimeoutException` | An [exclusive-access](Exclusive-access) window can't drain the operations admitted before it opened within the `ExclusiveAccessDrainTimeout` [db context option](Startup-and-configuration): the exclusive action never runs beside them, and the engine returns to normal access. |
| `InvalidOperationException` | `Engine.DbContextLock` is read, or a [resource lock](Resource-locks) is asked for, on a [read-only](Read-only-access) context: claiming a [lock](Db-context-lock) would write a database this context can only read. |
| `FormatException` | An id value serializes to a document or an array, so the operation can't address a document by it — an entity id is always a value ([[Domain models]]). `TryFindOneAsync` reads it as an id matching nothing and returns `null` instead of throwing. |

---

Next: [[Best practices and pitfalls]] to avoid the situations that trigger these.
