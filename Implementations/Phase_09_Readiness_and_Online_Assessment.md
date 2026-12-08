# Phase 09 — Readiness and Online Assessment

**Status:** Planned.  
**Depends on:** Phase 08.  
**Coverage:** `FS-09` readiness, `FS-11`; `MR-032`, `MR-037`–`MR-038`, `MR-042`.

## Goal

Let an invited applicant click Start only after current readiness and affirmative consent, complete the pinned online package, and lock an immutable final submission for scoring.

## Work

1. Open an application-scoped invitation, show the approved duration/deadline, support route and readiness requirements, then capture connection/device checks and exact consent text/version/time. Offer an accessible accommodation route before attempt start.
2. Enforce package version, stage/section order, attempts, time and deadline on the Fastify server. Present only permitted MCQ, text, reading, and work-sample questions. No audio/video assessment response or browser-only timer authority.
3. Persist one valid attempt/stage and one answer per question with allowed response type and evidence reference. Lock each section packet and its hash, then validate all required sections/questions and insert one immutable final packet with attempt/version provenance.
4. Hold submitted packets pending AI processing; never overwrite an answer, packet, or prior attempt when a later approved package version is used for an unstarted stage.

## Data used

`application_stages`, `invitations`, `readiness_events`, `assessment_attempts`, `section_packets`, `answers`, `final_packets`, `package_stages`, `package_sections`, `package_questions`, `package_options`, `deadline_clocks`, `evidence_objects`, `audit_events`.

## Verification and exit

- Start is denied without current checks/consent, after deadline, on revoked guest scope, or beyond attempt limit. Locked packets reject edits and duplicate final submit returns the same result.
- Tests prove required-question completeness, server time boundary, cross-section answer/option FKs, version pinning, accessible resume/error behavior, and audit. Record package/attempt/packet IDs, commits and test output.

## CLI assignment and ownership

- Recommended assignment: **Sol medium** for the bounded applicant assessment flow; ask Astra to review timing/immutability transaction boundaries before handoff.
- Own applicant readiness/Start UI, assessment command/query service and packet/answer persistence.
- Use Phase 08 invitation/grant and Phase 05 immutable package; do not build questions from mockup constants.
- Coordinate deadline clock interface with Phase 10 before implementing Start and timeout behavior.
- Keep AI request as an outbox intent for Phase 11; do not calculate an AI result in the browser.

## Candidate interaction contract

| Step | Server precondition | Persistent result |
| --- | --- | --- |
| Open invite | Valid guest grant, current invitation, active opening, clock | Candidate-safe package instructions and deadline. |
| Readiness | Required connection/device checks under pinned delivery policy | Append `readiness_events` with result/time. |
| Consent | Exact current consent text/version and affirmative act | Append readiness/consent evidence. |
| Start | Passing readiness, consent, deadline, attempt allowance | One valid attempt with server start time. |
| Save/submit section | Active attempt, current ordered section, allowed answer type | Answers and immutable locked section packet. |
| Final submit | Required locked sections/questions complete before deadline | One immutable final packet and AI intent. |

## Implementation sequence

1. Resolve the current invitation, guest scope, stage and pinned policy/package in Fastify.
2. Render readiness and consent text from server-provided versions; support accommodation route before Start.
3. Validate all readiness/consent fields and record time on the server.
4. Lock the application stage row and check stage order, clock generation, attempt count and state before Start.
5. Create valid attempt and return its server deadline and section order.
6. Present one configured section and its question kind/marks/instructions at a time.
7. Validate answer format and question/option/section lineage in the command and composite FKs.
8. Lock section packet with hash; a later edit becomes a denied command, not an overwrite.
9. Verify all required sections, then create final packet exactly once and mark awaiting score.
10. Preserve prior attempts and results when a later approved version applies only to unstarted stages.

## Timing, data and privacy rules

- Server UTC instants and clock generation govern deadlines; browser countdown is display only.
- The assessment invitation deadline can be configured; the missed-deadline grievance period is handled in Phase 10.
- A started or submitted attempt prevents no-response cancellation under the applicable rule.
- MCQ option must belong to the question; question must belong to the packet's section.
- Work samples use restricted `evidence_objects`; no public raw-object URL.
- Required answers cannot be replaced after packet lock, including by retry or stale tab.
- Final packet references one valid attempt and exact package version; duplicate requests are idempotent.
- Blind-scoring policy later controls what Phase 11 may send to AI.

## Test matrix

| Case | Expected result |
| --- | --- |
| Start before readiness/consent | Denied with actionable candidate state. |
| Start on expired/revoked guest grant | Denied and audited. |
| Start at/after deadline | Server clock decides; no browser bypass. |
| Concurrent Start in two tabs | One valid attempt; second returns existing/stale result. |
| Wrong option/section question | Rejected by command and FK. |
| Missing required question/section | Final submit rejected without partial final packet. |
| Locked section edited | Rejected; hash unchanged. |
| Duplicate final submit | Same packet ID, one AI intent. |
| Package revised mid-attempt | Started stage remains on pinned version. |

## Mockup handoff for this phase

Use the [pinned mockup map](./Mockup_Implementation_Map.md) and [reference HTML](<../mockup update/hirescope-steward-mockup.html>) for screen hierarchy, content and responsive behavior. The Master Requirements, Detailed Feature Specifications and Architecture govern behavior and data. Do not edit the mockup.

Inspect `applicantStageStatus`, `stageReadinessForm` and the **last** `applicantAssessmentPage`/`submitAptitude` definitions (lines 1181–1203). Preserve consent and readiness before Start, section progression and clear remaining-time/status cues. Server time and immutable version-pinned packets control the attempt; do not copy demo timing or deferred audio/video interactions.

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
- [ ] Verify section/question/option lineage and immutable packet hash on PostgreSQL.
- [ ] Use a controllable server clock and two-tab Start/final-submit race test.
- [ ] Record changed paths, exact repository commit SHA if committed, otherwise the working-tree diff/snapshot.
- [ ] Update the [Implementation Log](./Implementation_Log.md) with status, evidence and next dependency.
- [ ] Return a handoff with remaining risks and checks for the next phase; do not self-mark a phase complete on UI appearance alone.

## Handoff packet

Return guest/invitation/stage/attempt/final-packet fixtures, command routes, packet hashes, server-clock test helper, changed paths, commits and tests. Phase 10 must use the same attempt/clock states; Phase 11 must consume the immutable final packet only.

