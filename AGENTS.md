# AGENTS.md

Guide for agents working in `ugudlado/agent-skills`.

## What this is

A public, MIT-licensed set of agent skills in SKILL.md format. Each skill is one flat folder, `<slug>/SKILL.md`, with YAML frontmatter `name` (must equal the folder name) and `description`. New hc-team boxes and other consumers install skills straight from this repo's `main`, so whatever merges here ships.

There is no build, no package manager, no tests and no CI workflow. The repo is Markdown only.

## Where each skill is edited

Two repos hold skills. Edit a skill in its source of truth, or the next promotion overwrites your change.

| Skills | Source of truth |
|---|---|
| `code-reviewer`, `design-reviewer`, `designer`, `develop`, `developer`, `explorer`, `learner`, `qa-tester`, `ux-designer` | This repo. Edit here. The private repo's `promote.sh` refuses to promote these. |
| `humanizer`, `ideator`, `ux-generator`, `ux-reviewer` | The private `ugudlado/skills` repo (`roles/<slug>`). It is promoted one way into this repo with `scripts/promote.sh <this-repo> roles/<slug>`. An edit made only here is lost on the next promotion; make it in the private repo too. |

`promote.sh` strips `runs/`, `scenarios/`, `evals/`, `tests/`, `*.jsonl`, `*.log` and files listed in a skill's `.private`, refuses executables and `scripts/` folders, and fails on personal or secret patterns (tailnet hosts, home paths, tokens, personal email domains).

## Local-only files

The main checkout may hold eval data that is gitignored and never published: `*/scenarios/`, `*/runs/`, `*/metrics.md`, `*.promote.lock`, `.tmp/`. Don't commit them, and don't claim in docs that this public repo ships evals: it doesn't.

## Checks before merging

With no CI, run these yourself on the PR branch and paste the result in the PR:

1. Frontmatter: every `*/SKILL.md` starts with `---`, has `description:`, and its `name:` equals its folder name.
2. Sensitive-pattern scan over tracked files, the same patterns as `promote.sh`:
   ```sh
   git ls-files ':!AGENTS.md' | xargs grep -InoE -e '\.ts\.net|tail[0-9a-f]{6,}|vmi[0-9]+|100\.(6[4-9]|[7-9][0-9]|1[01][0-9]|12[0-7])\.[0-9]+\.[0-9]+|/Users/[a-z]|/home/[a-z]|ghp_[A-Za-z0-9]{20,}|github_pat_|sk-ant-|AKIA[0-9A-Z]{16}|xox[bp]-|BEGIN [A-Z ]*PRIVATE KEY|@gmail\.com|@live\.com'
   ```
   No output means clean (`AGENTS.md` is skipped because it quotes the patterns). This repo is public; nothing personal goes in.
3. No executable files (`find . -path ./.git -prune -o -type f -perm -u+x -print` prints nothing).
4. If a skill was added, removed or renamed, update the table in `README.md` and the cross-references in other skills (`grep -rn '<old-slug>' */SKILL.md`).
5. `git diff --check` is clean.

## Merge rules

- Squash-merge by default. Delete the branch after merge.
- Branch from `main`; never commit straight to `main`.
- Do PR work in a worktree under `~/code/feature_worktrees/`, and leave the main checkout on `main`.
- `gh` and `git push` can fail inside a sandbox with a TLS error; run them outside it.

## More

Decisions and follow-ups: [docs/setup-notes.md](docs/setup-notes.md).
