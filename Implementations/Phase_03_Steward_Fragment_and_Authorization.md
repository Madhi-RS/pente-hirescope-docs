# Phase 03 — Fragment Renderer and Scoped Domain Access

**Status:** Planned.  
**Depends on:** Phases 01–02.  
**Coverage:** `FS-01`; `MR-001`, `MR-005`–`MR-006`; Architecture §§2–3.

## Goal

Extend the **working Phase 01 Steward sign-in and role guard** with private Next.js fragment rendering, assignment-scoped projections, signed actions and applicant guest boundaries. This phase must reuse the established identity/role context and prove it survives the Phase 02 replay-store cutover; it does not defer first sign-in or first role enforcement until now.

## Work

1. Reuse and regression-test Phase 01's verified sign-in, signed page/event bytes, nonce/replay, Pente business, viewer identity and current module-role grants against Phase 02 persistence. Add per-record assignment, state and expected row version to protected reads/commands. Denials and sensitive reads append audit evidence.
2. Replace placeholder Fastify page responses with role-filtered projections and a short-lived private render call to Next.js. Return only body HTML and approved assets to Steward. The renderer receives no database credentials, Steward signing secret, or mutation authority.
3. Add typed Fastify command/query routing and field projections for Owner, Admin, HR, Manager, Reviewer, Approver, assigned Interviewer, and scoped Applicant. A UI role switch or direct URL never confers authority.
4. Scope guest grants to one application, implement expiry/revocation, and separate guest intake from staff membership. Keep legacy linked-mode cookie routes from becoming fragment authority.
5. Provide accessible loading, expiry, forbidden, stale-version, and retry screens; show only server-supplied deadlines and permitted fields.

## Verification and exit

- Connected signed page/form/event tests **rerun the Phase 01 sign-in/role matrix after the Phase 02 cutover** and cover valid staff/guest access, tampering, nonce replay, expired/revoked grants, cross-Pente and cross-application IDs, stale versions, denied direct commands and field redaction (`J-20`).
- Fastify alone performs domain writes and DB reads; Next.js renderer returns safe fragment markup. The test records real grant and event references with secrets removed, commit SHAs, and observed outcomes.

## CLI assignment and ownership

- Recommended assignment: **Astra** for the signed trust boundary and authorization design.
- Primary ownership: backend fragment gateway, auth/policy middleware, typed route contracts, private render adapter; coordinate with the frontend owner for the renderer entry point.
- Do not implement candidate decisions or add a local login to make a page work.
- Read Phase 01 working sign-in/role guard paths and connected evidence plus Phase 02 replay migration evidence before altering receiver routes. Do not replace the guard with a local identity source.
- Inspect existing `src/app.ts`, `src/modules/fragments/pages.ts`, `src/modules/fragments/store.ts`, frontend `app` and `lib` before editing.
- Keep current user changes and the already-passing receiver tests intact unless a documented contract requires replacement.

## Request path contract

| Boundary | Input | Required validation and output |
| --- | --- | --- |
| Steward → Fastify page | Exact signed envelope | Signature, timestamp/nonce, business, viewer/guest claim, grant and record scope; return fragment or safe error. |
| Steward → Fastify form | Signed action, target, expected version | Verify same authority again within transaction; reject stale/forged/expired action. |
| Fastify → Next.js renderer | Short-lived internal token + safe projection | Body-only HTML and approved asset manifest; no raw evidence or signing key. |
| Fastify → PostgreSQL | Tenant-scoped query/command | Composite tenant IDs, current assignment, state/version and field projection. |
| Fastify → audit | Read/denial/transition context | Actor, tenant, target/version, current authority, correlation, outcome. |

## Authorization matrix to implement

