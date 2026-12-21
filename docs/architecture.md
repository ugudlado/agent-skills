# agent-skills: architecture

How agent-skills is built. Keep it short and current; update it in the PR that changes it. Written from the repository contents (inferred), not from an owner statement.

## Overview

A Markdown-only repo, with no code, build or runtime. Each skill is a flat folder at the repo root, `<slug>/SKILL.md`: YAML frontmatter (`name`, `description`) followed by instructions. Each skill is self-sufficient: its description says when to use it and where it sits in the `develop` pipeline, its **Pipeline** line says what it reads and writes, and its **The bar** section is what the result must meet (there are no separate GOALS files). `develop`'s goal check verifies its own **Done when** list and that each stage left its result file; it does not re-check the role skills' bars. Consumers (agents in other repos, hc-team boxes) fetch skills from the GitHub repo's `main`, typically with `npx skills add ugudlado/agent-skills`.

The `develop` skill is the entry point of the development workflow: it names the role skills for each stage (`explorer`, `debugger`, `ux-designer`, `designer`, `design-reviewer`, `developer`, `code-reviewer`, `qa-tester`, `learner`) and says what each hands to the next. The role skills don't restate each other's rules.

A SKILL.md says what the role must deliver, not how to work: its purpose and inputs, the bar the result must meet, hard limits, and the result contract other skills depend on. Procedure that a capable model follows unprompted is left out. Three kinds of "how" stay, phrased as outcomes: evidence standards models skip because inferring is cheaper (probing on base, fresh enumeration, recording the command and result), facts about this workflow a model can't infer (the change is uncommitted until Ship, `gh pr create --attach`, screenshot names), and hand-off contracts (what a reviewer or subagent receives, verdict values, round limits).

Outputs that another skill or a person reads in a fixed shape carry a fenced template in the skill's Result section: `explorer` (`discovery`), `debugger` (`diagnosis`), `code-reviewer` (`review`), `qa-tester` (`qa`) and `develop` (the PR body, which is also its result). Prose outputs (`designer`, `ux-designer`) list their fields only. `ux-reviewer`'s scored JSON is its own template.

When `develop` runs a stage in a subagent, in any harness, the subagent loads or reads the role skill itself; the brief carries only the stage's inputs and the files to read and write. See `develop`'s Subagents section.

Over-engineering is judged with the ponytail ladder (not needed, stdlib, platform, something already installed, one line, then new code), written into `designer`, `design-reviewer`, `developer` and `code-reviewer` so they don't depend on the ponytail plugin.

Each stage's result is written to a task folder, `.tmp/develop/<branch>/` in the worktree (git-ignored, never committed), one file per stage and round, so the whole task can read it after context compaction, from a subagent or from another harness. Role skills write to the file the caller names and fall back to the response when none is named. The file list is in `develop`'s Task record section.

## Layers and where code goes

- A new skill goes in a new folder `<slug>/SKILL.md` at the root, plus a row in the `README.md` table and cross-references in related skills.
- A change to one of the ten skills owned here is made here. The four promoted skills (`humanizer`, `ideator`, `ux-generator`, `ux-reviewer`) are changed in the private `ugudlado/skills` repo (`roles/<slug>`) and promoted one way with its `promote.sh`; an edit made only here is lost on the next promotion.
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
