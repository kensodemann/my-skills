# PLAN — make skills self-consistent

Issue: none. Written from root `INTENT.md`. The maintainer waived the issue-number requirement for this session.

Agents that follow one skill sometimes treat a second passage in that same skill as cancelling the first. The sweep read every instruction file under `skills/`. Dual readings are in `skills/create-bug/SKILL.md`, `skills/create-feature/SKILL.md`, `skills/create-task/SKILL.md`, `skills/git-commit/SKILL.md`, `skills/plan-implementation/SKILL.md`, `skills/review-pull-request/SKILL.md`, `skills/review-pull-request/references/best-practices.md`, `skills/merge-pull-request/SKILL.md`, `skills/update-deps/SKILL.md`, `skills/create-tests/references/tdd-unit.md`, `skills/create-tests/references/vitest.md`, `skills/create-tests/references/flutter.md`, and `skills/implement-next-step/SKILL.md`. No dual reading showed up in `skills/capture-intent/SKILL.md`, `skills/create-tasks/SKILL.md`, `skills/create-pull-request/SKILL.md`, or `skills/create-tests/SKILL.md`.

## Decisions

- Findings live in this `PLAN.md`. That is the file for the sweep.
- An explicit condition is one reading. `plan-implementation` and `review-pull-request` both say to commit their file, and both say not to commit when some other path is already staged. A careful reader can follow both. Those lines are not steps.
- Each step below names two behaviors. The human sets **Choice** to A or B before that step is implemented. This plan does not pick the survivor.
- This repository has no lint, test, or build command. The maintainer waived the commit gate for this session.

## Out of scope

- A difference between two skills. One skill may commit while another must not. `create-tasks` always waits for approval before `gh issue create`, including when the request asked to create the issues. The other issue skills have an "immediately" clause. Leave `create-tasks` on its own rule.
- `.cursor/skills/release-plugin`.
- Agent memory and user rules.
- Adding a test suite. These files have none, and this work does not ask for one.

## File order

| Order | Step       | Status | Files |
| ----- | ---------- | ------ | ----- |
| 1     | [STEP-001] |        | `skills/create-bug/SKILL.md`, then `skills/create-feature/SKILL.md`, then `skills/create-task/SKILL.md` |
| 2     | [STEP-002] |        | `skills/git-commit/SKILL.md` |
| 3     | [STEP-003] |        | `skills/git-commit/SKILL.md` |
| 4     | [STEP-004] |        | `skills/plan-implementation/SKILL.md` |
| 5     | [STEP-005] |        | `skills/plan-implementation/SKILL.md` |
| 6     | [STEP-006] |        | `skills/review-pull-request/SKILL.md` |
| 7     | [STEP-007] |        | `skills/review-pull-request/SKILL.md` |
| 8     | [STEP-008] |        | `skills/review-pull-request/SKILL.md`, then `skills/review-pull-request/references/best-practices.md` |
| 9     | [STEP-009] |        | `skills/merge-pull-request/SKILL.md` |
| 10    | [STEP-010] |        | `skills/merge-pull-request/SKILL.md` |
| 11    | [STEP-011] |        | `skills/update-deps/SKILL.md` |
| 12    | [STEP-012] |        | `skills/create-tests/references/tdd-unit.md`, then `skills/create-tests/references/vitest.md`, then `skills/create-tests/references/flutter.md` |
| 13    | [STEP-013] |        | `skills/implement-next-step/SKILL.md` |

## Commit gate

This repository has no `lint`, `test`, or `build` command. This plan has no commit-gate command. A step does not run one. The human commits the step's change when they choose to.

## [STEP-001] Settle immediate issue creation

**Status:**

**Choice:** unsettled. Set this to A or B before implementation.

- A. When the human asks to create the issue immediately, skip the approval wait and create the draft just written.
- B. Always show the draft and wait for approval. "Create it immediately" does not skip that wait.

**Acceptance criteria:** In `create-bug`, `create-feature`, and `create-task`, the create step states one behavior for an immediate-create request, and that behavior is the one named in **Choice**. A careful reader cannot also require the other behavior.

**Files**

