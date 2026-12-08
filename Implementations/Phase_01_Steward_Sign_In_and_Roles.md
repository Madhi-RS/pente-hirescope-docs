# Phase 01 — Steward Sign-In and Role Foundation

**Status:** Partially complete (baseline only; sign-in/role acceptance is not evidenced); see [Implementation Log](./Implementation_Log.md).  
**Depends on:** None.  
**Sources:** [Architecture](../Architecture/Architecture.md) §§1–3, 6–8; [specification](./detailed_feature_specifications.md) FS-01 and §§9, 12; [8 December transcript](<../mockup update/0812demome.m4a.md>).

## Goal

**First deliverable: working Steward user sign-in and current role-based access.** Wire the existing Fastify receiver and the minimal Next.js/Steward entry surface so a verified Pente member reaches only their granted HireScope role workspace and every other protected request is denied. Preserve the current replay store until Phase 02 migrates it. Inventory the three repositories and confirm later Docket, AI, mail, privacy and data contracts as an accompanying handoff. Do not defer sign-in and roles to Phase 03 or claim a hiring workflow works from an entry screen alone.

## Work

1. Record current Git SHAs, dirty files, Prisma migrations/data, installed SDK version, backend routes/tests, Next.js role pages, environment/deployment configuration and baseline build/typecheck/test output. Preserve existing replay tables and linked-mode auth history for Phase 02 cutover planning.
2. Prove the installed Steward sign-in/PKCE or signed-fragment entry contract, exact signed page/form/event verification, nonce/replay, sign-out/expiry, Pente membership and current module-role grant lookup. Map Owner, Admin, Manager, Reviewer, Approver, HR and Interviewer explicitly; record how an applicant guest is scoped. Use sanitized real contract examples.
3. **Implement now:** shared Fastify verified-actor/request context and deny-by-default role guard for every protected route; a minimal Steward/Next.js role entry showing only granted workspace choices; server-checked role selection; no local password or client-supplied role/tenant authority. Keep the guard independent of the future 74-table schema by using the existing receiver/replay persistence and verified Steward identity; Phase 02 must preserve its behavior.
4. Test connected valid sign-in, single/multiple roles, missing grant, disabled membership/module, revoked role, expired/sign-out, tampered/replayed request, direct URL/API access and cross-Pente denial. Protected placeholders must deny when authority is missing. Public careers browsing remains the later anonymous read-only exception; protected applicant submission/actions await the confirmed scoped guest contract.
5. Confirm Docket direct API authentication through Steward, document/image upload/view/query/delete contract, Docket-owned extraction/embeddings and candidate-search workflow, application/document/criteria correlation and result provenance. HireScope saves application form data; Docket stores résumé and interview screenshots. Confirm AI score and ordinary mail/receipt contracts; HR arranges meetings manually.
6. Confirm privacy notice/legal basis, identity-image alternative, Docket and HireScope artifact access/retention, production weights/thresholds, and Steward lifecycle semantics before the later live gates. Publish a decision record with owner, date, version, sample payload/fixture, unresolved item and downstream phase; keep secrets and applicant data out of fixtures.

## Verification and exit

- **Working access gate:** a connected Steward sign-in opens a permitted role entry; multi-role selection never adds a grant; Fastify denies unauthenticated, revoked, disabled, expired, wrong-Pente, wrong-role and replayed requests before domain work. Record correlated denial/security-log evidence now; Phase 02 adds durable `audit_events` without weakening the guard. Show actual route/component, test commands, IDs and observed results. Mocked sign-in alone is not exit evidence.
- Existing backend/frontend checks are reproducible; the baseline log records command, SHA, date and output. The already observed six receiver tests are baseline evidence only.
- Contract decisions identify guest scope, Docket upload/view/workflow/result lineage, AI and mail correlation, with safe blocked states and affected later phase when a live contract is unavailable. **Unavailable Docket/AI/mail contracts do not block the Phase 01 access deliverable**; their dependent live-use phases remain gated. The provider integrations themselves remain in their numbered phases.
- Phase 02 can implement migrations without guessing identity and has explicit provisional/provider-key decisions where later contracts remain open; its cutover test preserves the Phase 01 sign-in/role result. Move Phase 01 to `complete` when the connected access gate, access contract decisions and tests are linked in the log; unresolved later provider contracts remain tracked against their own activation phases.

