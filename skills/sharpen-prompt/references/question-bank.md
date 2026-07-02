# Clarifying question bank

Ready-to-adapt questions, organized by which prompt element is missing.
Rules of use (from SKILL.md): at most 3–4 questions per round, at most 2
rounds, every question carries options + a recommended default, plain
language only.

## How to pick

1. List the missing-and-material gaps from Phase 1.
2. Take **one** question per gap, starting with the gap that would waste
   the most work if guessed wrong (usually Task or Definition of done).
3. Adapt the phrasing to the user's request — never paste a generic
   question.

## Task — the outcome is unclear

- "If this works perfectly, what do you have at the end that you don't
  have now?" *(options: a document / working code / a decision / an
  analysis)*
- "Is this about fixing something that's broken, or building something
  new?" *(recommend based on evidence in the request)*
- "You mentioned X and Y — if we could only do one today, which matters
  more?" *(forces priority without asking 'what is your priority')*

## Context — background is missing

- "Where does the relevant material live — a folder, a repo, a URL, or
  should I search for it?" *(offer the locations you already suspect)*
- "Is there an existing example of what 'good' looks like that I should
  imitate?" *(Claude Code best practice: point to an existing pattern
  instead of describing style)*
- "Has anyone tried this before here? If so, what happened?"

## Audience / purpose — unclear who it's for

- "Who will read/use this — you, your team, customers, or a machine
  (another program)?" *(tone, depth, and format all hang on this)*
- "Should someone unfamiliar with the topic be able to follow it, or can
  I assume expert readers?" *(recommend the safer, more explanatory
  default for novice users)*

## Output shape — format/length/tone unstated

- "Roughly how big should this be — a quick summary, a page, or as long
  as it takes to be complete?" *(recommend the middle option)*
- "Any format preference — plain prose, a table, bullet points, or a
  specific file type?"
- "Which language should the result be in?" *(only when the conversation
  language and the artifact language could differ)*

## Constraints — limits unstated

- "Is there anything I must NOT touch or change while doing this?"
  *(the highest-value constraint question; ask it for any task that
  modifies existing work)*
- "Any deadline or size limit I should treat as hard?"
- "Should I stick to tools/libraries already in use, or is adding new
  ones okay?" *(recommend: stick to existing)*

## Definition of done — no checkable success criterion

- "How will you check whether this worked? I'd like to run that same
  check myself before handing it back." *(options: tests pass / it runs
  end-to-end / matches an example / you'll eyeball it)*
- "What's the one mistake here that would annoy you most? I'll guard
  against it specifically."
- For bug-shaped requests: "What did you expect to happen, and what
  happened instead?" *(symptom + expectation = a testable criterion)*

## Anti-patterns — never ask these

- "Can you give me more details?" *(open-ended; the user doesn't know
  which details matter — that's your job)*
- "Do you want me to use sub-agents / which model should I use?"
  *(implementation detail; the routing decision is yours)*
- Two questions about the same gap in the same round.
- Any question whose answer is already in the request, the files, or the
  conversation — re-asking erodes trust.
