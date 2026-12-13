# agent-skills: product

What agent-skills is, who it's for and the rules it must keep. Facts are from the README and `AGENTS.md` unless marked "(inferred)".

## What it does

A public, MIT-licensed set of reusable agent skills in SKILL.md format: the development workflow (`develop`, `explorer`, `debugger`, `designer`, `design-reviewer`, `developer`, `code-reviewer`, `qa-tester`, `learner`), UX skills (`ux-designer`, `ux-generator`, `ux-reviewer`) and writing and ideation skills (`humanizer`, `ideator`). The development skills are maintained here; `humanizer`, `ideator`, `ux-generator` and `ux-reviewer` are promoted one way from a private repo. The skill list is in [README.md](README.md).

## Users

- The owner's agents (Claude Code, Codex, pi, Hermes) in every repo, which install the skills per repo with `npx skills` and pin them in `skills-lock.json`.
- New hc-team boxes and other consumers who install straight from `main`.
- Anyone reading or reusing the public skills (issues welcome).

## Must

- Keep one flat folder per skill, `<slug>/SKILL.md`, with frontmatter `name` equal to the folder name and a `description`.
- Keep `main` always shippable: consumers install from it, so whatever merges ships.
- Keep skills tool-agnostic where possible (inferred): they run in several agents.
- Edit each skill in its source of truth (this repo, or the private repo for the four promoted skills).

## Must not

- Contain anything personal or secret: no tailnet hosts, home paths, tokens or personal email addresses. This repo is public, and the sensitive-pattern scan in `AGENTS.md` must be clean.
- Ship evals, run logs or scenarios; they are gitignored and stripped by `promote.sh`.
- Contain executables or `scripts/` folders in a skill.
- Be edited directly on `main`; changes go through a PR.

## Not now

- CI or a published eval suite: both were left out on purpose (see [docs/setup-notes.md](docs/setup-notes.md)).
- A package or build step: the repo is Markdown only.
