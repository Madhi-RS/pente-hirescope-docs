# Phase 14 — Retention, Operations, and Release Verification

**Status:** Planned.  
**Depends on:** Phases 02–13.  
**Coverage:** `FS-17`–`FS-18`; `MR-070`–`MR-075`; `J-01`–`J-22` final connected acceptance.

## Goal

Finish retention, reporting, notification/recovery and security controls; then prove the complete release journey from Owner policy to HR offer delivery.

## Work

1. Preserve approved listing/decision history. Schedule closed non-joining application evidence deletion **six calendar months** after closure, subject to exact-scope legal holds. Keep selected/offer-pending records active. Prove actual blob deletion receipt and audit; never equate queued deletion with completed deletion.
2. Implement Admin hold/release and reasoned export, with a different Admin approving broad export. Narrow closed-record projections: Interviewer access ends; HR/Manager/Reviewer/Approver/Owner see only policy-permitted history.
3. Complete outbox/timer/deletion worker leases, retries and idempotency, per-recipient delivery attempts, provider correlation, named operator recovery actions, and append-only audit. Reconcile Steward disable/purge without blind cascade through permanent or held records.
4. Build authorised reporting for distinct opening/application counts, stage funnel, SLA, capacity, delivery failure and operations health from real IDs/timestamps. Reports are read-only and apply the same field projection as detail views.
5. Run `J-01`–`J-22` end-to-end against connected services with actor grants, IDs/versions, expected/observed outcomes, audit, provider/message receipts and CI/test links. Resolve defects and accessibility/security/performance issues; keep any unapproved live contract in its documented safe blocked state.

## Data used

`legal_holds`, `export_requests`, `deletion_jobs`, `evidence_objects`, `timers`, `outbound_messages`, `message_attempts`, `integration_attempts`, `recovery_actions`, `audit_events`, plus read-only projections over the release workflow tables. The ten Architecture §4.8 post-offer tables remain deferred.

## Verification and exit

- `J-18`–`J-20` prove historical access, hold at deletion due time, and cross-role denial; earlier journeys are rerun as one connected release suite.
- Migration/replay, transaction/concurrency, state/role, provider failure, time/calendar, restricted evidence, accessibility, and deployment rollback checks pass. The [Implementation Log](./Implementation_Log.md) records every journey's input, outcome, commit, test and receipt; unresolved gates are explicitly blocked, never reported as production success.

## CLI assignment and ownership

- Recommended assignment: **Astra** for retention, lifecycle reconciliation and final integration; bounded read-only reports can go to Sol medium once projections are fixed.
- Own legal hold/export/deletion and operational recovery services, reporting projections and integrated acceptance evidence.
- Do not change earlier phase domain rules silently to make end-to-end tests pass; return a defect to its owning phase and retest.
- Coordinate exclusive access to any shared test database, mail sandbox, Docket/AI fixture endpoint and mutable Steward tenant.
- Do not run production deletion, broad export, deployment or external mail from this phase without appropriate authorization.

## Retention and access contract

| Record class | Retention/action | Reader rule |
| --- | --- | --- |
| Approved listing and decisions | Permanent history under policy | Role-filtered historical projection. |
| Closed non-joining application | Evidence due six calendar months after closure, subject to active hold | Limited authorised readers until deletion. |
| Selected/offer-pending application | Active hiring record; not due solely from selection | HR and other permitted projections. |
| Held application/evidence/opening | No deletion while hold active; release re-evaluates due work | Hold metadata restricted to Admin/Owner as policy allows. |
| Interview record after closure | Historical metadata under policy | Interviewer loses candidate evidence/decision access. |
| Broad export | Different Admin approves requested scope before execution | Only authorised artifact recipient and audited access. |

## Operations implementation sequence

1. Calculate due dates using calendar-month arithmetic from the correct closure event.
2. Enqueue deletion only for eligible closed non-joining evidence and preserve permanent listing history.
3. Check exact active legal hold under lock before lease, before object deletion and before final completion.
4. For Docket-backed documents/screenshots, call Docket's confirmed delete/restrict API with scoped provider ID/version and collect actual receipt/proof; for HireScope-owned artifacts, delete from its restricted store. Mark metadata/job complete only after the owning provider confirms the action and audit records it.
5. On hold release, re-evaluate due jobs rather than assume the old schedule remains valid.
6. Implement reasoned export request, second-Admin approval for broad scope, restricted artifact and expiry.
7. Implement outbox/timer/deletion leases, idempotent retry and named recovery action with prior/new attempt.
8. Reconcile Docket, AI, Steward and mail failures with request correlation and honest provider state.
9. Apply historical projections to HR, Manager, Reviewer, Approver and Owner, and revoke Interviewer access.
10. Build distinct-ID/time-based funnel, SLA, capacity and failure reports without decision mutations.
11. Define/test `business.purged` and `module.disabled` effects on permanent records, holds, blobs and receipts.
12. Run integrated journeys and security/accessibility checks on the combined repository snapshots.

