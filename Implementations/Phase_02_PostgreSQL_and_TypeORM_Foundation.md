# Phase 02 — PostgreSQL and TypeORM Foundation

**Status:** Planned.  
**Depends on:** Phase 01 working Steward sign-in/role guard and contract decisions needed for live schema and cutover.  
**Sources:** [Architecture](../Architecture/Architecture.md) §§4–6; [diagrams](../Architecture/Architecture-diagrams.md) §§6–10.

## Goal

Create the **complete 74-table first-release relational model together**, with a reviewed migration chain and shared transactional primitives. Do not create the ten deferred post-offer tables or use TypeORM schema synchronization.

## Work

1. Inventory current Prisma `organizations`, `identities`, `memberships`, `membership_roles`, `auth_sessions`, `auth_signin_attempts`, `steward_nonces`, and `steward_event_deliveries`. Back up and test replay continuity; map the single Pente tenant only from a verified Steward business ID.
2. Add TypeORM and PostgreSQL driver to the **existing Fastify service**, a single `app` schema `DataSource`, typed repositories, migration runner, and transaction service using one `QueryRunner`/manager per command. Keep provider DTOs separate from entities and object bytes out of SQL rows.
3. Review every Architecture §4.1–§4.6 table as one model; migrate in foundation/governance/operations, package/listing, intake/Docket, assessment/exceptions, interview/ranking, and offer/capacity/retention batches. Use tenant-scoped composite FKs with `ON DELETE RESTRICT`, explicit state `CHECK`s, immutability triggers, partial unique indexes, deferred current pointers, and typed-target checks.
4. Add audit-event/outbound-intent atomic commit helper, replay/idempotency keys, provider-attempt and message-attempt history, timer lease/generation primitives, provider-neutral restricted evidence metadata, and capacity-safe row-lock helper. Docket owns résumé/document and interview-screenshot bytes; HireScope SQL stores provider IDs/versions and access/retention state. HireScope restricted storage holds only approved non-Docket artifacts such as offer bodies.
5. Cut `FragmentStore` replay writes from Prisma to TypeORM after migration and replay verification. Rerun the **Phase 01 connected sign-in and role matrix** before and after cutover. Do not run dual writers on the same table; keep linked-mode auth tables read-only until explicit retirement.

## Verification and exit

- Real PostgreSQL migration up/down/reapply and legacy replay data tests pass; the working Phase 01 sign-in/role guard still denies unauthorized access after cutover. TypeORM `synchronize: false` is checked in all environments.
- Database tests reject cross-tenant FKs, duplicate current/active rows, illegal state/weights, mutable approved evidence, missing typed target, and `reserved + filled > target` independently of API validation.
- One transition test proves domain row + audit + outbound intent commit or roll back together; stale replay and late callback tests cannot duplicate effects. Record migration IDs, schema diff, commit SHA, test output, and replay cutover evidence in the log.

## CLI assignment and ownership

- Recommended assignment: **Astra**; this phase owns cross-domain schema, migration order and replay cutover.
- The implementer owns `pente_hirescope_be` persistence code, migration files, and the dependency manifest during this phase.
- Do not let another phase write migrations, TypeORM entity definitions, or `FragmentStore` concurrently.
- Read Phase 01 contract record and all Architecture §4 tables before writing the first migration.
- Capture the existing Prisma migration history and actual schema; do not infer it only from entity names.
- Never run a destructive migration against a shared or production database as part of the CLI handoff.
- Stop on an unresolvable data/backfill ambiguity; record the smallest decision that unblocks it.

## Migration batches and entity ownership

| Batch | Tables and purpose | Database proof |
| --- | --- | --- |
| Replay | Existing `steward_nonces`, `steward_event_deliveries` | Old nonce/event records still prevent replay after cutover. |
| Foundation | `tenants`, `staff_projections`, `member_requests`, `role_requests`, `guest_grants`, `policy_versions`, `privacy_notice_versions` | Tenant root, current version, unique external reference. |
| Package/opening | `package_families`, `package_versions`, `package_stages`, `package_sections`, `package_questions`, `package_options`, `package_areas`, `package_reviews`, `listings`, `listing_versions`, `listing_reviews`, `openings`, `posting_versions`, `lifecycle_requests` | Exact version pinning, approval separation, counts and weights. |
| Intake/Docket | `applicant_profiles`, `applications`, `eligibility_answers`, `privacy_acknowledgements`, `evidence_objects`, `application_documents`, `duplicate_reviews`, `docket_requests`, `docket_criteria_handoffs`, `docket_facts`, `docket_corrections`, `shortlist_results` | Same-opening identity, provider-specific object locator, Docket workflow/source lineage, current shortlist. |
| Assessment | `application_stages`, `invitations`, `readiness_events`, `accommodation_cases`, `deadline_clocks`, `assessment_attempts`, `section_packets`, `answers`, `final_packets`, `ai_evaluations`, `ai_area_scores`, `stage_results`, `interruption_cases`, `grievances`, `non_proceed_cases`, `non_proceed_targets`, `manager_observations` | One current invitation/attempt/result; immutable packets; clock generation. |
| Interview/rank | `interview_plans`, `interviewer_assignments`, `interview_schedules`, `interview_scorecards`, `interview_area_scores`, `interview_evidence`, `interview_results`, `ranking_runs`, `ranking_entries` | Complete scorecards, one current run, tie hold. |
| Offer/operations | `offer_template_versions`, `offers`, `reservations`, `workflow_tasks`, `outbound_messages`, `message_attempts`, `integration_attempts`, `timers`, `legal_holds`, `export_requests`, `deletion_jobs`, `recovery_actions`, `audit_events` | Capacity, typed targets, audit/outbox, holds and receipts. |

