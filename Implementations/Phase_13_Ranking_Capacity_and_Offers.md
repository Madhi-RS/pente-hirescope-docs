# Phase 13 — Ranking, Capacity, and Offers

**Status:** Planned.  
**Depends on:** Phase 12 and confirmed email/template/receipt contract from Phase 01.  
**Coverage:** `FS-15`–`FS-16`; `MR-054`, `MR-056`–`MR-057`, release part of `MR-068`; `J-16`–`J-17`, `J-21`.

## Goal

Automatically identify the unique top qualified interviewee using the approved mean/tie rule, then let HR review scorecards/comments and release one offer with one reserved position.

## Work

1. For each valid complete scorecard calculate `I_j = Σ(area score × approved area weight) / 100`. Calculate applicant live score `(I_1 + … + I_n) / n`; each required panel-area score is the interviewers' arithmetic mean for that area. Compare unrounded live and area scores with strict-above thresholds.
2. Create immutable ranking run/entries from valid interview results. Rank eligible applicants on unrounded live mean. For an exact top tie compare `Σ(online stage score × approved stage weight) / Σ(online stage weights)`; if still tied, hold readiness for an HR-arranged structured tie-break interview. Never order by application ID/time. Mark only a unique top entry offer-ready.
3. HR opens the scorecards/comments, records review acknowledgement, and prepares the candidate-specific letter from the approved listing and versioned template. Validate approved INR terms, recipient, joining date and signed-copy deadline. There is no second score or offer-content Reviewer/Approver gate.
4. At release lock the opening, recheck current top entry and availability, create offer plus one active reservation, increment reserved count, and commit audit/outbound intent atomically. Enforce one pending offer/opening and idempotent replay; delivery attempts and real receipt update separately. Notify Manager; guest sees status only.

## Data used

`interview_results`, `interview_scorecards`, `interview_area_scores`, `ranking_runs`, `ranking_entries`, `offers`, `offer_template_versions`, `reservations`, `openings`, `evidence_objects`, `outbound_messages`, `message_attempts`, `audit_events`.

## Verification and exit

- `J-21`: two interviewers × three applicants produce six locked scorecards and three means; missing card stays pending, area equality fails, exact top tie uses online total, remaining tie holds.
- `J-16` proves two concurrent HR releases cannot over-reserve or create two pending offers; `J-17` proves delivery failure/retry leaves one offer/reservation and honest delivery status. Sending never increments filled count. Record numeric fixtures, run/offer IDs, commits and tests.

## CLI assignment and ownership

- Recommended assignment: **Astra** for unrounded ranking, tie and concurrent capacity transactions.
- Own interview-result calculation, ranking run, offer service and HR offer UI; coordinate mail adapter with Phases 08/11.
- Read current complete interview plan and all locked scorecards from Phase 12; do not rank partially complete plans.
- Use the Phase 02 capacity constraint/row-lock helper; do not rely on frontend disablement for one-offer safety.
- Keep signed response, verification, onboarding and position fill out of this release.

## Numerical rule contract

| Calculation | Exact rule |
| --- | --- |
| Interviewer weighted score | `I_j = Σ(area_score_j × area_weight) / 100`. |
| Candidate live score | `Σ(I_j) / n` for all assigned valid interviewers. |
| Required panel area | Arithmetic mean of the interviewers' scores for that area. |
| Eligibility | Every required panel-area mean and live score is **strictly greater than** its pinned threshold. |
| Primary rank | Highest unrounded live score among eligible applications. |
| Exact top tie | Higher `Σ(online_stage_score × approved_stage_weight) / Σ(online_stage_weights)`. |
| Remaining exact tie | `held_tie`; HR arranges structured tie-break using approved rubric. |
| Offer readiness | Exactly one top eligible entry in a final ranking run; no reservation yet. |

## Ranking implementation sequence

