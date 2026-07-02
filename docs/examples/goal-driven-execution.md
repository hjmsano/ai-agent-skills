# Example: goal-driven-execution

**Launch it when:** a multi-step task needs a shared plan and you want to
stay in the loop at the decision points — without sub-agents.

## Before (without the skill)

> **You:** migrate our session storage from memory to Redis

The agent starts editing immediately. Twenty minutes later you discover it
also "helpfully" changed the session TTL policy, there's no record of what
was decided, and you can't tell which parts are done.

## After (with the skill)

> **You:** /goal-driven-execution migrate our session storage from memory to Redis
>
> **Agent:** Before I touch anything:
>
> - **Goal:** sessions survive an app restart; behavior otherwise unchanged.
> - **Achieved when:** all session tests pass against Redis; restart keeps
>   users logged in; memory backend still works behind a config flag.
> - **Out of scope:** TTL policy, session schema, other caches.
> - **Question:** keep the memory backend as a fallback, or remove it?
>
> **You:** keep it. Goal confirmed.
>
> **Agent:** Plan written to `docs/plans/redis-sessions.md` — 3 slices:
> (1) storage interface + tests, (2) Redis implementation, (3) config
> switch + restart verification. Starting slice 1, spec and failing tests
> first.

Every slice updates the plan file as it lands (`todo → in-progress →
done`), decisions go in the decision log, and the task closes only when
you confirm the "achieved when" list — with test output as evidence.
