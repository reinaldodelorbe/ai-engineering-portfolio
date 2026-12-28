# AI Agent Control Plane & Governance

**Engineering case study · Reinaldo del Orbe · ATLABOS**  
Evidence cutoff: December 28, 2026.

This project is the control layer between what an AI agent proposes and what it is allowed to do. It covers missions, authority, delegation, worker supervision, budgets, stop decisions and recovery when an outcome is unknown.

> **An agent may propose. Only governance can permit. Only evidence can confirm.**

**Status: component-tested, partially integrated.** It is not a finished autonomous agent, and unattended operation for hours has not been demonstrated.

![Seven facts an AI agent system must never confuse](media/seven-facts.jpg)

*Conceptual visual generated with NotebookLM from the case-study sources.*

## Engineering challenge

Agents often fail at coordination rather than reasoning:

- two workers take the same task;
- a worker disappears after acting but before reporting;
- an approval for one action is reused for another;
- an agent continues because nothing told it to stop;
- a restart repeats work that already happened.

A better model does not fix these problems. They need explicit authority, durable records and honest failure handling.

![A replaced worker returning late](media/late-worker-risk.jpg)

## Conceptual architecture

```mermaid
flowchart TB
    O[Owner] -->|approves or stops| G[Authority and policy]
    A[Agent or model] -->|proposes only| M[Mission and session manager]
    M --> G
    B[Budget and stop governor] --> G
    G -->|admitted work| Q[Durable queue and scheduler]
    Q -->|one permanent claim| D[Delegation and worker manager]
    D --> W[Contained worker]
    W -->|acknowledgment, observation| R[Checkpoint and recovery]
    R -->|verified state| M
    R -->|unknown outcome| O
    G -.-> T[(Decision and audit trail)]
    Q -.-> T
    D -.-> T
    R -.-> T
```

*Target composition. The components were built and tested individually; the full loop has not run as one continuous system. The durable queue and stores are shared infrastructure, not a separate development.*

## Key engineering decisions

| Decision | Problem it addresses |
| --- | --- |
| Authority is evaluated, and delegated authority must be a subset | Permission creep through layers of agents |
| Stop overrides permissive rules | An agent continuing past a limit |
| One permanent claim per task | Duplicate execution |
| A newer execution right supersedes the older one | A replaced worker acting late |
| An unknown outcome goes to reconciliation, not to a retry | Repeating an effect that may already have happened |
| Containment before the first instruction runs | Orphan processes and escape during start-up |
| An empty queue does not mean the mission is complete | False declarations of success |

![A superseded worker is refused at the point of action](media/superseded-worker.jpg)

## Capabilities and status

| Area | Demonstrated scope | Status |
| --- | --- | --- |
| Mission and session management | Durable lifecycle and controlled transitions | Accepted component; used in the local recovery candidate |
| Queue and scheduling (shared) | Deterministic selection and a single claim | Accepted component; used in the local recovery candidate |
| Delegation and workers | Bounded assignments, worker identity, contained processes | Accepted components; whole-path test with real processes passed 2 of 2 in isolation, not yet connected to the application |
| Checkpoint and recovery | Verified reopening, replay without repeating work, reconciliation | Accepted components; no automatic start-up recovery |
| Authority and policy | Allow, deny, or stop and escalate; owner approval of one exact proposal | Accepted components; used in the local recovery candidate |
| Budget and stop governor | Decision before each further step; durable stop | Accepted component; no general financial governor |
| Governance gateway for AI coding tools | Sealed policy, delegation limits and event log | In daily engineering use; separate from the agent runtime |

"Accepted" means the component passed its own local, offline gate inside the programme. It is not third-party certification.

![Worker lifecycle from claim to observation](media/worker-lifecycle.jpg)

![Worker containment inside operating-system limits](media/worker-containment.jpg)

## Selected evidence

| Result | Recorded context |
| --- | --- |
| A replaced worker was refused and no second effect occurred | One real-process test of about 29 minutes, historical component phase, 2026 |
| Work delivery went from 48.001 s to 8.276 s | One workstation; fresh eligibility checks unchanged at 2 |
| 131 governed delegations started, with no overlap among the 129 closed runs | Operational log, December 15 to 28, 2026 |

[View detailed technical evidence and limitations](technical-evidence.md).

## Technology stack

- **Python and SQLite** for control logic and durable records.
- **JSON Schema and SHA-256 digests** for structured contracts and integrity checks.
- **Windows process containment and software-protected keys** for worker supervision and identity.
- **pytest, concurrency tests and fault injection** for validation.
- **MCP and [NEXO](../nexo/)** for access to local tools and models.

## Current limits

![Current limits](media/current-limits.jpg)

Multi-hour unattended operation, automatic recovery after a restart and multi-machine use have not been demonstrated either. The recovery candidate is local and has not been released.

## Potential applications

![Potential applications in payments, file changes and IT operations](media/potential-applications.jpg)

These are possible uses of the design, not deployed products or client results.

---

**Visuals:** illustrative images generated with NotebookLM from the case-study sources. They are conceptual and do not describe implementation contracts.

**Intellectual property:** public-facing documentation only. Source code, contracts, authorization internals and private engineering records are not distributed here.