1. Verify each plan's active assignment set, complete locked cards, area coverage and HR evidence.
2. Recalculate each scorecard weighted score from stored area scores and pinned weights.
3. Calculate candidate live mean and each required panel-area mean without premature rounding.
4. Compare strict thresholds; store inputs, comparison values, hashes and rule/package version.
5. Create immutable ranking run and one entry per considered application, with eligibility/reason.
6. Determine unique top or exact top tie; apply only approved weighted online total to that tie.
7. If tie remains, hold rank and open HR structured tie-break plan; no offer-ready candidate.
8. If unique, mark that entry/application offer-ready with system actor and audit.
9. Recalculation after a corrected valid input appends a new run and supersedes the prior current marker.

## Offer release transaction

1. HR reads all relevant online/live scores and interviewer comments; capture review acknowledgement.
2. Prepare letter from the approved listing, offer template and exact candidate identity/recipient.
3. Validate role, department, Manager/reporting line, employment type, location, INR amount, joining date and signed-copy deadline before joining.
4. Lock opening and current rank/offer rows; check unique top eligibility, no pending offer and available capacity.
5. Insert exact offer body/evidence reference and one active position reservation, then increment reserved count.
6. Commit offer, reservation, application status, audit and outbound message intent atomically.
7. On retry, return the same offer; do not create a second letter or reservation.
8. Dispatch HR-approved email, capture actual attempt/receipt, and separately notify Manager.
9. Guest workspace shows status only; negotiations/conflicts remain HR email handling.

## Concurrency and failure cases

- Two HR users racing for one position yield at most one pending offer/reservation.
- A stale ranking run cannot release after a new current run or terminal candidate change.
- A top tie cannot be bypassed by application timestamp or UUID order.
- Email failure does not undo offer/reservation or turn the applicant back into offer-ready.
- Queue insertion or provider acknowledgement is not confirmed delivery without supported receipt.
- Offer release reserves; no first-release path increments `filled_count` or creates `position_fills`.
- A later eligible candidate is considered only when no other offer is pending and policy permits it.

## Test matrix

| Case | Expected result |
| --- | --- |
| Two cards for one applicant | `(I1 + I2) / 2`, not sum or arbitrary divisor. |
| Three applicants × two interviewers | Six locked cards and three means (`J-21`). |
| Area mean equals threshold | Ineligible despite high total. |
| Exact live top tie with distinct online totals | Higher online total is unique top. |
| Exact live and online tie | Held for structured interview, no offer-ready entry. |
| Concurrent release for last position | One commit; invariant holds (`J-16`). |
| Release replay | Same offer/reservation IDs. |
| Delivery failure/retry | One offer, honest attempt states (`J-17`). |
| Send alone | `filled_count` unchanged. |

## Mockup handoff for this phase

Use the [pinned mockup map](./Mockup_Implementation_Map.md) and [reference HTML](<../mockup update/hirescope-steward-mockup.html>) for screen hierarchy, content and responsive behavior. The Master Requirements, Detailed Feature Specifications and Architecture govern behavior and data. Do not edit the mockup.

Inspect `rankedCandidates`, `scoreSummary`, `hrOfferSection`, `releaseOfferLetter` and `saveOfferDelivery` (lines 948, 963, 1223–1239). Preserve ranked score explanation, HR review/release form and delivery status. Apply the pinned arithmetic interviewer mean and tie hold, reserve exactly one slot on release, and record true mail receipt. `saveOfferResponse`, BGV and onboarding are future flows.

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
- [ ] Record six-card/three-mean fixture with exact top tie and tie-break inputs.
- [ ] Run a real concurrent last-position release test and verify one reservation.
- [ ] Record changed paths, exact repository commit SHA if committed, otherwise the working-tree diff/snapshot.
- [ ] Update the [Implementation Log](./Implementation_Log.md) with status, evidence and next dependency.
- [ ] Return a handoff with remaining risks and checks for the next phase; do not self-mark a phase complete on UI appearance alone.

## Handoff packet

Return numeric calculation fixtures with unrounded values, input scorecard hashes, rank/run IDs, HR review acknowledgement, offer/reservation/message IDs, SQL concurrency test, changed paths and commits. Phase 14 verifies the integrated journey and retention of offer-pending evidence.

