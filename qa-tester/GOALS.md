# Goals: qa-tester

What a finished QA pass must satisfy. Verify each line with tools (the
screenshots, the running build), never from the report. A line that does not
apply is marked `n/a` with the reason.

- Every item marked passed or failed was exercised on the running build, none
  from reading source, and has its screenshot and the observed values quoted.
- The verdict is `pass` only when every item passed and no blocking console or
  network error was seen.
- A failure called pre-existing is shown to be one: the change does not touch
  the failing code, or the same failure reproduces on the base branch.
- An item that could not be exercised is reported under `blocked` with the
  unblock action, never as passed.
- No source file was changed, and production was not tested.
