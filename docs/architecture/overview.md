# AAEM Technologies — Architecture Overview

_Last updated: 2026-12-15. Diagrams are Mermaid and render on GitHub; edit them as text._

## Platform at a glance

```mermaid
flowchart TB
    dev([Developer / Contractor]) -->|push / PR| gh[GitHub org<br/>AAEM-Technologies]
    gh --> gha[GitHub Actions<br/>build · test · deploy]

    subgraph CF [Cloudflare]
        dns[DNS + SSL<br/>aaemtechnologies.com]
        web[Cloudflare Pages<br/>marketing site]
    end

    subgraph FB ["Firebase — per app: dev + prod projects"]
        host[Firebase Hosting<br/>Angular PWA]
        fs[(Firestore)]
        auth[Firebase Auth]
    end

    gh -->|Cloudflare builds<br/>on push to main| web
    gha -->|firebase deploy| host
    dns --> web
    dns -->|app subdomain| host
    users([Customers & vendors]) --> dns
    host -. client SDK .-> fs
    host -. client SDK .-> auth
```

## Deployment flow (Firebase apps)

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

> **Current state:** Rewards Pilot still runs on Cloudflare Pages with manual uploads. The Firebase parts of these
> diagrams are the target, tracked in Jira RP-1. The marketing site is live as shown
> ([ADR-0005](../adr/0005-website-cloudflare-builds.md)).

## Environments

| Environment | Purpose | Who deploys |
|---|---|---|
| Preview channel | Review a PR | GitHub Actions on every PR |
| `<app>-dev` | Integration testing | GitHub Actions on merge to `main` |
| `<app>-prod` | Live customers | GitHub Actions on tag / manual approval |
