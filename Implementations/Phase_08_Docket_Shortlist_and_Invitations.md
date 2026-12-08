# Phase 08 — Docket Shortlist and Invitations

**Status:** Planned.  
**Depends on:** Phase 07 and confirmed Docket/mail contracts from Phase 01.  
**Coverage:** `FS-08`; `MR-027`, `MR-029`–`MR-031`; `J-04`, `J-22` invitation portion.

## Goal

Convert only a validated, source-bound Docket eligible result into an invite-ready application, then let HR invite **every** eligible applicant with a scoped link and a configurable deadline.

## Work

1. On publication, hand off the approved criteria/version once per opening version. Phase 07 has already uploaded applicant documents to Docket, where extraction/embeddings occur. Trigger or consume the Docket candidate-search workflow under its confirmed API; correlate each returned candidate to the saved tenant, opening, application, Docket document/version and criteria. Persist workflow run, attempts and provider references; do not run a second HireScope vector search.
2. Store returned facts, source spans, confidence/uncertainty and correction lineage. Quarantine mismatched, late or unauthenticated callbacks. Keep missing, failed or uncertain results pending for HR verification; do not infer a negative result.
3. Build an HR roster from current validated eligible `shortlist_results`, with an invariant that every eligible application appears exactly once and any exclusion/correction has a reason. Do not route routine candidate shortlist decisions to Reviewer/Approver.
4. HR initiates invitation to all roster members. Pin package/stage and configured start/deadline/duration, issue one application-scoped guest grant/link, create per-recipient outbound intent and attempt history, and expose delivery failure/retry. The applicant uses ordinary email at the registered address; no Gmail mailbox API.

## Data used

`docket_criteria_handoffs`, `docket_requests`, `docket_facts`, `docket_corrections`, `shortlist_results`, `application_stages`, `invitations`, `guest_grants`, `deadline_clocks`, `timers`, `outbound_messages`, `message_attempts`, `integration_attempts`, `audit_events`.

## Verification and exit

- `J-04` leaves Docket failure pending with no invitation or fabricated sync. Wrong tenant/document/version callbacks are quarantined; retries do not duplicate shortlist or invite.
- `J-22` proves every validated eligible candidate receives one HR invitation intent with an accurate scoped link/deadline and separately observed delivery state. Record Docket IDs, roster IDs, message IDs/receipts, commits and tests.

## CLI assignment and ownership

- Recommended assignment: **Astra** for callback lineage and invite-all invariants; Sol medium can implement HR roster presentation after the API contract is fixed.
- Own Docket candidate-search workflow adapter/result validator, HR roster/invitation commands and delivery attempt projection. Reuse Phase 07's direct Steward-authenticated Docket API/auth adapter.
- Use Phase 06 criteria hash and Phase 07 application/document IDs; do not rescreen against an unapproved listing draft.
- Coordinate the shared outbox/mail worker with Phase 11 and Phase 13 so all three use one receipt vocabulary.
- Treat Docket facts and summaries as source-bound evidence, not authority to mutate application state directly.

## Docket boundary contract

| Message | Required correlation | Result handling |
| --- | --- | --- |
| Criteria handoff | Tenant, opening, exact listing version and criteria hash | At most one handoff/version; record provider reference. |
| Docket workflow trigger/run | Tenant, opening, approved criteria/version/hash, source application and Docket document IDs/versions | Store provider run, pending attempt and idempotency key; Docket owns search and embeddings. |
| Shortlist result/callback | Run/correlation, each candidate's application and Docket source document/version, criteria version, eligible/pending, facts/confidence/source spans | Authenticate and validate each lineage before current result. |
| Correction | Original fact, corrected value, verifying HR, reason/time | Append correction; never erase source fact. |

## Invite-all transaction sequence

1. Reconcile the Docket workflow run only if expected tenant/opening/listing/criteria match, then reconcile each returned application and Docket document/version.
2. Store facts and current shortlist result with validation status; uncertainty stays pending.
3. Mark validated eligible application invite-ready without per-candidate Reviewer/Approver gate.
4. Build roster from all current eligible results for the opening and identify missing/failed/uncertain items separately.
5. HR reviews roster and submits invite-all action with expected roster/version/count.
6. Recheck current eligibility, active opening, package/stage, guest scope and communication policy under transaction.
7. Create one invitation/stage and one outbound intent per eligible applicant; use stable idempotency keys.
8. Store configured start/deadline/duration separately from fixed missed-assessment grievance window.
9. Worker dispatches mail, appends attempt/receipt and shows failures to HR for reasoned retry.
10. Re-run roster reconciliation after a correction or newly validated eligible result; never silently omit them.

## UI and failure states

- HR sees eligible, pending verification, failed provider, mismatched/quarantined and invited counts separately.
- An uncertain result does not appear as rejected or silently become eligible.
- HR sees why an applicant was excluded from an invitation action and who corrected the source.
- Applicant email contains only the scoped link, approved package context, deadline, duration, readiness and support route.
- A failed send remains failed/retryable; invitation state does not claim delivery on queue insertion.
- A late callback for withdrawn or closed application may add integration history but cannot invite it.

## Test matrix

| Case | Expected result |
| --- | --- |
| Docket outage/timeout | Pending request, no invitation or negative decision (`J-04`). |
| Docket run returns an unknown or stale application/document | Quarantine that result; no invitation from a search hit alone. |
| Wrong tenant/document/criteria callback | Quarantined; no shortlist progression. |
| Duplicate callback/retry | One current shortlist and one invitation intent. |
| Eligible roster contains N validated candidates | N invitation intents, no omitted eligible candidate. |
| Pending/uncertain candidate | Not invited and visibly pending, not failed. |
| Package or opening version changed | Stale invite action rejected and roster refreshed. |
| Guest link reused for another application | Scope denial. |
| Send fails after invitation commit | Result persists, failure and retry history visible. |
| Delivery receipt absent | `sent`/unconfirmed, never `delivery_confirmed`. |

## Mockup handoff for this phase

Use the [pinned mockup map](./Mockup_Implementation_Map.md) and [reference HTML](<../mockup update/hirescope-steward-mockup.html>) for screen hierarchy, content and responsive behavior. The Master Requirements, Detailed Feature Specifications and Architecture govern behavior and data. Do not edit the mockup.

Inspect `candidatesPage`, `hrPossibleMatchesPanel`, `assessmentInvitationPanel` and `serviceMailDetail` (lines 456, 560, 626, 1164). Follow HR roster/detail and invitation composition with status/receipt views. Only a validated source-bound Docket result may enter the eligible roster; HR invites every eligible applicant, with no per-candidate Reviewer/Approver gate.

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
- [ ] Compare roster count and invitation intents for every validated eligible application.
- [ ] Show wrong-lineage callback quarantine and failed mail receipt states.
- [ ] Record changed paths, exact repository commit SHA if committed, otherwise the working-tree diff/snapshot.
- [ ] Update the [Implementation Log](./Implementation_Log.md) with status, evidence and next dependency.
- [ ] Return a handoff with remaining risks and checks for the next phase; do not self-mark a phase complete on UI appearance alone.

## Handoff packet

Return Docket request/correlation fixtures, source-validation rules, roster reconciliation query, invitation and mail DTOs, changed paths, commits, `J-04`/`J-22` tests and actual receipt semantics. Phase 09 must read the current invitation and package version rather than trust link contents.