1. `skills/create-bug/SKILL.md` — the create step (workflow item 7).
2. `skills/create-feature/SKILL.md` — the create step (workflow item 6).
3. `skills/create-task/SKILL.md` — the create step (workflow item 7).

**Change**

Each of those steps now says both of these:

- Show the full draft in chat for approval before `gh` creates it, unless the human asked to create it immediately.
- The created issue is that approved draft.

Reading A treats the `unless` clause as permission to create without a separate approval. Reading B treats "approved draft" as a requirement that approval always happens, so the `unless` clause has nothing clear to change.

Rewrite that step in all three files so only the behavior named in **Choice** remains. Use the same behavior in all three. Do not add the `create-tasks` "always wait" rule, and do not remove it from `create-tasks`.

**Done when:** the acceptance criteria hold.

**Commit:** there is no commit-gate command. The human commits this step's change.

## [STEP-002] Define which branch name carries the issue

**Status:**

**Choice:** unsettled. Set this to A or B before implementation.

- A. Only a branch named `<issue-number>-<title-slug>` is "named for" that issue. A `feature/` branch is not, including `feature/reset-the-warp-core`. The first commit uses the issue intent only on that exact name.
- B. A branch is "named for" an issue when its name refers to that issue, including the `feature/<title-slug>` form. The first commit on those branches uses the issue intent.

**Acceptance criteria:** The description and **Associated branch** in `git-commit` use one definition. The first-commit rule in **Which message** uses that same definition. A careful reader cannot apply the other definition.

**Files**

1. `skills/git-commit/SKILL.md` — the description, **Which message** item 3, and **Associated branch**.

**Change**

The description says: "On a branch named for a GitHub issue, the first commit follows the issue intent."

**Associated branch** says a branch is associated only when its name is `<issue-number>-<title-slug>`, and that `feature/reset-the-warp-core` is not associated. **Which message** item 3 keys off "Associated with a GitHub issue," not off "named for."

Rewrite the description, item 3, and **Associated branch** so they share the definition named in **Choice**. Later commits on any non-main branch stay `WIP -` plus a short imperative. Do not change that later-commit rule.

**Done when:** the acceptance criteria hold.

**Commit:** there is no commit-gate command. The human commits this step's change.

## [STEP-003] Settle amend after a rejected hook

**Status:**

**Choice:** unsettled. Set this to A or B before implementation.

- A. When the human explicitly asks to amend, amend, including a commit a hook just rejected.
- B. A commit a hook rejected is never amended. Fix the failure and create a new commit. An explicit amend request does not cover that rejected commit.

**Acceptance criteria:** The opening amend rule and the rejected-hook paragraph describe one outcome for "the human asks to amend a commit a hook rejected." A careful reader cannot also follow the other outcome.

**Files**

1. `skills/git-commit/SKILL.md` — the opening paragraph of **Git commit**, and the rejected-hook paragraph under **Commit**.

**Change**

The opening says: "Do not amend unless the user explicitly asks."

**Commit** says: "If a hook rejects the commit, fix the failure and create a new commit. Do not amend that rejected commit."

Rewrite both so only the behavior named in **Choice** remains. Leave the rest of the amend ban, the no-force-push rule, and the new-commit-after-rejection path in place except where **Choice** changes the rejected-hook case.

**Done when:** the acceptance criteria hold.

**Commit:** there is no commit-gate command. The human commits this step's change.

## [STEP-004] Scope the git-commit handoff in plan-implementation

**Status:**

**Choice:** unsettled. Set this to A or B before implementation.

- A. The handoff covers only a rejected hook and the push. Staging stays "only root `PLAN.md`." The message stays that subject line only. A rejected hook still keeps this subject and creates a new commit rather than amending.
- B. The whole **git-commit** **Commit** section applies after the handoff, including its message body and its rule that an empty index means stage every current change.

**Acceptance criteria:** **Commit the plan** states one relationship to **git-commit** **Commit**. A careful reader cannot also stage other files, add a body, or apply **Which message**, unless **Choice** B says the body and the stage-everything rule apply.

**Files**

1. `skills/plan-implementation/SKILL.md` — **Commit the plan**.

