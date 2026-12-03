# DOC-REFACTOR

## Summary

These are planned changes to [README.md](README.md). Each section below is one change. Work them one by one. Leave a section `open` until that change is done, then set its status to `done` and update the table.

| Change | Status |
| ------ | ------ |
| Renumber the loop and separate the action from the issue-tree rules | open |
| State once that three skills sit outside the loop | open |
| Align the README with behavior the skill files already specify | open |
| Make the Cursor CLI install steps match the pinning warning | open |

## Renumber the loop and separate the action from the issue-tree rules

status: open

In [Usage → Loop](README.md#loop), the source numbers the item after the nested list as `4.`, so the raw file skips `3.`. GitHub disregards later numbers in an ordered list, and the rendered page shows a continuous 1–8. The source numbers 4–9 display as 3–8.

The four items nested under step 2 are mixed. The first is the `create-tasks` action. The other three are rules: a feature is never planned directly, a task is a child only when the human names a parent feature, and a bug is never a child.

Renumber the loop so the source numbers match the rendered sequence. Keep `create-tasks` as the action in that step. Move the feature, task, and bug rules out of that numbered sublist so they read as rules.

## State once that three skills sit outside the loop

status: open

`git-commit`, `create-tests`, and `update-deps` are described as outside the loop in three places:

- The paragraph under the title, before [Usage](README.md#usage).
- The paragraph after the numbered loop and before the skill table.
- The purpose column of those three rows in the skill table.

Keep one statement that those three skills sit outside the loop. Leave the table as the catalog of each skill’s purpose, without repeating the outside-the-loop sentence in both prose paragraphs.

## Align the README with behavior the skill files already specify

status: open

Four README descriptions omit behavior that the skill file states, or they claim a matching rule that two skills turn off. Update the loop text, the skill table, and the usage intro so each of these is visible.

- `git-commit` pushes after a successful commit. The README describes choosing the message from the branch and, on `main`, confirming a branch first.
- `merge-pull-request` removes a root `PLAN.md` and `REVIEW.md` before merging when they exist. It squashes when any commit subject is `WIP`, and it uses the first commit’s message. The README says it merges by rebase or squash, never with a merge commit, then switches to `main`, pulls, and deletes the branch.
- `update-deps` leaves major upgrades unapplied and writes `update-report.md`. The README says it takes patch and minor npm and pnpm updates.
- `create-tasks` and `update-deps` set `disable-model-invocation: true`, so they run when named. The usage intro says a pasted prompt is enough for the agent to match a skill from context. Say that those two run only when invoked by name, and that the other skills can match from context.

## Make the Cursor CLI install steps match the pinning warning

status: open

Under [Cursor Agent CLI (terminal)](README.md#cursor-agent-cli-terminal), the note says a Cursor CLI bug pins the plugin to the version from the first install, and it says to clone the repo into `~/.cursor/plugins/local/` instead. The numbered procedure under that note is the marketplace install: `agent plugin marketplace add`, then `/plugin` inside an `agent` session. The clone path is a parenthetical in the note.

Make the local-clone path the procedure in that section. Keep the marketplace steps available as the method the note currently sets aside, labeled so they are separate from the steps to follow.
