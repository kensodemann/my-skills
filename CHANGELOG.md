# Changelog

## [3.3.0]

- Resolve dual readings across skills so each instruction has one clear behavior for issue create approval, associated branches, amend after hooks, plan and review commit handoffs, merge WIP and pull rules, dependency classification, test nesting, and tests-only mark-complete.
- Bump release workflow actions to v7 and Node 26.

## [3.2.2]

- `plan-implementation` on `main` with an issue number brings `main` up to date, confirms the issue, and checks out a branch with `gh issue develop` before writing `PLAN.md`.

## [3.2.1]

- `plan-implementation` commits root `PLAN.md` after writing it, with a subject that names the plan's main goal, and pushes.
- `review-pull-request` commits `REVIEW.md` with the subject `WIP - review pull request` and pushes. It still does not post on the pull request.
- Document those commits in the README loop.

## [3.2.0]

- Document Grok Build install from GitHub, with Claude Code beside it, and point manual copies at Grok Build skill paths.
- `plan-implementation` uses the issue number from a branch named `<number>-<description>` when the skill is invoked with no other text and that issue exists.
- `create-tests` covers Vitest, Flutter, and other TDD-style unit runners such as Jasmine, Jest, and Mocha, and follows only the matching guide.

## [3.1.1]

- Keep release steps in a repo-local skill so they are not shipped in the plugin zip.
- `merge-pull-request` removes root `PLAN.md` and `REVIEW.md` before merging, and pushes that removal when either file is committed.
- `review-pull-request` ignores those files, since they do not land on the base branch.

## [3.1.0]

- Add `git-commit` to choose the commit message from the branch, push after a successful commit, and ask before committing on `main`.
- Add `create-pull-request` to open a pull request from the branch change and associate it when the branch names a GitHub issue.
- Add `merge-pull-request` to rebase or squash a pull request without creating a merge commit, then update `main` and delete the branch.
- Document those skills in the README loop.

## [3.0.2]

- Make `create-tasks` and `update-deps` user-invoked only, so they run when named and are not started from a matching request.

## [3.0.1]

- Make `capture-intent` interview one question at a time, gather enough detail for downstream issue templates, and preserve user edits when revising `INTENT.md`.
- Offer to remove root `INTENT.md` after `create-feature`, `create-task`, or `create-bug` creates an issue from it.
- Clarify commit-gate command resolution in `plan-implementation`, including priority order, optional `build`, `make check` overlap with `test`, and recording non-standard commands in local agent config.

## [3.0.0]

- Rename the set of skills from agent-skills to my-skills.

## [2.0.0]

- Add `capture-intent` to interview the user and write an uncommitted root `INTENT.md` before a GitHub issue.
- Add `create-tasks` to divide a feature into leaf child Task issues. Remove `create-subtasks`.
- File features, tasks, and bugs from an accepted `INTENT.md` or a prompt, using the repository issue templates and the matching GitHub issue type.
- A feature is split into child tasks and is never planned directly. A task or a bug is stand-alone and may reference a related issue without becoming its child.
- `plan-implementation` writes root `PLAN.md` only for a task or a bug.
- `implement-next-step` can run `tests only` to write that step’s tests and leave production code unchanged, and requires a clean tree only when starting a step.
- Remove `create-tdd-test-plan` and `create-tdd-tests`. `create-tests` remains for behavior already in the codebase.
- Add bug, feature, and task issue templates, and document the intent-to-review loop in the README.

## [1.2.0]

- Add `plan-implementation` to write a root `PLAN.md` that splits one GitHub issue into reviewable `[STEP-###]` steps.
- Add `implement-next-step` to implement the next incomplete `PLAN.md` step and mark it complete after the user validates it.
- Write `review-pull-request` reports to `REVIEW.md`.
- Document the Cursor CLI bug that pins a plugin to the version first installed, and cloning the repo as a local plugin.
- Clarify the release process in `CONTRIBUTING.md`.

## [1.1.0]

- Add `update-deps` to take patch and minor npm/pnpm upgrades, leave major upgrades unapplied, and write `update-report.md`.

## [1.0.0]

- Initial GitHub workflow skills: `create-feature`, `create-task`, `create-bug`, and `create-subtasks`.
- Add `review-pull-request` skill with local `PRXXX.md` reports, category tags, and per-framework best-practices links.
- Add Vitest skills: `create-tests` for existing behavior, `create-tdd-test-plan` for a `PLAN.md` before implementation, and `create-tdd-tests` for failing tests from that plan or a GitHub issue.
- Add instructions and plugin metadata for Claude and Cursor.
