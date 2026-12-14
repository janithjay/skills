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
| **humanize-yt** | Rewrites AI-sounding text (video scripts, posts, emails, blogs) so it reads naturally, keeping the original meaning. |

The two ThunderID skills are manual-only (`disable-model-invocation: true`) - they create things, so
you trigger them, not Claude. `humanize-yt` also triggers on its own when you ask Claude to humanize
or de-AI a piece of text.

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
ln -s ~/dev/janith-skills/skills/humanize-yt           ~/.claude/skills/humanize-yt
```

Now it is `/thunderid-create-pr`.

### Just one skill (no plugin)

To install only `humanize-yt` into Claude Code, copy its folder into your skills directory:

```bash
git clone https://github.com/janithjay/skills.git
mkdir -p ~/.claude/skills
cp -r skills/skills/humanize-yt ~/.claude/skills/
```

On Windows (PowerShell):

```powershell
git clone https://github.com/janithjay/skills.git
New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null
Copy-Item -Recurse skills\skills\humanize-yt "$HOME\.claude\skills\"
```

For a project-only install, copy it into `.claude/skills/` inside that project instead.

### Claude.ai and the Claude desktop app

1. Download the `skills/humanize-yt` folder (or clone the repo) and zip it so the zip contains the
   `humanize-yt` folder with `SKILL.md` inside:
   ```bash
   cd skills/skills && zip -r humanize-yt.zip humanize-yt
   ```
2. In Claude, open **Settings → Capabilities → Skills** (code execution must be on) and upload
   `humanize-yt.zip`. Menu names can differ by plan and app version.

## Using humanize-yt

Paste your draft and ask in plain words - Claude picks the skill up from the request:

```
Humanize this YouTube script, keep it casual: <paste text>
Make this LinkedIn post sound less like AI: <paste text>
```

Or call it directly: `/humanize-yt` (personal install) or `/janith-skills:humanize-yt` (plugin
install), followed by the text. It returns the rewritten text; ask for "what changed" if you want
the list of fixes too.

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