## Database invariants to implement explicitly

1. Every tenant-owned child FK includes `tenant_id`; cross-Pente linkage is impossible at SQL level.
2. Approved package/listing and locked evidence are immutable; corrections append a new version or row.
3. Current/active policy, shortlist, result, rank, invitation, valid attempt, pending offer and timer generation have partial unique indexes.
4. Stage weights and live-area weights each total 100 at approval; a child section belongs to its stated stage.
5. Exactly two eligibility answers and one exact approved privacy acknowledgement are required for final intake.
6. A final packet requires the configured locked sections; a score result references the same valid attempt and package version.
7. A valid scorecard has every configured area and an active assignment for that plan.
8. A final ranking run has at most one offer-ready top entry; a held tie cannot produce one.
9. `target_count > 0`, `reserved_count >= 0`, `filled_count >= 0`, and `reserved_count + filled_count <= target_count` are checked by SQL.
10. Typed-target operational rows satisfy `num_nonnulls(...) = 1` and cannot point across tenants.
11. Audit rows are append-only; an outbound intent has a foreign key to the transition audit event.
12. Blob deletion is explicit and auditable, never a cascaded consequence of deleting a parent.

## Transaction and cutover steps

1. Add `DataSource` configuration and migration command without enabling automatic synchronization.
2. Apply each migration batch to a clean test PostgreSQL instance and to a copy of legacy schema/data.
3. Add reviewed SQL constraints/triggers that TypeORM decorators cannot express.
4. Implement a transaction helper that carries actor, tenant, correlation, expected version and audit context.
5. Move replay reads first, then writes, comparing nonce/event behavior and row counts.
6. Remove Prisma as the live replay writer only after duplicate/replay tests pass; retain legacy tables for deliberate archival.
7. Run migration rollback/reapply on synthetic fixtures; verify no data loss or weakened constraint.
8. Document deployment ordering and a rollback that does not resurrect replay acceptance.

## Test matrix

| Case | Expected result |
| --- | --- |
| Cross-tenant parent ID | FK rejects insert even when the UUID exists in another tenant. |
| Duplicate active invitation/attempt/result | Second active row is rejected; historical superseded row remains. |
| Approved package/question update | SQL trigger rejects in-place change. |
| Weight sum 99 or 101 | Approval transaction rejects. |
| Two simultaneous last-position reservations | One succeeds, one fails/replays without over-capacity. |
| Missing typed task/hold/recovery target | SQL check rejects row. |
| Domain transition rolls back | Audit and outbox rows roll back with the domain row. |
| Existing used nonce after cutover | Remains used; signed request is denied. |
| Stale worker generation | No domain transition; attempt is recorded. |
| Held evidence at due deletion | Deletion remains blocked; blob stays available only by authorised read. |

## Mockup handoff for this phase

Use the [pinned mockup map](./Mockup_Implementation_Map.md) and [reference HTML](<../mockup update/hirescope-steward-mockup.html>) for screen hierarchy, content and responsive behavior. The Master Requirements, Detailed Feature Specifications and Architecture govern behavior and data. Do not edit the mockup.

Inspect `migrate`, `capacity`, `audit` and localStorage setup (lines 236–245, 281, 380, 383) to identify status/count projections required by later screens. Model these through the 74 release tables in Architecture §4 and typed Fastify queries. The HTML's localStorage arrays are neither a schema nor a persistence layer.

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
- [ ] Exercise constraints on real PostgreSQL, not only TypeORM decorators or mocks.
- [ ] Record replay cutover row counts and rollback proof before any live writer switch.
- [ ] Record changed paths, exact repository commit SHA if committed, otherwise the working-tree diff/snapshot.
- [ ] Update the [Implementation Log](./Implementation_Log.md) with status, evidence and next dependency.
- [ ] Return a handoff with remaining risks and checks for the next phase; do not self-mark a phase complete on UI appearance alone.

## Handoff packet

Return migration order and IDs, ER/entity map, constraints/triggers, legacy row reconciliation, rollback procedure, changed paths, commit SHAs, exact PostgreSQL version and test output. Phase 03 starts only after the verifier checks the Phase 01 sign-in/role/denial matrix and replay behavior still pass and the new transaction/audit helper is usable.

