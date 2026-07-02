# Platform adapters

Loaded on demand when resolving model tiers and delegation mechanics for a
concrete runtime. The core skill speaks only in tiers (**Frontier / Standard /
Economy**); this file maps them to real models and shows how to dispatch a
worker on each platform.

> Model names age quickly. The family mappings below are indicative — verify
> current model IDs against the provider's documentation before pinning one,
> and prefer the runtime's alias (e.g. `haiku`, not a dated snapshot ID) where
> one exists.

## Tier → model family mapping

| Tier     | Anthropic / Claude      | OpenAI                  | Google Gemini            |
| -------- | ----------------------- | ----------------------- | ------------------------ |
| Frontier | Opus (or above)         | largest GPT reasoning model | Pro tier             |
| Standard | Sonnet                  | mid "mini" tier         | Flash tier               |
| Economy  | Haiku                   | small "nano" tier       | Flash-Lite tier          |

For self-hosted or open-weight stacks, map by capability: Frontier = your
strongest reasoning model, Standard = your default workhorse, Economy = the
smallest model that reliably follows the worker output contract.

## Claude Code

- **Delegation mechanism**: the `Task` (subagent) tool. Its `model` parameter
  accepts `haiku`, `sonnet`, `opus` — set it explicitly on **every** spawn; an
  omitted model inherits the parent's, which silently makes every worker
  frontier-priced.
- **Cheap floor**: set `CLAUDE_CODE_SUBAGENT_MODEL=haiku` so any subagent
  spawned without an explicit model defaults cheap instead of inheriting.
- **Depth limit**: nested subagents require Claude Code v2.1.172+ and are
  hard-capped at depth 5. Stay at 2 levels for most tasks.
- **Skills**: workers can be told which installed skills to use; name them in
  the dispatch prompt.
- **Optional cost optimization — delegated orchestrator**: when the parent
  session runs on Opus and the task is large, you can spawn a single
  `model: sonnet` subagent to run Phases 1–3 (plan, dispatch, integrate) and
  have the parent only relay its result. This trades some planning quality for
  parent-token savings. Reserve it for long-running fan-outs where the
  integration does not need frontier judgment; otherwise keep orchestration in
  the parent as the core skill prescribes.

## OpenAI Codex CLI

- **Delegation mechanism**: no native subagent tool — shell out to
  non-interactive runs, one per worker:

  ```bash
  codex exec --model <economy-or-standard-model> \
    --sandbox read-only "<dispatch prompt>"
  ```

  Run several in parallel with your shell's job control where the DAG allows.
- **Tier control**: `--model` per invocation; `model_reasoning_effort` in
  `config.toml` (or `-c model_reasoning_effort=low`) is a second cost lever —
  Economy work rarely needs high effort.
- **Context isolation**: each `codex exec` starts fresh, which enforces the
  lean-context rule automatically; put everything the worker needs in the
  prompt or point it at files.

## Google Gemini CLI

- **Delegation mechanism**: no native subagent tool — shell out to
  non-interactive runs, one per worker:

  ```bash
  gemini -m <flash-or-flash-lite-model> -p "<dispatch prompt>"
  ```

- **Tier control**: `-m/--model` per invocation.
- **Context isolation**: as with Codex CLI, each invocation is fresh; the
  dispatch prompt must be self-contained.

## Agent frameworks (LangGraph, CrewAI, OpenAI Agents SDK, etc.)

The skill maps directly onto the orchestrator–worker graph these frameworks
already model:

- The orchestrator node/agent runs on the Frontier model and executes
  Phases 0–4.
- Each work item becomes a worker node/agent constructed with an explicit
  Standard- or Economy-tier model — never the framework default.
- Encode the DAG from Phase 1 as the graph's edges; parallel branches for
  independent items.
- Enforce the worker output contract with the framework's structured-output
  feature where available.

## Direct API

Any runtime that can make an HTTP call can delegate: send the dispatch prompt
as a single-turn request to a Standard/Economy-tier model and treat the
response as the worker output. This is often the cheapest adapter of all —
no agent harness overhead — and is the right choice for high-volume Economy
items (extraction, classification, formatting).

## No delegation support

Some runtimes are single-agent with no way to invoke a second model. The
procedure still applies, minus the tier savings:

- Run Phase 0 and Phase 1 exactly as written.
- Execute work items yourself, sequentially in DAG order, keeping each item's
  working context as small as the runtime allows.
- Shift savings to the remaining levers: batch related items, replace
  token-driven steps with deterministic scripts, and stop at the acceptance
  criteria instead of gold-plating.
