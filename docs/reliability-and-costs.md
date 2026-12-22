# Reliability and cost control

[Back to README](../README.md)

Generating thousands of pages means thousands of AI calls. The system is built so that a failure costs little and nothing is lost.

## Retries and backup models

- A failed call is retried after a short wait, with a longer wait each time.
- If it keeps failing, the backup model for that step is tried once.
- An answer that was cut off is retried with a higher output limit before the backup model is used.
- Failed steps run again by themselves after a delay, with a limit per step.
- These rules live in one place, the queue layer. Individual jobs do not repeat them.

## Rate limits

Each provider has limits for requests and tokens per minute. The queue respects them, so a large silo does not get blocked by a provider.

## Timeouts

Calls have separate connection and answer timeouts for each kind of step. A stuck call fails fast and moves on to a retry.

## Nothing runs twice

Jobs are unique per page and step, and a finished step is skipped. A restart, a double click or a retry never produces duplicate work or duplicate cost.

## Cost logging

Every AI call writes one record:

- provider and model
- prompt version
- tokens in and tokens out
- web searches used
- cost in dollars

Costs come from an editable price table for models and searches. The jobs screen lists all calls with filters, so cost per page, step or model can be traced.

## Cost levers

- A cheaper model for simple steps and a stronger one where quality matters
- Shared silo research instead of research on every page
- Smaller prompts for topic pages, which receive only their own section's notes
- A cap on web searches per page

## Verified by tests

An automated test runs a full 31-page silo with fake providers. It includes a forced failure that proves the retry and the switch to the backup model. Tests never call real AI services.

Next: [Security and access](security-and-access.md).
