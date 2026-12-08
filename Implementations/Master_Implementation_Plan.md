# HireScope — Master Implementation Plan

**Plan version:** 1.3 (sign-in first; Docket storage and search boundary)  
**Prepared:** 8 December 2026  
**Target:** First release from Steward fragment access through HR offer release and delivery tracking.  
**Tracking:** [Implementation_Log.md](./Implementation_Log.md). Each numbered phase has its own execution file below.

## Authority and release boundary

Implement the current [Master Requirements](./Master_Requirements.md) (`MR-001`–`MR-075`), [Detailed Feature Specifications](./detailed_feature_specifications.md) (`FS-01`–`FS-18`, `J-01`–`J-22`), [Architecture](../Architecture/Architecture.md), and [Architecture diagrams](../Architecture/Architecture-diagrams.md). If an older audit, mockup, or code path disagrees with these documents, resolve the discrepancy before implementing that behavior. In particular, Docket's validated eligible shortlist goes to HR for invitations to **all** eligible applicants; AI-scored online results and qualified live ranking progress under pinned rules without a per-applicant Reviewer/Approver score gate; HR reviews scorecards and releases the offer. HR arranges and sends remote meeting details manually. There is no Meet or direct Gmail mailbox integration.

The [8 December demo transcript](<../mockup update/0812demome.m4a.md>) sets the immediate implementation order: **Phase 01 must deliver working Steward sign-in and current role enforcement** before later domain features. It also clarifies storage: HireScope saves applicant form fields and assessment packages in PostgreSQL; Docket stores submitted documents and interview screenshots, performs extraction/embeddings and candidate search, and serves direct authenticated view/query APIs. HireScope validates the returned shortlist and keeps hiring decisions. Steward supplies authentication/roles for direct Docket access under the confirmed contract; it is not a media relay.

Use the [HireScope Steward mockup](<../mockup update/hirescope-steward-mockup.html>) as the **visual and interaction reference** for implementation. The [Mockup Implementation Map](./Mockup_Implementation_Map.md) identifies the relevant HTML screens for every phase and records where local demo behavior differs from the approved requirements. Preserve its useful layout, labels, navigation patterns and responsive intent, while implementing connected behavior from the requirements and architecture. **Do not edit the mockup.** Its local role switch, localStorage, seeded scores and switchboard messages are preview behavior, not Steward identity, PostgreSQL state, Docket/AI calls or mail delivery proof.

The first release ends at offer release and delivery tracking. Signed response, background verification, onboarding, employee records, verified position fill, and offboarding are deferred; the ten tables in Architecture §4.8 are designed references, not release migrations. Audio/video assessment responses, spoken integrity, and interview recording are also deferred.

## Baseline and execution rules

The workspace has three independent Git repositories: `pente-hirescope-docs`, `pente_hirescope_be`, and `pente_hirescope_fe`. The existing Fastify service receives signed Steward fragment routes and uses Prisma for replay storage. Next.js has a shell and placeholder role screens. TypeORM and the 74 release recruitment tables are not yet implemented. The older root `IMPLEMENTATION_AUDIT.md` describes a former flow and 55-table catalog; it is historical evidence, not the controlling plan. Baseline commit IDs and test results are in the [log](./Implementation_Log.md).

For every phase:

1. Keep Fastify as the sole recruitment command and PostgreSQL boundary. Next.js renders only authorised projections and public careers data.
   Reuse the Phase 01 Steward sign-in/current-role guard for every protected later route; public careers browsing alone is anonymous read-only, while applicant submission/actions require approved scoped identity.
2. Define typed command/query contracts, role and assignment checks, state/version checks, transactional audit/outbox behavior, and safe failure behavior before wiring screens.
3. Preserve tenant-scoped composite foreign keys, immutable approved/submitted evidence, reviewed SQL constraints, and idempotent retries. TypeORM `synchronize` stays disabled.
4. Verify both allowed and denied paths with connected evidence. Compare implemented screens with the pinned mockup at desktop, about 820px and about 400px, including keyboard and error states. A UI screenshot or mocked response alone does not prove a provider, delivery, clock, or hiring transition.
5. Record each phase's exact repository commit(s), test command, result, evidence path, date, and any blocker in the implementation log. Do not mark a phase complete from a merged UI alone.

## Development order and dependencies

