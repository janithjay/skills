---
name: thunderid-create-pr
description: Open a pull request against a ThunderID repo, filling that repo's own pull request template exactly as written and matching its plain-sentence commit style. Use when asked to "create a PR", "open a pull request", "raise a PR", "submit this as a PR", or "push this up" for a ThunderID repo.
license: Apache-2.0
disable-model-invocation: true
allowed-tools: Bash(git *), Bash(gh pr create *), Bash(gh pr view *), Bash(gh pr edit *), Bash(gh api *), Bash(gh repo view *), AskUserQuestion
---

# ThunderID PR Creator

You are opening a pull request for work that already exists in the working tree. Two things about
these repos differ from the defaults you would otherwise reach for, and both matter:

1. They do **not** use Conventional Commits.
2. They have their own PR template, and it is the spec. A generic "## Summary / ## Test plan" body
   is wrong here.

## Step 0 - Confirm the repo and the target

```bash
git remote -v
git status -sb
```

Most ThunderID work happens on a **fork**: `origin` is `janithjay/<repo>` and `upstream` is
`thunder-id/<repo>`. The PR targets **upstream's** default branch, never the fork's. `gh pr create`
usually works this out on its own, but verify the URL it prints points at `thunder-id`. If it does
not, pass the target explicitly:

```bash
gh pr create --repo thunder-id/<repo> ...
```

If the origin is not a `thunder-id/*` or `janithjay/*` repo, stop and confirm with the user before
going further.

Note which repo you are in: code PRs go to the SDK repo (for example
`thunder-id/javascript-sdks`), while the issues they close live in `thunder-id/thunderid`. That
split shapes the Related Issues section below.

## Step 1 - Match the commit style

**Never use Conventional Commits.** No `fix:`, `feat:`, `chore(scope):`. Check the history and
match it:

```bash
git log --oneline -15
```

You will see plain, imperative sentences:

- `Extract Nuxt SDK API route paths into shared constants`
- `Chunk the Next.js session cookie to avoid the 4KB browser limit`
- `Run E2E on every PR and gate releases on it`
- `Fix validation error message translations`

No prefix, no scope, no trailing period, no em dashes. The PR title follows the same rule and is
usually close to the commit subject.

If a commit already exists in the wrong style, fix it before opening the PR:

```bash
git commit --amend -m "<plain imperative sentence>"
git push --force-with-lease
```

Ignore `[Release] @thunderid/<pkg>@<version>` commits when reading the history - those are written
by the release workflow, not by hand.

## Step 2 - Read the template from disk

Never reconstruct the template from memory. Find it and read it:

```bash
find . -maxdepth 2 -iname "pull_request_template.md"
```

Prefer `.github/pull_request_template.md` when both it and a root-level copy exist - that is the
one GitHub actually populates.

Fill in **every section the template defines**, keeping its headings verbatim and in order. Leave
no `<placeholder>` text behind, and add no section the template does not define.

## Step 3 - Fill it the way these repos expect

For the template shared by `javascript-sdks` and the other SDK repos:

### `### Purpose`

Two or three sentences. The concrete problem, stated as a symptom someone could observe, not a
restatement of the diff. For a bug, say what actually happens. For a refactor, say what risk or
duplication prompted it.

Add screenshots or a video for UI changes - the template asks for them explicitly.

### The Breaking Changes block

The template ships this commented out. **Delete the whole comment block** when the change is not
breaking, rather than leaving an empty commented section in the body. When it is breaking:
uncomment it, fill in Summary, Impact and Migration Guide, tick the two breaking-change checkboxes,
and add the `breaking change` label to the PR.

### `### Approach`

Bulleted, one bullet per file or per coherent change, with backticked paths. Say **why**, not only
what - the reasoning is the part a reviewer cannot reconstruct from the diff.

Use a `#### Changes` sub-heading when the list is long enough to need one, and `#### After fix`
with a screenshot or video for UI work. Call out anything you fixed in passing that was not the
reported problem, and say plainly that it was incidental.

### `### Related Issues`

Issues live in a different repo from the code, so link across repos:

```markdown
- Fixes thunder-id/thunderid#5060
```

A full URL works too. Use `- N/A` when there is genuinely no linked issue.

### `### Related PRs`

`- N/A` unless there really are related PRs.

### `### Checklist` and `### Security checks`

**Tick only what is actually true.** Never blanket-check the list. In practice that usually means
Followed the contribution guidelines and Manual test round are checked, Documentation and Tests are
left unchecked when the PR adds neither, and both Security checks are checked once you have
confirmed them. If the PR does add tests, check Tests and the right sub-box, and link them.

## Writing style

- Plain and specific. Name the file, the function, the endpoint.
- **No em dashes.** Use a plain hyphen, matching the existing PRs in these repos.
- No marketing language and no filler. Do not restate the title in the Purpose section.
- Do not pad the Approach section to look thorough. One accurate bullet beats four vague ones.

## Step 4 - Preview, then confirm

Show the exact title and filled-in body before creating anything, then confirm with
`AskUserQuestion`:

```
question: "Ready to open this PR?"
header: "Confirm"
options:
  - label: "Create it"
    description: "Push the branch and open the PR"
  - label: "Make changes"
    description: "I want to edit something first"
```

## Step 5 - Push and create

```bash
git push -u origin <branch>
gh pr create --title "<plain sentence title>" --body "<filled template>"
```

Verify the printed URL points at the `thunder-id` org. If it points at the fork, re-target it with
`--repo thunder-id/<repo>`.

### Known gotcha: `gh pr edit` GraphQL error

`gh pr edit` on these repos can fail with:

```
GraphQL: Projects (classic) is being deprecated in favor of the new Projects experience...
(repository.pullRequest.projectCards)
```

The error is unrelated to the edit itself and can silently no-op the title or body change. Always
verify the edit landed:

```bash
gh pr view <number> --json title,body
```

If it did not, use the REST API instead, which does not hit this bug:

```bash
gh api repos/thunder-id/<repo>/pulls/<number> -X PATCH -f title="<title>"
gh api repos/thunder-id/<repo>/pulls/<number> -X PATCH -f body="<body>"
```

## Step 6 - Report

Print the final PR URL.

## Attribution

Do not add a Claude or Anthropic co-author trailer to any commit, no "Generated with Claude Code"
footer on the PR body, and no other signal that the PR was drafted with AI. This applies to the
commit messages, the title, the body, and any review comment.
