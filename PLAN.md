# PLAN — Correct the README

No GitHub issue. These are planned changes to [README.md](README.md).

`README.md` is the only file the steps change. Its loop list numbers the item after the nested rules as `4.`, so the source skips `3.`. The opening paragraph and the paragraph after the loop both say `git-commit`, `create-tests`, and `update-deps` sit outside the loop, and those three table rows say it again. The merge, commit, and dependency descriptions omit behavior the skill files state, and the usage intro says a pasted prompt matches every skill. The Installation section documents Cursor, including a marketplace install for the CLI and a GitHub install for the IDE. The Manual section tells people to copy skills into Cursor directories.

**Decisions**

- The issue-filing loop item keeps `create-tasks` as its action. The feature, task, and bug rules move into prose directly under that item.
- One sentence in the opening paragraph states that `git-commit`, `create-tests`, and `update-deps` sit outside the loop. The paragraph between the loop and the skill table is removed. Those three table rows describe purpose only.
- Skill behavior is added in the merge loop item, the skill table, and the usage intro. The opening paragraph stays that one sentence.
- The `### Cursor` section is replaced by a `### Grok Build` section. Desktop and CLI both install `kensodemann/my-skills` directly from GitHub. The section does not document a marketplace.
- Manual install uses `~/.grok/skills/` and `.grok/skills/`. The table drops the Cursor and Codex rows. `.agents/skills/` and `.claude/skills/` stay.

**Out of scope**

- Any file other than `README.md`.
- The Claude Code install section and Contributing. [STEP-005] is the only step that edits Manual.
- Skill files, plugin manifests, and the changelog.
- Adding a lint, test, or build command.

**File order**

| Order | Step       | Status | Files        |
| ----- | ---------- | ------ | ------------ |
| 1     | [STEP-001] | complete | `README.md`  |
| 2     | [STEP-002] | complete | `README.md`  |
| 3     | [STEP-003] | complete | `README.md`  |
| 4     | [STEP-004] | complete | `README.md`  |
| 5     | [STEP-005] | complete | `README.md`  |

**Commit gate**

This repository has no lint, test, or build command. No commit-gate commands are listed. A step is done when its acceptance criteria hold. The human commits.

## [STEP-001] Renumber the loop and separate the rules

**Status:** complete

**Acceptance criteria:** In the Usage loop, the source numbers run 1 through 8 with no skipped number. `create-tasks` is the action in the issue-filing item. The feature, task, and bug rules sit in prose under that item and are not numbered loop steps.

**Files**

1. `README.md` — the ordered list under `### Loop`.

**Change**

Renumber the loop so the source numbers match the rendered sequence. The item written as `4.` becomes `3.`, and each later item follows in order, through the merge item as `8.`.

Keep `create-tasks` as the action inside the issue-filing item. Move these three rules out of that item's numbered sublist into prose directly under the item: a feature is never planned directly, a task is a child only when the human names a parent feature, and a bug is never a child.

Leave every other loop sentence as it is.

**Done when:** the acceptance criteria hold. No commit-gate commands are listed.

**Commit:** No commit-gate commands. The human commits.

## [STEP-002] State once that three skills sit outside the loop

**Status:** complete

**Acceptance criteria:** The opening paragraph contains one sentence that `git-commit`, `create-tests`, and `update-deps` sit outside the loop, and it does not restate their purposes. The paragraph between the numbered loop and the skill table is gone. The purpose cells for those three skills do not say they are outside the loop.

**Files**

1. `README.md` — the paragraph under the title, the paragraph after the numbered loop, and the `create-tests`, `update-deps`, and `git-commit` rows of the skill table.

**Change**

In the paragraph under the title, keep one sentence that names `git-commit`, `create-tests`, and `update-deps` as outside the loop. Remove the purpose clauses for those three skills from that paragraph.

Remove the paragraph after the numbered loop that repeats the same outside-the-loop statement and the same three purposes.

In the skill table, remove the trailing "Outside the loop" from the `create-tests`, `update-deps`, and `git-commit` purpose cells. Leave the rest of each purpose cell as it is. [STEP-003] adds the missing behavior to those cells.

**Done when:** the acceptance criteria hold. No commit-gate commands are listed.

**Commit:** No commit-gate commands. The human commits.

## [STEP-003] Align the README with the skill files

**Status:** complete

**Acceptance criteria:** The merge loop item and the `merge-pull-request` table row include removing a root `PLAN.md` and `REVIEW.md` when they exist, and squashing when any commit subject is `WIP` using the first commit's message. The `git-commit` table row includes the push after a successful commit. The `update-deps` table row includes leaving major upgrades unapplied and writing `update-report.md`. The usage intro says `create-tasks` and `update-deps` run only when invoked by name, and that the other skills can match from context.

**Files**

1. `README.md` — the merge item in the Usage loop, the skill-table rows for `git-commit`, `merge-pull-request`, and `update-deps`, and the usage intro that tells the reader to invoke a skill or paste a prompt.

**Change**

Update the merge loop item and the `merge-pull-request` table row. Keep rebase or squash, never a merge commit, then switch to `main`, pull, and delete the pull request's local and remote branches. Add that the skill removes a root `PLAN.md` and `REVIEW.md` before merging when they exist, squashes when any commit subject is `WIP`, and uses the first commit's message.

Update the `git-commit` table row so it also says the skill pushes after a successful commit. Keep the message chosen from the branch and the confirmation before committing on `main`.

