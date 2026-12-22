# Silo/AI Portal System

A central dashboard that runs a network of WordPress portals. It imports content plans ("silos"), researches and writes every page with AI, keeps the SEO fields, and publishes the finished pages to the right website through a small connector plugin.

One dashboard controls many sites. Adding a portal means registering its address and pasting a key. It needs no code change.

> This repository is a product showcase. It describes what the system does and how it is built. The source code is private.

## What it does

- **Imports silos.** A silo is one pillar page, one whitepaper and 29 topic pages (31 pages). Other sizes work too. Files are validated field by field before anything is created.
- **Writes the pages.** Each page goes through four steps: research, outline, draft and SEO fields. A whole silo is generated in the background with one click.
- **Works with several AI providers.** OpenAI, Anthropic, Gemini, Perplexity and You.com are supported. Each step has its own model and its own backup model, set in the dashboard.
- **Keeps facts traceable.** Every source is stored with its URL, publisher, date and the statement it supports. Figures without a source are flagged.
- **Tracks every cost.** Each AI call is logged with provider, model, prompt version, tokens and cost.
- **Publishes to WordPress.** The connector plugin serves each page as complete server-side HTML on its own address.
- **Controls access.** Roles for admins, site managers and authors, scoped to one site or to all sites.

## Documentation

| Topic | What it covers |
|---|---|
| [Overview](docs/overview.md) | The problem, the idea and the main parts of the system |
| [Features](docs/features.md) | The full feature list, by area |
| [Architecture](docs/architecture.md) | Dashboard, connector, data model and how they talk |
| [Content pipeline](docs/content-pipeline.md) | From silo file to finished pages |
| [Research and sources](docs/research-and-sources.md) | Shared research, source records and the figure check |
| [Reliability and cost control](docs/reliability-and-costs.md) | Retries, backup models, rate limits and cost logging |
| [Security and access](docs/security-and-access.md) | Signed requests, keys, encryption and roles |
| [WordPress connector](docs/connector.md) | What runs on each portal |
| [Technology](docs/technology.md) | Stack and quality practices |

## At a glance

| | |
|---|---|
| Dashboard | Laravel 12, PHP 8.3+, PostgreSQL, Redis, Horizon |
| Portals | WordPress with the Silo connector plugin |
| AI providers | OpenAI, Anthropic, Gemini, Perplexity, You.com |
| Standard silo | 1 pillar, 1 whitepaper, 29 topic pages |
| Pipeline | Research, outline, draft, SEO fields |
| Page output | Server-side HTML, no JavaScript rendering |
| Connector security | HMAC-signed requests, 5-minute window, one revocable key per site |

## Built for a real client
f
The system was built for Intervertrieb, a German publisher of insurance and finance portals. It was delivered in milestones and is tested on a live server with the client's own silos.

- **Client:** Intervertrieb
- **Sector:** Insurance and finance content portals
- **Language:** German first, with other EU languages in mind
- **Starting point:** 5 pilot portals, designed to grow to 20 or more
- **Scale target:** up to 1,000 silos per portal
- **Delivered:** the full dashboard, the connector plugin, the AI content pipeline with research and source tracking

## Author

Built by **Aliyan Faisal**, AI and backend engineer.

- Website: [aliyanfaisal.com](https://aliyanfaisal.com)
- GitHub: [github.com/aliyanfaisal](https://github.com/aliyanfaisal)
- LinkedIn: [linkedin.com/in/aliyan-faisal-5162261b7](https://www.linkedin.com/in/aliyan-faisal-5162261b7/)
- Contact: contact@aliyanfaisal.com
