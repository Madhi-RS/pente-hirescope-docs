# Phase 05 — Assessment Package Approval

**Status:** Planned.  
**Depends on:** Phase 04.  
**Coverage:** `FS-04`; `MR-014`, `MR-020`; `J-02`.

## Goal

Let a Hiring Manager author an assessment package with pinned stages, sections, questions, rubrics, weights, thresholds and an exact approval trail.

## Work

1. Build Manager package draft/version screens and Fastify commands for online MCQ/text/reading/work-sample stages and live interview areas. Capture candidate instructions, attempts, duration, readiness, accommodations, mark/rubric/competency and stage/area thresholds.
2. Validate Owner caps and policy at submission; require stage weights and live-area weights to total 100 and all required questions/areas to be complete. Reject release-ineligible media response types and unsafe thresholds.
3. Lock the submitted snapshot/hash. Create a named Reviewer task, record recommendation, then a different Approver's decision. Return/reject reasons create a new editable version; approved versions and children stay immutable.
4. Expose only approved package versions to listing selection. Keep protected answer keys out of guest and unrelated staff projections.

## Data used

`package_families`, `package_versions`, `package_stages`, `package_sections`, `package_questions`, `package_options`, `package_areas`, `package_reviews`, `policy_versions`, `workflow_tasks`, `audit_events`.

## Verification and exit

- `J-02`: a returned version is corrected and resubmitted; an old task cannot approve the new version. Creator/self-approval and same Reviewer/Approver are denied.
- Database and API tests enforce weight totals, stage/section/question order, pinned rubric/answer-key access, approved immutability, and audit. Link commit, package/version IDs, and test output in the log.

## CLI assignment and ownership

- Recommended assignment: **Sol medium** for a bounded, versioned authoring workflow after the policy/DB contracts are verified; use Astra for approval-transaction review if a shared rule changes.
- Own package domain service, package API DTOs, Manager authoring and Reviewer/Approver task screens.
- Use Phase 02 tables and Phase 04 policy/task authority; do not create another package schema or policy store.
- Reserve migration edits to the Phase 02 owner or a coordinated follow-up migration review.
- Preserve submitted and approved snapshots while iterating UI validation.

## Content contract

| Object | Required fields and rule |
| --- | --- |
| Family/version | Stable family ID, increasing version, creator, pinned Owner policy, status, snapshot/hash. |
| Stage | Ordered online or live mode, approved weight, time/attempt limits, stage threshold. |
| Online section | Ordered title, duration, marks, instructions, mandatory completion rule. |
| Question | Ordered prompt, MCQ/text/reading/work-sample kind, marks, competency, rubric, required flag. |
| Option | MCQ-only ordered option text and restricted answer-key metadata. |
| Area | Stage-scoped name, weight, strict threshold, rubric; optional same-stage section link. |
| Review | Exact submitted version, named Reviewer recommendation, different Approver decision/reason/time. |

## API and transaction sequence

1. Manager creates family and versioned draft; API returns IDs and row version.
2. Manager edits stages, sections, questions, options and areas with ordered IDs, not array position as authority.
3. Server validates response kinds, marks, required questions, time and attempt limits against effective policy.
4. Server checks stage weights and live-area weights each total 100 using exact stored values.
5. Submission hashes/locks the exact version and child content and creates a Reviewer task atomically.
6. Reviewer may recommend, return or reject only the assigned exact version; reason is required where specified.
7. Approver must be distinct from Reviewer and creator and act on the exact recommended version.
8. Approval marks the version immutable and eligible for listing selection; task history remains visible.
9. A return creates a new draft version linked to prior content; it cannot mutate the old hash.
10. Candidate projections omit protected answer keys, hidden rubrics or unpublished versions.

## UI states and acceptance details

- Authoring shows stage and section order, total weights, missing required content and policy caps.
- A version comparison makes returned changes visible to Reviewer and Approver.
- A stale task shows that the package changed and cannot be approved.
- A rejected draft remains historically readable to permitted actors but is not selectable.
- An approved package is read-only; a revision begins a new version.
- Empty or invalid question/area input is shown at the field and rejected by Fastify.
- MCQ answer keys are never sent in applicant/guest payloads.

## Test matrix

| Case | Expected result |
| --- | --- |
| Stage weights total 99/101 | Submission rejected with exact validation error. |
| Live areas total 99/101 | Submission rejected. |
| Required question has no valid response kind/rubric | Submission rejected. |
| Live area links to another stage's section | Composite FK or command rejects. |
| Creator approves own package | Denied and audited. |
| Reviewer equals Approver | Denied even with both grants. |
| Old task acts after return/resubmit | Stale version denied; new task needed. |
| Approved question edited | SQL immutability guard rejects. |
| Guest requests answer key | Safe projection omits it. |

## Mockup handoff for this phase

Use the [pinned mockup map](./Mockup_Implementation_Map.md) and [reference HTML](<../mockup update/hirescope-steward-mockup.html>) for screen hierarchy, content and responsive behavior. The Master Requirements, Detailed Feature Specifications and Architecture govern behavior and data. Do not edit the mockup.

Inspect `libraryPage`, `packageForm`, `stageEditor`, `sectionEditor`, `questionEditor`, `evaluationAreasEditor` and `queuePage` (lines 628, 649, 664–667, 1306). Preserve the nested authoring flow, rubric/weight visibility and review task context. Validate and version on the server; do not expose answer keys to applicants or let one actor approve their own package.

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
- [ ] Use a complete approved package fixture with stages, sections, questions and live areas.
- [ ] Prove returned-version task staleness and protected answer-key projection.
- [ ] Record changed paths, exact repository commit SHA if committed, otherwise the working-tree diff/snapshot.
- [ ] Update the [Implementation Log](./Implementation_Log.md) with status, evidence and next dependency.
- [ ] Return a handoff with remaining risks and checks for the next phase; do not self-mark a phase complete on UI appearance alone.

## Handoff packet

Return approved package fixture with version/content hash, actor/task IDs, APIs, UI routes, validation rules, changed paths, commits, and `J-02` test evidence. Phase 06 must select the approved exact package version and reject drafts or stale versions.

