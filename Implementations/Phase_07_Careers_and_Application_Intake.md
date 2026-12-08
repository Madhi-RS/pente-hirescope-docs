# Phase 07 — Careers and Application Intake

**Status:** Planned.  
**Depends on:** Phases 04 and 06, plus approved live privacy/evidence gate from Phase 01.  
**Coverage:** `FS-07`; `MR-024`–`MR-026`, `MR-028`; `J-05`–`J-06`.

## Goal

Publish candidate-safe openings and accept a version-pinned, privacy-acknowledged application whose form data is saved in HireScope and uploaded document is stored/processed in Docket.

## Work

1. Serve public careers and opening details from Fastify safe projections for only published, active, in-window openings with available capacity. Next.js displays but does not decide eligibility or availability.
2. Validate server time/window, CSRF/abuse limits, applicant identity rule, two required eligibility answers, approved exact privacy notice and affirmative acknowledgement, file MIME/size/virus/quarantine path, and the Phase 01/03 applicant guest scope before protected submission. Anonymous public browsing grants no submit authority.
3. Store profile and form answers separately from each per-opening application in HireScope PostgreSQL; pin listing, package, Owner policy, form and notice versions plus exact notice text/hash/time. Upload résumé/work-sample document bytes to Docket through its direct Steward-authenticated API; retain Docket object ID/version, hash, state and correlation in HireScope metadata. Use Docket's authenticated view API for permitted reads, never a public raw URL or duplicate HireScope blob.
4. Block same-opening duplicate under the approved identity key. Surface possible cross-opening matches for HR reasoned link/keep-separate review without merging application histories.

## Data used

`applicant_profiles`, `applications`, `eligibility_answers`, `privacy_acknowledgements`, `evidence_objects`, `application_documents`, `duplicate_reviews`, `guest_grants`, `openings`, `posting_versions`, `audit_events`.

## Verification and exit

- `J-05` keeps separate opening histories while recording HR's duplicate disposition; `J-06` checks the final allowed instant and first disallowed instant using the server clock.
- Tests deny intake for missing/unapproved notice, missing answer, duplicate, suspended/closed/full opening, wrong guest scope, and unsafe file; protected fields never appear in public projections. Log connected IDs, version hashes, commits, and tests.

## CLI assignment and ownership

- Recommended assignment: **Sol medium** for bounded public careers and intake screens, with Astra review for guest trust, privacy and duplicate identity rules.
- Own public careers query, intake command, applicant profile/application service and direct authenticated Docket document upload/read adapter.
- Use Phase 03 guest scope and Phase 04 approved notice; never add a local applicant password table.
- Coordinate Docket provider refs and access/deletion contract with Phase 02 evidence metadata and Phase 14 retention rules. No direct S3 credential or HireScope résumé store is exposed to Next.js.
- Keep intake disabled until the notice, legal basis and restricted storage gate is resolved.

## Public read and intake contract

| Surface | Inputs | Output/side effect |
| --- | --- | --- |
| Careers list | Server time, filters, published openings | Candidate-safe title/location/type/visible budget and application window. |
| Opening detail | Opening ID | Active approved posting, exactly two eligibility questions and safe instructions. |
| Submit application | Name/email, identity key, answers, notice acknowledgement, résumé reference, expected posting/version | One profile/application with pinned listing/package/policy/notice/form versions. |
| Document upload | Authenticated/scoped applicant, permitted kind, confirmed Docket API | Docket document ID/version plus HireScope metadata/hash and pending/stored/quarantined state; never public raw URL. |
| HR duplicate review | Possible match IDs and reason | Link/keep-separate disposition without merging histories. |
| Guest status | Application-scoped grant | Own status and instructions only. |

## Implementation sequence

1. Add a safe openings query that checks published/open state, application window and capacity on the server.
2. Project approved budget only when the listing's visibility flag allows it.
3. Validate the approved exact privacy notice and show its current text/version before the affirmative act.
4. Accept exactly two required answers tied to the pinned listing version's question text/ordinal.
5. Validate identity key using the approved normalization rule; block same-opening duplicate transactionally.
6. Create profile/application and acknowledgement in one transaction with submitted timestamp and audit.
7. Upload résumé to Docket with MIME/size/hash, ownership/correlation and quarantine handling. Use an idempotent pending-intake/outbox or equivalent reconciliation so Docket upload and HireScope DB save cannot disagree silently; submit only when the verified Docket reference and form transaction are valid.
8. Issue or bind an application-scoped guest grant without giving staff authority.
9. Surface possible cross-opening duplicate to HR as a review item, preserving both IDs.
10. Provide accessible empty, window-closed, full, duplicate, upload-failed and retry states.

## Privacy and data constraints

- Applicant email is protected contact data and never a staff credential.
- A same-opening identity duplicate is blocked; a different opening may have a separate application.
- A suspected duplicate cannot silently change score, source document or application lineage.
- Exact displayed notice text/hash, approval version, form version and affirmative time are immutable.
- Intake cannot run against an unapproved notice or storage basis.
- Object metadata records tenant, Docket provider ID/version, hash, class and retention; raw bytes remain in Docket, outside HireScope SQL/public roots.
- A Docket request must use the current permitted résumé version, not whichever file name is newest in the browser.

## Test matrix

| Case | Expected result |
| --- | --- |
| Last allowed instant / first disallowed instant | One consistent server-clock availability decision (`J-06`). |
| Suspended, closed or full opening | No new application, even if page was cached. |
| Missing one answer or notice act | No submission; precise validation state. |
| Notice version changes during form fill | Stale form rejected or refreshed; no false acknowledgement. |
| Same-opening duplicate concurrent submits | At most one application, clear duplicate response. |
| Same person across two openings | Separate histories; HR can link/keep separate (`J-05`). |
| Uploaded file quarantined by Docket | Remains non-usable for shortlist and cannot be viewed by guest raw URL; HireScope records quarantine state. |
| Docket upload succeeds but HireScope transaction fails, or vice versa | Correlated pending/retry/cleanup state; no falsely submitted application or orphan accepted source. |
| Guest changes application ID | Denied and audited. |
| Budget hidden on listing | No amount in public/API payload. |

## Mockup handoff for this phase

Use the [pinned mockup map](./Mockup_Implementation_Map.md) and [reference HTML](<../mockup update/hirescope-steward-mockup.html>) for screen hierarchy, content and responsive behavior. The Master Requirements, Detailed Feature Specifications and Architecture govern behavior and data. Do not edit the mockup.

Inspect `careersPage`, `applicantJobPage`, `applicantApplicationsPage` and `collectApplication` (lines 906–922). Follow opportunity discovery, job detail, privacy notice, two-question intake and applicant status presentation. Show Docket upload pending/failed/ready state while HireScope saves form data and source reference. Use the approved live notice and scoped data; check blank, duplicate, closed and denied cases at mobile widths.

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
- [ ] Test the exact server-time cutoff, full/suspended opening and same-opening duplicate.
- [ ] Confirm notice text/hash and uploaded object reference are pinned to the submitted application.
- [ ] Record changed paths, exact repository commit SHA if committed, otherwise the working-tree diff/snapshot.
- [ ] Update the [Implementation Log](./Implementation_Log.md) with status, evidence and next dependency.
- [ ] Return a handoff with remaining risks and checks for the next phase; do not self-mark a phase complete on UI appearance alone.

## Handoff packet

Return active opening/posting fixtures, pinned application and notice IDs/hashes, Docket upload ID/version/status and reconciliation evidence, duplicate decision evidence, API/UI routes, commits and `J-05`/`J-06` tests. Phase 08 must use the application/Docket-document/listing lineage produced here.

