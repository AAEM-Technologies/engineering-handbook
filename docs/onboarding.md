# Onboarding — Employees & Contractors

Welcome to AAEM Technologies. This page gets you from zero to your first merged pull request.

## 1. Access checklist (owner completes)

- [ ] Added to GitHub org `AAEM-Technologies` (team: `developers` or `contractors`)
- [ ] 2FA enabled on your GitHub account (required by the org)
- [ ] Added to Confluence + Jira (aaemtechnologies.atlassian.net)
- [ ] Firebase access: **dev projects only** unless approved for prod
- [ ] Contractor agreement with IP assignment signed

## 2. Read first

1. [Engineering Handbook README](../README.md)
2. [Architecture overview](architecture/overview.md)
3. [ADR index](adr/README.md) — skim titles; read any for the project you're joining
4. The project's own `README.md` and `docs/` folder

## 3. Ways of working

- **Branches:** `feature/<jira-key>-short-name`, `fix/<jira-key>-short-name`. Never commit to `main` directly.
- **Commits:** short imperative summary, e.g. `Add vendor approve button (RP-42)`.
- **Pull requests:** small, linked to a Jira ticket, preview URL checked before requesting review.
- **Decisions:** if your change makes a hard-to-reverse or cross-project choice, add an ADR in the same PR.
- **Docs:** if behaviour, setup or architecture changes, update `docs/` in the same PR.

## 4. Secrets — non-negotiable

- Never commit service-account keys, API tokens or `.env` files. Firebase **web config** keys are fine.
- Secrets live in GitHub Actions secrets or the Firebase/Cloudflare consoles only.
- If you commit a secret by accident: tell the owner immediately so the key is revoked.

## 5. Offboarding (owner completes)

- [ ] Remove from GitHub org, Confluence/Jira, Firebase projects
- [ ] Rotate any shared tokens the person had access to
