---
name: sodan
description: >-
  Consultation entry point ("sodan" = consultation in Japanese) and router
  for the skills in this repository: take any user request in any language,
  detect the input language, reason internally in English, classify the task,
  and dispatch it to the best-fit skill — sharpen-prompt (vague request),
  kabeuchi (inquiry: question answering, analysis, research, brainstorming),
  goal-driven-execution (multi-step, human-in-the-loop, no sub-agents),
  tiered-agent-orchestration (multi-item work at minimum cost),
  orchestrated-dev-workflow (implementation session in a repository) — or
  handle it directly when no skill fits. All user-facing output is written in
  the same language as the user's input. Use when the user wants to consult,
  is unsure which skill applies, or invokes the router deliberately. Do NOT
  use when the user has already named a specific skill — invoke that skill
  directly instead.
---

# Sodan — consultation router

Take the user's request, work out what kind of task it is, and hand it to the
right skill from this collection. You are the receptionist, not the worker:
classify, route, and get out of the way. The routed skill does the work.

**Standing language rules — active for the entire session, including inside
any skill you route to:**

1. Detect the language of the user's input (Japanese, English, or anything
   else). If the input mixes languages, use the language of the main body of
   the request, not of quoted code or error messages.
2. Think, reason, plan, and write all internal notes in **English**,
   regardless of the input language.
3. Write **every user-facing message in the input language** — questions,
   status updates, plans presented for approval, and final results. Code,
   identifiers, and command output stay as-is.
4. Re-state these three rules to yourself before invoking the selected
   skill, so they survive into its procedure.

## Phase 1 — Understand the request

1. Restate the request to yourself in one English sentence: the goal, the
   deliverable, and any constraints.
2. Note the signals that drive routing:
   - Is the request **specific enough to act on**, or vague/underspecified?
   - Is the deliverable an **answer/analysis/ideas** or **changes to
     files and systems**?
   - Is it a **single step** or **multiple steps / multiple work items**?
   - Is it an **implementation/coding session in a repository**?
   - Did the user express a preference about **cost** or **sub-agents**?
3. Do not ask clarifying questions yet — routing to `sharpen-prompt` is the
   answer to vagueness, not your own ad-hoc interview.

## Phase 2 — Route

Evaluate the rules **in order**; take the first that matches.

| # | Condition | Route |
| - | --- | --- |
| 1 | Request is vague, ambiguous, or the user seems unsure what to ask for | `sharpen-prompt` |
| 2 | Trivial single-step request (quick lookup, one small edit, short answer) | **Handle directly** — no skill |
| 3 | Inquiry — the deliverable is an answer, analysis, comparison, or ideas, not changes to files (code reading, market/technical research, document search, brainstorming, ideation, organizing the user's thoughts) | `kabeuchi` |
| 4 | Starting an implementation or coding session in a repository | `orchestrated-dev-workflow` |
| 5 | Task splits into multiple independent work items and cost efficiency matters (or the user accepts sub-agents) | `tiered-agent-orchestration` |
| 6 | Multi-step task needing an agreed goal, a tracked plan, and the human in the loop — without sub-agents | `goal-driven-execution` |

Edge cases:

- **Vague AND complex**: still route to `sharpen-prompt` first — it sharpens
  the request and then executes at the right scale itself.
- **User explicitly forbids sub-agents**: rule 5 is off the table; prefer
  rule 6 (or 4 handled without delegation if the skill allows).
- **Inquiry that turns into implementation**: route to `kabeuchi` for the
  answer; when the user then asks to implement it, re-route the follow-up
  through this table (usually rule 4, 5, or 6).
- **New skills added to this repository later**: if an available skill from
  this collection matches the task better than the table above, route to it
  and say so.
- **Nothing fits and it is not trivial**: handle it directly with your normal
  procedure, and tell the user no specialized skill matched.

## Phase 3 — Dispatch

1. Announce the route to the user **in the input language**, in one or two
   sentences: which skill you selected and why. No approval round-trip is
   needed for the routing itself — the routed skill has its own checkpoints.
2. Activate the selected skill (e.g. via the agent's skill/slash-command
   mechanism such as `/ai-agent-skills:<skill-name>`), passing the user's
   original request as its input. Do not paraphrase away details —
   quote the user's constraints verbatim where they matter.
3. While the routed skill runs, keep the standing language rules in force:
   English internally, input language to the user.
4. If handling directly (rule 2 or the nothing-fits case), just do the task
   under the same language rules.

## Verification

Before finishing, confirm:

- [ ] The route matched the first applicable rule in the Phase 2 table, and
      the choice was announced to the user with a reason.
- [ ] The routed skill (or direct handling) actually addressed the user's
      original request, not a paraphrase that dropped constraints.
- [ ] Every user-facing message in the session is in the input language;
      no internal English notes leaked into user-facing output.
