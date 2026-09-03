# Skills

[![Claude Code](https://img.shields.io/badge/Claude%20Code-D97757?logo=claude&logoColor=white)](https://code.claude.com)
[![Agent Skills](https://img.shields.io/badge/Agent%20Skills-open%20standard-6E56CF)](https://agentskills.io)

My personal collection of [Agent Skills](https://agentskills.io) - an open, portable format for
packaging a procedure so a coding agent runs it the same way every time. This repo doubles as a
[Claude Code plugin marketplace](https://code.claude.com/docs/en/plugin-marketplaces), so the whole
set installs as one plugin.

## Skills

| Skill | What it does |
| --- | --- |
| **thunderid-create-issue** | Files an issue in `thunder-id/thunderid` using that repo's own issue form templates, reproduced exactly as the forms define them. |
| **thunderid-create-pr** | Opens a PR against a ThunderID repo, filling the repo's pull request template verbatim and matching its plain-sentence commit style. |

Both are manual-only (`disable-model-invocation: true`) - they create things, so you trigger them,
not Claude.

## Install

```
/plugin marketplace add janithjay/skills
/plugin install janith-skills@janith-skills
```

That gives you `/janith-skills:thunderid-create-pr`. For shorter names, symlink the skill folders
into your personal skills directory - this repo stays the source of truth:

```bash
git clone https://github.com/janithjay/skills.git ~/dev/janith-skills
mkdir -p ~/.claude/skills
ln -s ~/dev/janith-skills/skills/thunderid-create-pr    ~/.claude/skills/thunderid-create-pr
ln -s ~/dev/janith-skills/skills/thunderid-create-issue ~/.claude/skills/thunderid-create-issue
```

Now it is `/thunderid-create-pr`.

### Local development

Point Claude Code straight at a checkout, no install needed:

```bash
claude --plugin-dir /path/to/skills
```

Run `/reload-plugins` after edits.

## Adding a new skill

1. Create `skills/<skill-name>/SKILL.md`. The frontmatter needs `name` and `description`; the
   `description` is the only thing that decides when the skill triggers, so write it in the words
   you would actually type.
2. Validate: `claude plugin validate . --strict`
3. Test with `claude --plugin-dir .` in a **fresh** session - leftover context from writing the
   skill will mask gaps in it.
4. Bump `version` in `.claude-plugin/plugin.json` before pushing a release.

Keep `SKILL.md` under ~500 lines. Anything longer belongs in a `references/` file that the skill
points at, so it loads only when it is needed.

## License

[Apache-2.0](LICENSE)
