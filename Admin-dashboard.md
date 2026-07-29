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

## What it shows

- Each registered [database context](DbContext-and-engine), listed separately.
- The ability to **start a migration** for a context — for real or as a [dry run](Migrations) — and
  see migration status (the status/start endpoints are page handlers polled by the dashboard's own
  script). Dry run operations carry a *Dry run* badge, and their document migration logs list the
  failing documents with id and error.
- A [read-only](Read-only-access) context renders as a static card with a *Read-only* badge — no
  migration controls, no status polling.

Static assets are bundled in the package — no external client libraries or CDNs.

---

Next: [[Migrations]] for what the dashboard runs, or [[Startup and configuration]] for the rest of the
setup.
