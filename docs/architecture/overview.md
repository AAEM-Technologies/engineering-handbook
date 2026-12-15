# AAEM Technologies — Architecture Overview

_Last updated: 2026-12-15. Diagrams are Mermaid and render on GitHub; edit them as text._

## Platform today

What is running now, checked against GitHub, Cloudflare and Firebase on 2026-12-15.

```mermaid
flowchart TB
    dev([Developer / Contractor])

    subgraph GH ["GitHub org: AAEM-Technologies"]
        rweb[aaem-website<br/>public]
        rloy[aaem-loyalty<br/>private]
        rbook[engineering-handbook<br/>public, docs only]
    end

    subgraph CF ["Cloudflare: DNS + SSL + Pages"]
        web[Pages: aaem-website<br/>aaemtechnologies.com]
        loy[Pages: loyalty-rewards<br/>rewards.aaemtechnologies.com]
    end

    subgraph FB ["Firebase: rewards-pilot (one project, live data)"]
        fs[(Firestore<br/>customers, vendors, transactions)]
        auth[Firebase Auth<br/>shop staff and owners]
    end

    dev -->|pull request| rweb
    dev -->|push| rloy
    dev -->|pull request| rbook
    rweb -->|Cloudflare builds<br/>on merge to main| web
    dev ==>|manual upload| loy
    dev ==>|rules published by hand| fs

    visitors([Website visitors]) --> web
    shop([Customers and shop staff]) --> loy
    loy -.->|from the browser| fs
    loy -.->|staff sign-in| auth
```

Thick arrows are manual steps. Dotted arrows are calls the app makes from the user's browser; there is no AAEM server in between.

| Part | Source | How it deploys | Data |
|---|---|---|---|
| Marketing website | `aaem-website` | Automatic on merge to `main`; each branch gets a preview URL ([ADR-0005](../adr/0005-website-cloudflare-builds.md)) | None |
| Rewards Pilot | `aaem-loyalty` | Manual upload to Cloudflare Pages, not linked to the repo | Firestore + Firebase Auth |
| Firestore rules | `firestore.rules` in `aaem-loyalty` | Published by hand in the Firebase console; keep the file and the console the same | — |

**Known gaps**

- GitHub Actions is not used yet.
- Rewards Pilot has no test environment: its one Firebase project holds live pilot data.
- `main` is protected on the two public repos only. GitHub needs a paid plan to enforce it on `aaem-loyalty`.

## Target platform

Where Firebase apps are heading ([ADR-0002](../adr/0002-hosting-strategy.md), [ADR-0003](../adr/0003-ci-cd-github-actions.md)). The move is tracked in Jira RP-1. The marketing website stays as it is today.

```mermaid
flowchart TB
    dev([Developer / Contractor]) -->|pull request| gh[GitHub org<br/>AAEM-Technologies]
    gh --> gha[GitHub Actions<br/>build, test, deploy]

    subgraph CF [Cloudflare]
        dns[DNS + SSL<br/>aaemtechnologies.com]
        web[Cloudflare Pages<br/>marketing website]
    end

    subgraph FB ["Firebase: separate dev and prod projects per app"]
        host[Firebase Hosting<br/>Angular PWA]
        fs[(Firestore)]
        auth[Firebase Auth]
    end

    gh -->|Cloudflare builds<br/>on merge to main| web
    gha -->|firebase deploy| host
    gha -->|rules and indexes| fs
    users([Customers and shops]) --> dns
    dns --> web
    dns -->|app subdomain| host
    host -.->|from the browser| fs
    host -.->|sign-in| auth
```

## Deployment flow (Firebase apps)

_Target: these workflows do not exist yet (Jira RP-1 and AAEM-15)._

```mermaid
flowchart LR
    pr[Pull request] --> ci[Lint · test · build]
    ci --> prev[Preview channel<br/>temporary URL]
    main[Merge to main] --> devp[Deploy to<br/>app-dev]
    tag[Tag v* or<br/>manual run] --> prod[Deploy to app-prod<br/>+ rules & indexes]
```

## Hosting options considered

```mermaid
flowchart TB
    gha[GitHub Actions] --> A
    gha --> B
    subgraph A ["Option A — chosen for Firebase apps"]
        a1[Firebase Hosting] --- a2[(Firestore + Auth)]
    end
    subgraph B ["Option B — fallback if bandwidth grows"]
        b1[Cloudflare Pages] --- b2[(Firestore + Auth)]
    end
```

See [ADR-0002](../adr/0002-hosting-strategy.md) for why.

## Environments (target)

| Environment | Purpose | Who deploys |
|---|---|---|
| Preview channel | Review a PR | GitHub Actions on every PR |
| `<app>-dev` | Integration testing | GitHub Actions on merge to `main` |
| `<app>-prod` | Live customers | GitHub Actions on tag / manual approval |
