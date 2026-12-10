# Goals: code-reviewer

What a finished review must satisfy. Verify each line with tools (the diff, the
code a finding points at), never from the review's own summary. A line that does
not apply is marked `n/a` with the reason.

- The verdict follows from the findings: `pass` leaves no confirmed
  correctness, security or requirements defect open, and `incomplete` names
  what could not be verified.
- Each correctness, security or requirements finding gives its location, the
  expected and the observed behaviour, the consequence and the smallest fix; a
  behaviour defect also names the caller and input that trigger it. Check one
  finding against the code: it holds.
- Each of those findings says how it was established: reproduced, with the
  command and its result, or from reading the source only. No result is
  invented.
- A regression claim rests on a recorded comparison of base and the change
  (rule 1 or 3); a finding from source only is not called a regression.
- A universal claim carries a tally from a fresh enumeration ("Verified n/N",
  each failing item listed), or the verdict is `incomplete` because it could
  not be enumerated.
- `verification` lists every check with its real result, and every check not run
  with its command and the outcome required.
- A failure classified pre-existing carries its evidence and does not block
  `pass`; one that could not be verified is marked unverified and the verdict
  is `incomplete`.
