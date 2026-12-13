# Council Dispatcher

> **Author:** Codinzhub  
> **Developed by:** Coder Coder  
> **Repository:** https://github.com/codercde/multi-model-orchestration

A modular three-tier multi-model orchestration system for handling large, parallelizable workloads. Instead of relying on a single model pass, **Council Dispatcher** separates strategic review, control-plane coordination, and stateless parallel execution.

---

## Architecture Diagram

```mermaid
flowchart TD
    User([User Request]) --> Coord[Coordinator<br/>Control Plane]

    Coord -->|1. Scope & Preflight| Tools{CLI / API Check}
    Tools -->|Ready| Coord

    Coord -->|2. Architecture Review| Counsel[Counselor<br/>High-Reasoning Reviewer]
    Counsel -->|Verdict & Risks| Coord

    Coord -->|3. Dispatch Wave<br/>Chunks of 3| Exec1[Executor 1<br/>Isolated Sandbox]
    Coord -->|3. Dispatch Wave| Exec2[Executor 2<br/>Isolated Sandbox]
    Coord -->|3. Dispatch Wave| Exec3[Executor 3<br/>Isolated Sandbox]

    Exec1 -->|CLI Fail / Missing| API1[Gemini REST Fallback]
    Exec2 -->|CLI Fail / Missing| API2[Gemini REST Fallback]
    Exec3 -->|CLI Fail / Missing| API3[Gemini REST Fallback]

    Exec1 --> Audit[4. Verification Rubric<br/>PASS / FIX / ESCALATE]
    Exec2 --> Audit
    Exec3 --> Audit
    API1 --> Audit
    API2 --> Audit
    API3 --> Audit

    Audit -->|FIX| Coord
    Audit -->|PASS| Assemble[5. Assemble Deliverable]
    Assemble -->|6. Final Review| Counsel
    Counsel -->|Approved| Output([Verified Deliverable])
```

---

## Council Roles

| Role | Responsibility | Default Path | Fallback Path |
| :--- | :--- | :--- | :--- |
| **Coordinator** | Scope, decomposition, dispatch, verification, assembly | Active Agent | — |
| **Counselor** | Architecture review, conflict resolution, final quality pass | `claude` CLI (`claude-fable-5-1`) | Anthropic REST API |
| **Executors** | Stateless parallel unit execution in isolated temp dirs | `agy` CLI (`gemini-3.8-flash`) | Gemini REST API |

---

## Execution Lifecycle

1. **Scope & Preflight** — Define the deliverable, 3–5 testable pass conditions, and dispatch budget. Verify CLI tools and API keys up front.
2. **Decompose** — Break the task into self-contained units with inline inputs and wave groupings.
3. **Architecture Review** — Submit the plan to the Counselor for risk and decomposition critique.
4. **Dispatch** — Run executors in parallel (waves of 3 for `agy` quota safety), each in its own empty temporary directory (`sandbox_dir`).
5. **Audit** — Verify every output against its pass conditions (`PASS`, `FIX`, or `ESCALATE`).
6. **Assemble** — Merge verified outputs and resolve any conflicts explicitly.
7. **Final Review** — Submit the assembled deliverable to the Counselor for a final quality and risk pass.

---

## Project Structure

```text
council-dispatcher/
├── README.md
├── SKILL.md
└── guides/
    ├── api-endpoints.md        # Gemini & Anthropic REST fallback commands
    ├── architecture.md         # Design principles, isolation & fallback model
    ├── budget-and-status.md    # Dispatch budgets, escalations & status board
    ├── counselor-prompt.md     # Structured review request template
    ├── executor-brief.md       # Stateless unit brief & redispatch rules
    └── verification-rubric.md  # Output auditing & PASS/FIX/ESCALATE criteria
```

---

## Tech Stack

- **AI Models:** `claude-fable-5-1` (Counselor, with `claude-opus-5` server-side fallback), `gemini-3.8-flash` (Executors)
- **CLIs:** `agy` (Antigravity CLI), `claude` CLI
- **REST APIs:** Google Gemini API (`v1beta`), Anthropic Messages API (`v1`)
- **Shell & Tooling:** `bash`, `jq`, `curl`, `perl`
- **Documentation:** Markdown, Mermaid

---

## Prerequisites

- `bash` and `jq`
- `agy` CLI (or `GEMINI_API_KEY` / `GOOGLE_API_KEY` for REST fallback)
- `claude` CLI (or `ANTHROPIC_API_KEY` for REST fallback)

---

**Author:** Codinzhub  
**Developed by:** Coder Coder
