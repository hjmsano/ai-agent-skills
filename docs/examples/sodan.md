# Example: sodan

**Launch it when:** you're not sure which skill fits your task — sodan
(相談, "consultation") classifies the request, routes it to the best-fit
skill, and replies in whatever language you wrote in.

## Before (without the skill)

> **You:** 決済モジュールのリファクタリングをお願いしたい。テストも直したい。

The agent dives straight in — no plan, no skill discipline — and replies in
English even though you asked in Japanese. You get a half-refactor with no
tracked plan and answers you have to mentally translate back.

## After (with the skill)

> **You:** /sodan 決済モジュールのリファクタリングをお願いしたい。テストも直したい。
>
> **Agent:** これはリポジトリでの実装セッションにあたるため、
> **orchestrated-dev-workflow** スキルで進めます。リポジトリの方針
> （AGENTS.md / CLAUDE.md）を確認し、計画を立ててから、Developer /
> Reviewer などの役割で作業を進めます。
>
> *(…orchestrated-dev-workflow takes over: grounds itself in the repo's
> guidance, presents a plan in Japanese for your approval, then implements
> through role-based sub-agents…)*

The router reasons internally in English (classification, planning notes),
but every message you see is in your input language. If your request had
been vague instead — "なんかドキュメントを良くしたい" — it would have routed
to **sharpen-prompt** first; a trivial one-liner would be answered directly
with no skill at all.
