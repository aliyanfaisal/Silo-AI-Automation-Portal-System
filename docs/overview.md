# Overview

[Back to README](../README.md)

## The problem

A publisher with many niche portals needs hundreds or thousands of well-structured, sourced articles per site. Writing them by hand is slow. Managing each WordPress site on its own is slow too, and it makes costs and quality hard to control.

## The idea

Move all the work into one dashboard and keep the websites simple.

- The **dashboard** holds the content, the SEO data, the AI settings and the history of every job. It is the single source of truth.
- Each **portal** runs only a lightweight WordPress plugin. The plugin stores the pages it is given, serves them, and reports its status. It makes no decisions.

## The unit of work: the silo

A silo is a topic cluster built around one main subject.

- 1 pillar page that covers the topic broadly
- 1 whitepaper with the deep version
- 29 topic pages grouped into sections A to F

The system treats this as a standard, not a limit. Silos of any size can be imported.

## How a silo moves through the system

1. **Import.** A silo file (JSON) is uploaded or fetched from a feed URL. Every field is checked. Valid silos become page records.
2. **Generate.** One click queues all pages. Each page runs through research, outline, draft and SEO fields.
3. **Review.** Pages show their text, sources, content blocks and SEO fields. A reviewer can mark a page as reviewed.
4. **Publish.** The dashboard pushes a page to its portal. The connector stores it and serves it as full HTML.

## Main parts

| Part | Role |
|---|---|
| Dashboard | Users, projects, websites, silos, pages, AI settings, prompts, jobs and costs |
| Queue | Runs every AI step in the background with rate limits, retries and backup models |
| AI providers | Do the research and writing, chosen per step from settings |
| Connector plugin | Receives pages from the dashboard and serves them on the portal |

Continue with [Features](features.md) or [Architecture](architecture.md).
