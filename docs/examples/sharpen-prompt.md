# Example: sharpen-prompt

**Launch it when:** your request is still vague and you want the agent to
ask the right questions instead of guessing.

## Before (without the skill)

> **You:** our API docs are bad, can you make them better

The agent guesses: rewrites random pages, adds sections nobody asked for,
touches the OpenAPI spec you didn't want changed. You spend the review
round explaining what you actually meant.

## After (with the skill)

> **You:** /sharpen-prompt our API docs are bad, can you make them better
>
> **Agent:** Two quick questions before I start:
> 1. Who reads these docs — your own team, or external developers?
>    *(I'd guess external developers integrating for the first time.)*
> 2. How will you judge "better"? *(options: a newcomer makes their first
>    successful call unaided / fewer support tickets / you'll eyeball it)*
>
> **You:** external devs; a newcomer succeeds without asking us anything
>
> **Agent:** Here's what I understood — I'll proceed unless you want changes:
>
> - **Goal:** a first-time external developer makes a successful
>   authenticated call using only the docs.
> - **Output:** docs/api/ updated in place; every endpoint gets a
>   copy-pasteable curl example; new one-screen Quickstart.
> - **Constraints:** documentation only — no API or spec changes.
> - **Acceptance:** every curl example runs successfully against staging
>   (I'll run them myself); Quickstart covers signup → token → first call.

The vague adjective became a checkable behavior, the agent got a
verification it can run itself, and nothing out of scope was touched.
