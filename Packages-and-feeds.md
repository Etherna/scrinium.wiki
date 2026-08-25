Scrinium ships as a small set of NuGet packages: install the one that matches how much of the stack
you want wired for you.

## Packages

| Package | What it gives you | When to use |
|---|---|---|
| **`Etherna.Scrinium`** | Meta package that wires the full default stack (ASP.NET Core + Hangfire) behind a single entry point (`AddScriniumWithHangfire`). | **Start here.** Standard ASP.NET Core app using Hangfire for background tasks. |
| **`Etherna.Scrinium.Core`** | The framework itself: mapping, serialization, repositories, `DbContext`/`DbContextEngine`, migrations, tasks. Host-agnostic, talks to the MongoDB driver. Always pulled in transitively. | Reference directly only for a non-ASP.NET host, or to implement custom components. |
| **`Etherna.Scrinium.AspNetCore`** | Dependency-injection integration: the `AddScrinium` configuration builder, context registration, execution-context wiring. | You want ASP.NET Core integration but a **task runner other than Hangfire**. |
| **`Etherna.Scrinium.Hangfire`** | An `ITaskRunner` implementation that schedules Scrinium's maintenance tasks on [Hangfire](https://www.hangfire.io/) (storage via [Hangfire.Mongo](https://github.com/sergeyzwezdin/Hangfire.Mongo)). | Pair with `Etherna.Scrinium.AspNetCore` when you compose the stack yourself. |
| **`Etherna.Scrinium.AspNetCore.UI`** | The optional **admin dashboard** (Razor Pages area) to monitor contexts and run migrations. | Add when you want the built-in dashboard. See [[Admin dashboard]]. |

Installing `Etherna.Scrinium` transitively brings in `Etherna.Scrinium.AspNetCore`, `Etherna.Scrinium.Hangfire` and
`Etherna.Scrinium.Core`.

```
PM> Install-Package Etherna.Scrinium
PM> Install-Package Etherna.Scrinium.AspNetCore.UI    # optional: admin dashboard
```

> **Note.** Ambient execution-context support ships inside `Etherna.Scrinium.Core` (namespaces
> `Etherna.Scrinium.Core.ExecContext` and `Etherna.Scrinium.Core.ExecContext.AsyncLocal`) — no
> separate package is needed. See [[Execution contexts]].

## Feeds

- **Stable** releases are published on **NuGet.org**: <https://www.nuget.org/profiles/etherna>
- **Unstable/internal** releases are published on **MyGet** (NuGet v3):
  <https://www.myget.org/F/etherna/api/v3/index.json>

Add the MyGet feed to your `nuget.config` when you want the latest pre-release builds.

## Target frameworks

The libraries multi-target **.NET 8, 9 and 10**. The MongoDB driver they
use is the **Etherna fork** (`Etherna.MongoDB.Driver`, namespaces `Etherna.MongoDB.*`) — reference
Scrinium's packages, not the official `MongoDB.*` ones.

Next: **[[First steps]]** to build a small app, or **[[Startup and configuration]]** for the
registration and options reference.
