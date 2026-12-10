# agent-skills: architecture

How agent-skills is built. Keep it short and current; update it in the PR that changes it. Written from the repository contents (inferred), not from an owner statement.

## Overview

A Markdown-only repo, with no code, build or runtime. Each skill is a flat folder at the repo root, `<slug>/SKILL.md`: YAML frontmatter (`name`, `description`) followed by instructions. A skill may also carry `GOALS.md`, the short list its result is checked against (`develop`'s goal check reads it; `developer`, `code-reviewer` and `qa-tester` check themselves against it). Consumers (agents in other repos, hc-team boxes) fetch skills from the GitHub repo's `main`, typically with `npx skills add ugudlado/agent-skills`.

The `develop` skill is the entry point of the development workflow: it names the role skills for each stage (`explorer`, `ux-designer`, `designer`, `design-reviewer`, `developer`, `code-reviewer`, `qa-tester`, `learner`) and says what each hands to the next. The role skills don't restate each other's rules.

## Layers and where code goes

- A new skill goes in a new folder `<slug>/SKILL.md` at the root, plus a row in the `README.md` table and cross-references in related skills.
- A change to one of the nine skills owned here is made here. The four promoted skills (`humanizer`, `ideator`, `ux-generator`, `ux-reviewer`) are changed in the private `ugudlado/skills` repo (`roles/<slug>`) and promoted one way with its `promote.sh`; an edit made only here is lost on the next promotion.
- Repo docs: `AGENTS.md` (rules and manual checks), `PRODUCT.md`, `docs/architecture.md` and `docs/setup-notes.md`.

## Data

None. State is the Markdown files in git. Local-only files are gitignored and never published: `*/scenarios/`, `*/runs/`, `*/metrics.md`, `*.promote.lock`, `.tmp/`.

## Integrations

- The private `ugudlado/skills` repo, one-way promotion with `promote.sh`, which strips private files and fails on personal or secret patterns.
- Consumers install through `npx skills` and pin a commit in their own `skills-lock.json`.
- This repo's own `skills-lock.json` pins the development skills from itself and `project-setup` from `ugudlado/hawkeye`, so agents working here have them; the installed copies are gitignored.

## Decisions

- Flat folders, one per skill, so any installer can find them without a manifest.
- Two source repos: the development skills are edited here; the others stay private-first so unfinished or personal material is filtered before publishing.
- No CI, scripts or tests: the repo is Markdown only, so the checks in `AGENTS.md` are run by hand (a CI workflow is a known gap).
- Public, so the sensitive-pattern scan is a merge gate.
