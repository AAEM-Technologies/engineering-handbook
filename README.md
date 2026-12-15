# AAEM Technologies — Engineering Handbook

The single source of truth for **how AAEM builds software**: architecture decisions, standards, and onboarding for employees and contractors.

> Project-specific docs live in each project's own repo under `/docs`.
> Business docs (proposals, client notes, policies) live in Confluence.

## Where things live

| What | Where |
|---|---|
| Company-wide technical decisions (ADRs) | This repo → [`docs/adr/`](docs/adr/) |
| Company-wide architecture | This repo → [`docs/architecture/overview.md`](docs/architecture/overview.md) |
| Onboarding & ways of working | This repo → [`docs/onboarding.md`](docs/onboarding.md) |
| Project architecture, ADRs, runbooks | `<project-repo>/docs/` |
| Proposals, client notes, policies, HR | Confluence (aaemtechnologies.atlassian.net) |
| Tasks & sprints | Jira |

## Repositories

| Repo | Purpose | Hosting |
|---|---|---|
| [`AAEM-Technologies/engineering-handbook`](https://github.com/AAEM-Technologies/engineering-handbook) | This handbook | — |
| [`AAEM-Technologies/aaem-website`](https://github.com/AAEM-Technologies/aaem-website) | Marketing website (aaemtechnologies.com) | Cloudflare Pages |
| [`AAEM-Technologies/aaem-loyalty`](https://github.com/AAEM-Technologies/aaem-loyalty) (private) | Rewards Pilot loyalty PWA (rewards.aaemtechnologies.com) | Cloudflare Pages for now; moving to Firebase Hosting ([ADR-0002](docs/adr/0002-hosting-strategy.md)) |

_Update this table whenever a repo is added._

## Decision records (ADRs)

See the [ADR index](docs/adr/README.md). Write a new ADR whenever you make a decision that is
hard to reverse, affects more than one project, or someone will later ask "why did we do it this way?".
