MongODM ships as a small set of NuGet packages: install the one that matches how much of the stack
you want wired for you.

## Packages

| Package | What it gives you | When to use |
|---|---|---|
| **`MongODM`** | Meta package that wires the full default stack (ASP.NET Core + Hangfire) behind a single entry point (`AddMongODMWithHangfire`). | **Start here.** Standard ASP.NET Core app using Hangfire for background tasks. |
| **`MongODM.Core`** | The framework itself: mapping, serialization, repositories, `DbContext`/`DbContextEngine`, migrations, tasks. Host-agnostic, talks to the MongoDB driver. Always pulled in transitively. | Reference directly only for a non-ASP.NET host, or to implement custom components. |
| **`MongODM.AspNetCore`** | Dependency-injection integration: the `AddMongODM` configuration builder, context registration, execution-context wiring. | You want ASP.NET Core integration but a **task runner other than Hangfire**. |
| **`MongODM.Hangfire`** | An `ITaskRunner` implementation that schedules MongODM's maintenance tasks on [Hangfire](https://www.hangfire.io/) (storage via [Hangfire.Mongo](https://github.com/sergeyzwezdin/Hangfire.Mongo)). | Pair with `MongODM.AspNetCore` when you compose the stack yourself. |
| **`MongODM.AspNetCore.UI`** | The optional **admin dashboard** (Razor Pages area) to monitor contexts and run migrations. | Add when you want the built-in dashboard. See [[Admin dashboard]]. |

Installing `MongODM` transitively brings in `MongODM.AspNetCore`, `MongODM.Hangfire` and
`MongODM.Core`. Add `MongODM.AspNetCore.UI` separately if you want the dashboard.

```
PM> Install-Package MongODM
PM> Install-Package MongODM.AspNetCore.UI    # optional: admin dashboard
```

> **Note.** The former standalone `ExecutionContext` package no longer exists: its ambient
> execution-context support is now vendored inside `MongODM.Core` (namespaces
> `Etherna.MongODM.Core.ExecContext[.AsyncLocal]`). See [[Execution contexts]].

## Feeds

- **Stable** releases are published on **NuGet.org**: <https://www.nuget.org/profiles/etherna>
- **Unstable/internal** releases are published on **MyGet** (NuGet v3):
  <https://www.myget.org/F/etherna/api/v3/index.json>

Add the MyGet feed to your `nuget.config` when you want the latest pre-release builds.

## Target frameworks

The libraries multi-target **.NET 8, 9 and 10**, so they run on any of those. The MongoDB driver they
use is the **Etherna fork** (`Etherna.MongoDB.Driver`, namespaces `Etherna.MongoDB.*`) — reference
MongODM's packages, not the official `MongoDB.*` ones.

Next: **[[First steps]]** to build a small app, or **[[Startup and configuration]]** for the
registration and options reference.
