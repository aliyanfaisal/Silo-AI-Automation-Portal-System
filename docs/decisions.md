# Key decisions

[Back to README](../README.md)

The choices that shaped the system, and the reason for each.

| Decision | Reason |
|---|---|
| **The dashboard is the only source of truth** | Portals stay light and replaceable. A site can be rebuilt from the dashboard at any time. |
| **Models and prompts live in settings** | Providers change prices and quality often. Switching a model should take one click, not a release. |
| **Every AI call writes a log row** | Cost, tokens and prompt version are needed to find waste and to explain any page afterwards. |
| **Retries and fallback live in the queue layer** | One tested place for failure handling, instead of copies in every job. |
| **Jobs are unique per page and step** | A double click or a restart never produces duplicate work or duplicate cost. |
| **Shared research per silo** | Per-page research was the biggest cost in the first full runs. One research pass per silo is cheaper and keeps facts consistent. |
| **Sources stored per statement** | A reviewer can check each claim, and figures with no source can be flagged. |
| **Completeness check before "complete"** | A silo with short or empty pages should never look finished. |
| **Pages in a separate plugin table** | Keeps WordPress fast at tens of thousands of pages and protects pages from other plugins. |
| **Signature covers method, path, time and body hash** | A captured request cannot be replayed against another endpoint. |
| **One key per site, revocable** | Losing one site's key never exposes the others. |
| **Pause and stop never remove live pages** | Taking live pages offline would hurt the sites. Only an explicit unpublish does. |
| **PostgreSQL over MySQL** | Partial indexes enforce rules such as one active prompt per step, and the database supports vector search and partitioning for growth. |
| **Fake AI providers in tests** | The test suite is fast, free and repeatable, and never calls a real service. |
| **Server-side HTML only** | Search engines get every SEO element without running JavaScript. |