**Change**

**Commit the plan** says all of these:

- Do not apply **git-commit** **Which message**.
- The message is that subject line only.
- Stage only root `PLAN.md`, then commit that subject.
- Follow **git-commit** **Commit** for a rejected hook and the push.

**git-commit** **Commit** also says to stage every current change when nothing is staged, and its sample message has a subject and a body.

Reading A limits the handoff to the hook paragraph and the push paragraph. Reading B imports the whole **Commit** section, which fights the subject-only message and the "stage only `PLAN.md`" rule.

Rewrite **Commit the plan** so only the behavior named in **Choice** remains. Keep the subject rules (lowercase imperative, no period, no `WIP -` prefix, subject line only) unless **Choice** B replaces the subject-only rule.

**Done when:** the acceptance criteria hold.

**Commit:** there is no commit-gate command. The human commits this step's change.

## [STEP-005] Say who commits a plan step

**Status:**

**Choice:** unsettled. Set this to A or B before implementation.

- A. The human commits each implementation step. The agent does not. The step footer means the gate is clean for that human commit. This plan's own "no commit gate" note stays a session waiver, not a second reading.
- B. The agent git-commits each implementation step after the gate succeeds. The sentence "the human commits" is removed or rewritten so it no longer says the human commits the step.

**Acceptance criteria:** The **Commit gate** section and the step template's `**Commit:**` line assign step commits to one actor. A careful reader cannot also assign them to the other actor.

**Files**

1. `skills/plan-implementation/SKILL.md` — the **Commit gate** blurb in **PLAN.md sections**, and the step template's `**Commit:**` line.

**Change**

The **Commit gate** blurb says "the human commits." The template then says:

```markdown
**Commit:** the commit-gate commands succeed with no warning or error.
```

A careful reader can take `**Commit:**` as "create a git commit" or as "the gate is clean."

Rewrite the blurb and the template line so only the actor named in **Choice** remains. Do not change **Commit the plan**, which is the commit of `PLAN.md` itself and is [STEP-004].

**Done when:** the acceptance criteria hold.

**Commit:** there is no commit-gate command. The human commits this step's change.

## [STEP-006] Settle review commits that start on main

**Status:**

**Choice:** unsettled. Set this to A or B before implementation.

- A. On `main`, ask the **On main** question and wait. Do not commit in that turn. If the human wants a new branch, create the confirmed branch and stop without committing. A later request performs the commit.
- B. After the human answers, commit immediately with subject `WIP - review pull request`. Commit on `main` when they said to commit there. Commit on the new branch when they asked for one. "Stop there" only forbids inventing a new message. "Do not commit while following **On main**" only forbids committing before they answer.

**Acceptance criteria:** The `main` paragraph under **Commit the review** describes one sequence. A careful reader cannot both stop without a commit and commit in that same turn.

**Files**

1. `skills/review-pull-request/SKILL.md` — the `main` paragraph in **Commit the review**.

**Change**

That paragraph says all of these:

- Ask the question in **git-commit** **On main** and wait.
- If the human wants a new branch, create the confirmed branch and stop there.
- The commit is the one below, with subject `WIP - review pull request`, on `main` or on that new branch.
- Do not commit while following **On main**.

Rewrite the paragraph so only the sequence named in **Choice** remains. Keep the subject `WIP - review pull request` unless the rewrite has to mention it only as the subject of a later commit.

**Done when:** the acceptance criteria hold.

**Commit:** there is no commit-gate command. The human commits this step's change.

## [STEP-007] Scope the git-commit handoff in review-pull-request

**Status:**

**Choice:** unsettled. Set this to A or B before implementation.

- A. The handoff covers only a rejected hook and the push. Staging stays "only the review file." The message stays the subject line `WIP - review pull request`. A rejected hook keeps that subject and creates a new commit rather than amending.
- B. The whole **git-commit** **Commit** section applies, including its message body and its rule that an empty index means stage every current change.

**Acceptance criteria:** **Commit the review** states one relationship to **git-commit** **Commit**. A careful reader cannot also follow the other relationship.

**Files**

