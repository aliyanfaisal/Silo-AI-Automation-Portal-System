# Technology

[Back to README](../README.md)

## Stack

| Part | Choice |
|---|---|
| Dashboard | Laravel 12, PHP 8.3 or newer |
| Interface | Blade, Tailwind CSS, Alpine.js, Vite |
| Database | PostgreSQL |
| Queue | Redis and Laravel Horizon |
| Connector | WordPress plugin, PHP 8.0 or newer |
| AI providers | OpenAI, Anthropic, Gemini, Perplexity, You.com |
| Tests | Pest for the dashboard, PHPUnit for the plugin |

## Why these choices

- **Laravel 12.** A mature framework with strong queue, policy and validation support. Laravel 11 was avoided because of open security advisories.
- **PostgreSQL.** Partial indexes enforce rules such as one active prompt per step. It also supports vector search and partitioning for growth.
- **Redis and Horizon.** Fast queues with a live view of workers, throughput and failures.
- **A separate plugin table.** Keeps portals light at very large page counts.

## Quality practices

- PSR-12 code style with Laravel Pint, and type hints throughout
- Form requests for validation and policies for access
- Feature tests for every endpoint and queue job
- Fake AI providers in tests, so the suite never calls real services and never costs money
- Migrations for every schema change, and seeders for model settings, prices and default prompts
- Shared signature test vectors, asserted in both the dashboard and plugin suites
- Documentation kept current with every change to an interface, table or endpoint

## Configuration

Behaviour is set through settings and environment values, not code: models per step, prompts, rate limits, retry counts, research mode, search limits, request time window and the time before a silent site shows as stale.

Back to the [README](../README.md).