## CLI assignment and file ownership

- Recommended assignment: **Astra** for the cross-service contract and cutover decisions; use Sol medium for bounded inventory and fixture extraction after the contract questions are framed.
- Work in the three existing repositories; do not create a fourth application or commit generated secrets.
- Read `Master_Requirements.md`, `detailed_feature_specifications.md`, `Architecture.md`, and `Architecture-diagrams.md` before editing.
- Inspect each repository's `git status`, HEAD SHA, untracked files, and local instructions before touching a file.
- Preserve existing user edits in backend `src/modules/fragments/pages.ts`, tests, frontend pages, and documentation.
- Own the Fastify sign-in/request-context/role guard, minimal authorised role entry UI, contract notes, sanitized fixtures and baseline evidence. Coordinate before editing shared `package.json`, migration history or cross-phase API types.
- Put contract decisions in a versioned file under `Implementations` or backend `docs`, link it from the log, and keep secrets out.
- Return exact changed paths and commit SHAs; a working-tree diff is needed if work is not committed.

## Inventory to collect

| Item | Inspection target | Record |
| --- | --- | --- |
| Backend receiver | `pente_hirescope_be/src/app.ts`, `src/modules/fragments/*`, `test/fragments.test.ts` | Routes, SDK call sites, signature/replay behavior, test fixture assumptions. |
| Existing storage | `pente_hirescope_be/prisma/schema.prisma`, migrations, `FragmentStore` | Tables, live writers, row counts where access permits, backup/rollback path. |
| Frontend | `pente_hirescope_fe/app`, `components`, `lib` | Placeholder screens, linked-mode remnants, rendering entry points. |
| SDK | Vendored SDK package/version and relevant types | Signed page/form/event shape, guest claim, task/mail grant APIs. |
| Git | Each repository's HEAD and dirty/untracked state | Snapshot to which the baseline tests actually apply. |
| Runtime | Node, PostgreSQL, object store, worker and deployment configuration | Available connected services versus missing services. |

## Contract decision matrix

| Contract | Minimum evidence | Dependent phase |
| --- | --- | --- |
| Steward sign-in, page/form/event | Working verified staff entry, exact bytes/signature, replay key, timestamp skew, sign-out/expiry and role-safe body/asset response | **01**, then reused/extended in 03 |
| Steward person/grants | Pente business ID, all staff-role mappings, current grant lookup/revocation, deny-by-default route guard and task assignment | **01**, then reused in 03–06 |
| Steward guest | Issuance, application scope, expiry/revoke, guest claim validation | 07–09 |
| Steward member/directory | Member/role write semantics, staff ID and directory lookup, failure reconciliation | 04, 12 |
| Docket storage/search | Direct Steward-backed API authentication; document/image upload/view/query/delete; extraction/embeddings; candidate-search workflow trigger/result; source lineage, confidence and callback authentication | 07, 08, 12, 14 |
| AI scoring | Scale, required areas, model/version, evidence, partial/low-confidence behavior | 11 |
| Email | HR sender and send approval, intent/attempt/receipt, manual meeting evidence | 08, 11–13 |
| Privacy/evidence | Exact notice/legal basis; Docket document/screenshot and HireScope offer-artifact access, alternative and deletion proof | 07, 12–14 |
| Lifecycle | Disable/purge effects on permanent history, held data and blobs | 14 |

## Build sequence for this phase

