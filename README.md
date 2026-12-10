# Agent Skills

Skills for the path from a written intent to a reviewed pull request. Install them in [Grok Build](#grok-build) from GitHub, or as a [Claude Code](https://docs.anthropic.com/en/docs/claude-code) plugin (`.claude-plugin/`). A Cursor manifest remains at `.cursor-plugin/`. The loop below is the one those skills implement.

`git-commit`, `create-tests`, and `update-deps` stay outside that loop.

Skills live under [`skills/`](skills/) as standard Agent Skills (`SKILL.md` per folder).

---

## Usage

After [installing](#installation), open the **repository you are working in**. Issue skills read that repo’s `.github/ISSUE_TEMPLATE/` files; run `gh auth login` if you want the agent to create issues with the GitHub CLI.

Invoke a skill with **`/skill-name`** in Grok Build or Claude Code. **`create-tasks`** and **`update-deps`** run only when you invoke them by name. For the other skills, you can paste a prompt like the samples below—the agent can match the skill from context when the description fits.

### Loop

1. [capture-intent](skills/capture-intent/) writes one root `INTENT.md`. The file is a working draft and is not committed. This skill does not create the GitHub issue.
2. [create-feature](skills/create-feature/), [create-task](skills/create-task/), or [create-bug](skills/create-bug/) files the issue from that accepted intent, or from a prompt. A target repository needs `.github/ISSUE_TEMPLATE/bug.md`, `feature.md`, and `task.md`. This repository does not add those templates to target repos. If any of the three is missing, the issue skill names the missing files and waits.
   1. A feature must be broken into leaf child tasks with [create-tasks](skills/create-tasks/) (`/create-tasks #N`).
   2. A feature is never planned directly.
   3. A task is one unit of work: [create-task](skills/create-task/) creates it stand-alone unless the human names a parent feature, and a task is never a parent. A stand-alone task may reference a related feature or another task, and it is not a child of that issue.
   4. A bug is a stand-alone defect and is never split. It may reference a related feature or task, and it is never a child of that issue. The tree is only a feature and its child tasks.
3. [plan-implementation](skills/plan-implementation/) writes one root `PLAN.md` for a task or a bug. Give an issue number, or invoke the skill with no other text on a branch named `<number>-<description>` when that issue exists. Each step lists the test files for that change. A feature is refused until [create-tasks](skills/create-tasks/) has divided it. After writing root `PLAN.md`, the skill commits that file with a subject that names the plan's main goal, such as `create the profile editor`, and pushes.
4. [implement-next-step](skills/implement-next-step/) carries out the next incomplete step and asks the human to validate it. It marks the step complete only after the human says it is complete. The human commits. The skill does not commit and does not open the pull request. When the human says `tests only` or `tests-only`, the skill writes that step’s tests and leaves production code unchanged.
5. [create-pull-request](skills/create-pull-request/) opens the pull request. The title and body come from the change. A branch named for a GitHub issue associates the pull request with that issue.
6. [review-pull-request](skills/review-pull-request/) writes `REVIEW.md`, commits that file with the subject `WIP - review pull request`, and pushes. It does not post on the pull request.
7. The human addresses that feedback with ordinary prompts. No skill owns that turn.
8. [merge-pull-request](skills/merge-pull-request/) merges the pull request by rebase or squash. It never creates a merge commit. When a root `PLAN.md` or `REVIEW.md` exists on the branch, the skill removes them before merging. When the branch has more than one commit and any subject starts with `WIP - `, it squashes and uses the first commit's message. A single commit is a rebase. Then it switches to `main`, pulls, and deletes that pull request's local and remote branches.

| Skill | Purpose |
| ----- | ------- |
| [capture-intent](skills/capture-intent/) | Write an uncommitted root `INTENT.md` and recommend feature, task, or bug |
| [create-feature](skills/create-feature/) | File a feature that must be split into child tasks |
| [create-tasks](skills/create-tasks/) | Divide a feature into leaf child tasks (`/create-tasks #N`) |
| [create-task](skills/create-task/) | File one task, stand-alone unless the human names a parent feature. A stand-alone task may reference a related feature or another task, and it is not a child of that issue |
| [create-bug](skills/create-bug/) | File a stand-alone bug. It may reference a related feature or task, and it is never a child of that issue |
| [plan-implementation](skills/plan-implementation/) | Write one root `PLAN.md` for a task or a bug, commit it with a subject that names the plan's main goal, such as `create the profile editor`, and push. Give an issue number, or invoke it with no other text on a branch named `<number>-<description>` when that issue exists |
| [implement-next-step](skills/implement-next-step/) | Implement the next incomplete step, including `tests only`, and mark it complete after the human validates it |
| [create-pull-request](skills/create-pull-request/) | Open a pull request from the branch change. Associate it when the branch names an issue |
| [review-pull-request](skills/review-pull-request/) | Write `REVIEW.md`, commit it with the subject `WIP - review pull request`, and push. Do not post on the pull request |
| [merge-pull-request](skills/merge-pull-request/) | Rebase, or squash with the first commit's message when the branch has more than one commit and any subject starts with `WIP - `. Remove root `PLAN.md` and `REVIEW.md` when they exist, then update `main` and delete the branch |
| [create-tests](skills/create-tests/) | Unit tests for behavior already in the codebase. Detects Vitest, Flutter, or another TDD-style unit runner such as Jasmine, and loads only that guide. |
| [update-deps](skills/update-deps/) | Patch and minor npm/pnpm updates. Leaves major upgrades unapplied and writes `update-report.md`. |
| [git-commit](skills/git-commit/) | Commit the current changes with a message based on those changes, and push after a successful commit. On `main`, confirm whether to commit there or create a branch first |

### [capture-intent](skills/capture-intent/)

```text
/capture-intent
I want a shared inbox that files each request as a bug, a feature, or a task.
```

### [create-feature](skills/create-feature/)

```text
/create-feature
Add GitHub OAuth as a sign-in option alongside email/password.
```

### [create-tasks](skills/create-tasks/)

```text
/create-tasks #123
```

### [create-task](skills/create-task/)

```text
/create-task
Bump TypeScript to 5.7 across the monorepo and fix any new type errors in the Vue app package.
```

### [create-bug](skills/create-bug/)

```text
/create-bug
On mobile Safari, the checkout button stays disabled after autofill until the page is refreshed.
```

### [plan-implementation](skills/plan-implementation/)

```text
/plan-implementation 441
```

On branch `441-reset-the-warp-core`, when issue 441 exists:

```text
/plan-implementation
```

### [implement-next-step](skills/implement-next-step/)

```text
/implement-next-step
```

```text
/implement-next-step
tests only
```

### [create-pull-request](skills/create-pull-request/)

```text
/create-pull-request
```

### [review-pull-request](skills/review-pull-request/)

```text
/review-pull-request #87
```

### [merge-pull-request](skills/merge-pull-request/)

```text
/merge-pull-request
```

### [create-tests](skills/create-tests/)

```text
/create-tests Cover the logout flow in AuthService.
```

### [update-deps](skills/update-deps/)

```text
/update-deps
```

### [git-commit](skills/git-commit/)

```text
/git-commit
```

---

## Installation

Pick the path that matches your editor. **Plugin install** is the easiest way to get every skill and stay updatable. **Manual install** copies skill folders into discovery directories—you can mix, match, and install only the skills you want.

### Grok Build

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

---

### Claude Code

Claude Code reads the `.claude-plugin/` manifest and loads skills from this repo when the plugin is installed.

#### Install from GitHub (recommended)

**One step in Claude Code 2.1.275+** (in the Claude Code session):

```text
/plugin install my-skills --marketplace kensodemann/my-skills
```

If the marketplace is not registered yet, Claude adds it from the GitHub repo automatically.

**CLI** (same result; useful for scripts):

```bash
claude plugin install my-skills --marketplace kensodemann/my-skills
```

Or add the marketplace explicitly, then install:

```bash
claude plugin marketplace add kensodemann/my-skills
claude plugin install my-skills
```

**Install scope** (`-s` / `--scope`):

| Scope | Meaning |
| ----- | ------- |
| `user` (default) | Plugin available for **you** across projects (stored in user settings). |
| `project` | Plugin tied to the **current project** (checked in or referenced from project config). |
| `local` | Machine-local install for experimentation; not shared as project config. |

List installed plugins: `claude plugin list`.

#### Release zip (optional)

Tagged releases attach `my-skills-vX.Y.Z.zip` containing only the `skills/` tree. You can unzip individual skill folders into a manual path (see below) without installing the full plugin.

---

### Manual

Manual setup means copying **one or more** folders from `skills/<skill-name>/` (each folder contains a `SKILL.md`) into a directory your agent already scans. You do **not** need to copy `.claude-plugin/` or `.cursor-plugin/` unless you are packaging your own plugin.

Use manual install when you want **only some skills**, a **fork or pin** of one skill, or to **vendor** skills into a repo’s git history.

#### Where skills can live

Paths are grouped by **who sees them** and **which tools** pick them up.

| Location | Scope | Grok Build | Claude Code | Typical use |
| -------- | ----- | :--------: | :---------: | ----------- |
| `~/.grok/skills/<skill-name>/` | User (this machine) | Yes | — | Personal default in Grok Build for all projects |
| `.grok/skills/<skill-name>/` | Project (this repo) | Yes | — | Team-shared Grok Build skills committed with the project |
| `~/.agents/skills/<skill-name>/` | User | Yes | — | Alternate Agent Skills path at user scope |
| `.agents/skills/<skill-name>/` | Project | Yes | — | Alternate Agent Skills path in the project |
| `~/.claude/skills/<skill-name>/` | User | Yes | Yes | Personal skills. Loads as `<name>@skills-dir` only when the folder contains `.claude-plugin/plugin.json`; a folder with only `SKILL.md` is a plain skill |
| `.claude/skills/<skill-name>/` | Project | Yes | Yes | Project-vendored skills via git. A project `@skills-dir` plugin loads from the session’s primary working directory after workspace trust; it does not walk parent directories the way a plain skill does |
| `~/.cursor/skills/<skill-name>/` | User (this machine) | Yes | — | Cursor layout that Grok Build scans by default |
| `.cursor/skills/<skill-name>/` | Project (this repo) | Yes | — | Project Cursor layout that Grok Build scans by default |

Grok Build scans `.claude/skills/` and `.cursor/skills/` by default. It does not scan `.codex/skills/`.

**What “user” vs “project” means**

- **User** paths live under your home directory. They apply across repositories on this machine, are **not** committed to git, and are appropriate for personal preferences or trying a skill before adding it to a repo.
- **Project** paths live inside a repository (or monorepo subtree). They are **version-controlled** with the project, so everyone who clones the repo gets the same skills. In monorepos, nested folders such as `apps/web/.grok/skills/` or `apps/web/.claude/skills/` are supported; skills there are scoped to that part of the tree. Grok Build loads a nested skill directory when the session starts in that directory or in a child of it, because discovery walks from the working directory up to the repo root. A session started at the repo root does not load a nested directory below it at startup. For Claude Code, a nested `.claude/skills/` below the start directory loads the first time Claude reads or edits a file there.

#### Example: copy one skill into a project

From this repository’s root:

```bash
mkdir -p /path/to/your-repo/.grok/skills
cp -R skills/review-pull-request /path/to/your-repo/.grok/skills/
```

Commit `.grok/skills/review-pull-request/` if you want the team to share it.

#### Example: symlink while developing this repo

```bash
mkdir -p ~/.grok/skills
ln -s /path/to/my-skills/skills/review-pull-request ~/.grok/skills/review-pull-request
```

Grok Build reloads skills when the files change on disk. For Claude Code, run `/reload-skills` when a new skill does not appear. Live change detection covers `SKILL.md` text.

#### Plugin install vs manual copy

| Approach | Pros | Tradeoffs |
| -------- | ---- | --------- |
| **Plugin install** (Grok Build) | All skills and metadata; installs from the GitHub repo as in [Grok Build](#grok-build) above; update with `grok plugin update` | Installs the whole plugin bundle |
| **Plugin install** (Claude Code) | All skills and metadata; installs from the marketplace as in [Claude Code](#claude-code) above | Installs the whole plugin bundle |
| **Manual copy** | Cherry-pick skills; full control in git | You manage updates yourself; must use a discovery path (not root `skills/` here) |

---

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for skill layout, validation, and releases.