1. `skills/review-pull-request/SKILL.md` — the handoff sentence in **Commit the review**.

**Change**

**Commit the review** says the message is that subject line only, says to stage only the review file, and says: "Follow **git-commit** **Commit** for a rejected hook and the push."

**git-commit** **Commit** also stages every current change when nothing is staged, and its sample message has a body.

Rewrite the handoff so only the behavior named in **Choice** remains. Leave the `main` paragraph to [STEP-006]. Use the same staging and message limits the file already states unless **Choice** B replaces them.

**Done when:** the acceptance criteria hold.

**Commit:** there is no commit-gate command. The human commits this step's change.

## [STEP-008] Settle where review documentation links point

**Status:**

**Choice:** unsettled. Set this to A or B before implementation.

- A. A **Documentation** link is always a URL from `references/best-practices.md`. The skill no longer allows links elsewhere.
- B. A **Documentation** link may leave that file when the human asked for another source or the topic is not covered there. The reference file allows those same exceptions.

**Acceptance criteria:** **Documentation links** in the skill and the opening rule in `references/best-practices.md` describe one link policy. A careful reader cannot also follow the other policy.

**Files**

1. `skills/review-pull-request/SKILL.md` — **Documentation links**.
2. `skills/review-pull-request/references/best-practices.md` — the opening paragraph.

**Change**

The skill says: "Do not link elsewhere unless the user asked or the topic is not covered in that file."

The reference says: "Use only URLs from this file in the **Documentation** field when they match the change."

Rewrite both so only the policy named in **Choice** remains. Keep the rule that **Documentation** is omitted when the finding is clear from the diff alone.

**Done when:** the acceptance criteria hold.

**Commit:** there is no commit-gate command. The human commits this step's change.

## [STEP-009] Settle when a WIP history squashes

**Status:**

**Choice:** unsettled. Set this to A or B before implementation.

- A. One commit is a rebase, even when its subject starts with `WIP - `. Squash only when there is more than one commit and at least one subject starts with `WIP - `. A WIP mention in a body does not count.
- B. Squash whenever any commit subject counts as WIP, including a history of one WIP commit. Remove "One WIP commit is a rebase."

**Acceptance criteria:** The description and **Strategy** name one squash rule and one spelling of a WIP subject. A careful reader cannot rebase a case the description squashes, or the reverse.

**Files**

1. `skills/merge-pull-request/SKILL.md` — the description, and **Strategy**.

**Change**

The description says: "Squash when any commit subject is WIP."

**Strategy** says a WIP subject starts with `WIP - `, that one commit is a rebase, that one WIP commit is a rebase, and that squash applies when there is more than one commit and at least one subject starts with `WIP - `.

"WIP" in the description can mean the prefix `WIP - ` or any subject a reader would call WIP. The one-commit case rebases in **Strategy** and squashes in the description when that commit is WIP.

Rewrite the description and **Strategy** so only the rule named in **Choice** remains, and so both places spell a WIP subject the same way. Do not change the removal commit that uses `remove plan and review files`, and do not change "use the first commit's message" for the squash merge itself.

**Done when:** the acceptance criteria hold.

**Commit:** there is no commit-gate command. The human commits this step's change.

## [STEP-010] Settle git pull after the merge

**Status:**

**Choice:** unsettled. Set this to A or B before implementation.

- A. `git pull` after switching to `main` is allowed. The ban on merge commits forbids `git merge` and `gh pr merge --merge`. It does not forbid `git pull`.
- B. `git pull` can create a merge commit, so it is not allowed. Update `main` with a fast-forward-only pull. The ban on merge commits stays in force for that update.

**Acceptance criteria:** The opening merge ban and **After the merge** describe one update of `main`. A careful reader cannot treat `git pull` as both forbidden and required.

**Files**

1. `skills/merge-pull-request/SKILL.md` — the opening paragraph, and **After the merge**.

**Change**

The opening says: "Never create a merge commit. Do not pass `--merge`. Do not use `git merge`."

**After the merge** runs `git pull` with no fast-forward limit.

Rewrite those two places so only the behavior named in **Choice** remains. Leave the rebase and squash merge commands as they are. Leave the force-push exception in **Remove plan and review** as it is.