1. Freeze a read-only repository snapshot and record all three HEAD SHAs plus dirty/untracked summary.
2. Reproduce backend fragment tests, backend/frontend typecheck, build and lint where the local toolchain permits.
3. Trace the actual Steward sign-in/fragment entry and one signed staff page request through the installed SDK and Fastify. Implement a verified actor context and current-grant/role guard at the receiver before rendering a protected role entry.
4. Wire minimal Next.js/Steward role entry and permitted multi-role navigation from the server projection; deny unauthenticated, missing/revoked grant, disabled, wrong-Pente and direct-URL/API requests. Verify sign-out/expiry and replay with connected checks. Keep the existing Prisma replay writer until Phase 02.
5. Trace guest scope and a form submission if supported; record what later Phase 03/07 must add. Do not treat a public vacancy read as authority to submit an application.
6. Trace Docket direct authenticated document/screenshot APIs, extraction/embedding and candidate-search workflow plus AI/mail examples from connected contracts or SDK/types; do not invent fields from mockups.
7. Identify exact policy/legal decisions for applicant and identity-image collection, Docket retention, and non-Docket offer artifacts.
8. Record decision owner, status, version, sample and safe blocked behavior for every unresolved later contract; compare against `MR`/`FS` and Architecture A-01–A-07.
9. Run targeted role matrix, signature/replay, grant-revocation and frontend entry checks. Record actual connected evidence and baseline output separately in the implementation log.

## Negative and boundary checks

- A modified signed body must fail verification even if parsed JSON still looks valid.
- A reused nonce or SDK event ID must not execute the same transition twice.
- A Pente member without a current HireScope grant must be denied despite an existing page.
- An unauthenticated direct API request or demo-selected role must never reach a protected role page; a multi-role member cannot choose an ungranted workspace.
- Sign-out, expiry, module disablement and a role revoke after page render must deny the next protected request.
- A revoked staff assignment must stop task completion after revocation.
- A guest link for application A must not expose application B.
- A wrong-tenant Docket or AI callback must be rejected or quarantined.
- A queued message must not be represented as delivered without supported receipt.
- `business.purged` must not be called successfully deleted if protected held records or blobs remain.
- A test fixture must contain synthetic names, addresses, and IDs only.

## Mockup handoff for this phase

Use the [pinned mockup map](./Mockup_Implementation_Map.md) and [reference HTML](<../mockup update/hirescope-steward-mockup.html>) for screen hierarchy, content and responsive behavior. The Master Requirements, Detailed Feature Specifications and Architecture govern behavior and data. Do not edit the mockup.

Inspect `loginShell`, `profileRoleControl`, `shell`, `pages`, `phoneNav`, `flowSteps` and `switchboardMail` (HTML lines 385, 400–421, 502–509). Deliver the real Steward sign-in and permitted-role entry now; keep the mockup's role-specific navigation intent but never copy its local role switch as authentication. Inventory visible Docket, AI and mail dependencies for later phases.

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
- [ ] Verify connected Steward sign-in, current roles and denied direct access on the running receiver and minimal UI; preserve replay protection.
- [ ] Verify signed SDK envelopes and callback examples against installed SDK/types.
- [ ] Record missing decisions with owner and exact downstream phase, without inventing a live contract.
- [ ] Record changed paths, exact repository commit SHA if committed, otherwise the working-tree diff/snapshot.
- [ ] Update the [Implementation Log](./Implementation_Log.md) with status, evidence and next dependency.
- [ ] Return a handoff with remaining risks and checks for the next phase; do not self-mark a phase complete on UI appearance alone.

## Handoff packet

Provide: input HEADs and dirty-state snapshot; working sign-in/role route and guard paths; connected allowed/denied test IDs and redacted results; contract decision record/version; Docket direct API and later provider payload/type references; exact checks run with pass/fail/unrun; remaining decisions with affected phase IDs; changed files and SHAs. Phase 02 must prove replay cutover preserves the working access gate, and Phase 03 must reuse it rather than build another identity source.