| Phase | Implementation file | Depends on | Primary result | Source coverage |
| --- | --- | --- | --- | --- |
| 01 | [Steward sign-in and roles](./Phase_01_Steward_Sign_In_and_Roles.md) | None | **Working connected sign-in, current role grants, role-safe entry and denied access**; baseline and later provider contract decisions | Architecture §§1–3; `FS-01`, `MR-001`, `MR-005`–`MR-006` |
| 02 | [PostgreSQL and TypeORM foundation](./Phase_02_PostgreSQL_and_TypeORM_Foundation.md) | 01 working access and schema decisions | All 74 release tables, keys, constraints, migrations, replay continuity **without breaking sign-in/roles**, transactions, audit/outbox primitives | Architecture §§4–6; all release `FS` data needs |
| 03 | [Fragment renderer and scoped domain access](./Phase_03_Steward_Fragment_and_Authorization.md) | 01, 02 | Private Next.js fragment rendering, signed forms, per-record assignment and applicant guest access **on Phase 01 identity/role guard** | `FS-01` extension, `MR-005`–`MR-006` |
| 04 | [Staff and Owner governance](./Phase_04_Staff_and_Owner_Governance.md) | 03 | Member and role requests, directory, Owner policy and privacy notice | `FS-02`–`FS-03`, `MR-002`–`MR-004`, `MR-007`–`MR-012` |
| 05 | [Assessment package approval](./Phase_05_Assessment_Package_Approval.md) | 04 | Versioned stages/questions/rubrics; separate Reviewer/Approver approval | `FS-04`, `MR-014`, `MR-020` |
| 06 | [Listing, publication, lifecycle](./Phase_06_Listing_Publication_and_Lifecycle.md) | 05 | Approved listing automatically publishes opening; governed suspend/reactivate/close | `FS-05`–`FS-06`, `MR-013`, `MR-016`–`MR-018`, `MR-022`–`MR-023`, `MR-055`, `MR-071` |
| 07 | [Careers and application intake](./Phase_07_Careers_and_Application_Intake.md) | 04, 06 | Candidate-safe careers, HireScope form save, Docket document upload/reference, duplicate handling | `FS-07`, `MR-024`–`MR-026`, `MR-028` |
| 08 | [Docket shortlist and invitations](./Phase_08_Docket_Shortlist_and_Invitations.md) | 07 | Docket candidate-search workflow, validated source-bound shortlist and HR invitation to every eligible applicant | `FS-08`, `MR-027`, `MR-029`–`MR-031` |
| 09 | [Readiness and online assessment](./Phase_09_Readiness_and_Online_Assessment.md) | 08 | Scoped Start, readiness/consent, timed attempts and immutable packets | `FS-09` readiness, `FS-11`, `MR-032`, `MR-037`–`MR-038`, `MR-042` |
| 10 | [Deadlines and exceptions](./Phase_10_Deadlines_and_Exceptions.md) | 06, 09 | Holds, grievance/retest, interruption, withdrawal, non-proceed, safe timer races | `FS-09` accommodation, `FS-10`, `FS-12`, `MR-033`–`MR-036`, `MR-039`, `MR-041`, `MR-048` |
| 11 | [AI scoring and stage results](./Phase_11_AI_Scoring_and_Stage_Results.md) | 09, 10 | Validated per-area scores, strict threshold result, HR result emails | `FS-13`, `MR-043`–`MR-047` |
| 12 | [Live interview](./Phase_12_Live_Interview.md) | 11 | HR manual schedule, scoped interviewer assignments, locked independent scorecards and Docket screenshots | `FS-14`, `MR-019`, `MR-021`, `MR-049`–`MR-053` |
| 13 | [Ranking, capacity, offers](./Phase_13_Ranking_Capacity_and_Offers.md) | 12 | Unrounded mean/rank/tie rule, HR release, one reservation and delivery tracking | `FS-15`–`FS-16`, `MR-054`, `MR-056`–`MR-057`, release part of `MR-068` |
| 14 | [Retention, operations, release verification](./Phase_14_Retention_Operations_and_Release.md) | 02–13 | Holds/deletion/export, reports, recovery, audit and all connected acceptance journeys | `FS-17`–`FS-18`, `MR-070`–`MR-075` |

The table is the preferred delivery sequence. A team may implement independent code in parallel after its listed dependencies, but no candidate-facing release opens until the relevant exception, privacy, delivery, and retention gates are verified. The critical path to an offer is **01 → 02 → 03 → 04 → 05 → 06 → 07 → 08 → 09 → 10 → 11 → 12 → 13 → 14**.

## CLI model routing and handoff

