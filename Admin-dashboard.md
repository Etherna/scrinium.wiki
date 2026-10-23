Scrinium ships an optional web dashboard to monitor your database contexts and run
[migrations](Migrations) from a UI — no need to build your own. It's a self-contained Razor Pages
area in the `Etherna.Scrinium.AspNetCore.UI` package.

## Install and register

```
PM> Install-Package Etherna.Scrinium.AspNetCore.UI
```

Add `AddScriniumAdminDashboard()` in service registration, and make sure ASP.NET Core's **authorization
middleware** is in the pipeline (the dashboard is guarded by an authorization policy):

```csharp
using Etherna.Scrinium.AspNetCore.UI;
using Etherna.Scrinium.Extensions;

builder.Services.AddRazorPages();            // the dashboard is a Razor Pages area
builder.Services.AddScriniumWithHangfire()
    .AddDbContext<ISampleDbContext, SampleDbContext>();
builder.Services.AddScriniumAdminDashboard();

var app = builder.Build();
app.UseStaticFiles();        // serves the dashboard's own script and stylesheet
app.UseRouting();
app.UseAuthorization();      // required by the dashboard
app.MapRazorPages();
```

The dashboard is then reachable at its base path — by default `/Scrinium`.

## Options

Pass a `DashboardOptions` to `AddScriniumAdminDashboard`:

| Property | Default | Meaning |
|---|---|---|
| `BasePath` | `"Scrinium"` | Path where the dashboard is served (`/Scrinium`, `/admin/db`, …). Leading, trailing and repeated `/` are normalized away; **empty** mounts it on the application root — what an application dedicated to the dashboard wants, and a collision with the pages of any other. |
| `AuthFilters` | `[LocalRequestsOnlyAuthFilter]` | Filters that must **all** pass to access the dashboard. |
| `AppPath` | `"/"` | Target of the back link to your app shown in the UI: a **relative path**, or an **absolute `http`/`https` URL**. Any other URL scheme, and any control character, is refused at registration with an `ArgumentException`, since the value renders as the `href` of the link. Set `null` to hide the link. |

```csharp
builder.Services.AddScriniumAdminDashboard(new DashboardOptions
{
    BasePath = "admin/scrinium",
    AuthFilters = [new AdminOnlyAuthFilter()]
});
```

## Access control

Access is governed by `IDashboardAuthFilter`s — **every** configured filter must authorize the
request, and the first one denying it refuses the access:

```csharp
public interface IDashboardAuthFilter
{
    Task<bool> AuthorizeAsync(HttpContext? context);
}
```

The default `LocalRequestsOnlyAuthFilter` authorizes a request only when it reaches the application
**directly** from the host running it: a loopback or local-address connection — the IPv4-mapped IPv6
forms included — carrying no forwarding header. A request bringing `Forwarded`, `X-Real-IP`, or the
`For`/`Host`/`Prefix`/`Proto` members of the `X-Forwarded-*` and `X-Original-*` families is denied
whatever its connection address, because a proxy makes that address its own: without this an
application behind a reverse proxy on the same host would authorize every client the proxy serves.

That also means the default filter **cannot** authorize a proxied deployment, not even a legitimate
one: identifying the client is beyond what an address can do there. Add your own filter for real
deployments:

```csharp
public sealed class AdminOnlyAuthFilter : IDashboardAuthFilter
{
    public Task<bool> AuthorizeAsync(HttpContext? context) =>
        Task.FromResult(context?.User.IsInRole("Admin") == true);
}
```

An **empty** filter list leaves the dashboard unrestricted: an application whose access is already
decided elsewhere — by the endpoint hosting it, or by its own authentication — declares it emptying
the list, instead of configuring a filter allowing everyone.

> **Warning.** The dashboard can start migrations and exposes internal state. The default filter only
> allows direct local requests; if you change `AuthFilters` to expose it, gate it behind real
> authentication.
> A proxy that forwards without adding any header is indistinguishable from a direct client, so on
> that setup the default filter authorizes what the proxy serves: configure a filter of your own.

State-changing requests are also antiforgery-protected: the migration start and the missing origin
references removal handlers validate the ASP.NET Core antiforgery token — sent by the dashboard's own
script as a request header — so a cross-site page can't drive them through an authorized browser.

Every dashboard response denies storing and content type sniffing (`Cache-Control: no-store`,
`X-Content-Type-Options: nosniff`), and the page also denies framing and any foreign content source
(`X-Frame-Options: DENY` and a `default-src 'none'` content security policy), which it can afford
being entirely first party. The page carries `Cache-Control: no-cache, no-store` instead: it renders
the antiforgery token, and a response carrying one is denied both by the framework anyway —
declaring both leaves it nothing to override.

**Throttling is yours.** The dashboard endpoints run at the rate your pipeline allows: a status poll
queries every db context, a migration start — dry run included — scans every migrated collection, and
a missing origin references scan reads every referenced id of a collection. A library can't register
the rate limiter, an application-wide middleware; add yours if the dashboard is reachable beyond a
trusted operator. Migration starts are already serialized per db context: one won't start while
another owner holds the [db context lock](Db-context-lock).

