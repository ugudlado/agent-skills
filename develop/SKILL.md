---
name: develop
description: "Take a software change from request or ticket to a reviewed pull request with evidence for every acceptance criterion, by running the role skills as a pipeline (explorer or debugger, ux-designer, designer, design-reviewer, developer, code-reviewer, qa-tester, learner) with a goal check before shipping. Use for any feature, bug fix or refactor that should end in a PR. Not for coding one scoped task (use developer)."
---

# Develop

Take one change to a reviewed PR with evidence for every acceptance criterion.
Each stage runs a role skill; each role skill says what it reads, what it
writes and the bar its result must meet. This skill says which runs when,
where results live, and where to stop.

## Stages

1. **Criteria.** The acceptance criteria, explicit or implied. One that is
   unclear with no sensible default: ask one question if a human is present,
   otherwise record the assumption.
2. **Understand.** `explorer` for a feature or refactor; `debugger`, with the
   minimal fix, for a bug.
3. **Plan.** `designer`, after `ux-designer` for a UI change. For a bug, the
   diagnosis and minimal fix are the plan: no `designer`.
4. **Plan review.** `design-reviewer` in a fresh context on the strongest
   model. At most 2 rounds.
5. **Implement.** `developer`, in plan order. Independent tasks may go to
   cheaper subagents. Only Ship commits. Read every diff yourself: a report is
   a claim.
6. **Review.** `code-reviewer` in a fresh context on the strongest model, at
   most 3 rounds; what's still open goes under open issues. A visible change
   (screen, page, rendered email or chart, CLI output a person reads) also
   gets `qa-tester` where a browser is available: every changed screen after,
   and before for an existing one, from seeded or test data only. Missing
   screenshots are a required fix unless the reason is recorded.
7. **Goal check.** A fresh-context subagent on the strongest model checks,
   with tools and trusting no summary, that "Done when" below and the bar and
   Result contract of every role skill used hold; a line that does not apply
   is `n/a` with the reason, not a failure. It gets the task folder, the base ref and the
   worktree, and changes nothing but its own result file. It answers `pass`,
   or `retry` with what failed. On `retry`, fix, give a code change one more
   review round (beyond stage 6's three) and re-run a failed review or QA
   once, then check again. At most 3 attempts; what still fails goes under
   open issues and the PR opens as a draft. No subagent available: run it
   yourself and say so.
8. **Ship.** Final verification re-run, then commit, push and open the PR
   from `pr-body.md` (`gh pr create --body-file`, screenshots attached with
   `--attach` and never committed; if they can't be attached or weren't
   captured, the PR is a draft that says why). Never merge.
9. **Learn.** `learner`, only when a stage looped, a reviewer found a real
   defect or a human corrected the work.

Small change (one file, about 20 changed lines or fewer, tests and docs
included): skip stages 3 and 4 and stage 5's subagents. A new dependency is
never a small change.

## Task record

Every stage writes its result to the task folder, `.tmp/develop/<branch>/` at
the root of the worktree holding the change (`/` in the branch name becomes
`-`; the repo's `AGENTS.md` may name another place). The whole task reads it,
after context is compacted, from a subagent or in another harness; resuming
starts by reading it. Before the first write, check git ignores it (`git
check-ignore -q .tmp/develop`); if not, add `.tmp/` to the file `git rev-parse
--git-path info/exclude` prints, never to `.gitignore` as part of the change.
Nothing in it is committed; secrets are redacted.

| File | Written by |
|---|---|
| `criteria.md` | stage 1: criteria, base ref, stage reached; updated as evidence comes in |
| `discovery.md` or `diagnosis.md` | `explorer` or `debugger` |
| `ux.md` | `ux-designer` |
| `design.md`, `tasks.md`, `decisions.md` | `designer` |
| `plan-review-<n>.md` | `design-reviewer`, round n |
| `impl-<task>.md` | `developer`, per task |
| `review-<n>.md` | `code-reviewer`, round n |
| `qa-run-<n>/` | `qa-tester`, run n (result and screenshots) |
| `goal-check-<n>.md` | goal check, attempt n |
| `pr-body.md` | Ship |
| `learning.md` | `learner` |

Each stage is told the files to read and the one to write, and returns that
path with a one-line status. Read the file, not just the status.

## Subagents

A stage run in a subagent, in any harness, runs its role skill itself, never a
paraphrase: the subagent loads it by name, or first reads its `SKILL.md` (the
folder beside this one, or the repo's installed copy under `.agents/skills/`
or `.claude/skills/`; in a new worktree, restore them from `skills-lock.json`).
One that cannot read files gets the SKILL.md pasted in. The brief carries only
the inputs and the task-record files to read and write. A subagent that
cannot write returns its result and you save it unchanged. A result not in
the skill's template is sent back once; then run the stage yourself.

## Done when

- The change breaks no rule of the repo's instructions (`AGENTS.md` or
  equivalent).
- Every criterion has evidence from this run: a command with its real output,
  or a screenshot. "Should pass" is not evidence.
- A test added for changed behaviour fails without the change (spot-check one
  in a throwaway worktree at base with only the test copied in).
- The repo's checks ran on the final diff: green, or each failure shown
  pre-existing with evidence.
- The change had a code review and, above the small-change limit, a plan
  review.
- Every review finding is fixed and re-checked, or listed under open issues
  with a reason. None dropped silently.
- What Ship commits holds only what the criteria need: no unrelated edits,
  debug code or scratch files.

## Policy

The repo's `AGENTS.md` or the caller decides commit, push and PR permissions,
where proof is stored, extra gates and where Learn proposals go. When policy
forbids a step, stop before it and report. The human gate is PR review and
merge.

## Result

`pr-body.md`, also the run's summary (drop an empty section, except the
criteria and open issues):

```markdown
## Summary
<what changed and why, 1-3 lines>. Closes <ticket>.

## Acceptance criteria
| # | Criterion | Evidence |
|---|---|---|
| 1 | <criterion> | `<command>` → <result>, or screenshot 1 |

## Screenshots
1. <caption>: ![before](./qa-run-1/before-<slug>.png) ![after](./qa-run-1/after-<slug>.png)
   (or: not captured, <reason>)

## Reviews
Plan review <verdict>, <n> rounds (or: skipped, small change). Code review
<verdict>, <n> rounds. QA <verdict> (or: not run, <reason>). Goal check
<verdict>, <n> attempts.

## Open issues
- <finding or check>: <reason> (or: none)
```

Report the PR link (or why none was opened), Learn proposals, and the task
folder path.
