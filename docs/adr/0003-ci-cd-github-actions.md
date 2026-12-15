# ADR-0003: CI/CD with GitHub Actions and separate dev/prod Firebase projects

- **Status:** Accepted
- **Date:** 2026-12-02
- **Decider(s):** Syed
- **Related:** ADR-0001, ADR-0002, ADR-0005 (exception for the marketing website)

## Context

Deployments were manual from a developer laptop. There was no automated build/test, no preview
environment, and only one Firebase project — so testing could touch live pilot data.

## Options considered

1. **Manual deploys** — no setup, but error-prone and not repeatable by contractors.
2. **Hosting provider's built-in builds** (Cloudflare Pages builds) — simple, but 500 builds/month cap and provider lock-in.
3. **GitHub Actions builds and deploys** — host-agnostic, free minutes for small teams, one place for all pipelines.

## Decision

We will **build, test and deploy with GitHub Actions**, and every Firebase app gets **two Firebase projects**:
`<app>-dev` and `<app>-prod`.

| Trigger | Action |
|---|---|
| Pull request | Lint, test, build → deploy to a Firebase **preview channel** (temporary URL) |
| Merge to `main` | Deploy to **dev** project |
| Git tag `v*` or manual run | Deploy to **prod** project, including Firestore rules and indexes |

Deploy credentials: prefer **Workload Identity Federation** over a stored service-account JSON key.

## Consequences

- **Positive:** every change is built and previewed; prod deploys are deliberate; contractors can ship without laptop access.
- **Negative:** workflow files and two Firebase projects per app to maintain.
- **Follow-ups:** write workflows for Rewards Pilot; create `aaem-rewards-dev` / `aaem-rewards-prod`; remove local deploy credentials.

## Revisit when

Builds exceed the GitHub Actions free minutes, or a client requires Azure DevOps.
