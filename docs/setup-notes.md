# Setup notes

Decisions and follow-ups for this repo. Newest first.

## 2026-12-02 upkeep

- Closed PR #2 ("Add skill evals note to README"). It was an hc-team end-to-end test run that added "Skills are tested with evals under each skill folder." The public repo ships no evals (they are gitignored here and stripped by `promote.sh`), so the sentence would have been false. Branch `feature/e2e-feature` deleted; all refs were backed up to a local bundle first.
- Added `AGENTS.md`, `CLAUDE.md` and this file.
- README intro updated: only some skills are promoted from the private repo; the development skills are edited here.

## Setup gaps (not filled, by owner's choice)

- No CI workflow. Nothing checks PRs automatically; the checks in `AGENTS.md` are run by hand. A small workflow running the frontmatter check and the sensitive-pattern scan would cover most of it.
- No lint for Markdown or SKILL.md frontmatter beyond the manual check.
- No pre-commit hooks (for example gitleaks).
- No published evals.
