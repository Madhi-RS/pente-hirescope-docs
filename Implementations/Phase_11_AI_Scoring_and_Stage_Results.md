# Phase 11 — AI Scoring and Stage Results

**Status:** Planned.  
**Depends on:** Phases 09–10 and confirmed AI/mail contracts from Phase 01.  
**Coverage:** `FS-13`; `MR-043`–`MR-047`; `J-13`–`J-14`, `J-22` result-email portion.

## Goal

Store exact online AI score evidence, apply HireScope's pinned strict-above threshold rule, and let HR communicate the resulting pass/next-stage or unsuccessful outcome.

## Work

1. Send only permitted blind-scoring packet content to AI. Exclude résumé/context-only fields while configured blind scoring applies. Bind request and callback to tenant, application, valid attempt/final packet, package/stage/area versions and correlation.
2. Store raw restricted output reference, model/version, each required area score, rationale, confidence and source evidence. Reject partial, mismatched, low-confidence or failed output into `awaiting_score`/recovery; never substitute zero or a fail.
3. On complete validated output, calculate unrounded area and stage scores under the pinned package. Each required `score > threshold` must pass; equality fails. Append a current `stage_results` row with rule/version and audit, then progress only an active eligible application to the configured next stage.
4. Show HR the permitted score/result and approved message draft. HR sends each result email with a per-recipient attempt and actual delivery state. Manager may read released evidence and add an observation, never modify the result.

## Data used

`final_packets`, `ai_evaluations`, `ai_area_scores`, `stage_results`, `application_stages`, `applications`, `package_areas`, `package_stages`, `manager_observations`, `integration_attempts`, `outbound_messages`, `message_attempts`, `audit_events`.

## Verification and exit

- `J-13` proves blind evidence boundaries and Manager read/comment-only access; `J-14` proves a required area at or below its threshold fails even with a high total.
- Late score for withdrawn/superseded attempt cannot progress; invalid output stays pending; email failure does not roll back score/result. Record model/correlation, score and message IDs, commits, and observed tests/receipts.

## CLI assignment and ownership

- Recommended assignment: **Astra** for AI contract validation, blind evidence and state progression; Sol medium can own HR result-screen rendering after service behavior is fixed.
- Own AI adapter, evaluation/result transaction, HR result communication and Manager observation projection.
- Read the exact AI contract record from Phase 01 and immutable packet/exception states from Phases 09–10.
- Do not let provider callbacks write `applications` or `stage_results` directly outside Fastify domain service.
- Reuse Phase 08 mail/outbox vocabulary and receipt worker rather than implementing a parallel email path.

## Evaluation and rule contract

| Stage | Required input | Output/state |
| --- | --- | --- |
| Request AI | Valid current final packet, pinned package/areas, blind projection | Correlated pending evaluation and provider attempt. |
| Receive AI | Authenticated callback with matching tenant, request, packet, stage and area IDs | Raw restricted response plus parsed scores/rationale/confidence. |
| Validate | All required area scores in approved range with sufficient confidence and references | Complete evaluation or pending/quarantined exception. |
| Decide | Complete matching scores and active valid application/attempt | Unrounded strict-above area/stage result and audit. |
| Notify | HR reviews stored result and approved wording | Outbound message/attempt/receipt; no change to score on mail failure. |
| Observe | Assigned Manager after policy release | Append-only comment, never score/status mutation. |

## Implementation sequence

1. Build a blind packet projection that includes only score-relevant answers/evidence allowed by policy.
2. Persist request correlation/idempotency, model/version and exact package/attempt IDs before provider call.
3. Authenticate callback; compare all lineage fields and quarantine mismatches.
4. Store raw result in restricted evidence and parsed per-area scores with rationale/confidence.
5. Keep invalid/missing/low-confidence output awaiting score for named recovery, not an automatic fail.
6. Compute area and stage scores using approved scale/weights and retain unrounded values.
7. Require every configured strict `>` comparison to pass; equality and lower score fail.
8. Recheck current application/attempt/hold/terminal state and row version inside result transaction.
9. Append result and audit; advance only a valid pass to the next configured stage.
10. Present HR permitted result and send approved pass/next-stage or unsuccessful email.
11. Expose only released evidence to Manager and capture observation separately.

## Boundary and privacy rules

- Docket may use résumé for shortlist, but AI online scoring receives only the configured blind evidence.
- AI rationale/confidence is preserved exactly, while HireScope alone computes the hiring result.
- A provider timeout, malformed response or model mismatch remains pending with retry history.
- Do not replace a score with zero, infer absent areas, or treat a missing callback as failure.
- Corrections append a new evaluation/result and supersede current marker without deleting old evidence.
- A late result for withdrawn, closed or superseded attempt cannot reopen or progress it.
- HR sends ordinary email; meeting date/time/link is supplied manually in Phase 12 when the next stage is live.

## Test matrix

| Case | Expected result |
| --- | --- |
| High total but required area equals threshold | Fail (`J-14`). |
| Stage score equals threshold | Fail; strict greater-than required. |
| All areas valid and above thresholds | Pass, next stage created once. |
| Missing or low-confidence area | Awaiting score, no fail or progression. |
| Wrong packet/package/tenant callback | Quarantined, no domain change. |
| Duplicate provider callback | Same result/idempotent receipt, no second progression. |
| Withdrawn or replaced attempt | No progression despite valid late score. |
| AI payload requests résumé/context-only fields | Blind projection omits them (`J-13`). |
| Email send failure | Stored score/result persists; delivery failure visible. |

## Mockup handoff for this phase

Use the [pinned mockup map](./Mockup_Implementation_Map.md) and [reference HTML](<../mockup update/hirescope-steward-mockup.html>) for screen hierarchy, content and responsive behavior. The Master Requirements, Detailed Feature Specifications and Architecture govern behavior and data. Do not edit the mockup.

Inspect `onlineEvidencePanel`, `saveAiAdvisory`, `saveHumanAreaReview` and `managerObservationPanel` (lines 1318–1338) for area-score presentation and separate Manager observation context. Replace the mockup's legacy Reviewer/Approver score confirmation with validated AI scores, automatic strict-above-threshold result and HR result email. Show awaiting/invalid scoring separately from fail.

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
- [ ] Record raw-to-parsed score lineage and exact unrounded threshold fixture.
- [ ] Prove blind packet excludes résumé/context and mail failure leaves result intact.
- [ ] Record changed paths, exact repository commit SHA if committed, otherwise the working-tree diff/snapshot.
- [ ] Update the [Implementation Log](./Implementation_Log.md) with status, evidence and next dependency.
- [ ] Return a handoff with remaining risks and checks for the next phase; do not self-mark a phase complete on UI appearance alone.

## Handoff packet

Return model/score contract version, sanitized raw/parsed fixtures, numeric threshold examples, blind projection test, stage-result and mail IDs, changed paths, commits and `J-13`/`J-14`/`J-22` evidence. Phase 12 must use only a valid passed stage and HR-entered meeting details.

