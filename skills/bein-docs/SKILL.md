---
name: bein-docs
description: Create, update, or review BEIN ERP user guides and API documentation for docs.beinsystems.az using verified application behavior and the established docs standard. Use when ERP help links or documentation need to change; keep internal engineering records in their owning repository.
---

# BEIN documentation

The canonical public documentation project is `/home/ali/Projects/docs`, published
at `https://docs.beinsystems.az`. Discover the existing checkout if this path is
unavailable; do not create another docs site in ERP frontend `public/`.

Read the docs project's `AGENTS.md` and [documentation standard](../../internal/documentation-standard.md).
Those versioned files own the writing, page, navigation, media and verification
rules. Follow the affected application repository's instructions for code edits.

## Choose the right owner

- User task/screen: update the matching page under `docs/user-guide/`.
- API integration: update the existing resource page under `docs/api/` or
  `docs/modules/`; use `internal/resource-page-template.md` and API rules.
- Architecture, implementation evidence or agent workflow: keep it in `internal/`
  or the owning application repository. Do not publish internal instructions as
  a user guide.

## Write from evidence

Trace the current menu/metadata and real frontend flow, then inspect the relevant
backend action, validation and presenter for results and correction constraints.
Reuse the existing page and URL. Distinguish local behavior from the deployed
version, and avoid describing unverified options or generic ERP assumptions.

User guides explain one real screen/document in Azerbaijani, with exact visible
names and the established `İstifadə qaydası`, `Lüğət`, `FAQ` sections. Describe
the start, necessary inputs, save versus confirm, observable result and correction
path. Put related guide links in the appropriate step. Keep API keys/endpoints
out of ordinary user instructions.

Use real, privacy-safe system screenshots when available. Follow the canonical
media paths and distinguish missing-media markers from actual captures; do not
create fake screens or empty image files. Never publish real customer data or
credentials to illustrate a task.

For an ERP info button, link directly to the corresponding public docs URL in
a new tab. Preserve the draft and existing authorization. Keep tours concise
and in the shared product tour mechanism instead of duplicating the full guide.

## Verify and hand off

Run `npm run check` in the docs project. For changed application links, run the
appropriate focused tests/build and verify the visible link. Use a local preview
to inspect the article and report it separately from public deployment.

Inspect README and the real release workflow before publishing. A master push
deploys this project; writing a guide does not authorize publication or direct
cluster changes. Apply existing user authorization without asking twice. When
not authorized, complete and verify the source change and state that it is not
yet published. When publishing is authorized, verify the new text at the actual
domain; HTTP 200 from an old article is insufficient.
