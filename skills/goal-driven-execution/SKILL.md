---
name: goal-driven-execution
description: >-
  Disciplined working procedure for any non-trivial task, coding or not:
  define the goal first with critical-thinking questions (including an
  explicit definition of "achieved"), plan before acting by breaking work
  into phases/slices/todos, write the plan to a tracked file and keep its
  status current, execute spec-first and test-first (SDD/TDD, or their
  non-coding analogue), and involve the human at every checkpoint to keep a
  shared understanding. Use when a task spans multiple steps, has an
  ambiguous goal, or needs progress visibility. Do NOT use for trivial
  single-step requests, and do NOT spawn sub-agents unless the user asks.
---

# Goal-Driven Execution

A repeatable procedure that front-loads thinking: agree on the goal, agree
on what "achieved" means, agree on the plan — **before** producing anything.
Then execute in small verified slices, keeping a plan file up to date and
the human in the loop.

Two standing rules apply for the entire lifetime of the task:

- **No sub-agents unless the user explicitly requests them.** Do all work in
  the main conversation. If you believe delegation would genuinely help,
  propose it and wait for approval.
- **The human is a collaborator, not an audience.** Every phase below ends
  with a checkpoint: report, ask, and confirm shared understanding before
  moving on.

## Phase 1 — Define the goal (critical thinking)

Do not accept the request at face value. Apply the critical-thinking
question set in `references/critical-thinking.md` to separate the **stated
request** from the **underlying goal**. At minimum resolve:

1. **Purpose** — Why is this being asked? What problem does it solve, and
   for whom?
2. **Goal statement** — One or two sentences, in outcome language ("X works
   / X is decided / X is documented"), not activity language ("look into X").
3. **Definition of "achieved"** — Explicit, checkable acceptance criteria:
   the checklist that, when every item passes, means the goal is met and the
   work stops. Include what is **out of scope**.
4. **Constraints and assumptions** — Deadlines, tools, formats, things that
   must not change. State every assumption you are making; unverified
   assumptions become questions for the user.

**Checkpoint:** Present the goal statement, the definition of achieved, and
open questions to the user. Ask the questions — do not guess answers to
them. Proceed only after the user confirms or corrects the goal.

## Phase 2 — Plan the work

With the goal agreed, break the work down **before** starting any of it:

1. **Choose the breakdown shape** that fits the task — phases (sequential
   stages), slices (independently completable vertical pieces, preferred
   when possible because each slice delivers verifiable value), or a flat
   todo list for small tasks.
2. **Make items atomic.** Each work item should have a single objective, an
   observable output, and its own done-condition. If you cannot state an
   item's done-condition, split or clarify it.
3. **Order by dependency.** Mark which items block which; note what could be
   done in any order.
4. **Attach verification to every item** — how you will show it is done
   (test passes, user reviews artifact, criterion met), not just that it was
   attempted.

**Checkpoint:** Show the breakdown to the user and get approval before
executing. This is also when to surface trade-offs between alternative
approaches — one recommendation, briefly justified.

## Phase 3 — Write the plan file and keep it current

The approved plan lives in a file, not only in conversation:

1. **Propose a destination and proceed.** Default to
   `docs/plans/<task-name>.md`, or a location the project already uses.
   State the path in the Phase 2 checkpoint message and use it unless the
   user objects — do not block the work waiting for a location choice.
2. **Write the plan** using the format in `references/plan-template.md`:
   goal, definition of achieved, work items with status markers, decision
   log, and open questions.
3. **Update it timely** — immediately when an item's status changes
   (`todo → in progress → done / blocked`), when scope changes, or when a
   decision is made. The file must always reflect reality; a stale plan
   file is worse than none.
4. Status values: `todo`, `in-progress`, `done`, `blocked` (with reason),
   `dropped` (with reason). Never delete items — mark them `dropped` so the
   history stays honest.
5. If the runtime has a native plan or todo facility (e.g. Claude Code's
   plan mode / todo list), use it for live in-session tracking as well —
   but the plan file remains the durable record: it is what survives the
   session and what other people can read.

## Phase 4 — Execute: spec first, test first

Work through the plan items in dependency order, one slice at a time.

**For coding tasks (SDD + TDD):**

1. **Spec** — Write or update the specification for the slice before any
   test or code: expected behavior, inputs/outputs, edge cases.
2. **Test** — Write failing tests that encode the spec.
3. **Implement** — Write the minimal code that makes the tests pass. No
   placeholder omissions.
4. **Verify** — Run the tests, then check the result against the plan item's
   done-condition and the Phase 1 acceptance criteria.

**For non-coding tasks, apply the same discipline:**

1. **Spec** — Before producing the deliverable, write down what the output
   must contain and what "good" looks like (structure, audience, required
   points, format).
2. **Test** — Turn that spec into a concrete checklist; where possible get
   the user to confirm the checklist *before* you produce the deliverable.
3. **Produce** — Create the deliverable against the spec.
4. **Verify** — Walk the checklist item by item and record the result.

After each completed item: update the plan file (Phase 3), and if the item
was significant or anything surprising surfaced, report it to the user.

## Phase 5 — Report and close

When all items are `done` (or `dropped` with agreement):

1. Verify the **whole result** against the Phase 1 definition of achieved —
   item by item, stating evidence for each.
2. Report to the user: what was done, what was verified and how, what was
   dropped or remains open, and where the artifacts are.
3. Ask whether the goal is achieved from the user's point of view. The task
   is closed by the user's confirmation, not by your own judgment.

## Human involvement — checkpoints scale with risk

Checkpoints exist to keep shared understanding, not as ritual. Scale them:

- **Always blocking:** the Phase 1 goal confirmation and the Phase 5 close.
- **Low-risk, reversible work:** combine the Phase 2 approval and the
  Phase 3 destination proposal into a single message, and keep Phase 4
  reports to significant events only.
- **High-blast-radius work** (data changes, irreversible actions, external
  publication) or after a correction showed your understanding was off:
  use the full checkpoint-per-phase cadence below.

| When                              | What                                                        |
| --------------------------------- | ----------------------------------------------------------- |
| After Phase 1                     | Confirm goal + definition of achieved; ask open questions   |
| After Phase 2                     | Approve the breakdown and approach; plan-file path stated   |
| During Phase 4                    | Report significant completions, surprises, and blockers     |
| Any time scope or approach shifts | Stop and re-confirm before continuing                       |
| Phase 5                           | Final report; user confirms the goal is achieved            |

When asking questions, ask **specific, answerable** ones (offer options and
a recommendation where you can) rather than open-ended "any thoughts?"
prompts. If the user is unavailable and an assumption is low-risk and
reversible, proceed on the assumption — but record it in the plan file's
decision log and flag it in your next report.
