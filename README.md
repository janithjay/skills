# Skills

[![Claude Code](https://img.shields.io/badge/Claude%20Code-D97757?logo=claude&logoColor=white)](https://code.claude.com)
[![Agent Skills](https://img.shields.io/badge/Agent%20Skills-open%20standard-6E56CF)](https://agentskills.io)

Hey! These are the skills I use with Claude. A skill is a small folder of instructions that teaches
Claude to do one job the same way every time. Feel free to grab any of them.

## What's in here

**humanize-yt** takes text that sounds like AI wrote it and makes it sound like a person did. It
works for YouTube scripts, LinkedIn posts, emails and blog posts, and it doesn't change what you're
saying.

**thunderid-create-issue** files an issue in the ThunderID repo using the repo's own issue forms.

**thunderid-create-pr** opens a pull request on a ThunderID repo and fills in the PR template the
way the maintainers expect.

The two ThunderID skills only run when you call them, since they create things on GitHub.
humanize-yt kicks in on its own when you ask Claude to make something sound more human.

## Install

Pick whichever matches how you use Claude.

### I use Claude on the web or in the desktop app

1. Download this repo: click the green **Code** button above, then **Download ZIP**, and unzip it.
2. Inside, go to the `skills` folder. Zip up the skill you want (for example the `humanize-yt`
   folder) so the zip has that folder with `SKILL.md` inside it.
3. In Claude, go to **Settings → Capabilities → Skills** and upload the zip. Code execution needs
   to be turned on. The menu names can be a little different depending on your plan.

### I use Claude Code and want everything

Run these two commands inside Claude Code:

```
/plugin marketplace add janithjay/skills
/plugin install janith-skills@janith-skills
```

The skills show up as `/janith-skills:humanize-yt`, `/janith-skills:thunderid-create-pr` and so on.

### I use Claude Code and only want one skill

Copy that skill's folder into your Claude skills folder.

macOS or Linux:

```bash
git clone https://github.com/janithjay/skills.git
mkdir -p ~/.claude/skills
cp -r skills/skills/humanize-yt ~/.claude/skills/
```

Windows (PowerShell):

```powershell
git clone https://github.com/janithjay/skills.git
New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null
Copy-Item -Recurse skills\skills\humanize-yt "$HOME\.claude\skills\"
```

Now it's just `/humanize-yt`. Want it in one project only? Copy the folder into that project's
`.claude/skills/` folder instead.

> **Tip:** if you'd like to get my updates with a simple `git pull`, link the folder instead of
> copying it:
> `ln -s ~/path/to/skills/skills/humanize-yt ~/.claude/skills/humanize-yt`

## Using humanize-yt

Paste your text and ask the way you normally would:

```
Humanize this YouTube script, keep it casual: <your text>
Make this LinkedIn post sound less like AI: <your text>
```

You can also call it by name with `/humanize-yt`, or `/janith-skills:humanize-yt` if you installed
the whole plugin. You get the rewritten text back. If you want to see what it changed, just ask.

## Making your own changes

If you're editing skills in this repo, you can point Claude Code straight at your copy without
installing anything:

```bash
claude --plugin-dir /path/to/skills
```

After you edit something, run `/reload-plugins` to pick up the change.

Adding a new skill:

1. Make a folder `skills/<skill-name>/` with a `SKILL.md` in it. The header at the top needs a
   `name` and a `description`. Claude reads the description to decide when to use the skill, so
   write it the way people would actually ask.
2. Check it with `claude plugin validate . --strict`.
3. Try it in a **new** Claude Code session. An old session still remembers you writing the skill,
   and that hides gaps in it.
4. Bump the `version` in `.claude-plugin/plugin.json` before you push.

Keep `SKILL.md` under about 500 lines. If it gets longer, move the extra material into a
`references/` file that the skill points to. Claude then only loads it when it needs it.

## License

[Apache-2.0](LICENSE)
