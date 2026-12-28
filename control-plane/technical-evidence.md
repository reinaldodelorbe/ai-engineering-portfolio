# Technical evidence and validation boundaries

**AI Agent Control Plane & Governance · Reinaldo del Orbe · ATLABOS**  
Audit date: December 28, 2026. This read-only review used historical acceptance records, December 2026 audits and recovery reports. No product test was re-run for this portfolio.

Results belong to different versions, dates and scopes. **They overlap and must not be added together.**

## Component acceptance, 2026

| Component | Focused tests | Acceptance gate |
| --- | ---: | --- |
| Admission gate | 42 | 18 of 18 |
| Delegated authority | 50 | 19 checks |
| Authenticated invocation | 44 | 21 of 21 |
| Worker handoff | 78 | 40 of 40 |
| Budget and stop governor | 57 | 61 of 61 |
| Mission core / session core | 34 / 28 | Accepted |
| Queue / scheduler and claim (shared) | 34 / 29 | 40 of 40 required controls |
| Claimed work assignment | 39 | 33 controls |

Gates were local, offline and internal to the programme. Passing one gave no credit for platform completion.

## Audit and re-execution, December 2026

| Check | Result |
| --- | --- |
| Independent audit by a separate AI executor, older version | 35 component packages fully green (2,138 tests); 7 with bounded failures; 9 heavy suites exceeded the time limit |
| Application suite of that older version | 200 passed, **87 failed**, 2 skipped; one root cause, a contract mismatch |
| Mission and session manager, re-executed | 61 passed, 1 failed in a concurrency race where both contenders were safely refused |
| Whole-path worker coordination, version used for the recovery candidate | 45 passed, including 2 of 2 end-to-end scenarios with a real worker process; one synthetic task, one machine |
| Same component, separate and more advanced branch | 236 passed, **14 failed**, 5 skipped; the failures were in a watchdog suite that needed a missing folder, and the real-process cases were skipped |
| Capabilities with verifiable functional evidence | 18 of 39 reviewed, each in isolation |
| Local recovery candidate, application suite | 561 passed, 2 skipped; one test later found to depend on execution order |

## Performance

One workstation, synthetic data, mostly single final runs.

| Operation | Before | After | Status |
| --- | ---: | ---: | --- |
| Work delivery | 48.001 s | 8.276 s | Accepted |
| Database opens per delivery | 7,459 | 1,293 | Accepted |
| Acknowledgment recovery | 19.134 s | 0.556 s | Accepted |
| Synthetic coordination chain | 43.76 s | 19.12 s | Accepted |
| Same chain, later optimization | 19.12 s | 10.33 s | **Validated, not accepted** |

Execution admission originally did not finish within 90 seconds and later took 4.129 s, so no speed-up ratio is claimed. It also missed two efficiency targets, which remain open. No throughput, scalability or service-level claim is made.

## Governance gateway, December 15 to 28, 2026

| Measure | Recorded value |
| --- | ---: |
| Delegations started / with a recorded end | 131 / 129 |
| Completed / partial / failed / blocked / timed out | 76 / 36 / 12 / 4 / 1 |
| Overlaps among closed runs | 0 |
| Longest run, against a 900 s ceiling | 875 s |
| Requests rejected | 108 |
| Process termination verified | 123 of 129 |

## Remaining validation

- Formally accept the whole worker path and connect it to the application.
- Demonstrate multi-hour unattended operation and recovery after a real restart.
- Demonstrate isolation between operating-system identities.
- Add a trusted source to decide final mission states.
- Complete owner acceptance of the recovered analysis and repair missions.

**Correction, December 28, 2026:** an earlier edition said that the physical end-to-end gate for the worker path had failed. The records show that it passed 2 of 2 in the version used for the recovery candidate.

The design prevents known duplicates and exposes unknown outcomes. It does not guarantee exactly-once effects in external systems. Source records are held privately by the owner.
