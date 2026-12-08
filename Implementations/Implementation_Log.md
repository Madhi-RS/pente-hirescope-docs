# HireScope — Implementation Log

**Plan:** [Master_Implementation_Plan.md](./Master_Implementation_Plan.md)  
**Started:** 8 December 2026  
**Plan revision:** 1.3 makes connected Steward sign-in/current roles the Phase 01 exit gate and aligns Docket-owned documents/screenshots/search with the 8 December transcript; no implementation status changed from this documentation revision.  
**Status vocabulary:** `planned` = queued; `started` = implementation begun without a demonstrated slice; `partially complete` = a demonstrated slice exists but exit criteria remain; `complete` = all phase exit criteria and evidence recorded; `blocked` = named external dependency prevents an exit criterion.

This log tracks implementation, not the act of writing the plan. Each phase needs a dated entry with repository, exact commit SHA, test command, result, and artifact or connected event reference before its status advances. `—` means no phase implementation commit or passing phase acceptance evidence has been recorded. Do not use a documentation commit, UI preview, or pre-existing baseline test as proof of a completed recruitment workflow. The workspace has separate docs, backend, and frontend Git histories.

**UI reference at plan revision 1.3:** [pinned mockup map](./Mockup_Implementation_Map.md) and [reference HTML](<../mockup update/hirescope-steward-mockup.html>), current SHA-256 `D5DF2B0D32D33E35D1ACB15BBAFB590D9C15B85B1CF28959459E4F0257D295A9`. A phase handoff should identify the mockup screen, implemented route/component, responsive and keyboard checks, and any approved-workflow correction. Visual evidence is separate from connected API, database and provider evidence.

## Current phase register

| Phase | Status | Implementation commits | Phase acceptance/test evidence | Next exit criterion or blocker |
| --- | --- | --- | --- | --- |
| [01 Steward sign-in and roles](./Phase_01_Steward_Sign_In_and_Roles.md) | partially complete | —; baseline backend `53d5fe761ff692697f13bcd499f918a5445d9eef`, frontend `d633632e70fb6ff3df0230012b9de8f178fcbab5` are prior work | Baseline observations below; **connected sign-in/role allowed-and-denied tests not recorded** | Deliver working Steward sign-in, current role grants, role-safe entry and deny-by-default Fastify guard; confirm later Docket/AI/mail contracts. |
| [02 PostgreSQL and TypeORM foundation](./Phase_02_PostgreSQL_and_TypeORM_Foundation.md) | planned | — | — | Migrate all 74 release tables and prove database constraints/replay continuity **and Phase 01 access regression**. |
| [03 Fragment renderer and scoped domain access](./Phase_03_Steward_Fragment_and_Authorization.md) | planned | —; existing receiver is baseline only | —; six receiver tests are baseline only | Extend Phase 01 guard with private rendering, signed actions, assignment/guest scopes; do not create a second sign-in path. |
| [04 Staff and Owner governance](./Phase_04_Staff_and_Owner_Governance.md) | planned | — | — | Connected member/role/directory requests and versioned policies. |
| [05 Assessment package approval](./Phase_05_Assessment_Package_Approval.md) | planned | — | — | Versioned package authoring and distinct Reviewer/Approver approval. |
| [06 Listing, publication, lifecycle](./Phase_06_Listing_Publication_and_Lifecycle.md) | planned | — | — | Approved listing publishes once; lifecycle gates and clock effects. |
| [07 Careers and application intake](./Phase_07_Careers_and_Application_Intake.md) | planned | — | — | Approved-notice HireScope form save, Docket document upload/reference, duplicates, candidate-safe views. |
| [08 Docket shortlist and invitations](./Phase_08_Docket_Shortlist_and_Invitations.md) | planned | — | — | Docket workflow source-validated eligible roster; HR invite-all with delivery history. |
| [09 Readiness and online assessment](./Phase_09_Readiness_and_Online_Assessment.md) | planned | — | — | Readiness/consent before Start and immutable version-pinned packets. |
| [10 Deadlines and exceptions](./Phase_10_Deadlines_and_Exceptions.md) | planned | — | — | Fixed grievance window, holds, retest, withdrawal and timer race proof. |
| [11 AI scoring and stage results](./Phase_11_AI_Scoring_and_Stage_Results.md) | planned | — | — | Complete validated scores, strict threshold result, HR email. |
| [12 Live interview](./Phase_12_Live_Interview.md) | planned | — | — | Scoped independent scorecards, HR manual meeting and validated Docket screenshot references. |
| [13 Ranking, capacity, offers](./Phase_13_Ranking_Capacity_and_Offers.md) | planned | — | — | Mean/tie result, HR review/release, concurrent reservation and delivery proof. |
| [14 Retention, operations, release](./Phase_14_Retention_Operations_and_Release.md) | planned | — | — | Holds, deletion/export, reporting/recovery, `J-01`–`J-22` acceptance. |

