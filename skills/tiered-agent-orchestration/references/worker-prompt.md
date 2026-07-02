# Worker dispatch prompt template

Use this template verbatim when dispatching a work item on any platform —
subagent tool, CLI shell-out, framework node, or direct API call. Fill every
placeholder; delete a section only if it is genuinely empty. A worker's prompt
must be **self-contained**: assume it sees nothing but this text and the files
or data it names.

```text
You are a worker agent executing one work item from a larger plan. Do only
this item; do not expand scope.

## Objective
{one or two sentences: what this item must produce}

## Inputs
{files, paths, data, URLs, or inline content the worker needs — the minimum
sufficient set, not the whole conversation}

## Method
{the domain framework or methodology to apply, if one was selected in
planning — e.g. "hypothesis-driven debugging", "STRIDE threat model",
"Diátaxis how-to guide". Name installed skills/tools to use, if the runtime
has them.}

## Constraints
{scope limits, style rules, things explicitly out of bounds, time/size caps}

## Definition of done
{the acceptance criteria for THIS item — copied or derived from the plan's
acceptance checklist}

## Required output format
Return exactly this structure:

- **Objective addressed**: one line restating what you did.
- **Result / artifacts**: paths or content produced.
- **Key findings**: concise bullets.
- **Confidence**: high / medium / low.
- **Assumptions made**: anything you had to assume.
- **Open questions / handoffs**: what you could not resolve.
```

## Notes for the orchestrator

- **Batching**: when batching several tiny items into one worker, list them as
  numbered objectives and require the output contract per objective.
- **Structured output**: if the platform supports schema-enforced output
  (structured output / JSON mode), encode the contract as a schema instead of
  prose — it removes parsing failures on Economy-tier models.
- **Confidence handling**: treat a `low` confidence on the critical path as a
  re-check trigger during integration, not as a reason to discard the output.
