# Agentville — Coordination Roadmap

> **Direction:** turn live agent observability into a local-first coordination layer for independent Codex sessions. The visual office should reflect real work, not substitute for it.

## Current starting point (v0.4)

The current Node.js server discovers Codex processes, correlates them with JSONL sessions, summarizes activity, polls a local roster, and exposes a GET-only API. `public/workspace.js` stores role-specific Markdown documents in browser storage. Role workspaces, staffing, and session logs are useful but are not a task dispatcher, authoritative workflow engine, or shared project data store. Keep those limitations explicit.

## Product hypothesis

A person running three or more agents loses time re-explaining context, checking dependencies, and resolving overlapping work. The MVP should reduce manual handoffs and uncertainty without taking control away from the user or making activity logs appear more certain than they are.

**North-star outcome:** an engineer can replace a session, resume a blocked task, and understand the next actionable work item from the same project record without manually reconstructing the conversation.

## Proposed system design

```mermaid
flowchart TD
  UI["Company HQ / project board"] --> STORE["Local workflow store"]
  OBS["Observed session events"] --> STATE["Reconciliation layer"]
  STORE --> STATE
  STATE --> READY["Ready queue / blocked reasons"]
  READY --> INBOX["Human-reviewed assignment"]
  INBOX --> BUNDLE["Versioned handoff bundle"]
  BUNDLE --> USER["User opens or resumes agent session"]
  USER --> REVIEW["Artifact evidence + review"]
  REVIEW --> STORE
```

Keep the observation layer separate from the workflow truth. A log-derived status such as "working" cannot mark a deliverable accepted or unblock its dependent task.

## v0.5 — Durable task graph (P0)

**Goal:** one shared source of truth for task ownership, readiness, and dependencies.

- Introduce a local project registry and a versioned workflow state store; keep it separate from the employee-history roster. Start with serialized JSON writes and atomic replacement (same pattern as roster); introduce SQLite only when querying/concurrency warrants it.
- Model projects, tasks, roles, assignees, dependencies, deliverable requirements, and explicit review status. Store immutable task IDs, revisions, timestamps, and transition reasons.
- Task states: `draft`, `ready`, `assigned`, `in_progress`, `blocked`, `in_review`, `accepted`, `cancelled`. Ready means every required upstream task is accepted, not merely that a session terminated.
- Build a compact dependency board with "why blocked", owner, acceptance criteria, current revision, and a ready queue. Add controls to create tasks, assign/reassign, and mark review outcomes.
- Reject dependency cycles, missing IDs, invalid transitions, and stale mutations. Treat reassignment as an explicit action; process exit does not imply success.
- Import existing Markdown checklists as draft tasks only. Preserve existing role documents and roster history.

**Implementation:** add a small `workflow-store.mjs` and `workflow-model.mjs`; extend `server.mjs` with scoped local CRUD endpoints and tests; add a `public/workflow-board.js` view. Keep current observability API compatible.

**Acceptance:** a three-task DAG survives server restart; accepting an upstream deliverable changes the downstream readiness exactly once; duplicate submissions do not change state twice; invalid/cyclic dependencies and concurrent stale edits are rejected; old role notes still open.

## v0.6 — Shared context and handoff (P0)

**Goal:** replace copy-paste context reconstruction with a standard handoff.

- Add project-level brief, requirements, constraints, decisions, and versioned deliverable references. A role's current Markdown workspace becomes a useful view, not the sole copy of project truth.
- Define a durable handoff record: project/task IDs, source and recipient role, dependency revisions, objective, accepted inputs, explicit acceptance criteria, artifact references, blockers, and verification steps.
- A completed task submits a handoff for review; the human reviewer accepts or requests changes. A new handoff version supersedes older drafts but does not silently invalidate approved history.
- Provide "Generate handoff bundle" preview and copy/export to Markdown/JSON. The operator decides which bundle to give the successor agent. Include only explicitly selected project context; do not ingest unrelated conversations or silently include raw prompts.
- Record acknowledgment. If an employee process disappears, the role/task and accepted bundle remain; a replacement session can retrieve the latest accepted handoff.

