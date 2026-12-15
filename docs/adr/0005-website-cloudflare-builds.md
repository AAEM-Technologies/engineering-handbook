# ADR-0005: Marketing website — deploy with Cloudflare Pages builds

- **Status:** Accepted
- **Date:** 2026-12-15
- **Decider(s):** Syed
- **Related:** ADR-0002, ADR-0003 (this is an exception to it), Jira AAEM-16

## Context

ADR-0003 says every project builds and deploys with GitHub Actions. The marketing website never had a workflow:
it was deployed by Cloudflare Pages' own GitHub integration. That link broke when the repo moved to the
organization, so the site stopped updating. It is a static site with no database and no dev/prod split.

## Options considered

1. **GitHub Actions + wrangler** — matches ADR-0003, but needs a workflow and a Cloudflare API token stored in the repo.
2. **Cloudflare Pages builds** — no workflow or stored token; preview URLs for branches. Capped at 500 builds/month.

## Decision

We will **deploy `aaem-website` with Cloudflare Pages builds** on every push to `main`, because it is the simplest
option for a static site and stores no deploy secret. ADR-0003 still applies to Firebase apps.

## Consequences

- **Positive:** nothing to maintain; no Cloudflare secret in GitHub.
- **Negative / trade-offs:** two deployment methods across the company; no automated tests before a deploy.
- **Follow-ups:** delete the old `aaem-technologies-website` Pages project once it is no longer needed as a backup.

## Revisit when

The website needs automated tests before deploying, or nears 500 builds a month.
