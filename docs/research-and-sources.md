# Research and sources

[Back to README](../README.md)

Insurance and finance content has to be accurate. The system treats research and sources as part of the pipeline.

## Research modes

- **Model knowledge only.** The model writes notes without web access.
- **Web research per page.** Each page runs its own search, with a limit on searches per page.
- **Shared silo research.** One or two research runs per silo. Every page in the silo uses the same notes. This lowers cost and keeps the facts consistent across the silo.

## Research sources

| Source | Use |
|---|---|
| Perplexity Search API | Main source for shared research |
| You.com Research API | Alternative source with several depth tiers, fee logged per request |
| Anthropic web search | Alternative and automatic fallback |

The source is chosen in settings. If it fails, the next one takes over.

## Source records

Every source found by research is saved with:

- the URL
- the publisher
- the page title
- the date it was retrieved
- the statement it supports

Duplicates are stored once. Sources belong to a page, or to a silo when the research is shared.

## Drafting from sources

The draft prompt receives the research notes and the stored sources. The model may state facts only from these. Topic pages receive the general notes, the notes for their own section and only the sources those notes cite. That keeps prompts short and costs low.

## Figure check

After drafting, the system compares the numbers in the text with the numbers in the sources. A figure that appears in no source is flagged on the page, so a reviewer sees it before publishing.

## Review dates

Each page carries two dates:

- **Sources checked:** when research last saved sources for the page.
- **Reviewed:** set by the Mark as reviewed button. A new draft clears it, because the new text has not been reviewed.

## Control

Web research is a switch. It can be turned on or off, and its search limit changed, without touching code.

Next: [Reliability and cost control](reliability-and-costs.md).
