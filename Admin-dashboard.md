MongODM ships an optional web dashboard to monitor your database contexts and run
[migrations](Migrations) from a UI — no need to build your own. It's a self-contained Razor Pages
area in the `MongODM.AspNetCore.UI` package.

## Install and register

```
PM> Install-Package MongODM.AspNetCore.UI
```

Add `AddMongODMAdminDashboard()` in service registration, and make sure ASP.NET Core's **authorization
middleware** is in the pipeline (the dashboard is guarded by an authorization policy):

```csharp
using Etherna.MongODM.AspNetCore.UI;
using Etherna.MongODM.Extensions;

builder.Services.AddRazorPages();            // the dashboard is a Razor Pages area
builder.Services.AddMongODMWithHangfire()
    .AddDbContext<ISampleDbContext, SampleDbContext>();
builder.Services.AddMongODMAdminDashboard();

var app = builder.Build();
app.UseRouting();
app.UseAuthorization();      // required by the dashboard
app.MapRazorPages();
```

The dashboard is then reachable at its base path — by default `/MongODM`.

## Options

Pass a `DashboardOptions` to `AddMongODMAdminDashboard`:

| Property | Default | Meaning |
|---|---|---|
| `BasePath` | `"MongODM"` | Path where the dashboard is served (`/MongODM`, `/admin/db`, …). |
| `AuthFilters` | `[LocalRequestsOnlyAuthFilter]` | Filters that must **all** pass to access the dashboard. |
| `AppPath` | `"/"` | Back-link to your app shown in the UI; set `null` to hide it. |

```csharp
builder.Services.AddMongODMAdminDashboard(new DashboardOptions
{
    BasePath = "admin/mongodm",
    AuthFilters = [new AdminOnlyAuthFilter()]
});
```

## Access control

Access is governed by `IDashboardAuthFilter`s — **every** configured filter must authorize the request:

```csharp
public interface IDashboardAuthFilter
{
    Task<bool> AuthorizeAsync(HttpContext? context);
}
```

The default `LocalRequestsOnlyAuthFilter` allows only requests from localhost / the local address. Add
your own for real deployments:

```csharp
public sealed class AdminOnlyAuthFilter : IDashboardAuthFilter
{
    public Task<bool> AuthorizeAsync(HttpContext? context) =>
        Task.FromResult(context?.User.IsInRole("Admin") == true);
}
```

> **Warning.** The dashboard can start migrations and exposes internal state. The default filter only
> allows local requests; if you change `AuthFilters` to expose it, gate it behind real authentication.
> A permit-all filter is fine only on an endpoint that's already network-isolated.

State-changing requests are also antiforgery-protected: the migration start handler validates the
ASP.NET Core antiforgery token — sent by the dashboard's own script as a request header — so a
cross-site page can't start a migration through an authorized browser.

## What it shows

- Each registered [database context](DbContext-and-engine), listed as its own card.
- The ability to **start a migration** for a context — for real or as a [dry run](Migrations), with a
  *Stop at first error* option applying to both — and see migration status (the status/start endpoints
  are page handlers polled by the dashboard's own script). Operations carry a *Dry run* and a *Stop at
  first error* badge for the options they were started with, and their document migration logs list
  the failing documents with id and error.
- A **Model schemas** section per context: which [schema ids](Versioned-schemas) the documents of each
  collection can carry, and — on request — how many documents sit on each one.
- A [read-only](Read-only-access) context renders with a *Read-only* badge and without migration
  controls or status polling; its model schemas section works, since counting is a read.

Static assets are bundled in the package — no external client libraries or CDNs.

## Model schemas: what still needs a migration

Each collection lists the active and secondary schemas of the concrete model types it stores — a
document carries the active schema id of its own concrete type. Counting the documents adds a row for
every schema id found on documents that no map declares, and one for documents carrying no schema id:

| Row | Meaning |
|---|---|
| *current* | The active schema of a model type: what writes produce today. |
| *deprecated* | A registered secondary schema: documents still read fine, and keep their old shape on disk. |
| *unrecognized* | A schema id no map declares — read through the [fallback](Versioned-schemas), when you register one. |
| *no schema id* | Documents written without the schema id element. |

Every non-zero count outside the *current* rows is what a [migration](Migrations) rewrites.

Expanding the section sizes each collection from its metadata, at constant cost, and shows the size
next to the collection name. Counting by schema id is a separate button, one collection at a time.

> **Warning.** MongoDB serves the per-schema grouping with a full collection scan — an index on the
> schema id element does not change that — so its cost grows with the collection. The collection size
> shown next to the button tells you what a count is about to read.

The same two counts are available in code on every repository, outside the dashboard: see
[[Repositories]].

---

Next: [[Migrations]] for what the dashboard runs, or [[Startup and configuration]] for the rest of the
setup.
