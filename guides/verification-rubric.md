# Verification Rubric

Every executor output must be audited against its own pass conditions before
assembly.

## Audit Rules

- Exercise the actual deliverable: run the generated command, inspect the real
  output, and verify behavior directly.
- Never treat file existence, grep matches, or trivial `exit 0` stubs as
  passing verification.
- Never silently accept a partial pass or manually patch a broken output;
  redispatch instead.

## Verdicts

- **PASS**: All pass conditions satisfied.
- **FIX**: One or more conditions failed. Redispatch a fresh brief citing the
  exact failed condition.
- **ESCALATE**: A unit fails twice, two units contradict each other beyond
  provided context, or a required tool/key is unavailable.
