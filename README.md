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

> AI-written, source-backed content, produced in topic groups and published to many WordPress sites from one place. This repository describes the system and how it works. The source code is private.

## Overview

Publishers with many niche websites need hundreds of well-researched articles per site, organized by topic and kept consistent. This platform automates the whole chain from a content plan to a published page, across any number of WordPress portals.

| | |
|---|---|
| **Input** | A content plan (a "silo"): one pillar page, one whitepaper and 29 topic pages |
| **Process** | Research, outline, draft and SEO fields for every page, run by AI in the background |
| **Output** | Reviewed pages served as full HTML on the right WordPress site |
| **Scale** | 5 portals to start, built for 20 or more and up to 1,000 silos per portal |

## Core capabilities

<table>
<tr>
<td width="33%" valign="top">

### Silo import
Upload a file or read a feed URL. Every field is validated, errors are listed per silo and bad silos are skipped.

</td>
<td width="33%" valign="top">

### AI content pipeline
Four chained steps per page. Separate prompts and models for pillar pages, whitepapers and topic pages.

</td>
<td width="33%" valign="top">

### Source-backed research
Shared research per silo. Every source is stored with its URL, publisher, date and supported statement.

</td>
</tr>
<tr>
<td valign="top">

### Multi-provider AI
OpenAI, Anthropic, Gemini, Perplexity and You.com. A model and a backup model per step, changed in settings.

</td>
<td valign="top">

### Cost tracking
Every call logged with provider, model, prompt version, tokens, searches and cost, with an editable price table.

</td>
<td valign="top">

### WordPress publishing
A lightweight connector serves each page as server-side HTML. Pause and stop never take live pages offline.

</td>
</tr>
</table>

## Engineering highlights

| Area | How it is handled |
|---|---|
| **Reliability** | Failed calls retry, then switch to a backup model. Cut-off answers retry with a higher limit. Failed steps re-run on their own after a delay. |
| **No duplicate work** | Jobs are unique per page and step. Finished steps are skipped, so restarts and double clicks cost nothing. |
| **Cost control** | Shared silo research, smaller prompts for topic pages, search limits per page and per-call cost logs. |
| **Content quality** | A completeness check on steps, word share and SEO fields before a silo counts as complete. Figures without a source are flagged. |
| **Rate limits** | Per-provider request and token limits are respected by the queue, in one place. |
| **Scalability** | Adding a portal needs no code change. Pages live in a dedicated table with one indexed lookup per page, plus a render cache. |
| **Security** | HMAC-signed requests with a 5-minute window, one revocable key per site, encrypted provider keys. |
| **Access control** | Admin, site manager and author roles, limited to one site or all sites, plus custom roles. |
| **Configurability** | Models, prompts, limits, retries and research mode change in the dashboard. No release is needed. |
| **Testing** | Pest and PHPUnit suites with fake AI providers. A full 31-page run is tested, including a forced failure and fallback. |

See [Key decisions](docs/decisions.md) for the reasoning behind these choices.

## Integrations

| Integration | Role |
|---|---|
| **OpenAI** | Planning and writing steps |
| **Anthropic** | Writing, plus web search as research source and fallback |
| **Gemini** | Alternative model provider |
| **Perplexity Search API** | Main source for shared research |
| **You.com Research API** | Research source with several depth tiers |
| **WordPress REST API** | Signed two-way link between dashboard and portals |
| **PostgreSQL** | Data store with partial indexes that enforce rules such as one active prompt per step |
| **Redis and Horizon** | Queue, job locks and a live view of workers |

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
| **Delivered** | Architecture, dashboard, AI pipeline, research layer, WordPress connector, tests and documentation |

## Author

Built by **Aliyan Faisal**, AI and backend engineer.

[![Website](https://img.shields.io/badge/Website-aliyanfaisal.com-111827?style=flat-square&logo=googlechrome&logoColor=white)](https://aliyanfaisal.com)
[![GitHub](https://img.shields.io/badge/GitHub-aliyanfaisal-181717?style=flat-square&logo=github)](https://github.com/aliyanfaisal)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Aliyan%20Faisal-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/aliyan-faisal-5162261b7/)
[![Email](https://img.shields.io/badge/Email-contact@aliyanfaisal.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:contact@aliyanfaisal.com)
