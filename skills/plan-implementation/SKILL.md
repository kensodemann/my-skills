---
name: plan-implementation
description: >-
  Write PLAN.md at the repository root for a task or a bug. The plan breaks
  that issue into implementation steps. Use when the user gives an issue
  number and asks for that plan, or invokes this skill with no other text
  on a branch named `<number>-<description>`. A feature is refused until it
  is broken into tasks. Does not implement steps or mark them complete.
  Commits root PLAN.md after writing it. implement-next-step implements the steps.
---

# Plan implementation

**Scope:** Write **`PLAN.md` at the repository root** only. Do not implement a step, edit application or test code, or set Status to complete. After the file is written, commit it per **Commit the plan**.

This skill writes the only `PLAN.md` for a change, at the repository root. Each step lists the test files for the change it makes. There is no `PLAN.md` beside a spec.

Not **create-tasks** (GitHub child tasks under a feature).

## Issue number

The current repository owns the issue. Use the first match.

1. The user gives an issue number. Use that number.
2. The request is only this skill, with no issue number and no other text, and the current branch matches `^[1-9][0-9]*-.+` (a positive integer, a hyphen, then a description). That integer is the candidate. Use it when the issue loads. When it does not, follow match 3.
3. Otherwise, ask for the issue number and wait. Do not write `PLAN.md`. When the current branch is `main`, skip this ask. **Prerequisite** stops when no issue number was given.

For match 1, or a match 2 candidate, load `gh issue view <number> --json title,body,state,url,comments,issueType`. If the user gave a number and `gh` cannot load it, stop and say so. Do not write `PLAN.md`. When the current branch is `main`, **Prerequisite** brings `main` up to date before this load, and a failed load means do not run `gh issue develop`.

A bare `/plan-implementation` on `73-reset-the-warp-core` is match 2 for issue #73.

## Prerequisite

`PLAN.md` is written on a feature branch. Read the current branch with `git branch --show-current`.

If the branch is `main` and the user did not give an issue number, stop. Do not write `PLAN.md` and do not ask to continue on `main`.

If the branch is `main` and the user gave an issue number, leave `main` before writing `PLAN.md`:

1. Bring `main` up to date. Fast-forward it when it is behind `origin/main`.

```bash
git pull --ff-only origin main
```

If that pull fails, stop and say so. Do not write `PLAN.md`.

2. Load the issue per **Issue number**. If `gh` cannot load it, that section already stopped. Do not run `gh issue develop`.

3. Create the branch for that issue and check it out:

```bash
gh issue develop <number> --checkout
```

For an existing issue #73, that command is `gh issue develop 73 --checkout`. If the command fails, stop and say so. Do not write `PLAN.md`.

After checkout, compare the current branch to the accepted names below.

Accepted branch names, compared to the issue number and title. Slug the title in lowercase with spaces turned into hyphens. Issue #73, "Reset the warp core", accepts:

- `feature/reset-the-warp-core`
- `feature/` plus other wording close to that title
- `73-reset-the-warp-core`

If the branch matches none of those, ask whether this branch is the correct feature branch and wait. Do not write `PLAN.md` until the user confirms.

## Chunks

