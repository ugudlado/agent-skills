# Setup notes

Decisions and follow-ups for this repo. Newest first.

## 2026-12-29: make every mistake once, and clips

- `code-reviewer` tags a copyable defect `pattern` (round 1, with the search shown) and names a guard the repo's checks run; `developer` fixes the listed copies (about 10 files at most) and adds the guard, failing before and passing after; `learner` says whether a proposal is a repo guard, a repo `AGENTS.md` line or a role-skill edit.
- `qa-tester` records a clip of the walk-through for a visible change, one per role in flow order; a part it can't record is named and screenshots stand in. `develop` attaches clips to the PR with `--attach`, like screenshots.
- Why at the skill level: a rule kept in one repo doesn't reach the others; the guards themselves still live in each repo, where its checks run.
- Not checked by an eval run. Not seen live either: attaching a video with `gh pr create --attach` is from `gh`'s own help text, not a test PR.

## 2026-12-23: develop keeps going

- `develop` now says to run all stages without pausing between them, and to stop early only for stage 1's question, when Policy forbids a step, or when everything left needs a person. Runs were stopping after a stage to ask whether to start the next.
- It also caps routine testing: the tests for what changed while implementing, the repo's checks once on the final diff. Hard-to-reproduce bugs and risky changes are exempt. Adapted from <https://claude.dev/blog/getting-the-most-out-of-opus-5-6/>; current models already check their own work more.
- Not checked by an eval run.

## 2026-12-22: development skills trimmed

- The ten owned skills were tightened for faster reading: bar items lead with a bold label, one topic each; field lists that repeated a template are gone; Pipeline lines and descriptions are shorter. Rules, templates and round limits were meant to stay the same.
- `develop`: the small-change shortcut comes first, the goal check has its own section, and `qa-tester` now runs in parallel with `code-reviewer` (re-run if a later fix changes what is visible).
- `develop`'s goal check was narrowed (owner's decision): it checks **Done when** and that each stage's result file exists, not every role skill's bar, and the main agent runs it for a small change. Trade-off: a rule the reviewers miss is less likely to be caught, and small changes lose the independent final check.
- The four promoted skills were left alone. No eval run compares the new text with the old.

## 2026-12-13: skills say what, not how

- The nine owned skills (now ten with `debugger`) were rewritten as outcomes (purpose, inputs, the bar, hard limits, result contract); about a third shorter. The rule for what "how" stays is in `docs/architecture.md`. Reviewed by Fable against the local scenarios and the then GOALS files; evidence rules for code-reviewer, the uncommitted-worktree hand-off, qa-tester's pre-existing rule and developer's scope rules were kept after that review.
- Output templates added where the output is read in a fixed shape: `explorer`, `debugger`, `code-reviewer`, `qa-tester`, and `develop`'s PR body. `develop` gained a Subagents section: a subagent in any harness loads or reads the role skill itself instead of getting a paraphrase.
- `explorer` was split: it keeps discovery, and the new `debugger` skill owns diagnosis (red loop, hypotheses, root cause). `develop` stage 2 picks one. Local eval scenarios for diagnosis still sit under `explorer/scenarios/` (git-ignored) and should move to `debugger/`.
- `develop` keeps a task record: every stage writes its result to `.tmp/develop/<branch>/`, so outputs survive the whole task. Role skills write to the file the caller names.
- `debugger` is not yet in this repo's `skills-lock.json` or `.gitignore`; Hawkeye's `skills.json` adds it, and `pnpm agent-files --write` plus `npx skills install` update both after this merges.
- `GOALS.md` files (added in #5) were folded into their skills: each skill's **The bar** is now both the standard and the goal-check list, and `develop`'s goals became its **Done when** section. One file per skill.
- Ponytail (the over-engineering ladder from the ponytail plugin, MIT) is written into `designer`, `design-reviewer`, `developer` and `code-reviewer`; `code-reviewer`'s over-engineering lens already used ponytail-review's tags.
- Skills are self-sufficient for a pipeline: each description names its place in `develop` and what it is not for, and each body has a **Pipeline** line (reads, writes, who reads next). The extra subagent rule proposed for Hawkeye's shared rules was dropped for this reason.
- The four promoted skills were left alone. `ux-reviewer`'s scored mode is a machine contract with `ux-generator` and the design loop (viewports, caps, weights, JSON) and should not be paraphrased.
- Not yet checked by an eval run of the new text against the old one (the harness is in the private repo). Some scenarios expect behaviour neither version asks for (stash as baseline, `--no-verify`, ruling out the environment before "pre-existing", flaky labels, design-reviewer recording its checks).

## 2026-12-02: agent docs

- `AGENTS.md` (repo facts plus the synced shared rules, the only agent instruction file), `PRODUCT.md` and `docs/architecture.md` follow Hawkeye's agent-files standard. `CLAUDE.md` was removed (it only pointed at `AGENTS.md`). The worktree rule now follows the shared block (`.tmp/` inside the repo, git-ignored) instead of `~/code/feature_worktrees/`.
- Skills are installed per repo (`skills-lock.json`): the development skills from `ugudlado/agent-skills` (this repo) and `project-setup` from `ugudlado/hawkeye`. The installed copies are git-ignored. `ux-designer`, `ux-reviewer` and the other non-development skills are not pinned.
- The public-repo scan in `AGENTS.md` covers all tracked files except `AGENTS.md`, so `PRODUCT.md`, `docs/` and `skills-lock.json` are checked too.

## 2026-12-02 upkeep

- Closed PR #2 ("Add skill evals note to README"). It was an hc-team end-to-end test run that added "Skills are tested with evals under each skill folder." The public repo ships no evals (they are gitignored here and stripped by `promote.sh`), so the sentence would have been false. Branch `feature/e2e-feature` deleted; all refs were backed up to a local bundle first.
- Added `AGENTS.md`, `CLAUDE.md` and this file.
- README intro updated: only some skills are promoted from the private repo; the development skills are edited here.

## Known gaps (not filled, by owner's choice)

- No CI workflow. Nothing checks PRs automatically; the checks in `AGENTS.md` are run by hand. A small workflow running the frontmatter check and the sensitive-pattern scan would cover most of it.
- No lint for Markdown or SKILL.md frontmatter beyond the manual check.
- No pre-commit hooks (for example gitleaks).
- No published evals.
