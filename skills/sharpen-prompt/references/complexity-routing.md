# Complexity scoring and sub-agent routing

How to turn a sharpened prompt into a complexity level (Phase 4) and, when
warranted, into concrete sub-agent assignments (Phase 5). Tier names match
the `tiered-agent-orchestration` skill so the two compose.

## Scoring signals

Count how many of these are true for the sharpened prompt:

| Signal | Example |
| --- | --- |
| Touches more than ~3 files or more than one subsystem | change spans api + db + docs |
| Has ordering dependencies between steps | schema change before code change |
| Needs discovery before the approach is even known | "find every place we do X" |
| Multiple deliverables in the acceptance criteria | code + tests + migration note |
| High blast radius if wrong | auth, payments, data deletion |
| Genuinely open-ended question | "what should our strategy be" |

- **0 signals → Trivial.** One obvious step.
- **1 signal → Standard.** A few related steps, known approach.
- **2–4 signals → Complex.** Real decomposition pays for itself.
- **"Open-ended" signal present → Research**, regardless of the others:
  run a cheap scout pass first, then re-score with what it finds.

When torn between two levels, **pick the lower one**. Under-orchestrating
costs a retry; over-orchestrating costs tokens on every run. Escalating
mid-task is always allowed.

## Model tiers and effort

Route by capability tier; resolve tiers to concrete models in your
runtime (in Claude Code, e.g. Frontier ≈ opus, Standard ≈ sonnet,
Economy ≈ haiku — check what is current). Where the runtime supports a
per-delegation reasoning-effort setting, set it alongside the model.

| Tier | Effort | Use for |
| --- | --- | --- |
| Economy | low | file/code discovery, search, extraction, formatting, log scanning, boilerplate |
| Economy | medium | simple transforms with a few edge cases, structured summarization |
| Standard | low–medium | routine coding, refactoring, most documentation, straightforward analysis |
| Standard | high | tricky-but-scoped coding, synthesis across several inputs, test design |
| Frontier | medium–high | ambiguous architecture, subtle correctness/security reasoning, high-stakes trade-offs |

Two rules carry the economics:

1. **Route by the nature of the work, not its importance.** An
   important-but-mechanical item still goes to Economy/low.
2. **The orchestrator (you) already runs on the expensive model.**
   Planning, routing, integration, and verification are yours; justify
   any Frontier worker beyond that.

## Routing plans by level

### Trivial — no sub-agents

Do it directly. Any delegation overhead exceeds the task.

### Standard — usually no sub-agents

Do it directly by default. Delegate **one** worker only when the task
would flood your context (e.g. reading many files to answer one
question) — an Economy or Standard scout that reports back a summary.

### Complex — orchestrated workers

1. Decompose into work items; note dependencies (small DAG).
2. Assign tier + effort per item from the table above.
3. Dispatch independent items in parallel; sequence only true
   dependencies.
4. Batch tiny related items into one worker.
5. Require each worker to report: objective addressed, result/artifacts,
   key findings, confidence, assumptions, open questions.
6. Integrate and verify yourself against the acceptance criteria.

Typical shape for a complex coding task:

| Item | Tier / effort |
| --- | --- |
| find all affected call sites | Economy / low |
| implement the change + tests | Standard / medium |
| write the migration/usage note | Standard / low |
| review the diff for edge cases (fresh context) | Standard / high |

### Research — scout, then re-plan

1. Send an Economy/low (or Standard/low for judgment-heavy domains) scout
   to map the terrain: what exists, where, how big.
2. Re-score complexity with the findings — research tasks often collapse
   to Standard once the shape is known.
3. Proceed with the matching plan above.

## Cost checklist before dispatching

- [ ] Would doing this directly be cheaper? (If yes, don't dispatch.)
- [ ] Model **and** effort set explicitly on every delegation?
- [ ] Any Frontier worker individually justified?
- [ ] Tiny items batched?
- [ ] Each worker's context trimmed to its item?
- [ ] Could any item be a deterministic script instead of tokens?