**Done when:** the acceptance criteria hold.

**Commit:** there is no commit-gate command. The human commits this step's change.

## [STEP-011] Settle which version is classified

**Status:**

**Choice:** unsettled. Set this to A or B before implementation.

- A. Classify from the installed version recorded in the lockfile. "Currently specified version" means that installed version. Do not classify from the lower bound of a range. `wanted` stays unused as a target when a newer same-major version exists.
- B. Classify from the version written in the manifest specifier, including the number inside `^` or `~`. The installed version is the rollback target, not the classification base.

**Acceptance criteria:** **Version policy** and workflow step 3 name one classification base. The `^1.2.3` → `^1.8.1` example matches that base. A careful reader cannot classify from the other base when the specifier and the installed version differ.

**Files**

1. `skills/update-deps/SKILL.md` — the opening of **Version policy**, the range-operator bullets, and workflow step 3 **Classify**.

**Change**

**Version policy** says: "Compare the **currently specified** version to the newest published version."

The example moves `^1.2.3` to `^1.8.1` using the numbers in the specifier.

Step 3 says: "Classify against the installed version, not against the minimum of the range."

Rewrite those passages so only the base named in **Choice** remains. Keep major upgrades unapplied. Keep the rule that the range operator stays (`^`, `~`, or an exact pin). Keep rollback to the version recorded in step 3.

**Done when:** the acceptance criteria hold.

**Commit:** there is no commit-gate command. The human commits this step's change.

## [STEP-012] Settle how new tests nest

**Status:**

**Choice:** unsettled. Set this to A or B before implementation.

- A. Neighboring tests win. Use one inner `describe` or `group` per exported function only when the file has no hierarchy to extend.
- B. Always use one inner `describe` or `group` per exported function or interactive unit, even when neighboring tests in that file are flat.

**Acceptance criteria:** The structure section in all three reference files states one nesting rule. A careful reader of a file that already has a flat layout cannot also be required to follow the other rule.

**Files**

1. `skills/create-tests/references/tdd-unit.md` — **Test file structure**.
2. `skills/create-tests/references/vitest.md` — **Test file structure**.
3. `skills/create-tests/references/flutter.md` — **Test file structure**.

**Change**

Each file says both of these:

- Do not assume every function gets its own root-level `describe` or `group`. Extend the existing hierarchy.
- One inner `describe` or `group` per exported function, or per interactive unit.
- Match the naming, nesting, and assertion style of neighboring tests in the same file.

When neighbors are flat, the "one inner block per function" rule and the "match neighbors" rule ask for different trees.

Rewrite the structure section in all three files so only the rule named in **Choice** remains. Keep Flutter on `group` and the other two on `describe`. Do not change spec location or the run command.

**Done when:** the acceptance criteria hold.

**Commit:** there is no commit-gate command. The human commits this step's change.

## [STEP-013] Settle a tests-only step whose tests fail on purpose

**Status:**

**Choice:** unsettled. Set this to A or B before implementation.

- A. On the tests-only path, a test failure caused by behavior that is not in the tree does not block **Mark complete**. Other gate failures still block it.
- B. **Mark complete** refuses a failing gate command, including that expected test failure. The step stays incomplete until the tests pass.

**Acceptance criteria:** The tests-only path and **Mark complete** agree on whether that expected failure can stand while Status becomes `complete`. A careful reader cannot also apply the other rule.

**Files**

1. `skills/implement-next-step/SKILL.md` — tests-only items 4 and 5, and **Mark complete** item 1.

**Change**

The tests-only path says a test failure caused by missing behavior is the expected result, and that a gate command other than that expected failure must succeed.

**Mark complete** says: if any command fails or warns, do not mark the step.

Rewrite those lines so only the behavior named in **Choice** remains. Leave the ban on editing production code on the tests-only path. Leave the ban on committing. Leave "do not mark the step complete" in the turn that only implements or only writes tests. This step is about the later turn where the human says the step is complete.

**Done when:** the acceptance criteria hold.

**Commit:** there is no commit-gate command. The human commits this step's change.
