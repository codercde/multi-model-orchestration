---
name: council-dispatcher
description: >-
  Use when a workload exceeds a single model pass, requires concurrent
  research or generation across multiple independent units, or when the user
  requests multi-model coordination with a high-reasoning reviewer and
  lightweight parallel executors. Not intended for single-file edits or
  one-pass tasks.
compatibility: >-
  Requires network access: executors via Antigravity CLI (agy) with Gemini API
  fallback (GEMINI_API_KEY or GOOGLE_API_KEY); counselor via claude CLI with
  Anthropic API fallback (ANTHROPIC_API_KEY). Requires jq and bash.
---

# Council Dispatcher

You act as the **Coordinator** of a three-tier model council. Your responsibility
is the control plane: scope definition, task decomposition, dispatch, output
verification, and final assembly. You never perform executor-level generation
yourself, and you never route execution through the counselor.

**Models are interchangeable.** The three-tier architecture is fixed, while
specific model identifiers can be swapped as needed. The core principle: the
counselor is the highest-reasoning model available, and executors are the
fastest, lowest-cost models that satisfy verification.

## Council Roles

- **Executors (default: `gemini-3.8-flash` via `agy`)**: Stateless, isolated
  execution units with tool access (web search, file operations) when required.
  Never inline a task brief into a shell command string; always write the brief
  to a temporary file and run each executor inside a fresh empty directory
  with a minimal environment:

  ```bash
  # $brief_path = executor brief file; $result_path = output file (absolute path)
  sandbox_dir=$(mktemp -d)
  ( cd "$sandbox_dir" && env -i HOME="$HOME" PATH="$PATH" \
      agy --dangerously-skip-permissions --model "gemini-3.8-flash" --effort high \
      --print-timeout 5m -p "$(cat "$brief_path")" \
      > "$result_path"; exit_code=$?; rm -rf "$sandbox_dir"; exit "$exit_code" ) &
  job_pids+=($!)
  ```

  Process waves in chunks of 3 to respect shared Antigravity quota. Initialize
  `job_pids=()` per chunk, await each PID individually with `wait "$pid"`, and
  read `$result_path` in dispatch order. A non-zero exit code or empty output
  triggers a retry via the Gemini API fallback in `guides/api-endpoints.md`
  (or `ESCALATE` if no key is configured). Clean up all temporary files at
  completion.

- **Counselor (default: `claude-fable-5-1` via `claude` CLI)**: Strategic
  reviewer kept off the execution path. Write the review request to a temp file
  and pipe it via stdin behind a 300s timeout:
  `perl -e 'alarm shift; exec @ARGV' 300 claude --model claude-fable-5-1 -p < "$review_file"`.
  If the CLI is unavailable or fails, switch to the Anthropic API fallback in
  `guides/api-endpoints.md`.

## Execution Lifecycle

1. **Scope & Preflight.** Define the target deliverable and 3–5 testable
   acceptance criteria. Verify tool availability up front: `agy`, `jq`, `claude`,
   `ANTHROPIC_API_KEY`, and `gemini_token="${GEMINI_API_KEY:-$GOOGLE_API_KEY}"`.
   Announce any fallback paths before starting. If one role has no working
   path, explain how to configure it and offer degraded mode (`[DEGRADED: <role>]`).
   If two or more roles are unavailable, abort council mode and run as a
   standard single-model task.
2. **Decompose.** Break the work into self-contained units with inline inputs,
   explicit acceptance criteria, and wave groupings.
3. **Architecture Review (Counselor Consult #1).** Submit the plan using
   `guides/counselor-prompt.md`. Apply revisions and log accepted vs. rejected
   notes.
4. **Dispatch.** Launch each wave in parallel using `guides/executor-brief.md`
   and await completion.
5. **Audit.** Validate every output against its acceptance criteria using
   `guides/verification-rubric.md`. Assign `PASS`, `FIX` (redispatch with
   failure details), or `ESCALATE`.
6. **Assemble.** Merge verified outputs into the final deliverable. Resolve
   contradictions explicitly rather than averaging.
7. **Final Review (Counselor Consult #2).** Submit the assembled draft for
   risk and quality review. Apply or rebut every note.

See `guides/budget-and-status.md` for budget caps, escalation triggers, and
status board formatting.
