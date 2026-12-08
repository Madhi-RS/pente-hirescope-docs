# Phase 10 — Deadlines and Exceptions

**Status:** Planned.  
**Depends on:** Phases 06 and 09.  
**Coverage:** `FS-09` accommodation, `FS-10`, `FS-12`; `MR-033`–`MR-036`, `MR-039`, `MR-041`, `MR-048`; `J-07`–`J-12`.

## Goal

Make timer-driven cancellation and human exceptions safe under concurrent applicant, HR, Reviewer/Approver, and worker actions.

## Work

1. Use database UTC instants, clock generations, row locks, leases and idempotency keys. A missed assessment deadline opens a fixed **24-hour in-product grievance window** distinct from the configurable invitation period. Cancel only after the window ends and no attempt, timely grievance, accommodation, suspension or withdrawal hold exists.
2. Keep accommodation details restricted to HR and decision actors. Reviewer recommends, a different Approver decides and HR communicates; interviewers receive only the approved operational instruction.
3. A timely grievance blocks cancellation; distinct actors decide retest eligibility. Close the original application in either outcome and permit a linked new application no earlier than six calendar months under the approved rule.
4. Preserve interrupted attempt/clock/evidence, obtain distinct actors' reasoned replacement/retake decision, and mark the one valid attempt. Withdrawal and approved company non-proceed stop tasks/clocks/late progression, preserve evidence, and release only a real unfilled reservation.
5. Recheck terminal state, policy, assignment and clock generation within each worker transaction; stale callbacks may update attempt history but never reverse a terminal outcome.

## Data used

`deadline_clocks`, `timers`, `accommodation_cases`, `grievances`, `interruption_cases`, `assessment_attempts`, `non_proceed_cases`, `non_proceed_targets`, `applications`, `reservations`, `workflow_tasks`, `outbound_messages`, `audit_events`.

## Verification and exit

- `J-07`–`J-12` cover missed deadline, timely grievance, suspension race, accommodation confidentiality, valid replacement attempt, and withdrawal after submit. Exercise at-deadline and after-deadline races with a controllable server clock.
- Denied or stale commands leave history intact and cannot double-cancel or re-open. Record actual timer generations, actor decisions, audit IDs, commits, and test results.

## CLI assignment and ownership

- Recommended assignment: **Astra** for timer races, exception decisions and terminal-state invariants.
- Own deadline/timer domain rules and accommodation, grievance, interruption, withdrawal and non-proceed commands.
- Use Phase 02 timer lease/generation primitive and Phase 09 valid-attempt state; do not add a second scheduler source of truth.
- Coordinate lifecycle cancel/reactivate with Phase 06 and AI late-callback handling with Phase 11.
- Keep exception evidence append-only and confidential fields out of interviewer projections.

## State and clock contract

| Trigger | Server action | Guard against |
| --- | --- | --- |
| Assessment deadline missed | Open grievance clock ending exactly 24 hours later | Attempt, submission, accommodation/suspension/withdrawal hold. |
| Grievance submitted in window | Append timely row and block cancellation | Stale or late form. |
| Grievance window ends without blocker | Cancel original once with policy reason | Concurrent grievance, started attempt, stale timer generation. |
| Accommodation requested | Hold affected clock and limit readers | Automatic cancellation and leaked rationale. |
| Interruption reported | Hold attempt, preserve packets and clock | Lost evidence or silent replacement. |
| Withdrawal/non-proceed | Make terminal, stop tasks/clocks, release real unfilled reservation | Late AI/worker progression. |
| Opening suspension/reactivation | Cancel old generations; issue approved new ones | Old timer firing after state change. |

## Exception decision sequence

1. Capture applicant or HR exception request with target application/stage/attempt and reason/evidence.
2. Check submission time, current state, actor/guest scope and policy version before accepting it.
3. Mark the affected clock/attempt held while retaining previous state and evidence.
4. Assign Reviewer task on the exact case/version; a different Approver decides with reason.
5. HR communicates the outcome through an outbound intent and real attempt history.
6. For a retest, close original application and calculate six-calendar-month eligibility from the approved event/date rule.
7. Create a new linked application only when a later eligible opening and eligibility date permit it.
8. For interruption, retain old attempt and select one replacement valid attempt by approved decision.
9. For company non-proceed, record individual target effects even for a linked batch request.
10. For withdrawal, stop future provider/domain progression while retaining submitted evidence.

## Privacy and concurrency rules

- Applicant accommodation rationale is visible only to HR and authorised decision actors.
- Interviewers receive the approved operational instruction, never the sensitive reason.
- No-response cancellation uses an explicit no-attendance/no-grievance reason code.
- Timer worker locks and re-reads current application, opening, clock generation, hold, grievance and attempt.
- A leased timer that became stale records its attempt but makes no hiring transition.
- Terminal application state cannot be reopened by a callback, timer or retry.
- Releasing a reservation requires an actual active unfilled reservation and is idempotent.
- Calendar-month arithmetic is not a fixed 180-day duration.

## Test matrix

| Case | Expected result |
| --- | --- |
| Grievance exactly within / just after fixed window | Accepted versus late using server time (`J-08`). |
| Timer and grievance race | At most one valid outcome; timely grievance prevents cancel. |
| Timer after suspension | No cancellation (`J-09`). |
| Accommodation request pending | Clock held; private rationale hidden (`J-10`). |
| Replacement attempt | Old packet retained; only approved attempt valid (`J-11`). |
| Withdrawal after final submit | Late AI result cannot progress (`J-12`). |
| No grievance/hold/attempt after window | One cancellation with policy reason (`J-07`). |
| Batch non-proceed target fails | Other target history explicit; no generic mass status write. |
| Retest before six calendar months | New application rejected. |

## Mockup handoff for this phase

Use the [pinned mockup map](./Mockup_Implementation_Map.md) and [reference HTML](<../mockup update/hirescope-steward-mockup.html>) for screen hierarchy, content and responsive behavior. The Master Requirements, Detailed Feature Specifications and Architecture govern behavior and data. Do not edit the mockup.

Inspect `applyDeadlines`, `applicantExceptions`, `hrExceptions`, `accommodationDecisionPanel` and `exceptionDecisionPanel` (lines 1027, 1080–1088). Keep applicant request, HR decision, confidential evidence and hold/recovery layouts. Enforce the pinned grievance window and timer races on the server; distinguish pending, granted, denied, expired and withdrawn states.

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
- [ ] Run timer/grievance/suspension race tests at boundary instants.
- [ ] Demonstrate an old attempt and a terminal application remain unchanged after late callback.
- [ ] Record changed paths, exact repository commit SHA if committed, otherwise the working-tree diff/snapshot.
- [ ] Update the [Implementation Log](./Implementation_Log.md) with status, evidence and next dependency.
- [ ] Return a handoff with remaining risks and checks for the next phase; do not self-mark a phase complete on UI appearance alone.

## Handoff packet

Return case/clock/timer state diagrams, lock order, time arithmetic tests, reason codes, actor/task/message evidence, changed paths and commits. Phase 11 must recheck terminal and valid-attempt state at score commit; Phase 14 must retain/delete according to these closure timestamps.

