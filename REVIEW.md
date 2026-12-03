# Review: Align README with Grok Build install and skill behavior (#12)

## Summary

Reviewed the README diff on [pull request #12](https://github.com/kensodemann/my-skills/pull/12) against the skill files under `skills/` and the Grok Build plugin and skills guides. Root `PLAN.md` is ignored. The loop is renumbered to 1–8, the Grok Build install steps match a direct GitHub install, and the manual table now describes Grok and Claude discovery. Approve. DOC-001 is closed: loop item 8 and the merge purpose cell now use the `WIP - ` prefix and the multi-commit condition. DOC-002 is closed: the `git-commit` cell now confirms whether to commit on `main` or create a branch, and the generic `create-tests` cell is accepted. DOC-003 is closed: the opening and the invoke line name Grok Build and Claude Code, and the opening notes the Cursor manifest at `.cursor-plugin/`. DOC-004 is closed: the manual sentence names `.claude-plugin/` and `.cursor-plugin/`, and the discovery table has user and project `.cursor/skills/` rows.

## Finding counts

| Category                                   | Count |
| ------------------------------------------ | ----: |
| 🔒 Security concerns (immediate attention) |     0 |
| ⚡ Performance issues/optimizations        |     0 |
| 🧹 Code cleanup and maintainability        |     0 |
| 📚 Documentation gaps                      |     0 |
| ✅ Positive feedback                       |     3 |
| 🚨 Critical blockers                       |     0 |
| 💭 Questions for discussion                |     0 |
| **Total**                                  |     3 |

Counts are open findings. DOC-001, DOC-002, DOC-003, and DOC-004 are closed and are not included.

## Findings

### 📚 Documentation gaps

[DOC-001]

**Status:** Closed. Loop item 8 and the merge purpose cell now state the `WIP - ` prefix and the multi-commit condition, and they treat a single commit as a rebase.

**Issue:** Loop item 8 and the `merge-pull-request` purpose cell say the skill squashes whenever any commit subject is `WIP`. `skills/merge-pull-request/SKILL.md` squashes only when the branch has more than one commit and at least one subject starts with `WIP - ` (the prefix, including the spaces around the hyphen). One commit is a rebase, including a single subject that starts with `WIP - `. A `WIP` mention in a commit body does not count.

**Suggestion:** State the prefix and the multi-commit condition in both places.

Loop item 8:

```markdown
8. [merge-pull-request](skills/merge-pull-request/) merges the pull request by rebase or squash. It never creates a merge commit. When a root `PLAN.md` or `REVIEW.md` exists on the branch, the skill removes them before merging. When the branch has more than one commit and any subject starts with `WIP - `, it squashes and uses the first commit's message. A single commit is a rebase. Then it switches to `main`, pulls, and deletes that pull request's local and remote branches.
```

Purpose cell:

```markdown
| [merge-pull-request](skills/merge-pull-request/) | Rebase, or squash with the first commit's message when the branch has more than one commit and any subject starts with `WIP - `. Remove root `PLAN.md` and `REVIEW.md` when they exist, then update `main` and delete the branch |
```

**Why:** A reader who follows the README will expect a squash that the skill will not perform. The `WIP - ` prefix is also the subject form `git-commit` writes, so the two skills should use the same token.

[DOC-002]

**Status:** Closed. The `git-commit` cell now asks whether to commit on `main` or create a branch, and the comma splice is gone. The `create-tests` cell stays "Tests for behavior already in the codebase." Dropping Vitest leaves that sentence true and less precise. The skill will be made generic shortly, so restoring Vitest in the table is not required.

**Issue:** Two purpose cells that this pull request rewrote no longer match the skills.

- `create-tests` changed from "Vitest tests for behavior already in the codebase" to "Tests for behavior already in the codebase." The skill description and body are Vitest-specific: they tell the agent to follow the repo's Vitest harness and to run the project's Vitest command.
- `git-commit` says "On `main`, confirm a branch first." The skill asks whether to commit on `main` or create a branch, and it waits before doing either. The same cell is a comma splice: "Commit the current changes with a message chosen from the branch, push after a successful commit."

**Suggestion:**

```markdown
| [create-tests](skills/create-tests/) | Vitest tests for behavior already in the codebase |
| [git-commit](skills/git-commit/) | Commit the current changes, choose the message from the branch, and push after a successful commit. On `main`, confirm whether to commit there or create a branch first |
```

Keep the same punctuation as the other purpose cells (no trailing period).

**Why:** The table is the short contract for each skill. Dropping Vitest sends people to a general test skill this repo does not ship. "Confirm a branch first" reads as if a commit on `main` is refused.

[DOC-003]

**Status:** Closed. The opening and the invoke line name Grok Build and Claude Code, matching Installation. The opening includes "A Cursor manifest remains at `.cursor-plugin/`."

**Issue:** The opening still says this repo ships a Claude Code plugin and a Cursor plugin, and that the loop is the one both plugins ship. The invoke line, which this pull request edited, still names Cursor IDE, `agent`, and Claude Code. Installation no longer documents Cursor. It documents Grok Build and Claude Code. Grok Build is not named in the opening or in the invoke line. The repository still contains `.cursor-plugin/plugin.json`.

**Suggestion:** Name the installs the Installation section actually explains, and point at the Cursor manifest in one sentence so the file on disk is not a surprise.

```markdown
Skills for the path from a written intent to a reviewed pull request. Install them in [Grok Build](#grok-build) from GitHub, or as a [Claude Code](https://docs.anthropic.com/en/docs/claude-code) plugin (`.claude-plugin/`). A Cursor manifest remains at `.cursor-plugin/`. The loop below is the one those skills implement.
```

```markdown
Invoke a skill with **`/skill-name`** in Grok Build or Claude Code. **`create-tasks`** and **`update-deps`** run only when you invoke them by name. For the other skills, you can paste a prompt like the samples below—the agent can match the skill from context when the description fits.
```

If Cursor install should stay in this README, restore a short Cursor section instead of removing those names from the opening.

**Why:** The first screen and the install section currently describe different products. Someone who follows the opening looking for Cursor steps will not find them, and someone who just installed for Grok Build is told to invoke skills in Cursor IDE or `agent`.

[DOC-004]

**Status:** Closed. The manual sentence names `.claude-plugin/` and `.cursor-plugin/`. The discovery table includes `~/.cursor/skills/<skill-name>/` and `.cursor/skills/<skill-name>/`. The `.codex/skills/` exclusion is unchanged.

**Issue:** The manual-setup sentence now says you do not need to copy `.grok-plugin/` or `.claude-plugin/` unless you are packaging your own plugin. This repository has `.claude-plugin/` and `.cursor-plugin/`. It has no `.grok-plugin/` directory. Below the discovery table, the README says Grok Build scans `.cursor/skills/` by default, but the table has no user or project row for that path, so the scope of the scan is not shown.

**Suggestion:** Name the manifests that are in the tree:

```markdown
Manual setup means copying **one or more** folders from `skills/<skill-name>/` (each folder contains a `SKILL.md`) into a directory your agent already scans. You do **not** need to copy `.claude-plugin/` or `.cursor-plugin/` unless you are packaging your own plugin.
```

Add the compatibility paths the following sentence already relies on:

```markdown
| `~/.cursor/skills/<skill-name>/` | User (this machine) | Yes | — | Cursor layout that Grok Build scans by default |
| `.cursor/skills/<skill-name>/` | Project (this repo) | Yes | — | Project Cursor layout that Grok Build scans by default |
```

Leave the `.codex/skills/` exclusion as it is. Grok Build does not scan that tree.

**Why:** Telling people not to copy a directory that is not in the clone makes the manual path look like it is hiding a Grok manifest. The table is where scope is defined; a sentence that names `.cursor/skills/` without a row does not say whether that is `~/.cursor/skills/`, `.cursor/skills/`, or both.

### ✅ Positive feedback

[POS-001]

**Suggestion:** The outside-the-loop statement now appears once, in the opening, for `git-commit`, `create-tests`, and `update-deps`. The invoke paragraph limits name-only invocation to `create-tasks` and `update-deps`.

**Why:** Those are the only two skills whose frontmatter sets `disable-model-invocation: true`. The other skills, including `create-tests`, can still be matched from a prompt. Saying that once, and naming the two exceptions, matches the skill files.

[POS-002]

**Suggestion:** The Grok Build section is a direct GitHub install, for desktop and for the CLI, with no marketplace step. Desktop uses `/plugins`, then `a`, then `kensodemann/my-skills` or the GitHub URL, then trust. The CLI command is `grok plugin install kensodemann/my-skills --trust`. A new session or `r` in the Plugins tab picks up the install, and the comparison table tells people to update with `grok plugin update`.

**Why:** That matches the plugin guide: `owner/repo` and an `https://github.com/...` URL are the same source, `--trust` skips the confirmation and lets the plugin load, and `r` or a new session reloads a plugin that was just installed.

[POS-003]

**Suggestion:** Loop item 8 and the merge purpose cell now say that root `PLAN.md` and `REVIEW.md` are removed before the merge when they exist, and that the skill then switches to `main`, pulls, and deletes the pull request's local and remote branches.

**Why:** That is the cleanup and the post-merge sequence in `skills/merge-pull-request/SKILL.md`. The `WIP` condition in DOC-001 is closed.
