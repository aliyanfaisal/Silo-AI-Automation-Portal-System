# Content pipeline

[Back to README](../README.md)

## From file to pages

1. **Import.** A silo file is validated and turned into page records, grouped by section.
2. **Queue.** One click queues every page. Each page gets four chained jobs.
3. **Run.** Workers pick up the jobs, call the chosen provider and save the output.
4. **Check.** When all pages are done, the silo passes a completeness check before it is marked complete.

## The four steps

| Step | What happens | Result |
|---|---|---|
| Research | The model gathers facts for the page, or copies the shared notes of the silo | Plain-text notes |
| Outline | The model plans the page | A structured outline with headline, intro, sections and FAQ |
| Draft | The model writes the page from the outline, the notes and the stored sources | Long-form text in named blocks |
| SEO fields | The model writes the search and social fields | SEO title, meta description, social title and text, FAQ |

Each step has its own prompt and its own model. Pillar pages and whitepapers can use a stronger model than topic pages.

## Content blocks

Drafts are saved as named blocks: intro, sections, comparison, FAQ and conclusion. Block names can be set per page type. Blocks make it possible to render and edit parts of a page on their own.

## Affiliate placeholders

The draft places markers such as a loan offer or an insurance offer at suitable places in the text. These markers are not links and do not appear on the website. They reserve the spot for an affiliate module.

## Safe to repeat

- A step with an output is never run twice.
- Starting a finished silo queues nothing.
- Two clicks do not run the same step at the same time.
- A silo can be regenerated from any step. Earlier outputs are kept.
- Failed steps run again by themselves after a delay, with a limit per step.

## Completeness check

A silo is marked complete only when:

1. Every page has an output for every step.
2. Every page reaches a minimum share of its target word count.
3. Every page has an SEO title and a meta description.

Problems are listed on the silo screen. After fixing them, one button runs the check again.

## Target lengths

Lengths are soft targets, set per page type and per page. Quality comes first. Defaults are about 3,000 words for a pillar page, 4,000 for a whitepaper and 2,000 for a topic page.

Next: [Research and sources](research-and-sources.md).
