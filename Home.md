# MongODM

**MongODM** is an **Object-Documental Mapper (ODM)** for **MongoDB** on .NET, built for ASP.NET Core
applications. It maps your domain objects to documents and takes care of the hard parts of a
documental data layer for you: **denormalized references** between documents with **automatic
dependency updates**, **versioned document schemas** in the same collection, and **data migrations**.

> **Version.** This wiki documents **MongODM `0.25.0`**, currently in **`dev`** (not yet released) —
> examples track the `dev` branch and become the `0.25.0` docs on release. See [[Versions]] for status.

## Why MongODM

Document databases are fast because they let you **denormalize** — store together what you read
together, and read a whole aggregate in a single query without joins. The price is usually paid at
the application layer: when a denormalized value changes you must find and update every copy, and
when your schema evolves you must migrate or guard every stored document.

MongODM removes that price. You model a plain domain, declare how it serializes, and the framework
keeps denormalized copies in sync, serves versioned schemas side by side, and migrates documents on
your terms — so you get **denormalized-document efficiency with a clean domain model**.

## Feature highlights

- Document relations with fine-grained control over denormalized (summary) members
- **Auto-creation** of linked models never persisted before, saved with complete references
- Transparent **lazy loading** of members not yet loaded from referenced documents
- **Automatic update** of denormalized data across referencing documents
- Repositories organized under **database contexts** (unit of work)
- ACID **transactions** with automatic enlistment of repository operations
- **Multiple versioned schemas** per collection, with configurable **migration** scripts
- Per-scope **identity map** and member-level change tracking
- Server side **resource locks** on your own resources, exclusive or shared, with background-renewed leases
- Asynchronous maintenance tasks via **[Hangfire](https://www.hangfire.io/)** (or your own task runner)
- First-class **dependency injection**, ASP.NET Core and Hangfire integration
- Optional **admin dashboard** to monitor and run migrations

> **Status.** MongODM is pre-beta: features are still being added and the public API can change
> between minor versions.

## Start here

- **[[Packages and feeds]]** — which NuGet package to install
- **[[First steps]]** — build a small app end to end with the `AspNetCoreSample`
- **[[Startup and configuration]]** — register MongODM in ASP.NET Core and set its options

## Documentation map

**Getting started** — [[Packages and feeds]] · [[First steps]] · [[Startup and configuration]]

**Core concepts** — [[Architecture overview]] · [[Domain models]] · [[DbContext and engine]] · [[Repositories]]

**Working with data** — [[CRUD operations]] · [[Querying]] · [[Change tracking and saving]] · [[Transactions]]

**Serialization & mapping** — [[Model mapping]] · [[Versioned schemas]] · [[References and denormalization]] · [[Custom serializers]]

**Operations & maintenance** — [[Migrations]] · [[Database seeding]] · [[Background tasks]] · [[Admin dashboard]] · [[Indexes]]

**Advanced & reference** — [[Execution contexts]] · [[Exclusive access]] · [[Db context lock]] · [[Resource locks]] · [[Read-only access]] · [[Best practices and pitfalls]] · [[Exceptions reference]]

## Resources

- Source code: <https://github.com/Etherna/mongodm> · sample: [`samples/AspNetCoreSample`](https://github.com/Etherna/mongodm/tree/dev/samples/AspNetCoreSample)
- Issue tracker (Jira **MODM**): <https://etherna.atlassian.net/projects/MODM>
- Underlying driver: MongODM uses the Etherna MongoDB driver fork (`Etherna.MongoDB.*`); for
  driver-level topics see the [MongoDB C# Driver docs](https://www.mongodb.com/docs/drivers/csharp/)
- License: GNU LGPL-3.0 · Questions: [info@etherna.io](mailto:info@etherna.io)
