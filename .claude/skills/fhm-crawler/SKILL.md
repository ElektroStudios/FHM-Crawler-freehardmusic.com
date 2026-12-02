---
name: fhm-crawler
description: Maintain FHM Crawler, the VB.NET .NET Framework 4.8 Windows desktop application. Use for API review, SearchQuery and AlbumInfo contracts, offline HTML/XML parsing tests, session lifecycle, cancellation, WinForms themes, ListView rendering, CSV, dependencies, builds and releases. Usar para cambios, auditorías, pruebas, documentación y regresiones de FHM Crawler.
---
# FHM Crawler maintenance

## Required workflow
1. Inspect the actual working tree, pending changes, project files and applicable user constraints. The snapshot and historical lessons below are orientation, not permission to overwrite newer code. Do not fetch/reset or replace a user's uncommitted changes. Prefer the latest user-provided base when requested.
2. Read [coding standards](references/coding-standards.md) completely before writing code, and [repository and standards](references/repository-and-standards.md) to identify real targets, dependencies and compile registration.
3. Read the relevant references before modifying their subsystem:
   - [Crawler API and parsing](references/crawler-api-and-parsing.md): model contracts, query validation, pagination, HTML/XML, query strings.
   - [Session, cancellation and ownership](references/session-and-lifecycle.md): authorized session use, context, concurrency, failures and disposal.
   - [UI, sorting and export](references/ui-and-export.md): search modes, progress, data sources and CSV.
   - [Theming and native rendering](references/theming-and-rendering.md): palette, ListView drawing, scrollbars, redraw suspension and Win32.
   - [Testing and verification](references/testing-and-verification.md): offline fixtures, MSTest and Windows verification.
   - [Historical lessons and regression risks](references/lessons-and-regressions.md): consult before changes to any affected behavior.
   - [Delivery and release](references/delivery-and-release.md): project registration, versioning, CI, packaging and Git.
4. Identify impacted callers, public and protected members, docs, existing tests and designer resources before editing. Preserve complete XML documentation and public extension points. Add a failing regression test where practical, then make the smallest coherent fix; never regress the accepted API merge or visual design.
5. Keep all work within authorized, lawful use. Use synthetic offline fixtures, not a real account, actual download URLs, credentials or live crawling. Do not bypass authentication, access controls, rate limits, copyright restrictions or site policies. Do not introduce download automation or expand collection scope as incidental maintenance.
6. Validate actual build and test outcomes if permitted and tools are available. Honor static-only requests; distinguish source inspection, cross-platform approximations, Windows runtime and visual verification. Never invent passing results.

## Definition of done
- Scope and actual repository configuration respected, public API and documentation retained, no obsolete files re-registered or foreign project rules imported.
- Relevant tests and callers updated; deterministic cleanup, thread affinity and cancellation reviewed; no secrets or real session data in code, fixtures, logs or output.
- New handwritten source included in the classic project and resources correctly registered; no unauthorized designer or dependency changes.
- Actual checks and limitations reported in Spanish; repository text and code in English. Use English commit title/body when delivering code changes; user controls commits and releases. Synchronize version and changelog only as required by the task.
