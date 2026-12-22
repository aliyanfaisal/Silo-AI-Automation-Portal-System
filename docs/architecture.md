# Architecture

[Back to README](../README.md)

## Two parts

```mermaid
flowchart LR
    U[Admins, managers, authors] --> D[Dashboard<br/>Laravel 12]
    D --- DB[(PostgreSQL)]
    D --- R[(Redis + Horizon queue)]
    R --> AI[AI providers]
    D -- signed requests --> W[WordPress portal<br/>Silo connector]
    W -- signed check-ins --> D
    V[Visitors] --> W
```

The dashboard is the single source of truth. A portal stores only the pages it was given, serves them to visitors and reports its status.

## Principles

1. **One source of truth.** All content, SEO data and settings live in the dashboard.
2. **No code change for a new portal.** Every table carries a project and a website reference.
3. **Models are settings, not code.** The provider and model for each step come from the settings screen.
4. **Every AI call is logged.** No call runs without a record of provider, model, prompt version, tokens and cost.
5. **Safe to run twice.** Jobs are idempotent. A step that already has an output is skipped.
6. **One place for limits.** Rate limits, retries and backup models live in the queue layer, not in individual jobs.
7. **Server-side HTML.** Every SEO-relevant element is in the HTML the server sends.

## Data model

| Table | Purpose |
|---|---|
| projects | Groups the websites of one client or network |
| domains | One WordPress site, with its connection keys and status |
| silos | One silo definition |
| pages | Every page, with type, slug, content and status |
| page_seo | SEO title, meta description and social fields per page |
| page_blocks | The named content blocks of a page |
| page_sources | Sources with URL, publisher, date and supported statement |
| jobs | One row per AI call, with tokens and cost |
| model_settings | Which provider and model each step uses |
| prompts | Versioned prompts, one active per step |
| pricing | Price per model and per search |
| roles, users, domain_user | Access control |

## Publishing flow

1. A page is written in the dashboard and approved.
2. The dashboard sends it to the portal's connector in a signed request.
3. The connector checks the signature, sanitizes the content and stores it in its own table.
4. A visitor opens the page address. The connector renders the HTML once, caches it and serves it.
5. A page view never calls the dashboard.

## Connection flow

1. An admin registers a website. The dashboard creates a key ID and a secret, shown once.
2. The admin pastes both into the plugin settings and presses Connect.
3. The dashboard sends a signed message with its own address. The plugin verifies it and answers.
4. The plugin sends a status check-in every 15 minutes. A site that stays silent for an hour shows as stale.

More on the plugin in [WordPress connector](connector.md) and on keys in [Security and access](security-and-access.md).