## Acceptance journey evidence plan

| Journeys | Connected evidence needed |
| --- | --- |
| `J-01` | Owner policy through approved package/listing, intake, Docket, HR invite, AI result, interview, rank and HR offer delivery. |
| `J-02`–`J-03` | Returned exact versions, stale task denial, one stable opening. |
| `J-04`–`J-06` | Docket failure pending, distinct cross-opening history, server window boundary. |
| `J-07`–`J-12` | Clock/grievance/hold/interrupt/withdrawal races and terminal invariants. |
| `J-13`–`J-15` | Blind scoring, strict failed area, interviewer replacement history. |
| `J-16`–`J-17` | Concurrent offer reservation and mail delivery failure/retry. |
| `J-18`–`J-20` | Closed-record access, hold at retention due, cross-role denial. |
| `J-21`–`J-22` | Six cards/three means/rank/tie and HR invitation/result/manual meeting emails. |

## Security, recovery and release checks

- Cross-tenant and direct-ID access deny on all role-specific queries and commands.
- Signed form replay, revoked assignment and stale version deny after UI rendering.
- Docket-backed résumé/work-sample and interview-screenshot bytes never become public; Docket view/query and delete/restrict outcomes are verified under Steward-backed authorization and audited in HireScope. HireScope-owned offer artifacts receive the same protection through its restricted store.
- Outbox delivery failure and provider callback retry cannot change a hiring result twice.
- Legal hold prevents actual deletion at due time; release resumes correctly (`J-19`).
- Export artifact scope and approver separation are verified against real records.
- Report totals count distinct source IDs and preserve field-level visibility.
- Migration rollback and replay continuity are checked against the integrated revision.
- Accessibility checks cover keyboard, focus, error summary, timer announcement and role-safe content.
- Operational runbook names retry/hold/export/deletion owners and concrete recovery steps.
- Any unavailable external contract is tested for safe blocked state and remains an unresolved release gate.

## Mockup handoff for this phase

Use the [pinned mockup map](./Mockup_Implementation_Map.md) and [reference HTML](<../mockup update/hirescope-steward-mockup.html>) for screen hierarchy, content and responsive behavior. The Master Requirements, Detailed Feature Specifications and Architecture govern behavior and data. Do not edit the mockup.

Inspect `retentionPanel`, `adminRecordsPanel`, `operationsPanel` and `activityPage` (lines 622, 630–631, 1321). Follow hold/export/recovery control, real-ID reporting and audit presentation. Check role filtering, empty/error states, desktop/mobile and keyboard behavior with connected data. Omit mockup employee/BGV/onboarding screens from first-release acceptance.

In the handoff, name the implemented route/component and mockup entry point, show the changed approved-workflow state, and record browser/keyboard checks alongside connected API or database evidence.

## CLI execution and evidence gate

- [ ] Re-read the current requirements, architecture, this phase file and direct predecessor handoff; compare versions.
- [ ] Record the backend, frontend and docs HEADs plus dirty/untracked state before edits.
- [ ] Confirm predecessor exit evidence applies to the current integrated tree; reopen stale dependencies.
- [ ] Name files/contracts this agent owns and avoid concurrent writers to shared migrations or DTOs.
- [ ] Use the existing Fastify, Next.js, PostgreSQL and Steward boundaries defined in Architecture A-01–A-07.
- [ ] Implement server validation, role/assignment scope and state/version checks for every new command.
- [ ] Keep database constraints, audit events and outbound intent in the same transition transaction where required.
- [ ] Make asynchronous provider, mail and timer operations idempotent and store attempt/receipt history.
- [ ] Handle pending, denied, stale, failed and retry states in the relevant role UI.
- [ ] Use synthetic fixtures; do not place credentials, applicant data or raw evidence in docs or commits.
- [ ] Run targeted unit/integration tests for the acceptance cases above and preserve actual output.
- [ ] Run relevant backend/frontend typecheck, lint and build after integration; label any unrun check.
- [ ] Record tests as pass, fail, not run or blocked; a build alone is not workflow evidence.
- [ ] Pin all three final repository snapshots before integrated acceptance.
- [ ] Record every J-01–J-22 outcome with IDs, events, receipts and unresolved live gates.
- [ ] Record changed paths, exact repository commit SHA if committed, otherwise the working-tree diff/snapshot.
- [ ] Update the [Implementation Log](./Implementation_Log.md) with status, evidence and next dependency.
- [ ] Return a handoff with remaining risks and checks for the next phase; do not self-mark a phase complete on UI appearance alone.

## Handoff and release decision

Return all three repository SHAs plus dirty-state snapshot, migration IDs, test/build/lint/security results, `J-01`–`J-22` evidence links, provider/message/audit references, unresolved findings and rollback instructions. Mark release complete only when required connected evidence matches the final integrated tree; otherwise state partial or blocked and name the exact gate.