## What it shows

Each registered [database context](DbContext-and-engine) is a card, ordered by what it answers.

- The **header** carries the context identifier and its status badge.
- An **operations block**, right under it and always visible, carries everything that happens on
  that context: the operation in progress — whatever kind — with its own detail, and the history
  below it. Nothing that runs is behind a collapsed section, so you never have to go looking for it.
  *Latest operations* shows the most recent ones; *Show all* expands to every operation the context
  ran, loading the older ones one page at a time on request, so the polled status keeps carrying the
  latest ones alone whatever the history size. The operation in progress carries an **Abort**
  control, behind a confirmation: once asked, the block says so until the operation closes — see
  [Aborting a migration](Migrations#aborting-a-migration). The handler refuses a request for any
  operation other than the open one of the context with a live lease.
- A **Migrations** section: what a start executes, the *Stop at first error* and *Rewrite deprecated
  schemas* options applying to both buttons, **Start migration** and **Dry run**, and an *Advanced*
  block carrying the *Lock lease duration* — see below.
- A **Model schemas**, a **Document structures** and a **Missing origin references** section —
  each detailed below.
- A [read-only](Read-only-access) context renders with a *Read-only* badge and without the operations
  block or the migrations section; its counting and scanning sections work, since counting and
  scanning are reads and the structures come from the maps — only the write they offer, the
  references repair, isn't available there.

The status and start endpoints are page handlers polled by the dashboard's own script.

### The operations history

The operations collection holds every kind of operation a context runs, so the history reads it as
it is stored, without filtering by type:

| Kind | What its entry shows |
|---|---|
| Migration | Its status, a badge per option it was started with, how and when it closed (*completed*, *failed* or *cancelled*, with the closing instant), the reason of a failed one, and its logs — the document migration ones listing the failing documents with id and error; a log still *executing* on a closed operation renders as *interrupted*, and the operations stored with two entries per index step render one. An aborted operation reads *aborted*, with the instant it was asked. |
| References repair | Its status, how and when it closed, the reason of a failed one, the collection it repairs, and the state of each reference path it was started with — a path still *executing* on a closed operation renders as *interrupted*. |
| Seed | The instant it happened. A seeding records nothing else: the document is written only when a seed succeeds, so its existence is the whole fact. |

Static assets are bundled in the package — no external client libraries or CDNs.

## Starting a migration: the lock lease duration

Every start claims the [db context lock](Db-context-lock), and the *Advanced* section chooses the
**lease duration** of that claim, in minutes — defaulted to `ResourceLock.DefaultLeaseDuration`
(10 minutes), accepted up to 24 hours (`IndexModel.MaxLockLeaseDurationMinutes`).

What the duration covers — the death of this instance and the queue pickup window, never the
migration itself — is explained on [[Db context lock]].

The start handler validates the value server side, so a request bypassing the control gains nothing:
a missing, non-positive or over-maximum duration is rejected with an error the card renders in its
feedback line, and nothing starts.

The same duration is claimed by a [references repair](#missing-origin-references-repairing-dangling-references)
started from the card: the kinds share the db context lock, so one runs at a time.

The start controls — including this one, and the repair ones — are disabled while an operation is in
progress, or while an [exclusive access](Exclusive-access) is running in this process. "In progress"
is **not** the operation status alone: the dashboard reports one as running only when an open
operation is paired with a live db context lock lease. An operation left open by a dead instance
therefore keeps the controls enabled, which matters because starting any operation is what closes
those orphaned ones (as *cancelled* or *failed*, per [[Migrations]]) — of every kind, since a claim
only succeeds when nobody live holds the lock. Cancelled operations get their own badge in the
history, with their closing instant: *aborted* on a request, or *cancelled* when they never executed;
one stored without the instant is marked *cancelled before executing*.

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
| *of the above, on the deprecated schema id element* | How many of the counted documents carry their schema id in the deprecated `_m` element instead of `_s` — see [[Versioned schemas]]. |

Every non-zero count outside the *current* rows is what a [migration](Migrations) rewrites.

That last row is **not an addend** of the column. The count reads the schema id from `_s` or from
`_m`, so a document written under the previous name is already counted above, under its own schema
id; the row says how many of them are, and the *Rewrite deprecated schemas* option of a migration
start has to bring those onto the current name too, whatever schema id they carry. The count matches
the element at the **root** of a document, which tells the whole document: a root carrying `_s` was
written whole by a version writing it, its sub-documents included.

Both counts run on the same request and fail together: an [exclusive access](Exclusive-access)
denying the collection between them reports it unavailable, rather than rendering a count you would
read as complete.

Expanding the section sizes each collection from its metadata, at constant cost, and shows the size
next to the collection name. Counting by schema id is a separate button, one collection at a time.

> **Warning.** MongoDB serves the per-schema grouping with a full collection scan — an index on the
> schema id element does not change that — so its cost grows with the collection. The collection size
> shown next to the button tells you what a count is about to read.

The same counts are available in code on every repository, outside the dashboard, together with a
migration restricted to the documents on the deprecated element alone: see [[Repositories]].

## Document structures: how a document looks

Each collection renders the shape of its documents: one structure per registered model map schema of
the concrete model types it stores — the *current* one, and every *deprecated* one still shaping the
documents written while it was active. A structure opens with the schema id element carrying its own
id, and lists the elements the schema writes, in the order it writes them, expanding every
sub-document:

```
_s: 3a1f…order          Order   current
_id: String
Owner: User             reference
    _s: 3f2c…user-summary   User   current
    _id: String
    DisplayName: String
```

You read at once what MongoDB holds: element names, nesting, and the denormalized data each document
carries.

| Mark | Meaning |
|---|---|
| *reference* | The element carries the [summary](References-and-denormalization) of a referenced document: the elements below it are denormalized copies, rewritten in every document carrying them when the referenced document changes them. |
| *external* | No repository of this context handles the referenced model, so its documents are saved on the context owning them: [dependency updates](Background-tasks) refresh this summary only when the change is applied by an application hosting both contexts. |
| *not propagated* | An unknown document key sits in the element's path — a dictionary written with its keys as element names — which the [dependency-update task](Background-tasks) can't address with a filter: it skips it. |
| *cycle* | The structure repeats one already expanded above it, naming the schema it repeats: documents nest it as deep as their data goes. |

The containers of an element render one symbol each: `[]` an array (a list of references reads
`Members[]: User`), `{}` a dictionary written with its keys as element names. The extra elements bag
isn't listed: it carries no element of its own, it collects the ones no member maps.

A sub-document is written by the **concrete** type its element receives, whatever the declared one, so
an element declaring a type with derived ones renders a structure for each of them — every serialized
model type has a [model map](Model-mapping), so the alternatives are all there. Documents also carry
their type discriminator when their concrete type differs from the declared one.

The whole section reads the maps, and nothing else: no query runs to render it, on any context.

## Missing origin references: repairing dangling references

Each collection can be scanned for [references](References-and-denormalization) whose **origin
document doesn't exist anymore** — deleted, or never created by a flow that persisted the referencing
document alone. The scan runs on request, one collection at a time, and renders one row per reference
element path:

| Column | Meaning |
|---|---|
| *Reference path* | The element path of the reference, as the documents nest it (`Owner`, `Blog.LastPost`, …). |
| *Origin collection* | The collection the referenced ids were verified against — resolved from the reference serializer, sources on a child db context included. |
| *Missing origins* | How many distinct referenced ids have no origin document. Expanding the count lists them; the listing is capped (100 ids per path), the count is always complete. |
| *Referencing documents* | How many documents carry at least one of the listed missing origin ids — a lower bound (`≥`) when the listing is capped. Expanding the count lists their ids, capped the same way: the documents a repair would touch. |
| *On origin delete* | What the mapping declares the deletion of an origin document does to the documents referencing it — the policy a repair of this path follows by default. |
| *Repair with* | What to apply to this path, preselected on that policy and changeable before confirming. |

Null references are never reported: they address no origin document. Reference paths the scan
**can't verify** are listed apart, tagged *unverifiable*: a dictionary written with its keys as
element names, a fixed array position in the path (an `ArrayOfArrays` dictionary value), or an origin
repository that doesn't resolve on the current scope. Their references are not scanned, and a removal
leaves them untouched.

On writable repositories, **Fix** and **Dry run** start the repair of that collection as an
[operation](#the-operations-history), claiming the db context lock with the lease duration of the
migrations section and reporting in the operations block like any other one: the plan is readable the
moment it opens, and each path advances through it. Only the chosen action per path travels — the
repair scans the collection again server side, and never trusts the rendered listing.

What each action does is declared by `OriginDeleteMode`, and explained on
[[References and denormalization]]: *Keep the reference* leaves the path alone, and doesn't even scan
it; *Remove the reference* pulls an array item out of its array and sets any other reference to null;
*Delete the document* deletes the referencing documents through a domain delete, so they propagate
their own reference policies in turn. The confirmation names the paths whose documents get deleted.

The handler rejects read-only repositories also when the request doesn't come from the page, and
refuses a mode that isn't one of the origin delete modes, an empty path list, or a lease duration
outside the accepted range.

> **Warning.** The scan reads **every referenced id** of the collection — one aggregation per
> reference path, plus the existence checks on the origin collections — so its cost grows with the
> collection and its references. Like the schema ids count, it belongs to on-demand diagnostics.

The same scan and repair are available in code on every repository, outside the dashboard: see
[[Repositories]].

---

Next: [[Migrations]] for what the dashboard runs, or [[Startup and configuration]] for the rest of the
setup.
