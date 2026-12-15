# Architecture Decision Records (ADRs)

An ADR is a short, one-page record of **one decision**: the context, what we chose, and the consequences.
They are never deleted — if a decision changes, write a new ADR and mark the old one `Superseded by ADR-XXXX`.

## How to add one

1. Copy [`0000-template.md`](0000-template.md) to `NNNN-short-title.md` (next number, kebab-case).
2. Fill it in. Keep it to one page.
3. Open a pull request. Merging it = the decision is accepted.
4. Add it to the index below.

## Index

| # | Title | Status | Date |
|---|---|---|---|
| [0001](0001-github-organization.md) | Use a GitHub Organization for all AAEM code | Accepted | 2026-12-02 |
| [0002](0002-hosting-strategy.md) | Hosting: Firebase Hosting for Firebase apps, Cloudflare Pages for static sites | Accepted | 2026-12-02 |
| [0003](0003-ci-cd-github-actions.md) | CI/CD with GitHub Actions and separate dev/prod Firebase projects | Accepted | 2026-12-02 |
| [0004](0004-documentation-strategy.md) | Docs-as-code in repos, business docs in Confluence | Accepted | 2026-12-02 |
| [0005](0005-website-cloudflare-builds.md) | Marketing website: deploy with Cloudflare Pages builds | Accepted | 2026-12-15 |

## Statuses

`Proposed` → `Accepted` → (`Deprecated` | `Superseded by ADR-XXXX`)
