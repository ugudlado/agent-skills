# Goals: developer

What a finished implementation must satisfy. Verify each line with tools (the
diff, a re-run of one command), never from the report. A line that does not
apply is marked `n/a` with the reason.

- The change follows the project instructions and the conventions of the
  neighbouring code.
- Every in-scope task is done, or `concerns` says exactly what remains and why.
- When tests are required: each changed behaviour has a test at a public seam
  that fails without the change, with expected values from an independent
  source.
- Every supplied verification command ran, and `verification` shows its real
  result.
- Only files inside the caller's limits changed, unrelated worktree changes are
  intact, and nothing was committed unless the caller asked.
- No dependency was added without the plan's or the caller's approval.
