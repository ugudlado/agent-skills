# Goals: develop

What a finished run must satisfy. A line that does not apply is marked `n/a`
with the reason.

- The change breaks no rule of the repo's instructions (`AGENTS.md` or
  equivalent).
- Every acceptance criterion has evidence produced in this run: a command with
  its real output, or a screenshot. "Should pass" is not evidence.
- A test added for changed behaviour fails without the change. Spot-check one:
  run it in a throwaway worktree at the base ref with only the test copied in,
  and see it fail.
- The repo's checks ran on the final diff: green, or each failure classified
  pre-existing with evidence. Re-run one when it is cheap.
- The change had a code review and, above the small-change limit, a plan
  review; the verdicts are in the role results.
- Every review finding is fixed and re-checked by the reviewer, or listed with a
  reason under open issues. None was dropped silently.
- What Ship will commit holds only what the criteria need: no unrelated edits,
  debug code or scratch files.