Use **GPT-6.2 Sol at medium effort** for bounded implementation from stable contracts: Phase 05 package authoring, Phase 07 careers/intake UI and service slice, and Phase 09 assessment UI/packet slice. Use **Astra** for cross-boundary or high-risk work: Phases 01–04, 06, 08, and 10–14. A Sol medium agent can also implement a bounded UI/report slice inside an Astra phase after the owning agent freezes its DTO; it must not independently rewrite migrations or shared contracts. This is a starting allocation based on the work in this plan, not a guarantee of model quality or availability; compare a representative phase and its test evidence before changing assignments. [Official OpenAI model selection guidance](https://developers.openai.com/api/docs/guides/model-selection) describes Sol medium for existing-code features and Astra for demanding engineering/analysis.

Give each CLI run **one numbered phase file**, this master plan, the implementation log, the four authority documents, the [mockup map](./Mockup_Implementation_Map.md), the [reference HTML](<../mockup update/hirescope-steward-mockup.html>), and the predecessor handoff. A usable prompt is:

> Implement Phase XX in `pente-hirescope-docs/Implementations/Phase_XX_...md`. Read the current Master Requirements, Detailed Feature Specifications, Architecture, Master Implementation Plan, Implementation Log, Mockup Implementation Map, reference HTML, and predecessor evidence. Use the mockup for this phase's screens and responsive interactions, applying the documented workflow corrections. Do not edit the mockup. Inspect all three repository HEADs and dirty/untracked changes before edits. Own only this phase's files and coordinate any shared migration/contract changes. Complete the phase's API, data, UI, worker and tests as applicable. Preserve existing user work. Return exact changed paths, full commit SHAs if committed, tests actually run with results, visual and connected evidence IDs, unrun checks, blockers, and the next-phase handoff. Update the Implementation Log truthfully; do not claim later phases are complete.

The receiving agent must verify predecessor outputs against the current tree before pickup. The phase owner may use multiple CLI sessions and commits; **Phase 02 has seven migration batches and is not a one-shot prompt**. A returned handoff remains pending until the next agent or verifier checks its artifacts and tests. Schema migrations, shared API types, manifests, SDK adapters, and mutable test environments have one writer at a time. Do not commit, push, migrate production, deploy, or send external mail merely to satisfy the log; record a diff/snapshot when no commit was authorised.

## Data-layer sequence

Phase 02 reviews and migrates the **whole 74-table release model together** from Architecture §§4.1–§4.6, so later phases do not invent incompatible keys or states. Migrations may be split into seven reviewed, reversible batches and multiple CLI sessions: (1) replay continuity and Pente foundation; (2) governance, audit, outbox, provider-neutral evidence, timers, and operations; (3) package/listing/opening; (4) intake/Docket; (5) assessment/exceptions; (6) interview/ranking; (7) offer/capacity/retention. Each batch has forward/backward migration checks and a real PostgreSQL constraint fixture. Later phase files name the tables they use, but do not independently redefine their schema. Approved current-version pointers, partial unique indexes, composite FKs, `CHECK`s, triggers, and capacity locks are validated at database level. Existing Prisma replay writers are cut over only after continuity tests **and the Phase 01 sign-in/role regression matrix**; no two persistence layers write the same live table.

## External and policy activation gates

| Gate | Required before | Failure behavior |
| --- | --- | --- |
| Steward sign-in, signed page, current membership/grants and role mapping | **Phase 01 exit; all later protected work** | Protected entry/actions deny; no local password, demo role or cached grant substitution. |
| Steward signed forms, applicant guest scope, directory and member/role APIs | Phases 03–04 and 07 live use | Protected actions deny or requests remain pending. |
| Approved live privacy notice/legal basis; Docket upload/view/restrict contract | Phase 07 live intake | Intake remains disabled; no unapproved sensitive collection or false document-ready state. |
| Docket candidate-search workflow, criteria/source and correlation contract | Phase 08 live invitations | Mismatched or uncertain result remains pending; no invite or negative decision. |
| AI per-area score, scale, confidence, evidence, and pinned-version contract | Phase 11 live progression | Incomplete/invalid output remains awaiting score; no zero fallback. |
| Ordinary outbound mail route and actual supported delivery receipt semantics | Phases 08, 11, 13 live email | Record intent, attempt, and true receipt; `sent` never means confirmed delivery. |
| Approved package weights/thresholds, identity-image basis/alternative, manual meeting evidence | Phases 05, 12, 13 live use | Reject unsafe package or hold interview completion/offer readiness. |
| Steward lifecycle purge/disable behavior against permanent records, held data, and blobs | Phase 14 release | Do not claim deletion or cascade through held records. |

## Completion and change control

A phase is **complete** only when its migrations (if any), Fastify contracts and authorization, Next.js/Steward screens, worker/provider behavior, audit and retry behavior, and listed acceptance tests are evidenced in the log. `blocked` means a named external decision or dependency prevents an exit criterion; work that can proceed safely stays `partially complete`. Use the [log](./Implementation_Log.md) for status and immutable evidence references, and update its current row whenever scope or status changes. The final release gate in Phase 14 runs `J-01`–`J-22` against connected services or records the specific safe blocked state for an unapproved live contract. Do not backfill test evidence from mockup screenshots or sample data.