| Role | Initial projection | Mutation scope |
| --- | --- | --- |
| Owner | Aggregate governance and policy | Owner policy and privacy version publication only. |
| Organisation Admin | Member/role status and limited operational monitoring | Steward-backed member/role requests, holds/exports under later gates. |
| HR | Assigned recruiting operations and applicant communication | Workflow commands defined by current stage, not generic status edits. |
| Hiring Manager | Own listings/packages and permitted released applicant facts | Draft/submit and observation within assignment. |
| Hiring Reviewer | Exact assigned review task | Recommendation on exact version/exception. |
| Hiring Approver | Exact assigned approval task | Final decision by a different actor on exact version. |
| Interviewer | Assigned candidate brief and own scorecard | Own scorecard within plan/attempt/expiry only. |
| Applicant guest | Own application/invitation/status | Scoped intake/readiness/assessment/grievance/withdrawal actions only. |

## Implementation sequence

1. Reuse the Phase 01 request-context parser/role guard for verified Steward claims and correlation ID; extend its policy inputs for record assignment and guest scope.
2. Preserve raw signed bytes until SDK verification finishes; never parse then reserialize before signature check.
3. Implement nonce and event deduplication through the Phase 02 repository.
4. Resolve tenant from verified Steward business ID; reject an unknown business rather than creating a tenant implicitly.
5. Preserve Phase 01 current-grant and role mapping checks; restrict further by record assignment and field projection.
6. Define typed query/command route results, expected row version, and consistent forbidden/stale response shape.
7. Add private renderer token audience, expiry and one-purpose payload; ensure renderer cannot call domain command APIs.
8. Build fragment templates and form actions for one representative role and guest route, then expand roles.
9. Add request/response and audit correlation to make denial and transition evidence inspectable.
10. Keep protected file reads behind a Fastify checked short-lived URL, not the renderer or public object path.

## Failure and security cases

- Signature mismatch, expired envelope, replayed nonce and duplicate event are denied before domain work.
- Role revocation between page render and form submit is denied at submit and at commit.
- Assignment revocation or version change between query and commit is denied as stale/forbidden.
- A Manager URL cannot read an unrelated listing or an applicant's hidden score evidence.
- An Interviewer cannot read peer scorecards, budget, or confidential accommodation rationale.
- An applicant cannot change another application ID in a submitted URL or form body.
- Errors and logs must not return signed envelope bytes, token contents, résumé URLs or sensitive fields.
- A legacy linked-mode cookie cannot substitute for a Steward fragment grant.

## Test matrix and acceptance

| Test layer | Required scenarios |
| --- | --- |
| Unit/policy | Role × record ownership × state × field projection; explicit deny default. |
| SDK contract | Valid, tampered, expired, nonce replay and duplicate event envelopes. |
| Transaction | Revoked grant/assignment and stale row version at commit. |
| Renderer | No secret/raw evidence/command authority in payload; body-only response and asset policy. |
| Browser | Accessible loading, forbidden, expired, stale and retry states in Steward mount. |
| Integration | `J-20` cross-role/direct-URL denial with audit and no data mutation. |

## Mockup handoff for this phase

Use the [pinned mockup map](./Mockup_Implementation_Map.md) and [reference HTML](<../mockup update/hirescope-steward-mockup.html>) for screen hierarchy, content and responsive behavior. The Master Requirements, Detailed Feature Specifications and Architecture govern behavior and data. Do not edit the mockup.

Inspect `shell`, `pages`, `moduleNav`, `phoneNav` and `applicantShell` (lines 400–421, 905). Extend the Phase 01 real sign-in/role entry with role-specific fragment navigation, per-record projections and guest layout. Test desktop, about 820px and about 400px plus denied navigation; the demo role switch cannot grant access.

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
- [ ] Test direct API, stale grant, guest-scope and field-projection denial.
- [ ] Compare rendered fragment payload against the no-secret/no-raw-evidence rule.
- [ ] Record changed paths, exact repository commit SHA if committed, otherwise the working-tree diff/snapshot.
- [ ] Update the [Implementation Log](./Implementation_Log.md) with status, evidence and next dependency.
- [ ] Return a handoff with remaining risks and checks for the next phase; do not self-mark a phase complete on UI appearance alone.

## Handoff packet

Return signed contract version, route/type map, role projection matrix, renderer interface, changed backend/frontend paths, commit SHAs and exact tests. The Phase 04 implementer must inspect these actual routes and verify that the recorded grant/denial evidence applies to the current integrated tree.

