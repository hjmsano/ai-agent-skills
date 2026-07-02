# Plan File Template

Copy this structure into the agreed destination file. Keep it current:
update status the moment it changes, and append to the decision log rather
than rewriting history.

```markdown
# Plan: <task name>

- **Created:** <date>
- **Last updated:** <date> <!-- update on every edit -->
- **Status:** planning | executing | blocked | done

## Goal

<1–2 sentences, outcome language.>

## Achieved when

- [ ] <checkable criterion 1>
- [ ] <checkable criterion 2>

**Out of scope:** <explicit exclusions>

## Work items

<!-- Shape: phases for sequential stages, slices for independently
     completable pieces, or a flat list for small tasks.
     Status: todo | in-progress | done | blocked(reason) | dropped(reason)
     Never delete an item — mark it dropped. -->

### Phase 1 — <name>

| # | Item | Done-condition | Depends on | Status |
| - | ---- | -------------- | ---------- | ------ |
| 1.1 | <atomic item> | <how completion is verified> | — | todo |
| 1.2 | <atomic item> | <how completion is verified> | 1.1 | todo |

### Phase 2 — <name>

| # | Item | Done-condition | Depends on | Status |
| - | ---- | -------------- | ---------- | ------ |
| 2.1 | <atomic item> | <how completion is verified> | 1.2 | todo |

## Decision log

<!-- Append-only. Record decisions, who made them (user/agent), and
     assumptions proceeded on without confirmation. -->

- <date> — <decision> (<by whom / assumption flagged>)

## Open questions

- [ ] <question for the user — remove to "Decision log" once answered>
```

## Maintenance rules

1. Update **Last updated** and the relevant status on every change.
2. Status transitions: `todo → in-progress → done`; any item may move to
   `blocked(reason)` or `dropped(reason)`. `blocked` items need the blocker
   named; `dropped` items need user agreement.
3. Check off "Achieved when" criteria only with evidence (test output,
   user confirmation, verified artifact) — note the evidence inline.
4. Scope changes (added/dropped items, changed criteria) require a decision
   log entry and user confirmation.