- The size of the chunks for the task is determined by a logical breakdown of the bug or task
- The chunk should be large enough to be a meaningful and self-contained change, but small enough for a human to quickly review, both within the PLAN.md and in the code
- The chunks will be labeled as [STEP-###]
- The working flow after the plan is generated is that a user will ask for a step to be implemented. After the step is implemented and committed (AI), the human will review the change, potentially request changes or make the changes themselves, and decide when to commit any follow-up work (which may take several prompts)
- As such, each step must pass the repository's commit gate (lint, test, and build when present) without warning or error at the end of the step
- Do not generate any steps that do not make modifications (that is, no step that simply runs the regression tests, as that is done as part of the completion criteria of every step)
- The human will ask for steps to be marked complete as they are implemented, so the "Status" in the step table is important

Leave every Status value empty. **implement-next-step** sets Status to `complete` in the table and under that step after the user validates it. This skill does not.

Number steps `[STEP-001]`, `[STEP-002]`, in dependency order. A later step may assume earlier steps are already committed. Each step, on its own, must leave the commit gate clean.

## Commit gate commands

Resolve the project's `lint`, `test`, and `build` commands from local agent config (`AGENTS.md`, `CLAUDE.md`, `.cursor/rules/`) or the repository's tooling (`package.json`, `Makefile`, etc.). When matching common project commands, use this priority order for each role (picking the first command that exists in the project):

- **lint:** `pnpm lint` (or `npm run lint`), `make lint`, `make check`
- **test:** `pnpm test` (or `npm test`), `make test`
- **build:** `pnpm build` (or `npm run build`), `make build`, `make web`, `make`

If `make check` is used for `lint` and the `check` target in `Makefile` already includes the `test` target, skip the separate `test` command in the gate.

A project may not yet have a `build` command. If `build` is absent, move forward with `lint` and `test` (or `make check` alone when it already runs `test`) as the gate.

If `lint` or `test` cannot be found, stop and ask. When the project uses non-standard commands, ask the human for the commands and instruct them how to add a commit-gate section to their local agent config (for example, adding the `lint`, `test`, and optional `build` commands to `AGENTS.md`, `CLAUDE.md`, or a rule file under `.cursor/rules/`) so future runs pick them up automatically.

## Stop and ask

Do not write `PLAN.md` until these are settled. Ask in chat, list every open choice together, and wait. Do not record an unanswered choice as a Decision.

- The issue number is not resolved (**Issue number**, match 3). On `main`, do not ask; **Prerequisite** stops when no issue number was given.
- The current branch matches none of the accepted names in Prerequisite, and the user has not confirmed it.
- A step depends on a choice the issue does not settle (behavior, API, or which part of the code owns the change).
- `PLAN.md` already exists.
- The repository's `lint` or `test` command cannot be identified (a missing `build` is OK). Do not invent a package manager, target, or linter. Ask the user for the missing commands and show them how to record the commands in local agent config (`AGENTS.md`, `CLAUDE.md`, or `.cursor/rules/`).

After the user answers, those choices are settled. Then write the plan.

## Workflow

1. Read the current branch with `git branch --show-current`. If it is `main` and the user did not give an issue number, stop per **Prerequisite**.
2. If it is `main` and the user gave an issue number, bring `main` up to date per **Prerequisite**. If the pull fails, stop.
3. Resolve the issue per **Issue number**.
4. If the branch is still `main`, run `gh issue develop <number> --checkout` per **Prerequisite**. If that command fails, stop.
5. If the branch is not `feature/` plus the title slug or wording close to the title, and not `<issue-number>-<title-slug>`, ask whether it is the correct feature branch and wait.
6. Classify `issueType.name`.
   - `Feature`: stop. Tell the human to break it into tasks first. Do not write `PLAN.md`.
   - `Task` or `Bug`: continue. A task is one unit of work, stand-alone or a child of a feature, and is never a parent. Write root `PLAN.md` in this request. Do not stop to propose splitting the issue into child issues. Do not refuse it for being large. Do not read sub-issues.
   - `issueType` null, or any other name: name what was found and wait. Do not write `PLAN.md`.
7. Read the code the issue touches. Name real files only. State current behavior from that code.
8. The step lists the test files for the change it makes and states what they assert. Do not require a failing test before production code. Do not add a new test suite when that area has none and the issue does not ask for tests. Do not write a second `PLAN.md`.
9. Resolve the commit gate (`lint`, `test`, and `build` when available) per **Commit gate commands**. Those commands must succeed with no warning or error.
10. Write root `PLAN.md` with the sections below.
11. Commit it per **Commit the plan**. If that commit does not happen, stop after reporting why.
12. Tell the user to review and edit the plan. This commit already includes `PLAN.md`, so a later edit of the plan has to be committed before the next step can start. **implement-next-step** implements the next incomplete step and marks it complete only after the user validates it.

## Commit the plan

After root `PLAN.md` is written, commit that file.

If any path other than `PLAN.md` is already staged, stop, name those paths, and do not commit.

The subject names the main goal of the plan just written. It is a lowercase imperative, with no period, no `WIP -` prefix, and no list of the fields or files inside that goal. A plan whose goal is a profile editor where the user sets their name, phone number, and email uses `create the profile editor`. Use that subject whether or not the branch already has commits. The message is that subject line only.

Do not apply **git-commit** **Which message**, and do not replace this subject from the diff.

Stage only root `PLAN.md`, then commit that subject:

```bash
git add -- PLAN.md
git commit -m "$(cat <<'EOF'
<subject>
EOF
)"
```

Do not apply the rest of **git-commit** **Commit** (its staging rules and sample message body). Use only its rejected-hook and push paragraphs: if a hook rejects the commit, fix the failure and create a new commit with this same subject; do not amend. Then push as those paragraphs describe. Because `PLAN.md` is staged, the commit includes that file and leaves every other unstaged or untracked path out. Report the branch, the commit subject, and the push result.

## PLAN.md sections

Title: `# PLAN-<number> — <short title>`

First lines: `Issue: [#<number>](<url>) (<state>).` Then dependency, related issue, or parent feature links only when the issue states them.

One short paragraph of current behavior, with the files and symbols the steps change.

**Decisions** — one settled choice per bullet. Omit the section when the issue already settled every choice the steps need.

**Out of scope** — exclusions stated by the issue, and neighboring work a step must not absorb. Omit the section when there is nothing to exclude.

If acceptance depends on specific observable values or wording, add a short contract section that lists them. Otherwise omit it.

**File order** — this table. Leave Status empty. Each step changes at least one file. List files in edit order.

| Order | Step       | Status | Files                   |
| ----- | ---------- | ------ | ----------------------- |
| 1     | [STEP-001] |        | `path/a`, then `path/b` |

**Commit gate** — the agent commits each implementation step after the gate succeeds. A spot-check does not replace the gate. Record the repository's commands (omit `<build>` when the project does not have a build command, and omit `<test>` when `make check` already runs the `test` target):

```bash
<build>
<test>
<lint>
```

State that every commit-gate command must succeed with no warning or error before the agent commits that step.

**Each step** uses this shape. The same `[STEP-###]` label appears in the table and the heading.

```markdown
## [STEP-001] <imperative title>

**Status:**

**Acceptance criteria:** <observable outcome of this step>

**Files**

1. `path` — <what changes in this file>

**Change**

<Concrete change. Enough to implement without re-deriving the issue.>

**Spot-check**

<narrowest existing test command for this step's files>

- <what that run should show>

**Done when:** <acceptance criteria hold, and the commit-gate commands succeed with no warning or error.>

**Commit:** the agent commits after the commit-gate commands succeed with no warning or error.
```

Omit **Spot-check** when the repository has no narrower test command for that step.
