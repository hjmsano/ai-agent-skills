# Contributing

All skills must conform to the [Agent Skills specification](https://agentskills.io/specification).

## Setup

The only tool you need is the `agentskills` validator. Open the repository in VS Code
or GitHub Codespaces and choose **Reopen in Container**, or install it yourself with
Python 3.11 or later:

```bash
pip install --require-hashes -r .github/validator/requirements.txt
```

The validator and its dependencies are pinned with hashes, and GitHub Actions use full
commit SHAs. Dependabot proposes updates, and they merge automatically when all checks
pass. To change the validator version yourself, edit `requirements.in` and run
`pip-compile --generate-hashes --strip-extras requirements.in` in `.github/validator/`.

## Frontmatter rules

| Field           | Required | Constraints                                                                 |
| --------------- | -------- | --------------------------------------------------------------------------- |
| `name`          | Yes      | 1–64 chars; lowercase `a-z`, `0-9`, hyphens; no leading/trailing/double hyphens; **must match the directory name** |
| `description`   | Yes      | 1–1024 chars; state **what** the skill does and **when** to use it, with keywords agents can match on |
| `license`       | No       | License name or bundled license file reference                              |
| `compatibility` | No       | 1–500 chars; only if the skill has environment requirements (packages, network, product) |
| `metadata`      | No       | String-to-string map for extra properties (e.g. `author`, `version`)        |
| `allowed-tools` | No       | Space-separated pre-approved tools (experimental; support varies by agent)  |

## Authoring guidelines

- Keep `SKILL.md` under 500 lines (< ~5000 tokens). Move detail into `references/`.
- Write instructions for the agent, not the end user: imperative steps, concrete
  examples of inputs/outputs, and known edge cases.
- Reference bundled files with relative paths from the skill root
  (e.g. `references/REFERENCE.md`, `scripts/extract.py`), one level deep.
- Scripts must be self-contained or clearly document their dependencies.
- Prefer agent-agnostic instructions. Only add `compatibility` when the skill
  genuinely needs a specific product or environment.

## Checklist before submitting

- [ ] Directory name matches `name` in frontmatter
- [ ] `description` covers both *what* and *when*
- [ ] `SKILL.md` body is concise; heavy material moved to `references/`
- [ ] `agentskills validate skills/<name>` passes (see [Setup](#setup))
- [ ] No secrets, credentials, or machine-specific paths
