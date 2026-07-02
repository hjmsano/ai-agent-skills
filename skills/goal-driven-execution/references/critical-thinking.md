# Critical-Thinking Question Set for Goal Definition

Work through these before writing the goal statement. Not every question
needs a long answer — but every question needs to have been *considered*,
and any answer you cannot derive from the request or context becomes a
question for the user.

## 1. Clarify the request

- What exactly is being asked, in the requester's own words?
- Which terms are ambiguous or overloaded? (Define them.)
- Is this a request for a *deliverable*, a *decision*, or an *assessment*?

## 2. Find the underlying purpose (ask "why")

- Why is this being asked now? What triggered it?
- Who benefits from the result, and how will they use it?
- If the stated request were fulfilled literally but the underlying problem
  remained, would the requester be satisfied? If not, what is the real goal?
- Is the request a *solution in disguise*? ("Add a button" may really mean
  "users can't find X.") Name the underlying problem separately from the
  proposed solution.

## 3. Challenge assumptions

- What am I assuming about scope, environment, audience, or quality bar?
- What is the requester assuming that might not hold?
- Which assumptions, if wrong, would invalidate the work? Verify or ask
  about those first.

## 4. Define "achieved"

- What observable state of the world means the goal is met?
- Write acceptance criteria that are **checkable** — a third party could
  verify each one as pass/fail without asking anyone.
- What is explicitly *out of scope*? (Prevents silent scope creep.)
- What does *failure* look like? What outcome must be avoided?
- When should work *stop*? ("Good enough" threshold — avoid gold-plating.)

## 5. Consider alternatives and risks

- Is there a simpler way to reach the same outcome?
- What could go wrong during execution, and what is the early-warning sign?
- Is anything irreversible? Flag it for explicit user confirmation.

## Output of this exercise

A short block, presented to the user for confirmation:

```markdown
**Goal:** <1–2 sentences, outcome language>

**Achieved when:**
- [ ] <checkable criterion 1>
- [ ] <checkable criterion 2>

**Out of scope:** <explicit exclusions>

**Assumptions:** <what you are assuming, marked verified/unverified>

**Questions for you:** <numbered, specific, with options where possible>
```
