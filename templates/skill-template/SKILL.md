---
name: skill-template
description: >-
  REPLACE ME (1–1024 chars): state WHAT this skill does and WHEN an agent
  should use it, with keywords agents can match on. End with the negative
  trigger: "Do NOT use for ..." so the skill doesn't over-fire.
---

# Skill Title

One short paragraph: what this skill accomplishes and the outcome it
guarantees when followed.

State any standing rules that apply for the whole task up front (things
that are true in every phase, e.g. "never do X without user approval").

## Phase 1 — First step

Imperative instructions to the agent, not prose about the skill. Prefer:

1. Numbered, atomic steps with an observable output each.
2. Concrete examples of inputs and outputs.
3. Known edge cases and what to do about them.

## Phase 2 — Next step

Move heavy material (question banks, templates, rubrics, platform notes)
into `references/*.md` and load it on demand:

> Load `references/example-reference.md` and apply the matching section.

## Verification

End with how the agent proves the skill's outcome was achieved — a
checklist, a command to run, or criteria the result must satisfy.

<!--
Checklist before submitting (see CONTRIBUTING.md):
- [ ] Directory name matches `name` in frontmatter
- [ ] description covers both WHAT and WHEN (+ a "Do NOT use" clause)
- [ ] SKILL.md under 500 lines; heavy material in references/
- [ ] agentskills validate skills/<name> passes
-->
