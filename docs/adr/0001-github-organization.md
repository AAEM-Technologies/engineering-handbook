# ADR-0001: Use a GitHub Organization for all AAEM code

- **Status:** Accepted
- **Date:** 2026-12-02
- **Decider(s):** Syed
- **Related:** ADR-0003

## Context

AAEM's projects (the marketing website and Rewards Pilot) started in a personal GitHub account.
As the company takes on clients, contractors and employees, code must be owned by the business,
access must be grantable and revocable per person, and repos must not depend on one personal login.

## Options considered

1. **Keep repos in the personal account** — zero effort, but code is tied to one person and access control is per-repo collaborator only.
2. **A second GitHub user account for AAEM** — shared login, no teams, poor security.
3. **A GitHub Organization (`AAEM-Technologies`)** — free, owned by a personal account, supports teams and org-wide security settings.

## Decision

We will **host all AAEM code in the `AAEM-Technologies` GitHub Organization**. It is a separate organization,
owned by the `aaemtechnologies` user account (corrected 2026-12-15: that account was not converted).
Ownership is set to "personal account" until the Pty Ltd is registered, then switched to business ownership.

## Consequences

- **Positive:** one place for all code; contractors get org/team access and lose it in one click; org-wide 2FA.
- **Negative:** GitHub Actions and installed apps (Cloudflare) had to be re-enabled/re-installed after the repos moved.
- **Follow-ups:**
  - Require 2FA for all members.
  - Protect `main` (PR required, no force push) — may need a paid plan for private repos.
  - Switch org ownership to the business once AAEM Technologies Pty Ltd is registered.

## Revisit when

A second permanent developer joins (consider GitHub Team plan for branch protection on private repos and required reviewers).
