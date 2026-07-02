# Visualization guide

Load-on-demand companion to `SKILL.md` Phase 5. Map the **shape of the
idea** to a form, copy the matching snippet, keep it small.

## 1. Choosing the form

| Idea shape | First choice | Fallback (no Mermaid) |
| --- | --- | --- |
| Comparison across options / criteria | Markdown table | — (tables always render) |
| Process, flow, decision, causal chain | `flowchart` | numbered list |
| Hierarchy, breakdown, idea clusters | `mindmap` | indented list |
| Interaction over time between parties | `sequenceDiagram` | numbered dialogue |
| Overlap between 2–3 sets | ASCII/text Venn (see §4) | overlap table |
| Trade-off positioning (2 dimensions) | `quadrantChart` | table with two score columns |
| Proportions of a whole | `pie` | table with % column |
| Events on a time axis | `timeline` | table with date column |
| States and transitions | `stateDiagram-v2` | transition table |
| Data-model relationships | `erDiagram` | field tables |
| Trend / series data | `xychart-beta` | table (Mermaid support varies) |

Rules:

- Prefer a **table** whenever the data is naturally rows × columns — it
  renders everywhere and is easiest to scan.
- At most 2–3 visuals per answer; each gets one prose line stating its
  takeaway ("what to see here").
- The answer must survive with all diagrams stripped — never make a
  diagram the only carrier of a conclusion.
- Keep diagrams small: ~12 nodes / 6 slices / 10 events. Split or
  summarize beyond that.

## 2. Mermaid syntax gotchas

- Quote labels containing `(){}[]:;,#`&<>` or non-ASCII punctuation:
  `A["revenue (JPY)"]`.
- One statement per line; no trailing commas in `quadrantChart` /
  `xychart-beta` data.
- `mindmap`, `timeline`, `quadrantChart`, `xychart-beta` are newer diagram
  types — older renderers may fail on them; `flowchart`, `pie`,
  `sequenceDiagram` are the safest. If the interface's renderer is
  unknown, prefer the safe three or a table.
- Direction: `flowchart TD` (top-down) for hierarchies/causality,
  `flowchart LR` (left-right) for pipelines and timelines-as-flow.

## 3. Snippets

Flowchart (decision / causal chain — including Five-Whys results):

```mermaid
flowchart TD
    P["Problem: deploys take 40 min"] --> W1["Why? CI rebuilds all images"]
    W1 --> W2["Why? cache keys never hit"]
    W2 --> W3["Why? lockfile timestamp in key"]
    W3 --> R["Root cause: key includes non-content data"]
    R -.countermeasure.-> C["Hash file contents instead"]
```

Mindmap (breakdown / clustered brainstorm):

```mermaid
mindmap
  root((Churn drivers))
    Product
      Missing integrations
      Slow dashboard
    Pricing
      Annual-only plans
    Support
      Slow first response
```

Sequence diagram (interaction):

```mermaid
sequenceDiagram
    participant U as User
    participant A as API
    participant D as DB
    U->>A: POST /orders
    A->>D: INSERT order
    D-->>A: ok
    A-->>U: 201 Created
```

Quadrant chart (prioritization / positioning):

```mermaid
quadrantChart
    title Impact vs Effort
    x-axis Low Effort --> High Effort
    y-axis Low Impact --> High Impact
    quadrant-1 Big bets
    quadrant-2 Quick wins
    quadrant-3 Fill-ins
    quadrant-4 Money pits
    "Cache fix": [0.2, 0.85]
    "Full rewrite": [0.9, 0.7]
```

Pie (proportions):

```mermaid
pie title Support tickets by area
    "Billing" : 45
    "Onboarding" : 30
    "Bugs" : 25
```

Timeline:

```mermaid
timeline
    title Rollout
    2026 Q3 : Internal beta
    2026 Q4 : Design partners
    2027 Q1 : GA
```

State diagram:

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> Review : submit
    Review --> Draft : request changes
    Review --> Published : approve
    Published --> [*]
```

## 4. Venn diagrams

Mermaid has no Venn type. Two options:

Text Venn for 2–3 sets (keep labels short):

```
        ┌─────────────┐
        │  Data eng   │
        │      ┌──────┼──────┐
        │      │ MLOps│      │
        └──────┼──────┘      │
               │   ML eng    │
               └─────────────┘
```

Overlap table — scales better and renders everywhere:

| Region | Belongs to | Example |
| --- | --- | --- |
| Data eng only | pipelines, warehousing | Airflow DAGs |
| ML eng only | modeling, training | loss curves |
| Overlap (MLOps) | both | feature stores, model CI |
