# WordPress connector

[Back to README](../README.md)

A small plugin that turns a WordPress site into a portal. It has no business logic. It stores what the dashboard sends, serves it and reports back.

## What it does

- Verifies the signature and time window of every dashboard request
- Stores pages in its own table
- Serves each page as a complete HTML document on its own address
- Caches the rendered page
- Sends a status check-in every 15 minutes
- Offers an admin screen for the connection and a list of published pages

## Why a custom table

Pages live in a dedicated table instead of the WordPress posts table.

- A portal can hold tens of thousands of pages without filling the posts and post meta tables.
- A page is served with one indexed lookup.
- Other plugins cannot change the stored pages.

The plugin looks up the request path by page address. It does not register a rewrite rule per page, which would not scale.

## Serving and cache

The rendered HTML is stored with the page. Any update or purge clears it. A page view never calls the dashboard, so a portal stays fast and keeps serving pages even when the dashboard is busy.

## Admin screen

- Key ID and secret fields
- Connection status
- Pause, resume and stop
- A read-only list of published pages
- Cache purge

## Pause and stop

- **Pause:** the plugin refuses dashboard requests but keeps sending check-ins marked as paused. Published pages stay online.
- **Stop:** the plugin tells the dashboard to revoke its key, then wipes its credentials. Published pages stay online.

## Conventions

- Everything is prefixed `silo_`.
- All output is escaped.
- Uses the WordPress REST API.
- Uninstalling removes the plugin's options and table.

Next: [Technology](technology.md).