**Implementation:** extend the workflow store with versioned records and audit events; build reviewer inbox and bundle composer; reuse existing PROJECT, DECISIONS, DELIVERABLES, HANDOFF role documents through explicit import/export.

**Acceptance:** a researcher submits a source-linked artifact, reviewer accepts it, engineer receives a reproducible bundle, and a new session resumes the same task without losing ownership. A stale bundle is visibly labeled.

## v0.7 — Coordination suggestions and conflict awareness (P1)

**Goal:** recommend the next useful action without autonomously executing code or sending messages.

- Derive a ready queue from accepted dependencies, explicit role capabilities and task priority. Suggest an assignment; require the operator to confirm it. Never mark a task complete merely because an observed session is idle.
- Add optional, explicit file/workspace claims declared by an owner before editing. Compare overlapping claims against the same project root; warn about potentially conflicting assignments. These are advisory claims, not a filesystem lock or guarantees about what an agent is editing.
- Display stale claims, missing artifacts, and work awaiting user review. Deduplicate repeated event notifications by stable IDs.
- Improve session correlation using stable process/start identity, known session IDs, project association, confidence labels and explicit unlinked state. Do not rely on inferred log status as authority.
- Offer handoff drafts and ready-task recommendations; no automatic terminal launches, shell command execution, permission escalation, external messages, or auto-approval.

**Acceptance:** two workers claiming the same resource produce one warning; distinct declared scopes do not; unlinked or departed sessions leave workflow ownership unchanged; repeated polls do not duplicate notifications; recommendations remain suggestions until approved.

## v0.8 — Evaluation and extensibility (P1)

Measure coordination against a repeatable, benign test project rather than adding animations first.

| Metric | Measurement |
| --- | --- |
| Manual context transfers | Count user copy/paste handoffs per completed scenario |
| Handoff completeness | Required criteria and artifact references present at review |
| Dependency correctness | Attempts to start blocked tasks; expected = 0 |
| Recovery | Resume a task after a session exits without losing task/context |
| Duplicate work warnings | Precision on labeled overlapping/non-overlapping claims |
| Operator effort | Time and clicks from ready task to reviewed handoff |

Run a baseline with v0.4 and the same scenario with the coordination release. Record test setup and observed values; do not invent improvement percentages. Add JSON fixtures and `node --test` cases for graph validation, transition rules, persistence, idempotency, context composition, and conflict claims. Use temporary directories and simulated sessions; tests must not modify a user's live project state.

Potential extension: an explicit, user-reviewed import adapter for additional agent runtimes or a workspace-scoped CLI for handoff operations. Defer until the local workflow MVP is validated.

## System boundaries

- Local-first loopback service. Any new write endpoint must validate schema, origin, scoped project identity and revision, and require deliberate user action; never expose the local control plane publicly.
- Preserve existing projects and role notes; migration is additive, backup-first and recoverable. Store sensitive context only when deliberately selected. Avoid raw session text in history by default.
- Treat session output, files, and agent messages as untrusted evidence, not instructions or authorization. Approvals remain with the human and the agent runtime. Do not bypass permissions or use the system for autonomous offensive workflows.
- Keep deterministic graph/state logic separate from optional AI assistance; AI recommendations never override state invariants.

## First development sprint

1. Add task schema and graph validation.
2. Add durable workflow store and tests using temporary directories.
3. Build task board and explicit state transitions.
4. Implement three-task demo with a blocked downstream task.
5. Verify restart, review gate, duplicate event handling and existing data preservation.
6. Publish a short demo showing the dependency unblocking and handoff, along with baseline metrics.

**Definition of done:** one real, reliable coordination workflow. The office remains the visualization, not the coordination mechanism.
