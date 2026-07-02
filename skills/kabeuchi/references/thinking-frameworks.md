# Thinking frameworks

Load-on-demand companion to `SKILL.md` Phases 3–4. Pick the smallest tool
that fits; never run a framework for its own sake.

## 1. Method selection

| Question shape | Reach for |
| --- | --- |
| "Why does X happen?" (causal) | Five Whys → causal chain/flowchart |
| "How should we do X?" / "Which option?" | Issue tree + option table + devil's advocate |
| "What's the landscape of X?" (research) | MECE segmentation (3C, 4P, value chain) |
| "Is claim X true?" | Hypothesis tree: claim → sub-claims → evidence for/against |
| "Give me ideas for X" (generative) | SCAMPER / reverse brainstorming / Six Hats, then cluster MECE |
| "Help me organize my thoughts" | Extract atomic statements → group by one axis → pyramid |
| "What should we do first?" (prioritize) | Impact × Effort 2×2 or ICE scoring |

## 2. MECE decomposition axes

Choose **one** axis per level of the tree. Standard axes, in rough order of
how often they fit:

| Axis | Example split |
| --- | --- |
| **Process / steps** | acquire → activate → retain → refer |
| **Formula factors** | revenue = customers × frequency × basket size |
| **Stakeholder** | user / operator / developer / regulator |
| **Component / layer** | UI / API / domain / storage / infra |
| **Time** | short / medium / long term; before / during / after |
| **Internal vs. external** | in our control vs. market conditions |
| **Segmentation frameworks** | 3C (Company / Customer / Competitor), 4P (Product / Price / Place / Promotion), SWOT quadrants |

Tests for a finished tree:

- **ME test**: for every item, try to file it under a *different* sibling.
  If it fits, the axis is mixed — re-split.
- **CE test**: name three concrete instances of the topic at random; each
  must have exactly one home. If one is homeless, add a group or an
  explicit "other" bucket (and say what's in it).
- **Altitude test**: siblings answer the same-level question. "Pricing" and
  "the checkout button color" are not siblings.
- Prefer **2–4 groups** per level. Five or more usually means one level of
  hierarchy is missing.

## 3. Pyramid principle (answer-first delivery)

1. Top: the one-sentence answer to the user's actual question.
2. Middle: 2–4 MECE groups of support (the Phase-3 tree, one level deep).
3. Bottom: evidence — citations, data, quotes.

Two symmetric checks bind the layers:

- **Why-so?** (top-down): for each claim, do the items below it actually
  establish it?
- **So-what?** (bottom-up): for each piece of support, does it change the
  claim above it? If removing it changes nothing, cut it.

## 4. Five Whys

For causal analysis ("why is the build slow?", "why did churn spike?").

1. State the problem as an observed fact with a magnitude ("deploys take
   40 min, up from 10").
2. Ask "why?" of the current statement; answer with an evidenced cause,
   not a guess. Repeat ~5 times — stop earlier when you reach a cause
   someone can **act on**, and keep going if the current answer is still a
   symptom.
3. **Branch** when a why has several credible answers — the result is a
   small tree, not always a chain. Follow each branch that survives the
   evidence.
4. Guardrails: never end on a person or team ("because ops misconfigured
   it" → keep asking why the system allowed it); reject any link you
   cannot support with Phase-2 evidence — mark it "hypothesis, unverified"
   instead.
5. Deliverable: the chain/tree (prose or Mermaid flowchart) + the root
   cause(s) + the countermeasure each root cause implies.

## 5. Hypothesis tree

For "is X true?" / "should we believe X?":

1. Root: the claim, phrased so it can be false.
2. Children: the 2–4 sub-claims that must hold for the root to hold (MECE
   over the ways it could fail).
3. Leaves: evidence for **and against** each sub-claim, from Phase 2.
4. Verdict per sub-claim: supported / refuted / unknown — the root's
   verdict follows, and "unknown" propagates honestly.

## 6. Ideation methods (Generative mode)

Diverge first — no evaluation while generating — then converge.

- **SCAMPER**: run the seed idea through Substitute, Combine, Adapt,
  Modify/Magnify, Put to other use, Eliminate, Reverse. Good for improving
  an existing product/process.
- **Reverse brainstorming**: "how would we make this problem *worse* /
  guarantee failure?" — invert each answer into a countermeasure. Good
  when the group is stuck or the topic is risk-shaped.
- **Six Thinking Hats**: revisit the topic once per lens — facts (white),
  feelings (red), risks (black), benefits (yellow), alternatives (green),
  process (blue). Good for balanced coverage of a decision.
- **How Might We**: reframe each pain point as a "How might we …?"
  question, then generate per question. Good for turning complaints into
  an idea space.
- **Forced analogy**: "how would a logistics company / a game studio / a
  hospital solve this?" Good for escaping domain habits.

Converge: cluster the raw ideas MECE (Section 2), dedupe, then prioritize
(Section 7). Report the count of raw ideas so pruning is visible.

## 7. Prioritization

- **Impact × Effort 2×2**: quick wins (high/low) first, big bets
  (high/high) scheduled, fill-ins (low/low) maybe, money pits (low/high)
  dropped. Render as a Mermaid `quadrantChart`.
- **ICE**: score Impact, Confidence, Ease 1–10; rank by product. Use when
  items are too many for a quadrant to stay readable (>~12).
- Always state the scoring assumptions — a prioritization inherits every
  bias of its inputs.
