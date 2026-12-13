# Architecture

> **Author:** Codinzhub  
> **Developed by:** Coder Coder

## Design Principles

1. **Separation of Concerns**:
   - **Coordinator** (Control Plane): Owns planning, wave scheduling, verification, and final assembly. Never performs executor-level generation.
   - **Counselor** (Strategic Plane): High-reasoning model kept off the execution path. Used only for architecture critique, conflict resolution, and final quality review.
   - **Executors** (Data Plane): Stateless, low-cost parallel workers that execute isolated units with no shared memory.

2. **Process & Context Isolation**:
   - Each executor runs inside a fresh temporary directory (`sandbox_dir`) created via `mktemp -d` and cleaned up immediately on exit.
   - Minimal environment (`env -i HOME="$HOME" PATH="$PATH"`) prevents local project files or `.antigravity.md` context from leaking into worker runs.
   - Briefs are passed via temporary files (`$brief_path`), never interpolated into shell strings.

3. **Quota-Aware Wave Execution**:
   - `agy` CLI dispatches are grouped into waves of 3 (`job_pids=()`) to avoid exhausting shared Antigravity quota.
   - Each PID is reaped individually (`wait "$pid"`) and outputs are read in dispatch order.

4. **Resilient Fallback & Escalation**:
   - If `agy` or `claude` CLI is unavailable or fails, the Coordinator automatically switches to the corresponding REST API fallback (`guides/api-endpoints.md`).
   - If one role has no working path, the Coordinator offers `[DEGRADED: <role>]` mode.
   - If two or more roles are unavailable, council mode is aborted in favor of single-model execution.
