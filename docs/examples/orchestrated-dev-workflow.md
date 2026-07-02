# Example: orchestrated-dev-workflow

**Launch it when:** starting an implementation session in a repository and
you want plan-grounded work with built-in review, security, and docs
passes.

## Before (without the skill)

> **You:** implement the next item on our roadmap

The agent picks an item by vibes, implements it in one shot, and reports
"done". Nobody reviewed the diff, the security-sensitive auth change got
no second look, and the docs still describe the old behavior.

## After (with the skill)

> **You:** /orchestrated-dev-workflow implement the next item on our roadmap
>
> **Agent:** Grounding first: read CLAUDE.md and docs/ROADMAP.md. The next
> unblocked item is **2.3 — rate-limit the token endpoint**. Confirming
> that's the one before I start. *(You: yes.)*
>
> **Agent:** Orchestrating:
> - **Developer** (cost-efficient model): implement + tests → done, 14 tests green.
> - **Reviewer**: 2 findings — missing burst-window edge case, unclear
>   error body. Fed back to Developer → resolved in round 1.
> - **Security expert** (peer-tier — this touches auth, justification
>   recorded): confirms limits can't be bypassed via header spoofing.
> - **Technical writer**: docs updated; found the old 429 example was
>   already wrong and fixed it.
>
> Verified with my own hands: ran the full test suite and the rate-limit
> integration check myself — green. Acceptance criteria from the roadmap
> item all pass. Diff, review notes, and doc changes below.

The parent never trusted a sub-agent's "it works" — it re-ran the checks
itself, and the review loop was capped so it couldn't ping-pong forever.