Update the `update-deps` table row so it also says the skill leaves major upgrades unapplied and writes `update-report.md`. Keep patch and minor npm and pnpm updates.

Update the usage intro. Say that `create-tasks` and `update-deps` run only when invoked by name. Say that the other skills can match from a pasted prompt when the description fits.

Leave the opening paragraph as the single outside-the-loop sentence from [STEP-002].

**Done when:** the acceptance criteria hold. No commit-gate commands are listed.

**Commit:** No commit-gate commands. The human commits.

## [STEP-004] Replace the Cursor section with Grok Build install steps

**Status:** complete

**Acceptance criteria:** The `### Cursor` section is gone, including the Agent CLI, IDE, and local plugin development subsections. A `### Grok Build` section explains a desktop install and a CLI install. Both install `kensodemann/my-skills` directly from GitHub. The section contains no marketplace install.

**Files**

1. `README.md` — the `### Cursor` section under Installation, from that heading through the end of Local plugin development.

**Change**

Delete the `### Cursor` section: the intro, Cursor Agent CLI, Cursor IDE, and Local plugin development.

Put a `### Grok Build` section in its place. It has two install paths, and neither one adds or browses a marketplace.

Desktop, inside a Grok Build session:

1. Open `/plugins`.
2. Press `a` and enter `kensodemann/my-skills`, or `https://github.com/kensodemann/my-skills`.
3. Trust the plugin when asked. That installs it from the GitHub repository.

CLI, from any directory:

```bash
grok plugin install kensodemann/my-skills --trust
```

`kensodemann/my-skills` is the GitHub repository. `https://github.com/kensodemann/my-skills` is the same install. `--trust` skips the confirmation prompt and lets the plugin load.

After either install, a skill runs with `/skill-name`. A new session, or `r` in the Plugins tab, picks up the install.

Leave the Claude Code and Manual sections unchanged.

**Done when:** the acceptance criteria hold. No commit-gate commands are listed.

**Commit:** No commit-gate commands. The human commits.

## [STEP-005] Clean up the Manual section

**Status:** complete

**Acceptance criteria:** The Manual section documents Grok Build copy paths, `~/.grok/skills/<skill-name>/` and `.grok/skills/<skill-name>/`, in the table and in both examples. It has no Cursor or Codex discovery path. The Claude path notes match Claude Code's current skill and `@skills-dir` rules. The nested-folder, reload, and plugin-comparison text matches Grok Build and Claude Code.

**Files**

1. `README.md` — the `### Manual` section, from that heading through the plugin-install comparison table.

**Change**

Replace the Cursor manual instructions with Grok Build instructions.

- In the opening sentence, name `.grok-plugin/` with `.claude-plugin/` as a manifest a plain skill copy does not need. Drop `.cursor-plugin/`.
- In the location table, replace the `~/.cursor/skills/` and `.cursor/skills/` rows with `~/.grok/skills/<skill-name>/` (user, this machine) and `.grok/skills/<skill-name>/` (project). The Grok Build column is Yes for both. Grok Build also reads `.agents/skills/` and `.claude/skills/` at user and project scope, so those rows stay and the Grok Build column is Yes.
- Remove the `~/.codex/skills/` and `.codex/skills/` rows. Grok Build's Codex skill scan is inert, and Claude Code does not read those paths.
- Rewrite the footnote. Grok Build scans `.claude/skills/` and `.cursor/skills/` by default. It does not scan `.codex/skills/`. Drop the claim that those paths are Cursor compatibility aliases.
- Point both examples at `.grok/skills/` and `~/.grok/skills/`. A symlink of the skill folder is still the development example.
- Remove the Cursor cloud-agent sentence about **Settings → Agents → Sync Skills for Cloud Agents**. Do not add a cloud-sync claim for Grok Build.

Fix these inaccuracies in the same edit.

- The user-row note says Claude auto-loads `@skills-dir` plugins from `~/.claude/skills/`. A folder there, or in the project's `.claude/skills/`, loads as `<name>@skills-dir` only when that folder contains `.claude-plugin/plugin.json`. A folder with only `SKILL.md` is a plain skill. A project `@skills-dir` plugin loads from the session's primary working directory after workspace trust, and it does not walk parent directories the way a plain skill does. Put that on both Claude rows.
- Claude Code does not discover `.agents/skills/`. Leave those Claude cells as no.
- The user-versus-project paragraph says a nested `apps/web/.cursor/skills/` is supported and scoped to that part of the tree. Use `.grok/skills/` and `.claude/skills/` in the example. A session loads a nested skill directory when it starts in that directory or in a child of it, because discovery walks from the working directory up to the repo root. A session started at the repo root does not load a nested directory below it at startup. For Claude Code, a nested `.claude/skills/` below the start directory loads the first time Claude reads or edits a file there.
- The symlink example says to reload the window so Cursor rescans. Grok Build reloads skills when the files change on disk. For Claude Code, run `/reload-skills` when a new skill does not appear. Live change detection covers `SKILL.md` text.
- The comparison table says plugin install is for Cursor or Claude and that updates come through the marketplace. Name Grok Build and Claude Code separately. Grok Build installs from the GitHub repo, as in the Grok Build section, and updates with `grok plugin update`. Claude Code installs from its marketplace, as in the Claude Code section. Manual copy still means the reader manages updates and must use a discovery path. The repository root `skills/` directory is not one of those paths.

Leave the Claude Code install section and the Grok Build section unchanged.

**Done when:** the acceptance criteria hold. No commit-gate commands are listed.

**Commit:** No commit-gate commands. The human commits.
