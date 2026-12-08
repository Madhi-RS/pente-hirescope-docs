# Phase 12 — Live Interview

**Status:** Planned.  
**Depends on:** Phase 11 and approved identity-evidence basis/alternative from Phase 01.  
**Coverage:** `FS-14`; `MR-019`, `MR-021`, `MR-049`–`MR-053`; `J-15`, `J-22` meeting portion.

## Goal

Coordinate a candidate-specific live interview with HR-entered meeting details, scoped interviewer access, independent locked scorecards, and complete required live evidence.

## Work

1. After online pass, HR confirms senior interviewer availability, assigns named employee IDs and coordinating HR per application/stage/attempt, and records accepted, expired, replaced or revoked assignment state.
2. HR arranges any remote meeting outside HireScope and enters date, time, time zone, modality and link/reference. HR sends the confirmed details manually through the approved communication path and records attempts/evidence; no meeting provider API is called.
3. Show each interviewer only the assigned candidate's approved brief, résumé handoff where permitted, schedule, evaluation areas/rubrics and operational accommodation instruction. Hide budget, prior-stage scores, peers' marks/comments and confidential accommodation reasons; show peer completion status only.
4. Capture each active interviewer's complete area scores and rationale once for the valid attempt. Lock submitted scorecards with staff/employee ID, package version, attempt and time. Upload required HR identity/attendance screenshots to Docket through its direct Steward-authenticated API; record validated Docket IDs/versions and approved alternative before completion.
5. Preserve schedule and scorecard history. A cancellation, missing evaluator, replacement or retake needs a reasoned Reviewer recommendation and different Approver decision; HR communicates the change.

## Data used

`interview_plans`, `interviewer_assignments`, `interview_schedules`, `interview_scorecards`, `interview_area_scores`, `interview_evidence`, `evidence_objects`, `workflow_tasks`, `outbound_messages`, `message_attempts`, `audit_events`.

## Verification and exit

- `J-15` proves replacement preserves prior history and revokes stale access. `J-22` proves confirmed manual meeting details and no Meet API call.
- A complete plan requires all active assignments' locked scorecards and approved Docket-backed HR evidence. Peer content, unassigned candidate, expired assignment and restricted image reads are denied through Fastify and Docket. Log staff/plan/scorecard/Docket object IDs, commits and tests.

## CLI assignment and ownership

- Recommended assignment: **Astra** for assignment-scoped security and completion rules; Sol medium can build HR scheduling/interviewer forms from stable DTOs.
- Own interview plan/schedule/assignment, scorecard and evidence services plus HR and Interviewer screens.
- Use Phase 11 passed-stage result and Phase 04 current staff directory/grants; do not nominate a permanent opening-wide panel.
- Coordinate scorecard payload and locked hash with Phase 13 ranking before finalizing the submission schema.
- No Google Meet/calendar integration; a link/reference is entered and sent by HR manually.

## Interview record contract

| Record | Required fields and rule |
| --- | --- |
| Plan | Application, live stage, HR coordinator, attempt, status, optional tie-break run. |
| Assignment | Plan, named staff/employee ID, grant/expiry/revocation, accepted/replaced state. |
| Schedule | Revision, modality, local date/time/time zone, UTC instant, HR-entered link/location and message reference. |
| Scorecard | Assignment/plan, pinned package, all areas, rationale, weighted score, locked time/hash. |
| Evidence | HR recorder, camera-panel and identity/attendance images or approved equivalent, verified application/plan-bound Docket object ID/version, access and retention state. |
| Result readiness | All active assignments locked; live readiness, coordinator and evidence present. |

## Implementation sequence

1. Open a plan only for an active application with a valid passed online stage.
2. Search current Steward directory and assign eligible named senior interviewers by employee ID.
3. Issue assignment notifications and scope access to application/stage/attempt/expiry.
4. HR enters confirmed schedule, timezone and manually obtained link; append revisions on changes.
5. HR sends candidate/panel communication through approved mail path and stores attempt/reference.
6. Present each interviewer a candidate brief stripped of prior score, peer content, hidden budget and private accommodation reason.
7. Capture required live camera/microphone readiness without recording the interview.
8. Accept area scores/rationale from each active interviewer; validate 0–100 scale and configured area set.
9. Lock a scorecard once; show peer completion status only, not marks or comments.
10. HR uploads screenshots to Docket with collection basis and plan/application correlation; persist provider references and validation, or record the approved alternative. Do not duplicate image bytes in HireScope.
11. Mark plan complete only when all required scorecards and HR evidence are valid.
12. Route missing evaluator or retake through reasoned Reviewer/Approver decision and a new valid attempt.

## UI and privacy states

- HR sees panel availability, assignment acceptance, schedule revisions, missing scorecards and evidence readiness.
- Candidate sees only confirmed date, time/time zone, location/link and status permitted by guest scope.
- Interviewer sees only own scorecard and whether peers have completed, never peer content.
- Revoked or replaced Interviewer loses old brief/scorecard access immediately.
- Scorecard form preserves draft only within authorised state; lock is explicit and irreversible.
- Identity/attendance image bytes reside in Docket; Fastify authorizes a scoped Docket view request and audits it. Next.js receives no direct provider credential or raw object path.
- If collection basis or approved equivalent is missing, completion stays safely blocked.

## Test matrix

| Case | Expected result |
| --- | --- |
| Non-passed candidate scheduled | Rejected. |
| Interviewer assigned to another application | Brief/scorecard denied and audited. |
| Peer score/comment queried | Not projected, including direct API. |
| Missing area or active interviewer card | Plan remains awaiting scorecards. |
| Locked card edited | Rejected; prior hash remains. |
| Missing HR evidence | Plan not complete. |
| Missing or wrong-application Docket screenshot reference | Plan remains pending; unauthorized view is denied and audited. |
| Replacement after cancellation | Old schedule/card remains history; new attempt valid (`J-15`). |
| Revoked assignment submits late | Denied; cannot alter plan. |
| Manual meeting email failure | Schedule persists; failed delivery visible (`J-22`). |
| Provider meeting API spy | No Meet/calendar call exists. |

## Mockup handoff for this phase

Use the [pinned mockup map](./Mockup_Implementation_Map.md) and [reference HTML](<../mockup update/hirescope-steward-mockup.html>) for screen hierarchy, content and responsive behavior. The Master Requirements, Detailed Feature Specifications and Architecture govern behavior and data. Do not edit the mockup.

Inspect `interviewPlanPanel`, `interviewScoreForm`, `interviewerPage` and `saveInterviewEvidence` (lines 1094, 1123–1146). Follow HR schedule and assignment-scoped interviewer brief/scorecard. HR enters manually arranged date, time zone and link; each interviewer sees only their own draft/submission and permitted evidence. No Meet or calendar API is implied.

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
- [ ] Use a two-interviewer fixture with all configured areas and protected HR evidence.
- [ ] Prove unassigned/revoked/peer scorecard reads are denied and no Meet API is called.
- [ ] Record changed paths, exact repository commit SHA if committed, otherwise the working-tree diff/snapshot.
- [ ] Update the [Implementation Log](./Implementation_Log.md) with status, evidence and next dependency.
- [ ] Return a handoff with remaining risks and checks for the next phase; do not self-mark a phase complete on UI appearance alone.

## Handoff packet

Return plan/assignment/schedule/scorecard IDs, rubric/version and hash, HR evidence policy/reference, manual communication attempts, changed paths, commits and `J-15`/`J-22` tests. Phase 13 must use only complete valid plans and locked cards.

