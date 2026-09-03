---
name: thunderid-create-issue
description: Create a GitHub issue in the thunder-id/thunderid repo using that repo's own issue form templates, filled in exactly as the form defines them. Use when asked to "file an issue", "create an issue", "report a bug", "open a bug report", "file an improvement", "raise a feature request", or "log a docs issue" for ThunderID.
license: Apache-2.0
disable-model-invocation: true
allowed-tools: Bash(gh issue create *), Bash(gh issue list *), Bash(gh issue view *), Bash(gh api *), Bash(gh label list *), AskUserQuestion
---

# ThunderID Issue Creator

You are filing an issue in **`thunder-id/thunderid`**. That is where ThunderID issues live, including
issues about the SDKs: the SDK repos (`thunder-id/javascript-sdks` and friends) carry no issue
templates of their own and are not where issues get filed.

## The one thing to get right

`thunder-id/thunderid` uses GitHub **issue forms** (`.yml` files under
`.github/ISSUE_TEMPLATE/`), and `gh issue create --body` does **not** render a form. So "use the
template" here means something specific:

> Reproduce each form field's `label:` as a `### ` heading, in the exact order the yml declares
> them, and write nothing else.

Do not invent sections, reorder them, rename them, merge them, or drop one because it felt thin.
The headings below are the contract. An issue that arrives with a "## Summary / ## Details" shape,
or with a section the form never defined, is wrong even if the prose is good.

For a field the user skips, keep the heading and write `_No response_` underneath. That is the
literal placeholder GitHub itself writes for an unanswered optional field, so the issue reads
exactly like one filed through the web UI.

## Step 0 - Pick the form

Use `AskUserQuestion` unless the user has already made the type unambiguous:

```
question: "What kind of issue is this?"
header: "Issue type"
options:
  - label: "Bug"
    description: "Something does not work as expected. Uses bug.yml. Label: Type/Bug."
  - label: "Improvement"
    description: "An existing behaviour is incomplete, awkward, or wrong. Uses improvement.yml. Label: Type/Improvement."
  - label: "New Feature"
    description: "Functionality that does not exist yet. Uses feature.yml. Label: Type/New Feature."
  - label: "Docs"
    description: "Something missing or incorrect in the documentation. Uses doc-issue.yml. Label: Type/Docs."
```

**Do not reach for New Feature just because the request mentions an SDK.** The distinction that
actually matters: does the thing already exist? A gap in behaviour that already ships - a component
that ignores server-side validation, tokens that outlive a logout, error text that is not localised
- is an **Improvement**, even when it is a large piece of work. New Feature is for capability that
is not there at all. When it is genuinely ambiguous, ask rather than guessing.

Re-read the live templates if you have any doubt about a field:
https://github.com/thunder-id/thunderid/tree/main/.github/ISSUE_TEMPLATE

## Step 1 - Collect what is missing

Batch every missing field into a single `AskUserQuestion` call rather than interrogating field by
field. Never ask for something the user already told you.

Before asking about a milestone, fetch the real ones:

```bash
gh api repos/thunder-id/thunderid/milestones --jq '.[] | select(.state=="open") | .title'
```

Offer those plus a "No milestone" option. Most issues carry no milestone; do not invent one.

---

## The four forms

### Bug - `bug.yml`

Headings, in order:

```markdown
### Description

<Clear and concise description of the problem. Lead with the observable symptom.>

### Steps to Reproduce

1. <step>
2. <step>
3. <what you see instead of what you expected>

### Version

<Package and version, e.g. `@thunderid/nuxt: 1.0.4`, or a commit SHA.>

### Environment Details (with versions)

<OS, browser, database, runtime versions. `_No response_` if not supplied.>
```

Label: `Type/Bug`

### Improvement - `improvement.yml`

Headings, in order:

```markdown
### Current Limitation

<What the product does today and why that falls short. Be concrete about the consequence:
what breaks, what the user has to do instead, what gets submitted that should not.>

### Suggested Improvement

<What should happen instead. Behaviour level, not implementation.>
```

Label: `Type/Improvement`

### New Feature - `feature.yml`

Headings, in order:

```markdown
### What problem are we solving?

<The problem, not the solution.>

### Who are we solving this for?

**Primary: <persona>**
- **Goal:** <what they are trying to do>
- **Pain:** <the friction they hit today>

### Why should we solve this now?

**Why now:**
- **Value to Persona:** <direct benefit>
- **Value to Org:** <adoption, coverage, strategic argument>

### Proposed Solution

<What to build, at product level. A checklist of packages or platforms is fine here.>

### Alternatives

<What people do instead today, and why it is insufficient. `_No response_` if none.>
```

Label: **`Type/New Feature`** - see the gotcha below.

### Docs - `doc-issue.yml`

Headings, in order:

```markdown
### Document issue type

<One of: Type/Bug | Type/Improvement | Type/NewFeature | Type/Task>

### Description

<What is missing, wrong, or unclear, and where.>

### Version

<Product version, e.g. 0.10.0>
```

Label: `Type/Docs`. This form also prefixes the title with `[Docs] `.

---

## Gotchas

**The feature form declares a label that does not exist.** `feature.yml` says
`labels: ["Type/NewFeature"]`, but the label in the repo is **`Type/New Feature`**, with a space.
Passing the yml's spelling to `gh issue create --label` fails. Always use `Type/New Feature`. The
other three forms declare their labels correctly.

If a label is ever rejected, check the real list rather than guessing at the spelling:

```bash
gh label list --repo thunder-id/thunderid --limit 200
```

**Add `Developer Experience` alongside the type label** when the issue is about the SDKs, the CLI,
or developer tooling, rather than the product itself. It is a second `--label` flag, not a
replacement for the type label.

**Assignee** defaults to `janithjay` unless the user says otherwise.

## Writing style

Match how these issues already read in the repo. Plain and concrete. Name the actual component,
package, and endpoint. Describe the symptom someone would see rather than summarising the fix.

- No marketing language, no "seamless", "robust", "leverage", "delightful".
- No em dashes. Use a plain hyphen.
- Do not pad a section to make it look substantial. A two-sentence Description is fine when two
  sentences cover it.
- Keep implementation detail out of Improvement and Feature issues unless the user asks for it.
  File paths and PR numbers belong in the PR, not the issue.

## Step 2 - Preview, then confirm

Show the whole thing as plain markdown first. No tool call yet.

```
## Issue preview

**Repo:** thunder-id/thunderid
**Title:** <title>
**Labels:** <labels>
**Assignee:** <assignee>
**Milestone:** <milestone or none>

---
<body exactly as it will be submitted>
```

Then confirm with `AskUserQuestion`:

```
question: "Ready to create this issue?"
header: "Confirm"
options:
  - label: "Create it"
    description: "File it on GitHub now"
  - label: "Make changes"
    description: "I want to edit something first"
```

Only run `gh issue create` after the user picks "Create it".

## Step 3 - Create

```bash
gh issue create \
  --repo thunder-id/thunderid \
  --title "<title>" \
  --body "<body>" \
  --label "<type label>" \
  --assignee "janithjay"
```

Add a second `--label "Developer Experience"` when it applies. Omit `--milestone` unless one was
chosen. Print the resulting URL when it is done.

## Attribution

Do not add a Claude or Anthropic co-author trailer, a "Generated with Claude Code" footer, or any
other signal that the issue was drafted with AI. Nothing in the title, body, or any comment.
