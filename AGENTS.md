# Working on agent-skills (for agents)

agent-skills is a public, MIT-licensed set of agent skills in SKILL.md format. Each skill is one flat folder, `<slug>/SKILL.md`, with YAML frontmatter `name` (must equal the folder name) and `description`. New hc-team boxes and other consumers install skills straight from this repo's `main`, so whatever merges here ships. [README.md](README.md) lists the skills.

There is no build, no package manager, no tests and no CI workflow. The repo is Markdown only.

## Commands

| What | Command |
| --- | --- |
| Lint | none; the manual checks under Rules (frontmatter, sensitive-pattern scan, no executables, `git diff --check`) |
| Types | none |
| Tests | none |
| Build | none |
| Dev | none; edit `<slug>/SKILL.md` |

## Read before you change

- **What it is for and its constraints:** [PRODUCT.md](PRODUCT.md).
- **How it's laid out and how skills get consumed:** [docs/architecture.md](docs/architecture.md).
- **Decisions, upkeep log and known gaps:** [docs/setup-notes.md](docs/setup-notes.md).

## Rules

### Where each skill is edited

Two repos hold skills. Edit a skill in its source of truth, or the next promotion overwrites your change.

| Skills | Source of truth |
|---|---|
| `code-reviewer`, `debugger`, `design-reviewer`, `designer`, `develop`, `developer`, `explorer`, `learner`, `qa-tester`, `ux-designer` | This repo. Edit here. The private repo's `promote.sh` refuses to promote these. |
| `humanizer`, `ideator`, `ux-generator`, `ux-reviewer` | The private `ugudlado/skills` repo (`roles/<slug>`). It is promoted one way into this repo with `scripts/promote.sh <this-repo> roles/<slug>`. An edit made only here is lost on the next promotion; make it in the private repo too. |

`promote.sh` strips `runs/`, `scenarios/`, `evals/`, `tests/`, `*.jsonl`, `*.log` and files listed in a skill's `.private`, refuses executables and `scripts/` folders, and fails on personal or secret patterns (tailnet hosts, home paths, tokens, personal email domains).

### Local-only files

The main checkout may hold eval data that is gitignored and never published: `*/scenarios/`, `*/runs/`, `*/metrics.md`, `*.promote.lock`, `.tmp/`. Don't commit them, and don't claim in docs that this public repo ships evals: it doesn't.

### Checks before merging

There is no CI, so run these yourself on the PR branch and paste the result in the PR:

1. Frontmatter: every `*/SKILL.md` starts with `---`, has `description:`, and its `name:` equals its folder name.
2. Sensitive-pattern scan over tracked files, the same patterns as `promote.sh`:
   ```sh
   git ls-files ':!AGENTS.md' | xargs grep -InoE -e '\.ts\.net|tail[0-9a-f]{6,}|vmi[0-9]+|100\.(6[4-9]|[7-9][0-9]|1[01][0-9]|12[0-7])\.[0-9]+\.[0-9]+|/Users/[a-z]|/home/[a-z]|ghp_[A-Za-z0-9]{20,}|github_pat_|sk-ant-|AKIA[0-9A-Z]{16}|xox[bp]-|BEGIN [A-Z ]*PRIVATE KEY|@gmail\.com|@live\.com'
   ```
   No output means clean (`AGENTS.md` is skipped because it quotes the patterns). This repo is public; nothing personal goes in: no `/Users/` paths, tailnet hosts, emails or tokens, in any file including `PRODUCT.md`, `docs/` and `skills-lock.json`.
3. No executable files (`find . -path ./.git -prune -o -type f -perm -u+x -print` prints nothing).
4. If a skill was added, removed or renamed, update the table in `README.md` and the cross-references in other skills (`grep -rn '<old-slug>' */SKILL.md`).
5. `git diff --check` is clean.

### Merging

- Squash-merge by default. Delete the branch after merge.
- Branch from `main`; never commit straight to `main`.
- `gh` and `git push` can fail inside a sandbox with a TLS error; run them outside it.

<!-- shared-rules:start v=2a2a7c56 (synced from Hawkeye skills/project-setup/agent-files/shared-rules.md; edit it there) -->
## Shared rules (every project)

Every repo carries the same copy of this section: how this codebase is documented and changed. Don't edit it here: change the source in Hawkeye (`skills/project-setup/agent-files/shared-rules.md`) and sync it to the repos with `pnpm agent-files`.

### Project docs

Every repo has the same docs, and `AGENTS.md` links them under **Read before you change**:

- `PRODUCT.md`: what the product is, who it's for, what it must and must never do. Product truth; read it before changing behaviour.
- `docs/architecture.md`: how it's built: layers and where code goes, data flow, storage, integrations, and the decisions behind them.
- `docs/setup-notes.md`: decisions about tooling, the upkeep log, known gaps.
- `README.md`: how a person runs it.

When a change alters what one of these says, update it in the same PR. Keep `AGENTS.md` to what an agent needs every session and link the rest. `AGENTS.md` is the repo's only agent instruction file; there is no `CLAUDE.md`.

### Changing the code

- Keep the main checkout on `main` with no uncommitted changes. Do branch work in a worktree inside the repo's own `.tmp/` folder (`git worktree add .tmp/<slug> -b <branch>`; `.tmp/` is git-ignored).
- Commit, push, open or merge a PR only when asked. Run the repo's checks (the Commands above) before calling a PR ready; when the repo has no CI, paste the local results in the PR.
- After a merge, delete the branch locally and on `origin`. When cleaning up, compare a branch's content with `main`: `git branch --merged` misses squash merges.
- Secrets are never printed, logged or committed. Keep `.env*` ignored and an `.env.example` instead.
<!-- shared-rules:end -->
