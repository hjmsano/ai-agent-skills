# Sharpened prompt template

The Phase 3 rewrite target. Fill every section; write "none" rather than
omitting a section, so gaps stay visible. Keep the whole thing short —
this is a working contract, not documentation.

```markdown
## Goal
<One or two sentences, in outcome language: "X works", "X is documented",
"X is decided" — not "look into X".>

## Context
<Files, directories, URLs, data, prior work. Reference concrete paths and
point to existing examples to imitate where possible.>

## Audience & purpose
<Who consumes the result and why it matters. Drives tone and depth.>

## Output
<Format, structure, approximate length, language, destination
(chat reply / file at path / PR / …).>

## Constraints
<Hard limits: must-not-touch areas, deadlines, tool/library restrictions,
scope exclusions ("out of scope: …").>

## Acceptance criteria
<Checkable list. At least one item must be a verification the agent can
run itself (test, build, command, diff against an example, walked
checklist). "Looks good" is not a criterion.>

## Assumptions
<Everything inferred rather than stated by the user. These get flagged in
the final report.>
```

## Worked example

**User's original request:**

> "our api docs are bad, can you make them better"

**After two clarifying questions** (Who reads them? → external developers
integrating for the first time. How will you judge it? → a newcomer can
make their first successful call without asking us anything):

```markdown
## Goal
The REST API documentation lets a first-time external developer make a
successful authenticated call without contacting support.

## Context
Docs live in docs/api/. The auth flow is implemented in src/auth/ — the
docs currently do not mention token refresh. The Stripe API docs are the
style to imitate.

## Audience & purpose
External developers integrating for the first time; no knowledge of our
internal terms can be assumed.

## Output
Markdown files updated in place in docs/api/, English, each endpoint page
gaining a copy-pasteable curl example. New "Quickstart" page ≤ 1 screen.

## Constraints
Do not change any API behavior or OpenAPI specs — documentation only.
Out of scope: SDK docs, changelog.

## Acceptance criteria
- [ ] Every documented curl example executes successfully against staging
      (agent-runnable check).
- [ ] Quickstart covers signup → token → first call → refresh.
- [ ] No internal jargon without a definition on first use.

## Assumptions
Staging environment credentials in .env.example are usable for testing.
```

The transformation to aim for, in one line: **vague adjective → checkable
behavior** ("bad docs" → "a newcomer succeeds unaided").
