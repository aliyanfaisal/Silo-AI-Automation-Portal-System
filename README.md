<div align="center">

# AI Silo Content Platform for WordPress Portals

**One dashboard that researches, writes and publishes content for a whole network of WordPress websites.**

![Laravel](https://img.shields.io/badge/Laravel-12-FF2D20?style=for-the-badge&logo=laravel&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-8.3+-777BB4?style=for-the-badge&logo=php&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![WordPress](https://img.shields.io/badge/WordPress-Connector-21759B?style=for-the-badge&logo=wordpress&logoColor=white)

![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white)
![Anthropic](https://img.shields.io/badge/Anthropic-D97757?style=flat-square&logo=anthropic&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)
![Perplexity](https://img.shields.io/badge/Perplexity-1FB8CD?style=flat-square&logo=perplexity&logoColor=white)
![You.com](https://img.shields.io/badge/You.com-000000?style=flat-square)
![Tests](https://img.shields.io/badge/tests-Pest%20%7C%20PHPUnit-brightgreen?style=flat-square)

</div>

---

> AI-written, source-backed content, produced in topic groups and published to many WordPress sites from one place. This repository describes the system: the problem it solves, how it works and what it connects to. The source code is private.

## The problem

A publisher runs many niche websites. Each one needs hundreds of well-researched articles, grouped by topic so search engines see the site as an authority. Writing them by hand is slow. Managing every WordPress site on its own makes cost, quality and consistency hard to control.

The brief was to automate the full chain, from a content plan to a published page, across 5 sites first and 20 or more later, with up to 1,000 topic groups per site.

## My approach

I treated it as a production system, not a script that calls an AI.

1. **One brain, simple portals.** All content, settings and history live in one dashboard. Each website only runs a small plugin. A new portal needs no code change.
2. **Settings, not code.** Providers, models, prompts, limits and retries are changed in the dashboard. The next run picks them up.
3. **Log every AI call.** Provider, model, prompt version, tokens and cost are recorded for each call, so cost is never a surprise.
4. **Fail safely.** Jobs can be repeated without duplicates. Failed calls retry, then use a backup model.
5. **Make facts traceable.** Research sources are stored with each statement, and numbers without a source are flagged.
6. **Plain HTML for search engines.** Every page is served as full server-side HTML.
7. **Build in milestones.** Foundation first, then the AI pipeline, each one tested before the next.

## What I built

| Part | What it is |
|---|---|
| **Dashboard** | A Laravel 12 admin app: users and roles, projects, websites, silo import, prompts, AI settings, jobs, costs and pages |
| **AI pipeline** | A queue-driven process that researches, outlines, drafts and writes SEO fields for each page |
| **WordPress connector** | A lightweight plugin that receives signed requests, stores pages in its own table and serves them as HTML |
| **Research layer** | Shared silo research with stored sources and a figure check |
| **Reliability layer** | Rate limits, retries, backup models, timeouts and a completeness check |
| **Access control** | Roles for admins, site managers and authors, limited to one site or all sites |

## What I integrated

| Integration | Used for |
|---|---|
| **OpenAI** | Writing and planning steps |
| **Anthropic** | Writing, plus web search as a research source and fallback |
| **Gemini** | Alternative model provider |
| **Perplexity Search API** | Main source for shared research |
| **You.com Research API** | Research source with several depth tiers |
| **WordPress REST API** | Two-way link between dashboard and portals, with HMAC-signed requests |
| **PostgreSQL** | Data, with partial indexes that enforce rules such as one active prompt per step |
| **Redis and Horizon** | Queue, job locks and a live view of workers |

## Problems I solved

| Problem | What I did |
|---|---|
| Research on every page made a silo expensive | Added shared silo research: one or two runs per silo, reused by all pages. Topic pages get only their own section's notes. |
| Some AI answers came back empty or cut off | Detected them, retried with a higher output limit, then fell back to a second model |
| Failed steps needed manual restarts | Failed steps now re-run by themselves after a delay, with a limit |
| A silo could look done with short or empty pages | Added a completeness check on steps, word share and SEO fields before a silo is marked complete |
| Double clicks or restarts could repeat work | Made jobs unique per page and step, and skipped finished steps |
| AI could state numbers it never found | Stored sources per statement and flagged figures that appear in no source |
| Large portals slow WordPress down | Stored pages in a separate table with one indexed lookup per page, and cached the HTML |
| A stopped connector must not hurt live sites | Pause and stop keep published pages online |

More on the reasoning in [Key decisions](docs/decisions.md).

## Documentation

| | Topic | What it covers |
|---|---|---|
| 🧭 | [Overview](docs/overview.md) | The idea and the main parts |
| ✨ | [Features](docs/features.md) | The full feature list |
| 🏗️ | [Architecture](docs/architecture.md) | Dashboard, connector, data model and flows |
| 🧠 | [Key decisions](docs/decisions.md) | Why the system is built the way it is |
| ⚙️ | [Content pipeline](docs/content-pipeline.md) | From silo file to finished pages |
| 🔎 | [Research and sources](docs/research-and-sources.md) | Shared research and source records |
| 💰 | [Reliability and cost control](docs/reliability-and-costs.md) | Retries, backup models and costs |
| 🔐 | [Security and access](docs/security-and-access.md) | Signed requests, keys and roles |
| 🔌 | [WordPress connector](docs/connector.md) | What runs on each portal |
| 🧰 | [Technology](docs/technology.md) | Stack and quality practices |

## The complete workflow

```mermaid
sequenceDiagram
    autonumber
    actor Editor
    participant D as Dashboard
    participant Q as Queue (Redis + Horizon)
    participant AI as AI providers
    participant W as WordPress portal

    Editor->>D: Upload silo file
    D->>D: Validate every field, create 31 page records
    Editor->>D: Click Generate
    D->>Q: Queue four chained steps per page
    Q->>AI: Shared silo research (Perplexity, You.com or Anthropic)
    AI-->>D: Notes and sources saved
    loop Each page
        Q->>AI: Outline
        Q->>AI: Draft from notes and sources
        Q->>AI: SEO fields
        AI-->>D: Output, tokens and cost logged
    end
    D->>D: Completeness check and figure check
    Editor->>D: Review sources, mark as reviewed
    Editor->>D: Publish
    D->>W: Signed request with the page
    W->>W: Verify, sanitize, store, cache
    W-->>D: Signed status check-ins
```

**Step by step**

1. **Connect a portal.** An admin registers the website and gets a key ID and secret. The secret is shown once. Both go into the plugin, and the dashboard connects.
2. **Import a silo.** A JSON file is uploaded or fetched from a feed URL. Each field is checked. Errors are listed per silo, and a silo with errors is skipped.
3. **Set the models.** Each step has a model and a backup model. Prompts are versioned and editable.
4. **Generate.** One click queues every page. Research runs once for the silo, then each page runs outline, draft and SEO fields.
5. **Recover automatically.** A failed call retries, then switches to the backup model. A cut-off answer retries with a higher limit. Failed steps run again after a delay.
6. **Log everything.** Every call is recorded with provider, model, prompt version, tokens, searches and cost.
7. **Check quality.** The silo is complete only when every step has output, every page reaches its word share, and SEO fields exist. Figures without a source are flagged.
8. **Review.** An editor reads the text, checks the sources and marks the page as reviewed.
9. **Publish.** The dashboard sends the page to the portal in a signed request. The connector stores it and serves it as full HTML on its own address.
10. **Monitor.** The portal reports its status every 15 minutes. Pausing or stopping it never removes live pages.

## Built for a real client

Built for **Intervertrieb**, a German publisher of insurance and finance portals. It was delivered in milestones and tested on a live server with the client's own silos.

| | |
|---|---|
| **Client** | Intervertrieb |
| **Sector** | Insurance and finance content portals |
| **Language** | German first, with other EU languages in mind |
| **Starting point** | 5 pilot portals, designed to grow to 20 or more |
| **Scale target** | Up to 1,000 silos per portal |
| **My role** | Architecture, dashboard, AI pipeline, research layer, WordPress connector, tests and documentation |

## Author

Built by **Aliyan Faisal**, AI and backend engineer.

[![Website](https://img.shields.io/badge/Website-aliyanfaisal.com-111827?style=flat-square&logo=googlechrome&logoColor=white)](https://aliyanfaisal.com)
[![GitHub](https://img.shields.io/badge/GitHub-aliyanfaisal-181717?style=flat-square&logo=github)](https://github.com/aliyanfaisal)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Aliyan%20Faisal-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/aliyan-faisal-5162261b7/)
[![Email](https://img.shields.io/badge/Email-contact@aliyanfaisal.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:contact@aliyanfaisal.com)
