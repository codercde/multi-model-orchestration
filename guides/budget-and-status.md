# Budget & Status Reporting

## Dispatch Budget

Set a budget during the Scope & Preflight step:
- **Executor dispatches**: `2 × (number of units)` (includes retries and
  fallback dispatches).
- **Counselor consults**: `5` total (2 mandatory reviews + up to 3 mid-loop
  escalations).

Never exceed the budget silently. If exhausted, stop and report remaining work
and estimated cost to the user.

## Escalation Triggers

Consult the counselor mid-loop when:
- Two executor outputs contradict each other beyond the provided inputs
- A unit fails verification twice
- A decision falls outside the defined acceptance criteria
- The decomposition must change structurally mid-run

## Status Board

Print a one-line status summary after each lifecycle step, e.g.:
`U2: FIX -> PASS | agy->api | 1 retry`

States: `PENDING`, `DISPATCHED`, `PASS`, `FIX`, `ESCALATED`.
