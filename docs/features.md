# Features

[Back to README](../README.md)

## Dashboard

- Secure sign-in and profile management
- Roles: Admin, Site manager and Author, plus custom roles
- Access per site or for all sites, set for each user
- Projects that group the websites of one client or network
- Website management with one-click connection
- Connection status with the time of the last check-in
- Connection key rotation and revocation
- Test page push and removal
- Render cache purge
- Overview with project, website and user counts
- A separate workspace for each website, with a site switcher for people who manage several

## Pages

- Manual pages in HTML or Markdown, one set per website
- Publish and push are separate steps, so saving never changes the live site
- A page that changed since its last push is marked "Changes not pushed"
- Remove a page from the site while keeping it in the dashboard

## Silo import

- Upload a silo file or read it from a feed URL
- Choose the project and the website for each import
- Field checks for structure, page type, section, title, keyword, intent and target words
- Errors listed per silo, and a silo with errors is skipped
- Import history with status, pages created and problems
- Run an import again or delete it
- A silo screen with pages grouped by section and the progress of each page

## AI generation

- Four steps per page: research, outline, draft, SEO fields
- Separate prompts and models for pillar pages, whitepapers and topic pages
- Generate a whole silo with one click
- Finish only the missing steps of a partly generated silo
- Regenerate from any step while keeping the earlier steps
- A completeness check before a silo is marked complete, so short or empty pages are caught
- Pages saved in named blocks: intro, sections, comparison, FAQ and conclusion
- Affiliate placeholders placed at suitable spots in the text, invisible on the website

## Providers and settings

- API keys for OpenAI, Anthropic, Gemini and Perplexity, stored encrypted and shown only by their last 4 characters
- A model and a backup model for every step
- Global settings with optional overrides per project
- Changes apply to the next run without any code change
- Request and token limits per provider, and a retry count

## Prompts

- One editable prompt for each step, with a preview
- Every version is kept, and an older one can be made active again
- Each AI call records which prompt version it used

## Research and sources

- Web research that can be switched on, with a limit on searches per page
- Shared silo research: one or two research runs per silo, used by every page in it
- Perplexity, You.com and Anthropic web search as research sources, with automatic fallback
- Every source stored with URL, publisher, retrieval date and the statement it supports
- A figure check that flags numbers missing from the sources
- "Sources checked" and "reviewed" dates on each page, and a Mark as reviewed button

## Jobs and costs

- Jobs screen with the status of each page and step, error messages and a retry button
- A list of all AI calls with filters
- Every call logged with provider, model, prompt version, tokens, web searches and cost
- An editable price table for models and searches
- Failed steps run again on their own after a delay

## WordPress connector

- Secure connection with a key ID and secret
- Settings page, automatic status check-ins, pause, resume and stop
- List of published pages
- Pages served as full server-side HTML on their own addresses
- Cache purge on request
- Pause and stop never remove pages that are already published
