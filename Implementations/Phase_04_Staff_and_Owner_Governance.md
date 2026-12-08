# Phase 04 — Staff and Owner Governance

**Status:** Planned.  
**Depends on:** Phase 03.  
**Coverage:** `FS-02`–`FS-03`; `MR-002`–`MR-004`, `MR-007`–`MR-012`.

## Goal

Provide Steward-backed staff administration and published Owner policy before package authoring, intake, or candidate decisions.

## Work

1. Implement Admin member invitation, activation/deactivation/reinstatement, role grant/revoke requests and reconciliation through confirmed Steward APIs. Display pending, accepted, rejected, and failed outcomes; no local credential account. Revoke access and reassign open work when needed.
2. Read Steward directory people, units and reporting lines for authorised selection; cache only limited revocable `staff_projections`. Enforce distinct Reviewer/Approver actors, creator self-approval denial, and assignment-scoped Interviewer access.
3. Implement Owner-authored immutable, versioned workflow, delivery, retention/audit policies and approved privacy notice. Validate policy schema, weights/limits/readiness and effective version. Existing applicant evidence remains pinned to the version in force at submission.
4. Build Owner/Admin workspaces with precise authority: Admin manages members/holds/exports but cannot author Owner policy or decide candidate outcomes. Add audit for grant, policy, sensitive read, and denial.

## Data used

`tenants`, `staff_projections`, `member_requests`, `role_requests`, `policy_versions`, `privacy_notice_versions`, `workflow_tasks`, `integration_attempts`, `audit_events`.

## Verification and exit

- Connected Steward grant/revocation, directory, task and member tests prove that a local role label cannot authorise a command and stale assignments fail.
- Two distinct actors are required wherever Reviewer/Approver applies; Owner policy versions cannot be edited after publication. Record actor IDs, policy hashes, provider references, commits, and test evidence in the log.

## CLI assignment and ownership

- Recommended assignment: **Astra** for Steward write reconciliation and policy authority; bounded Owner/Admin screens can go to Sol medium after APIs stabilize.
- Own staff/governance Fastify commands and projections, Steward adapter and policy-version screens.
- Use Phase 03 request context and deny-by-default authorization; do not add a parallel local role source.
- Treat `staff_projections` as a cache/reference with freshness and revocation semantics, not an employee master.
- Before changing shared role types or task contracts, coordinate with package/listing/interview phase owners.
- Preserve the existing `recruiter` code as a migration input; map product roles from verified Steward grants.

## Service contract

| Command/query | Actor | Preconditions | Persisted/visible result |
| --- | --- | --- | --- |
| Search directory | Authorized staff | Current Steward grant | Limited current people/unit/reporting projection. |
| Invite member | Admin | Valid target and reason | Pending local request plus Steward attempt/reference. |
| Activate/deactivate/reinstate | Admin | Current target state and reason | Request/result; revocation triggers reassignment check. |
| Grant/revoke role | Admin | Allowed role, target, reason, no self-assignment violation | Steward-confirmed grant outcome; local request is not authority. |
| Draft policy | Owner | Valid policy type/schema | Versioned draft not yet effective. |
| Publish policy | Owner | All caps/rules validated | Immutable effective version, hash and audit event. |
| Publish privacy notice | Authorized governance path | Approved exact text and effective date | Immutable notice version used by later intake. |

## Policy model and edge rules

1. Separate workflow, delivery, and retention/audit policy types and their version numbers.
2. Store the source schema version and canonical content hash for each published policy.
3. Enforce one active version/type per tenant and immutable published rows.
4. Specify package safety caps, stage order, fair packs, scoring thresholds, panel limits and publication behavior.
5. Specify attempt/duration, readiness/consent, equivalent accommodation and fixed grievance handling.
6. Specify retention, legal hold and sensitive audit readers without changing old applications retroactively.
7. Pin effective policy versions into later package, listing, application and result records.
8. Reject policy publication that makes required values undefined, invalid or contradictory.
9. An Admin can administer member/role requests but cannot publish Owner policy or decide applicant outcome.
10. Reviewer and Approver grant availability does not waive distinct-actor rules in later transactions.

## UI and recovery states

- Admin sees current Steward-confirmed member state separately from local pending request state.
- A failed Steward write remains retryable without displaying a grant as active.
- A deactivated/revoked reviewer task is marked for reassignment; its old action link fails.
- Owner sees draft/effective/history policy versions and the difference before publication.
- Policy validation errors name the invalid field and preserve draft content.
- A publication race returns a stale-version response rather than silently replacing the active row.
- Sensitive privacy text and policy values appear only to roles authorised for their function.

## Test matrix

| Case | Expected result |
| --- | --- |
| Local role request exists but Steward has not confirmed | Target has no new authority. |
| Steward denies or times out | Request remains failed/pending, with retry and audit; no optimistic grant. |
| Grant revoked after page load | Direct command and task completion denied. |
| Admin tries Owner policy or candidate decision | Denied and audited. |
| Creator or same person as Reviewer/Approver | Invalid decision path later; no self-approval. |
| Two policy publish attempts for same active slot | One wins; version/current pointer consistent. |
| Published policy update | Database rejects in-place edit; new version required. |
| Existing application after new policy | Old pinned version and evidence remain unchanged. |

## Mockup handoff for this phase

Use the [pinned mockup map](./Mockup_Implementation_Map.md) and [reference HTML](<../mockup update/hirescope-steward-mockup.html>) for screen hierarchy, content and responsive behavior. The Master Requirements, Detailed Feature Specifications and Architecture govern behavior and data. Do not edit the mockup.

Inspect `ownerPage`, `stewardSettingsPage`, `organisationPage` and `adminRecordsPanel` (lines 442, 480, 622, 625). Carry forward policy history, member/role request and directory layouts with connected Steward operations and versioned policies. `employeeRecordsPage` is a deferred workflow, not a release navigation item.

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
- [ ] Verify Steward-confirmed grants separately from pending local requests.
- [ ] Record policy/notice version hashes and actor separation.
- [ ] Record changed paths, exact repository commit SHA if committed, otherwise the working-tree diff/snapshot.
- [ ] Update the [Implementation Log](./Implementation_Log.md) with status, evidence and next dependency.
- [ ] Return a handoff with remaining risks and checks for the next phase; do not self-mark a phase complete on UI appearance alone.

## Handoff packet

Provide Steward operation references, role mapping/version, policy JSON schema/version, exact command routes and response states, changed files, commit SHAs and connected test evidence. Phase 05 must use the published policy cap and exact actor-separation APIs, not duplicate those rules in the browser.

