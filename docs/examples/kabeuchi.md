# Example: kabeuchi

**Launch it when:** you want an answer, an analysis, or ideas — not a code
change. Kabeuchi (壁打ち, "bouncing ideas off a wall") gathers evidence
first, structures the answer MECE, stress-tests it with critical thinking,
and draws the picture when a picture beats prose.

## Before (without the skill)

> **You:** Why is our signup conversion dropping? Here's the funnel data.
>
> **Agent:** It could be page speed, or maybe the form is too long, or
> seasonality, or pricing… You might want to A/B test some changes.

A grab-bag of maybes at mixed altitudes — pricing next to button copy — with
no evidence cited, no structure, and no root cause. You leave with more
options than you arrived with, none of them checked.

## After (with the skill)

> **You:** /kabeuchi Why is our signup conversion dropping? Here's the
> funnel data.
>
> **Agent:** **The drop is concentrated in the email-verification step
> (–18pt); the rest of the funnel is flat.** Breaking the funnel down by
> step (one axis, MECE):
>
> | Step | Apr | May | Δ |
> | --- | --- | --- | --- |
> | Landing → form | 41% | 40% | –1pt |
> | Form → submit | 62% | 61% | –1pt |
> | **Submit → verified** | **71%** | **53%** | **–18pt** |
>
> Five Whys on that step: verification emails are arriving late → a new
> batching job delays transactional sends → **root cause: the May-12
> mailer change put transactional and marketing email in one queue**
> *(fact: deploy log; inference: timing correlation — one assumption
> flagged below)*.
>
> ```mermaid
> flowchart TD
>     A["Conversion –18pt at verification"] --> B["Why? emails arrive late"]
>     B --> C["Why? sends are batched"]
>     C --> D["Root cause: shared queue since May 12 deploy"]
> ```
>
> Unverified assumption: I couldn't see mailer latency metrics — if p95
> send time did **not** jump after May 12, this chain breaks and the next
> suspect is the spam-filter change. Want me to hand this to an execution
> skill to split the queues?

Answer first, one decomposition axis, every claim labeled fact or
inference, a root cause you can act on — and the skill stops at the
answer instead of "helpfully" editing the mailer.