## Baseline evidence — 8 December 2026

| Repository/area | Commit at inspection | Observation or test | Result and limit |
| --- | --- | --- | --- |
| `pente_hirescope_be` | `53d5fe761ff692697f13bcd499f918a5445d9eef` (7 Dec 2026) plus uncommitted edits | `node node_modules/vitest/vitest.mjs run` | **Pass:** 1 file, 6 fragment receiver tests on the inspected working tree. This does not test recruitment workflows or TypeORM. |
| `pente_hirescope_be` | `53d5fe761ff692697f13bcd499f918a5445d9eef` plus uncommitted edits | `node node_modules/typescript/bin/tsc --noEmit` | **Pass:** baseline typecheck. Current code still imports Prisma in `src/app.ts` and `src/modules/fragments/store.ts`; `typeorm` is absent from `package.json`. |
| `pente_hirescope_fe` | `d633632e70fb6ff3df0230012b9de8f178fcbab5` (7 Dec 2026) plus uncommitted edits | `node node_modules/typescript/bin/tsc --noEmit` | **Pass:** baseline typecheck. HR, applicant, interviewer, and organisation-admin pages still use `PlaceholderPanel`. |
| `pente-hirescope-docs` | `43d431656d41eeda351a33cbb094400099ea3138` (8 Dec 2026) plus uncommitted documentation changes | Requirements/architecture inspection | Current `Implementations` and `Architecture` documents are uncommitted at inspection; no implementation commit is attributed to this plan. |

`pnpm` was not on `PATH`, so the local `node_modules` executables were used. The first sandboxed Vitest attempt failed with `spawn EPERM`; the permitted rerun outside the sandbox passed. These are environment/test observations, not product blockers. The three repositories had pre-existing uncommitted changes at inspection; this planning work does not alter or attribute them.

## Evidence entry template

Copy one row per meaningful slice; keep earlier rows when a phase advances. Use `blocked` only with the concrete dependency and safe remaining work.

| Date (UTC) | Phase/status | Repository and commit SHA | Change and trace IDs | Test command, result, artifact or connected IDs | Mockup/UI check | Blocker / next action |
| --- | --- | --- | --- | --- | --- | --- |
| YYYY-MM-DD | 00 planned/started/partially complete/complete/blocked | repo `full-sha` | `FS-xx`, `MR-xxx`, migration IDs | exact command + pass/fail + CI URL or evidence path; provider/event IDs where relevant | reference function, route/component, desktop/mobile/keyboard result, corrected demo behavior | named dependency or next exit criterion |

## Acceptance evidence register

For each `J-01`–`J-22`, record input IDs and versions, actor grants/assignments, expected result, observed result, audit event, message/provider receipt, test/CI link, and responsible commit. Use a separate attached evidence file if a row becomes long; link it here. The register stays empty until a connected implementation is exercised. A safe blocked-state test is valid evidence of a blocked live contract, but is not a successful provider or delivery test.

| Journey | Status | Connected evidence | Commit(s) |
| --- | --- | --- | --- |
| `J-01`–`J-22` | planned | — | — |
