# Executor Brief Format

Each executor runs as a single stateless invocation with no memory of prior
calls. All required inputs must be included inline.

```text
You are an executor handling ONE isolated unit of a larger task. This brief
is your complete context.

UNIT GOAL: <one-line objective>
PROVIDED INPUTS: <complete inline inputs, entrypoints, and commands>
PASS CONDITIONS (output fails if any condition is unmet):
1. <condition>
2. <condition>
3. <condition>
RESPONSE FORMAT: <exact structure, length, and style>

Constraints: execute only the assigned unit. Do not expand scope or add
commentary. If inputs are missing or contradictory, prepend `INPUT GAP: <issue>`
on the first line and proceed with available data.
```

**Redispatch rule:** When an output receives `FIX`, issue a fresh brief quoting
the failed pass condition and describing the exact defect. Never reply to a
previous invocation.
