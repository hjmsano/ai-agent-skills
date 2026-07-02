# Example: tiered-agent-orchestration

**Launch it when:** a task genuinely splits into multiple work items and
you want it done at minimum cost — the expensive model plans, cheap models
execute.

## Before (without the skill)

> **You:** audit our repo for places that log PII and summarize the risk

The frontier-tier agent personally greps hundreds of files, reads each
one, and burns frontier-priced tokens on what is mostly mechanical
scanning. Cost: high. Or worse — it spawns sub-agents that silently
inherit the frontier model, so the "delegation" saves nothing.

## After (with the skill)

> **You:** /tiered-agent-orchestration audit our repo for places that log PII and summarize the risk
>
> **Agent:** Decomposing — this splits cleanly:
>
> | Item | Tier / effort |
> | --- | --- |
> | find all logging call sites (4 workers, one per top-level dir) | Economy / low |
> | classify each hit: does it touch user data? | Economy / medium |
> | trace the 12 ambiguous hits through the data flow | Standard / medium |
> | risk-rank the confirmed findings and draft remediation | (orchestrator itself) |
>
> Dispatching the Economy scouts in parallel, model set explicitly on
> every delegation…
>
> **Agent (later):** 214 call sites scanned, 9 confirmed PII logs, 3 high
> severity. One worker returned claims without file:line evidence — retried
> once with a sharper prompt before accepting. Full trace: what ran on
> which tier, and remaining uncertainty, below.

Same answer quality; the frontier model spent tokens only on planning,
the ambiguous cases, and the final synthesis.
