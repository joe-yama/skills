# skills

Personal collection of model-agnostic [Agent Skills](https://docs.claude.com/en/docs/claude-code/skills)
for AI coding agents. Each skill is a single self-contained `SKILL.md` that any
agent able to read, search, edit, and run commands can follow — no
model- or harness-specific vocabulary.

> 日本語版は [README.ja.md](README.ja.md) を参照してください。この英語版が正本です。
> (Japanese version: see README.ja.md. This English file is canonical.)

## Skills

| Skill | What it does |
|---|---|
| [`executing-long-horizon-tasks`](skills/executing-long-horizon-tasks/) | Execution discipline for complex, multi-file/multi-hour tasks: decomposition, step-by-step self-verification, next-action decisions, subagent workflows. |
| [`finding-unknowns`](skills/finding-unknowns/) | Surfaces unknown unknowns before they get expensive — blindspot passes, requirement interviews, cheap artifacts the user can react to. |

Each skill folder has its own `README.md` / `README.ja.md` with the details.

## Install

Recommended — install a skill straight from this repo:

```sh
# GitHub CLI
gh skill install joe-yama/skills/finding-unknowns

# or npx
npx skills add joe-yama/skills/finding-unknowns
```

Or copy it into your agent's skills directory manually (`~/.claude/skills/` for
user-level, `.claude/skills/` for project-level).

The agent picks it up on the next session and invokes it when the skill's
`description` matches the task.

## Layout

```
skills/<name>/
  SKILL.md            # the skill — the only file the agent loads
  README.md / .ja.md  # docs for humans, not loaded as skill content
```

## License

MIT
