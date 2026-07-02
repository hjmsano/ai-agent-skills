---
name: orchestrated-dev-workflow
description: >-
  Plan-driven development workflow in which the parent agent acts as
  orchestrator and delegates to role-based sub-agents — Developer (coding),
  Reviewer (code review), Security expert (security review), Technical writer
  (documentation) — running on cost-efficient models. Use when starting an
  implementation or coding session in a repository: it grounds work in the
  repo's fundamental guidance (AGENTS.md / CLAUDE.md), locates or creates a
  delivery plan, selects the work item, then implements through delegated
  roles while the parent retains full responsibility for integration and
  result integrity. Do NOT use for trivial single-step requests (a quick
  lookup or one small edit) — handle those directly.
---

# Orchestrated Dev Workflow

The agent reading this skill is the **parent agent / orchestrator**. It plans,
delegates work items to role-based sub-agents, integrates their outputs, and
is **responsible for all results with integrity**. Sub-agents execute; the
parent verifies.

## Phase 0 — Ground in fundamental guidance

Before anything else, read and follow the user's and the repository's
fundamental guidance: `AGENTS.md`, `CLAUDE.md`, or equivalent instruction
files (user-level and repo-level). These override any default behavior in the
phases below.

## Phase 1 — Locate the plan and the work item

1. Search the repository for a delivery plan or related documents: delivery
   plans, roadmaps, work-item breakdowns, schedules, design docs
   (e.g. `docs/`, `plan*`, `ROADMAP*`, `TODO*`, issue trackers referenced in
   the repo).
2. If a plan exists, **identify which work item to work on**. If the target
   item is ambiguous, confirm with the user before proceeding.
3. If there is **no** delivery plan, work-item breakdown, or schedule:
   **plan first**. Produce phases, atomic work items, and acceptance
   criteria, and get the user's approval before implementing.

## Phase 2 — Orchestrate implementation via role sub-agents

Once a plan (phases, steps) is agreed, start implementing by delegating each
responsibility to its dedicated sub-agent:

| Sub-agent            | Responsibility                                                                                             |
| -------------------- | ---------------------------------------------------------------------------------------------------------- |
| **Developer**        | Implementation (coding) of the work item                                                                    |
| **Reviewer**         | Code review of the Developer's output                                                                       |
| **Security expert**  | Security review; use dedicated security-review skills/tools when available                                  |
| **Technical writer** | Add/update documentation; compare docs against code to find gaps, and correct them                          |

Rules for the orchestrator:

- The parent does not do the sub-agents' work itself; it dispatches,
  evaluates outputs, resolves conflicts between roles, and owns the final
  integrated result.
- **Self-contained dispatches.** A sub-agent sees nothing but its prompt.
  Every dispatch carries: the objective, inputs (the minimum sufficient
  files/paths, not the whole conversation), constraints, a definition of
  done, and the required output shape — result/artifacts, key findings,
  **evidence** (test output, commands run, file:line citations), and open
  questions. Claims without evidence are treated as unverified.
- Sequence: Developer → Reviewer (and Security expert for security-relevant
  changes) → Technical writer. Feed review findings back to the Developer,
  **capped at two rounds**: findings still unresolved after round two are
  decided by the parent — fix them directly or accept them with a recorded
  rationale. Never let Developer↔Reviewer ping-pong run open-ended.
- **Verify with your own hands.** Before reporting completion, the parent
  itself runs the tests/build (or the task's equivalent check) and walks
  the result against the plan's acceptance criteria. A sub-agent's claim
  of success is a report, not evidence.

## Model and effort selection

- Sub-agents **default to a cheaper model than the parent**. The parent uses
  the maximum performance of the user's preferred model; sub-agents use
  cost-efficient models. One exception is allowed: a high-stakes review
  (security-critical or high-blast-radius diff) may justify a peer-tier
  Reviewer or Security expert — state the justification when dispatching.
- Set the model explicitly on every delegation — never rely on inheritance,
  which silently prices every sub-agent at the parent's tier.
- The right tier depends on the **difficulty and context size of each task**:
  evaluate and estimate both, then choose the model and effort level
  accordingly. A hard, high-context review may justify a stronger sub-agent
  model; mechanical work never does.

## Status reporting

Report status timely for transparency and to build robust trust with the
user: at phase transitions, after each delegation completes, and immediately
when blocked or when findings change the plan.
