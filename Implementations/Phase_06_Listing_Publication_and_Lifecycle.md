# Phase 06 — Listing, Publication, and Lifecycle

**Status:** Planned.  
**Depends on:** Phase 05.  
**Coverage:** `FS-05`–`FS-06`; `MR-013`, `MR-016`–`MR-018`, `MR-022`–`MR-023`, `MR-055`, `MR-071`; `J-03`, `J-09`.

## Goal

Create an approved, version-pinned opening by final listing approval, then govern posting edits, suspension, reactivation and closure.

## Work

1. Build Manager listing draft with the full approved terms: role/positions, reporting line, skills, two eligibility questions, Docket criteria, INR budget and visibility, justification, and an approved package version.
2. Lock each submitted listing version; route Reviewer recommendation and different Approver decision. Return/resubmit makes a new version while the prior approved opening remains intact. Final approval atomically creates/updates one stable opening, HR-editable posting version, advertised timestamp, and exactly one Docket candidate-search workflow criteria handoff. Docket owns subsequent search; HireScope does not implement embedding/vector matching.
3. Permit HR to edit only approved posting fields without changing approved terms. There is no separate opening/panel approval, Manager publish action, or pre-offer budget approval.
4. Implement HR reasoned lifecycle request, Reviewer recommendation, Approver decision, and creating Manager execution for suspend/reactivate/close. Suspension cancels assessment/grievance clock generations and stops stale timers; reactivation creates new generations. Apply historical access projection on closure.

## Data used

`listings`, `listing_versions`, `listing_reviews`, `openings`, `posting_versions`, `lifecycle_requests`, `docket_criteria_handoffs`, `deadline_clocks`, `timers`, `workflow_tasks`, `audit_events`.

## Verification and exit

- `J-03` proves returned version history and one opening; publication commits approved snapshot, posting, and Docket intent exactly once. Cross-version tasks fail.
- A database fixture proves lifecycle execution cancels an existing clock generation under lock; the fully connected `J-09` timer race is rerun in Phase 10 after the assessment worker exists. Actor separation, posting field limits, and closed projections are tested and logged.

## CLI assignment and ownership

- Recommended assignment: **Astra** because publication and lifecycle actions cross approval, Docket intent, and clock state.
- Own listing/opening/lifecycle services, publication transaction, and Manager/HR/Reviewer/Approver screens.
- Use the approved package version from Phase 05; no listing-wide interviewer panel is created here.
- Agree Docket handoff DTO with Phase 08 before finalizing the publication outbox event.
- Coordinate timer cancellation interface with Phase 10, and do not build a second clock model.

## Listing version contract

| Group | Required fields or rule |
| --- | --- |
| Role | Title, department, location/work mode, employment type, experience, priority, reporting line, target joining date. |
| Capacity | Position count > 0, approved INR budget and budget visibility. |
| Candidate input | Exactly two eligibility questions; approved candidate-safe description. |
| Selection | Required skills, Docket criteria, exact approved package version. |
| Governance | Business justification, Manager creator, named Reviewer/Approver, exact snapshot/hash and decision history. |
| Posting edits | HR may change only title, body, application open/close, and closing behavior as specified in Architecture. |

## Publication command sequence

1. Manager saves a draft; submission checks complete fields, package approval, policy caps and budget visibility.
2. Submission locks the version and creates a named Reviewer task with exact target version.
3. Reviewer records recommendation; different Approver approves, returns or rejects with required reason.
4. On final approval, lock listing row and check no duplicate opening or stale version.
5. Insert/update one `openings` row with pinned listing/package/policy IDs, target count and advertised time.
6. Insert posting version for careers and one Docket criteria handoff keyed to opening/listing version.
7. Commit opening, posting, handoff intent, audit and task completion atomically.
8. A returned version becomes a new draft without altering the previous live approved snapshot.
9. A retry of approval returns the existing opening/handoff rather than publishing twice.

## Lifecycle command sequence

1. HR raises suspend/reactivate/close request with reason and affected-applicant view.
2. Reviewer recommends and separate Approver decides the exact request/version.
3. Creating Manager executes approved action; stale or unapproved request cannot execute.
4. Suspension changes opening state and cancels active assessment/grievance clock generations under lock.
5. Reactivation creates new clock generations only under approved request/policy; old timers stay inert.
6. Closure narrows history projections, stops new intake and pending tasks, and queues HR communication intent.
7. Keep all lifecycle requests and state changes auditable; no direct generic status mutation endpoint.

## Test matrix

| Case | Expected result |
| --- | --- |
| Package draft or rejected version selected | Listing submission rejected. |
| Creator or same Reviewer/Approver approves | Denied and audited. |
| Return/resubmit while old opening live | One opening; prior approved snapshot still public until new approval. |
| Duplicate approval callback/retry | One opening, one posting/criteria handoff per approved version. |
| HR edits approved budget or questions in posting | Denied; must use listing version path. |
| Apply during suspended/closed window | Rejected by Fastify. |
| Existing clock under suspension transaction | Generation is cancelled; the later worker race is tested in Phase 10. |
| Reactivation without approved request | Denied; no new clock generation. |
| Closure history queried by interviewer | No retained evidence access. |

## Mockup handoff for this phase

Use the [pinned mockup map](./Mockup_Implementation_Map.md) and [reference HTML](<../mockup update/hirescope-steward-mockup.html>) for screen hierarchy, content and responsive behavior. The Master Requirements, Detailed Feature Specifications and Architecture govern behavior and data. Do not edit the mockup.

Inspect `requestList`, `requestDetail`, `jobDetail`, `jobsPage`, `hrPage` and `actionsPage` (lines 531–563, 636–639, 692). Preserve list/detail navigation, posting preview, lifecycle status and pending action cues. Approved listing publication and closing transitions use server state and clock; the mockup cannot add an approval gate.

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
- [ ] Verify one opening/posting/Docket handoff for each final approved version.
- [ ] Test a suspension/timer race against the same clock generation.
- [ ] Record changed paths, exact repository commit SHA if committed, otherwise the working-tree diff/snapshot.
- [ ] Update the [Implementation Log](./Implementation_Log.md) with status, evidence and next dependency.
- [ ] Return a handoff with remaining risks and checks for the next phase; do not self-mark a phase complete on UI appearance alone.

## Handoff packet

Return listing/opening IDs and versions, Docket handoff correlation, lifecycle actor trail, API/event contracts, changed files, commits and `J-03`/`J-09` tests. Phase 07 must consume only active candidate-safe posting data and Phase 08 must use the approved criteria hash.

