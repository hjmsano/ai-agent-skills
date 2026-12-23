# ai-agent-skills

**English** | [日本語](README.ja.md)

A collection of [Agent Skills](https://agentskills.io) for AI agents —
disciplined, repeatable workflows for working with coding agents.

Skills in this repository follow the open **Agent Skills** specification, so they
work with any agent that supports the format (Claude Code, Claude.ai, and other
compatible agents) — they are not tied to a single product.

## The skills — which one to launch, when

Each skill is designed to be **launched deliberately by you** (e.g. as a
slash command), not auto-selected. Pick by situation:

| Skill                                                                    | Launch it when…                                                                                                                                            | Example                                                |
| ------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------ |
| [sodan](skills/sodan/SKILL.md)                                           | you're not sure which skill applies — it detects your input language, classifies the task, and routes it to the best-fit skill (replying in your language) | [example](docs/examples/sodan.md)                      |
| [sharpen-prompt](skills/sharpen-prompt/SKILL.md)                         | your request is still vague — it asks a few plain-language questions, rewrites the request as a sharp prompt, then executes at the right scale             | [example](docs/examples/sharpen-prompt.md)             |
| [kabeuchi](skills/kabeuchi/SKILL.md)                                     | you want an answer, analysis, or ideas (code reading, research, brainstorming) — evidence first, MECE structure, critical-thinking checks, diagrams where they help | [example](docs/examples/kabeuchi.md)                   |
| [goal-driven-execution](skills/goal-driven-execution/SKILL.md)           | a multi-step task needs an agreed goal, a tracked plan file, and spec/test-first execution with you in the loop — no sub-agents                            | [example](docs/examples/goal-driven-execution.md)      |
| [tiered-agent-orchestration](skills/tiered-agent-orchestration/SKILL.md) | a task splits into multiple work items and you want minimum cost: the frontier model plans and integrates, cheaper models execute                          | [example](docs/examples/tiered-agent-orchestration.md) |
| [orchestrated-dev-workflow](skills/orchestrated-dev-workflow/SKILL.md)   | starting an implementation session in a repo: plan-grounded coding through Developer / Reviewer / Security / Technical-writer sub-agents                   | [example](docs/examples/orchestrated-dev-workflow.md)  |

## Installing

### Claude Code — plugin (recommended, stays up to date)

```
/plugin marketplace add hjmsano/ai-agent-skills
/plugin install ai-agent-skills@ai-agent-skills
```

Skills are then invocable as `/ai-agent-skills:<skill-name>` (e.g.
`/ai-agent-skills:sharpen-prompt`). Pull updates with
`/plugin marketplace update ai-agent-skills`.

### Claude Code — manual copy

```bash
# Per project
cp -r skills/sharpen-prompt /path/to/project/.claude/skills/

# Per user (available in all projects)
cp -r skills/sharpen-prompt ~/.claude/skills/
```

Copies do not receive updates — prefer the plugin for org-wide use.

### Other agents

Any agent supporting the Agent Skills spec can consume the `skills/`
directories directly. See your agent's documentation for its skill
discovery paths.

## What is a skill?

A skill is a directory containing a `SKILL.md` file: YAML frontmatter (metadata
used for discovery) followed by Markdown instructions the agent loads when the
skill is activated. Skills may bundle extra files loaded on demand:

```
skill-name/
├── SKILL.md          # Required: metadata + instructions
├── scripts/          # Optional: executable code
├── references/       # Optional: documentation loaded on demand
└── assets/           # Optional: templates, static resources
```

Agents load skills progressively:

1. **Metadata** (`name` + `description`) — loaded at startup for all skills
2. **Instructions** (`SKILL.md` body) — loaded when the skill is activated
3. **Resources** (`scripts/`, `references/`, `assets/`) — loaded only when needed

## Repository layout

```
.
├── skills/                   # All skills live here, one directory per skill
├── docs/examples/            # Before/after transcript per skill
├── templates/skill-template/ # Copy this to start a new skill
├── .claude-plugin/           # Plugin + marketplace manifests (Claude Code)
├── .github/workflows/        # CI: spec validation on every PR
├── .github/validator/        # Pinned version of the validator
├── .devcontainer/            # Dev Container with the validator installed
├── CONTRIBUTING.md           # Authoring rules and checklist
└── LICENSE                   # MIT
```

## Creating a new skill

1. Copy `templates/skill-template/` to `skills/<your-skill-name>/`.
2. Rename the directory — it must exactly match the `name` field in `SKILL.md`.
3. Fill in the frontmatter and instructions (see [CONTRIBUTING.md](CONTRIBUTING.md)).
4. Validate:

```bash
agentskills validate skills/<your-skill-name>
```

`agentskills` is the reference validator CLI from
[agentskills/agentskills](https://github.com/agentskills/agentskills/tree/main/skills-ref).
Install the same version as CI (Python 3.11 or later):

```bash
pip install --require-hashes -r .github/validator/requirements.txt
```

Or open the repository in the Dev Container (`.devcontainer/`), which installs it for you.

CI runs the same validation on every pull request.

## Feedback

A skill misfired, was too heavy for the task, or produced a poor result?
[Open a skill-feedback issue](../../issues/new?template=skill-feedback.yml) —
descriptions and procedures get tuned from real usage reports.

## License

[MIT](LICENSE) unless a skill declares otherwise in its own frontmatter.
