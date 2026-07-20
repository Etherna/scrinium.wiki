# MongODM Wiki

This repository is the **GitHub wiki** for [MongODM](https://github.com/Etherna/mongodm) — the
Object-Documental Mapper for MongoDB on .NET. It is the user-facing documentation: what MongODM
is, how to install and configure it, and how to use every feature with concrete, working examples.
It contains **only Markdown content**, no source code. Published at
<https://github.com/Etherna/mongodm/wiki>; the repo is `https://github.com/Etherna/mongodm.wiki.git`,
default branch `master`.

## Source of truth

The **code is the source of truth**, this wiki follows it. Never document an API from memory or from
an older wiki page — every statement, signature, option and code sample must be verified against the
actual MongODM source before writing it.

- The MongODM repo is checked out next to this one: `../mongodm`. It changes continuously (0.25.0 is
  in active development), so a **frozen snapshot** of it lives in `.reference/mongodm-snapshot/`
  (git-ignored, never published). Read from the snapshot for a stable reference while writing; see
  `.reference/README.md` for its exact commit and how to refresh it.
- When the snapshot is refreshed, reconcile the pages touching the changed areas.

## Documented version

The wiki documents **MongODM 0.25.0** — the first supported release. This is the API of the current
`dev` branch (scoped `DbContext` over a singleton `DbContextEngine`, `MapRegistry`, member-level
saves, per-scope identity map, source repositories; no `DbCache`). Do **not** document pre-0.25.0
APIs (`DbCache`, `SchemaRegister.AddModelMapsSchema`, `ICollectionRepository`, the `<TModelBase>`
generic on `AddMongODMWithHangfire`, the standalone `ExecutionContext` package). There is no
"upgrading" guide yet — it will be added when a release supersedes 0.25.0.

State the version once, near the top of `Home`, not on every page.

## How a GitHub wiki works

- Each `.md` file at the repo root is one page. The filename is the page identity: hyphens render as
  spaces (`First-steps.md` → page "First steps"). Use **kebab-case filenames**, **Sentence-case titles**.
- Internal links use `[[Page title]]` for a full-title link, and standard Markdown
  `[custom text](Page-title-slug)` (slug = filename without `.md`, e.g. `DbContext-and-engine`) when
  the link text must differ. **Avoid the piped `[[a|b]]` form** — its argument order is ambiguous
  across wiki renderers. A link whose target page does not exist yet renders but 404s — only link to
  pages that exist, or that this change creates.
- `Home.md` is the landing page. `_Sidebar.md` (navigation, shown on every page) and `_Footer.md` are
  special reserved pages — keep the sidebar in sync with the pages that actually exist.
- Images live under `img/` and are embedded with `[[img/<folder>/<file>.png]]`. For schematic diagrams
  prefer inline **Mermaid** fenced blocks (```` ```mermaid ````), which GitHub renders natively and keep
  the diagram in the page source; reserve exported `img/` assets (authored with
  <https://www.diagrams.net/>) for rich graphics Mermaid can't express.
- No page front-matter, no folders for content pages (keep the tree flat); GitHub renders standard
  GitHub-Flavored Markdown.

## Structure & navigation

Pages are grouped into these sidebar sections (a page belongs to exactly one):

1. **Getting started** — Home, Packages and feeds, First steps, Startup and configuration
2. **Core concepts** — Architecture overview, Domain models, DbContext and engine, Repositories
3. **Working with data** — CRUD operations, Querying, Change tracking and saving, Transactions
4. **Serialization & mapping** — Model mapping, Versioned schemas, References and denormalization, Custom serializers
5. **Operations & maintenance** — Migrations, Database seeding, Background tasks, Admin dashboard, Indexes
6. **Advanced & reference** — Execution contexts, Exclusive access, Best practices and pitfalls, Exceptions reference

When adding a page, place it in the right section, add it to `_Sidebar.md`, and cross-link it from
related pages. Prefer one well-scoped page over a sprawling one; link liberally with `[[...]]`.

## Writing style

- **Audience**: .NET developers using MongODM in an ASP.NET Core app. Assume C# and basic MongoDB
  knowledge; do not re-explain the MongoDB C# driver — link to its docs for driver-level detail.
- **Tone**: schematic and modern. Lead each page with a one-sentence statement of what it covers.
  Prefer short sections, tables for options/enums, fenced ` ```csharp ` blocks, and callouts
  (`> **Note**`, `> **Warning**`) for gotchas. Cut prose that doesn't help the reader act.
- **Examples must compile** against the documented version. Prefer real, minimal snippets grounded in
  `samples/AspNetCoreSample` or the integration tests. Omit the LGPL license header from snippets
  (it's boilerplate), but keep code otherwise faithful.
- **Never name or reference the Etherna consumer services** (index, sso, gateway, credit, beehive) or
  their types in published pages. Their code is a private research aid (`.reference/service-usage/`)
  for real-world patterns — adapt the pattern and present it with neutral example types (the running
  `Cat`/`Cats` domain, or plain `User`/`Order`/`Team`). Examples may be *inspired* by them, never
  *attributed* to them. This does not touch the library's own org/driver: `Etherna.MongoDB.*`,
  `Etherna.MongODM.*` and `github.com/Etherna/mongodm` are correct and stay.
- **Namespaces**: MongODM uses the Etherna MongoDB driver fork — types are `Etherna.MongoDB.*` and
  `Etherna.MongODM.*`. Never show `MongoDB.*` (official driver) namespaces.
- American English. Second person ("you configure…"). Keep terminology consistent with the code
  (`DbContext`, `DbContextEngine`, `Repository`, `MapRegistry`, `IModelMapsCollector`, schema id…).

## Maintenance workflow

- One logical change per commit; commit messages read as the team's own work. **Never reference AI
  agents or assistants** in commits or content — no agent names, no "generated/assisted by" notes,
  no `Co-Authored-By` agent trailers.
- Keep `_Sidebar.md` and cross-links consistent when adding, renaming or removing pages. Renaming a
  file changes its URL — update every `[[...]]` and `[...](slug)` reference to it.
- Do not commit `.reference/`, `.idea/` or `.vs/` (git-ignored).

## Issue tracker

MongODM issues are tracked in Jira project **MODM** (<https://etherna.atlassian.net/projects/MODM>).
Reference issue ids (`MODM-<id>`) when a feature or limitation is tied to one, as the code and its
`AGENTS.md` do.
