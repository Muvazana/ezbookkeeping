# Documentation

Back to [internals](README.md).

Rules for keeping this `docs/` tree concise, honest, and easy to maintain.

## Where a page belongs

- `docs/internals/`: project definition, roadmap index, repository boundaries, verification, design direction, performance budgets, and design handoff. Numbered `NN_topic.md`.
- `docs/operations/`: maintainer runbooks (change flow, local dev, backup/restore contract, release flow). Numbered `NN_topic.md`.
- `docs/user/`: end-user guide stubs and docs in the product's voice.

## Page rules

- Start with a back-link (`Back to [internals](README.md).` or equivalent).
- One topic per page. Leave unnumbered gaps rather than creating empty placeholder pages.
- Mark unknown or unverified items explicitly as `TBD`.
- Prefer tables and concise statements over prose.
- Do not include session-specific notes, personal local paths, server hostnames, credentials, or real financial data.
- Rewrite a page when a fact or decision changes; do not append a second account.

## What not to document

- Do not copy code that readers can inspect directly; link to source paths instead.
- Do not duplicate the GitHub issue task lists in `01_roadmap.md`; link to [issue #1](https://github.com/Muvazana/ezbookkeeping/issues/1).
- Do not commit raster PNG exports into git; keep them inside `docs/internals/design/_export/` (git-ignored) and attach previews to GitHub PRs when needed.

## Decisions

A decision is a table row with `Decision`, `Reason`, `Date`, and `Status`:

| Status | Means |
| :--- | :--- |
| `proposed` | Drafted for owner review (not yet approved) |
| `accepted` | Confirmed by the owner |
| `open` | Not decided yet; options need discussion |
| `superseded` | Replaced by a newer row or updated wording |
