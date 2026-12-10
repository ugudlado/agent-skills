---
name: develop
description: "Take a software change from request or ticket to a reviewed pull request: criteria, understand, plan, plan review, implement, review, goal check, ship, learn. Use for any feature, bug fix, or refactor that should end in a PR with evidence per criterion. Not for coding one scoped task (use developer)."
---

# Develop

Run one software change end to end. Each stage names an existing role skill;
load it and follow it. This skill does not restate their rules. It says when
to use each, what each hands to the next, and where to stop.

## Stages

1. **Criteria.** List the acceptance criteria, explicit or implied by the
   title and description. If one is unclear with no sensible default: ask one
   question when a human is present, otherwise record the assumption and go on.
2. **Understand.** `explorer`: `discovery` for a feature, `diagnosis` for a
   bug (red loop first; ask for the minimal fix too). Hands on: scope,
   constraints, or root cause.
3. **Plan.** A UI change runs `ux-designer` for the flow first, then
   `designer`; both research with web search when available. `designer`:
   ordered tasks, each with files and its own verification. Bug: the
   diagnosis plus the minimal fix is the plan; skip discovery and `designer`.
4. **Plan review.** `design-reviewer`, fresh context, strongest available
   model. At most 2 rounds; fix findings between rounds.
5. **Implement.** `developer`, task by task in plan order. Independent tasks
   may go to subagents on a cheaper model; each brief carries the task, the
   files, the constraints and the verification commands, and the subagent
   loads `developer` itself. Developers do not commit; Ship does. Read every
   diff yourself: a report is a claim.
6. **Review.** `code-reviewer`, fresh context, strongest available model.
   At most 3 rounds; findings still open after round 3 go under "Open issues".
   A visible change (a screen, page, rendered email or chart, CLI output a
   person reads) needs screenshots of every changed screen: after, plus before
   when an existing screen changed. Seeded or test data only, never secrets or
   real user data. Use `qa-tester` where a browser is available. The
   reviewer gets them; none on a visible change is a required fix unless
   the reason they could not be captured is recorded.
7. **Goal check.** A subagent in a fresh context, on the strongest available
   model, checks the work against each `GOALS.md` that exists in this
   skill's folder and in the folders of the role skills used; with none,
   skip the stage and say so. Give it those files, the criteria with their
   evidence, the open issues so far, the base ref, the worktree holding the
   change (uncommitted until Ship) and each role's result as returned. It
   verifies every goal with tools, trusts no summary and leaves the worktree
   as it found it. It answers `pass`, or `retry` with the goals that failed
   and why. On `retry`, fix and run it again: a code change gets one more
   Review round first (beyond stage 6's three; findings it leaves open go
   under "Open issues"), and a failed review or QA goal means re-running
   that role once. At most 3 attempts. Goals still failing after that go
   under "Open issues" and the PR opens as a draft. With no subagent
   available, run the check yourself and say so.
8. **Ship.** Re-run final verification, then commit, push and open a PR whose
   body maps each criterion to its evidence. Never merge. Screenshots go in
   the PR body itself: pass each as `--attach '<file>#<caption>'` to
   `gh pr create` or `gh pr edit` (gh 2.99+; gh appends them to the body).
   On older gh, attach them through the PR page with a browser-automation
   tool (drop them into a comment) and link the resulting URLs in the body.
   If that is not possible, treat them as not captured. Never commit them.
   If they could not be captured, open the PR as a draft and say why in the
   body.
9. **Learn.** `learner`, only when a stage looped, a reviewer found a real
   defect, or a human corrected the work. Proposals only; apply nothing.

## Small changes

One file and about 20 changed lines or fewer (tests and docs count): skip
stages 3 and 4 and stage 5's subagents. A new dependency is not a small change:
escalate to the full flow. Stages 1, 2, 5, 6, 7 and 8 still run.

## Runner policy

The runner says whether web search is available. The repo's `AGENTS.md` or
the caller decides: commit, push and PR permissions; where proof is stored;
extra gates (for example deploys needing approval); and where Learn
proposals go. When policy forbids a step, stop before it and report. The
human gate is PR review and merge.

## Result

Return a summary with:

- `criteria`: each criterion and its evidence (command, output, screenshot).
- `pr`: link, or why none was opened.
- `reviews`: plan review and code review verdicts and rounds used.
- `goal_check`: the verdict, the attempts used, and any goal marked `n/a`.
- `open_issues`: findings and goals left after the limits, each with its
  reason, or none.
- `lessons`: Learn proposals, or none.
