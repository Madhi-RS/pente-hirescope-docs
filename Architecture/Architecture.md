# HireScope — Architecture

**Version:** 2.1  
**Prepared:** 8 December 2026  
**Status:** Target design, not an implementation claim.  
**Release boundary:** One Pente recruitment workspace through HR offer release and delivery tracking. Signed response, verification, onboarding, employment records, and position fill are deferred.

## 1. Authority and architectural decisions

This design implements [Master Requirements](../Implementations/Master_Requirements.md) (`MR-001`–`MR-075`) and [Detailed Feature Specifications](../Implementations/detailed_feature_specifications.md) (`FS-01`–`FS-18`). The [8 December demo transcript](<../mockup update/0812demome.m4a.md>) confirms that working Steward sign-in and roles are the **first implementation deliverable**; Docket stores/processes uploaded documents and interview screenshots, exposes authenticated view/query APIs, and runs the candidate-search workflow, while HireScope stores application form fields and assessment packages. These transcript decisions refine the earlier mockup and plan. The prior workflow corrections still govern AI-scored progression, mean interviewer scoring, tie handling, and HR offer release. No per-applicant Reviewer/Approver gate is inserted into those routine transitions. Reviewer/Approver separation remains for package/listing approval, lifecycle actions, and discretionary exceptions. The stable MR and FS IDs are the trace keys for migrations, API commands, and acceptance evidence.

| ID | Decision |
| --- | --- |
| A-01 | Steward is the identity, member/grant, directory, task, and supported mail authority. **Phase 01 implements and proves sign-in, current role grants, role-filtered entry and deny-by-default access before any domain screen is enabled.** HireScope is a Steward fragment and owns recruitment state, access decisions, evidence references, audit, and rule execution. A browser role switch cannot grant access. |
| A-02 | Fastify is the only recruitment command and database boundary. Next.js owns the UI and public careers presentation; it never makes a hiring transition or reads PostgreSQL directly. |
| A-03 | PostgreSQL is authoritative. TypeORM is the planned backend persistence layer, with reviewed SQL migrations for constraints TypeORM decorators cannot express. Existing Prisma tables are migration inputs, not a completed recruitment model. |
| A-04 | Docket owns uploaded applicant documents and interview screenshots, their extraction/embedding and authenticated view/query API, and the candidate-search workflow. HireScope owns form fields, package definitions and workflow state; it consumes a source-bound eligible shortlist and HR invites every validated eligible applicant. Docket's storage and search APIs are called directly with Steward-backed authentication under the confirmed contract, not proxied through Steward. The AI provider returns scores, while HireScope applies the pinned package's strict-above online thresholds. Incomplete or uncertain output remains pending. |
| A-05 | Each interviewer's area scores produce a weighted score. HireScope averages the assigned interviewers, checks unrounded panel-area and live-stage thresholds, ranks eligible candidates, uses the approved weighted online total for an exact top tie, and holds a remaining tie for a structured interview. HR reviews the scorecards and releases the offer. |
| A-06 | HR arranges remote meetings and sends meeting details manually. HireScope stores the HR-entered date, time, time zone, link/reference, and communication evidence. No Google Meet or direct Gmail mailbox API is required. Ordinary outbound email capability and actual delivery evidence remain contract-dependent. |
| A-07 | Offer release, not selection, reserves one available position. A sent offer is not a fill. Business state, audit, and outbound intent commit together; delivery occurs separately. |

## 2. Steward fragment and application boundaries

```mermaid
flowchart LR
  U[Staff or applicant] --> S[Steward shell and sign-in]
  S -->|signed page/form envelope| F[Fastify fragment gateway]
  F -->|verified viewer and safe projection| N[Next.js fragment renderer]
  N -->|body-only HTML and assets| F
  F -->|fragment response| S
  F --> D[(PostgreSQL + TypeORM)]
  F --> O[(Restricted HireScope object storage<br/>offer and non-Docket artifacts only)]
  F <--> C[Steward identity, grants, directory, tasks/mail]
  F <-->|Steward-authenticated direct API<br/>document upload/view, workflow/results| K[Docket document and image store<br/>extraction, embeddings, shortlist]
  F <--> AI[AI evaluator]
  P[Public careers in Next.js] -->|public read / protected intake| F
  W[Workers] <--> D
  W <--> C
  W <--> K
  W <--> AI
```

**Current code, as inspected:** `pente_hirescope_be/src/app.ts` is a Fastify service with SDK-backed `/steward/pages`, `/steward/events`, health, and readiness routes. `pages.ts` renders placeholder HTML and rejects signed forms; `FragmentStore` uses Prisma for nonce/event replay records. `pente_hirescope_fe` is a Next.js application with placeholder role pages and an older open-in-Steward path. `prisma/schema.prisma` has identity/auth foundation and replay tables, not the recruitment schema. TypeORM is not installed. None of the domain workflow, renderer handoff, or public intake contracts below is claimed to be running.

**Phase 01 access path:** Establish Steward sign-in, current Pente membership/module grants and role mapping at the existing Fastify receiver before domain implementation. A verified staff member reaches only a role-permitted entry page; an unauthenticated, disabled, revoked, cross-Pente or missing-role request is denied by Fastify with correlated security-log evidence. Phase 02 adds durable `audit_events` while preserving this behavior. A multi-role user may select among **already granted** workspace views. The current Prisma-backed replay records remain in use until Phase 02's tested TypeORM cutover. No local password, demo role switch or cached grant alone becomes authority. Public careers browsing is the explicit anonymous read-only exception; application submission and later candidate actions require the confirmed applicant identity/guest scope and server checks.

**Target page path after Phase 01:** Steward signs a page/form request to Fastify. The gateway verifies the exact signed bytes, replay nonce, viewer/guest scope, Pente business, current grants, and action assignment. For a read, Fastify loads a role-filtered projection and calls a private Next.js fragment renderer with a short-lived internal render token; the renderer returns body-only HTML and approved assets for Steward to mount. The renderer receives no Steward secret, database credential, raw evidence file, or authority to mutate. For a form/action, Fastify executes the validated command, then returns a fresh fragment. Phase 03 expands this shared access foundation to private fragment rendering, typed domain commands, per-record assignments and applicant-scoped views; it does not introduce sign-in or roles for the first time. The fragment renderer contract, CSP/assets, signed form shape, and guest scope must be proven against the installed Steward SDK before replacing `pages.ts` placeholders. Next.js public careers may use a separate public origin, but its public reads and protected intake still terminate at Fastify.

| Component | Responsibility | Boundary |
| --- | --- | --- |
| Steward | Staff PKCE sign-in, guest invitation contract, current module grants, member/directory operations, supported task/mail delivery. | Does not decide HireScope application status or store its recruitment schema. |
| Next.js | Accessible role screens and fragment templates; public careers pages; client form validation; displaying server-supplied deadlines, scores permitted to HR, and status permitted to guests. | No direct DB, Docket, AI, or Steward credential access; browser timers and role labels are advisory. |
| Fastify | Signed fragment/event verification, guest/public intake boundary, policy and record authorization, typed command/query APIs, domain state machines, provider adapters, evidence URLs, audit, and error handling. | Rechecks scope, state, and expected version at commit; providers cannot write domain tables directly. |
| PostgreSQL/TypeORM | Transactions, versioned records, relational integrity, outbox, replay protection, timers, and audit. | SQL migrations enforce partial indexes, composite FKs, checks, and triggers not represented by decorators. |
| Workers | Dispatch outbox, evaluate deadlines, reconcile receipts, process holds/exports/deletion, and retry with idempotency. | Re-read current version/hold/clock generation before any state transition. |
| Docket | Store applicant résumé/work-sample documents and approved interview screenshots; extract text, create embeddings, expose authenticated view/query APIs, and run the approved candidate-search workflow. | HireScope stores Docket IDs, versions, hashes/status and source lineage; raw Docket bytes are not copied into PostgreSQL or a second HireScope object store. Direct Docket API calls use verified Steward-backed authentication, not Steward as a media relay. |
| Restricted HireScope object store | Offer body and any approved non-Docket artifact bytes keyed by database metadata and hash. | No public raw URL; Fastify authorizes short-lived reads. It is not the primary store for résumé or interview screenshots. |

## 3. Identity, authorization, and state ownership

Steward's signed business and person/guest claims establish context; Fastify maps them to one Pente tenant and refreshes grants under the confirmed contract. `staff_projections` below is a limited, revocable cache/reference, not a competing employee directory. Organisation Admin member/invitation and role requests are recorded locally, but the resulting identity or grant is effective only after Steward confirms it. Guest grants are application-scoped and never become staff membership. Existing linked-mode `auth_sessions` and `auth_signin_attempts` are legacy tables; fragment pages must not revive cookie login merely because they remain.

Every protected read and command checks `(tenant, current role, record assignment, state, version, field projection)`. The same checks run in the transaction that changes state. Reviewer and Approver must be distinct on each required approval; the listing/package creator cannot approve their own version. Interviewer assignment is application, live-stage, attempt, and expiry scoped. Owner sees aggregate metadata, HR sees coordination and scores, interviewers see only their brief/own scorecard and peer completion, and guests see only their own status and instructions. Sensitive reads and denials are audited. After closure, Interviewer access ends and the remaining historical projections narrow under `FS-17`.

The main release state machines are:

| Record | States and allowed direction |
| --- | --- |
| Package/listing version | `draft → submitted → recommended → approved`; `submitted/recommended → returned/rejected`; a return creates a new version, never edits an approved one. |
| Opening | `published ↔ suspended → closed`; reactivation uses a new approved lifecycle request and new clock generations. |
| Application | `submitted → shortlist_pending → invite_ready → invited → assessing → awaiting_score → online_passed/online_failed → interview_scheduled → interview_complete → offer_ready → offer_pending`. Applicable holds overlay a nonterminal state. `withdrawn`, `cancelled`, `non_proceed`, and failed/closed outcomes are terminal. No callback reopens them. |
| Application stage | `pending → invited → ready → in_progress → awaiting_score → passed/failed`; `held` preserves prior state and evidence. A replacement attempt supersedes the former valid marker, not its history. |
| Interview/rank | `planned → scheduled → awaiting_scorecards → complete`; rank run `pending → held_tie/final`. A unique top eligible entry becomes offer-ready. |
| Offer | `draft → released/sent → delivery_confirmed/delivery_failed`; signed response and later reservation release are future. `sent` is not `delivered`. |

The server applies Docket eligibility only after validating tenant/application/document/criteria lineage. It applies online pass/fail only after complete matching AI scores and strict-above comparisons. Live score `I_j = Σ(area_score_j × area_weight)/100`; applicant live score is `(I_1 + … + I_n)/n`. Required panel-area scores are per-area interviewer means. Use unrounded values for comparisons and rank. An exact top live tie uses `Σ(online_stage_score × approved_stage_weight)/Σ(online_stage_weights)`; a remaining tie creates a hold for an HR-arranged structured tie-break interview. No application timestamp or ID breaks a tie. (`MR-027`–`MR-031`, `MR-044`–`MR-046`, `MR-054`; `FS-08`, `FS-13`, `FS-15`)

## 4. PostgreSQL and TypeORM data model

The catalog below is the **complete target relational set for release workflows**, designed together so capacity, evidence, audit, and retention constraints are not added piecemeal. Deferred post-offer tables are listed separately in §4.8 and are not release migrations.

**Naming and key conventions:** All target tables live in PostgreSQL schema `app` and use `snake_case`. Unless noted, each table has `id uuid` primary key, `tenant_id uuid NOT NULL`, `created_at timestamptz NOT NULL`, and `UNIQUE (tenant_id,id)`. Child references use composite foreign keys `(tenant_id,parent_id) → parent(tenant_id,id)` with `ON DELETE RESTRICT`; this makes cross-Pente links impossible. `tenants.id` is the root key; the two SDK replay tables retain their current global keys and do not carry tenant data. A `steward_person_id` is an external reference, never a credential. Workflow rows also carry `updated_at`, integer `row_version`, and actor/correlation fields where mutated; TypeORM optimistic locks aid UX, while SQL `UPDATE … WHERE row_version = expected` and row locks decide commits. Durable timestamps use UTC `timestamptz`. Exact published content and finalized evidence are immutable; corrections append rows. All `status` values are database `CHECK` constraints and TypeScript unions; use reviewed migrations rather than `synchronize: true`.

### 4.1 Steward, people, and governance

| Table | Required columns and relationships | Key constraints / state |
| --- | --- | --- |
| `tenants` | `id`, unique `steward_business_id`, `name`, `active` | One configured Pente row for release; no self-service tenant creation. |
| `staff_projections` | `steward_person_id`, employee ID, display name, unit, reporting reference, grant snapshot/fetched time, active flag | `UNIQUE(tenant_id,steward_person_id)` and employee ID when supplied; never authority without current Steward check. |
| `member_requests` | requester staff FK, target external person/contact, kind, reason, Steward reference/result | `kind ∈ {invite,activate,deactivate,reinstate}`, `status ∈ {pending,accepted,rejected,failed}`; no local password. |
| `role_requests` | requester staff FK, target staff/external person, role, action, reason, Steward reference/result | `action ∈ {grant,revoke}`, same outcome states; unique live request per target/role/action. |
| `guest_grants` | application FK, Steward guest reference, issued/expires/revoked times, scope version | Unique active grant reference; one grant never spans unrelated applications. |
| `steward_nonces` | nonce PK, expiry | Existing replay table; unique nonce, expiry index. |
| `steward_event_deliveries` | SDK event ID PK, lease, processed flag, time | Existing deduplication table; event ID unique. |
| `policy_versions` | type, version, JSONB rules plus schema version, Owner staff FK, effective time, content hash | `UNIQUE(tenant_id,type,version)`; `type ∈ {workflow,delivery,retention_audit}`; published row immutable, one active version/type via partial unique index. |
| `privacy_notice_versions` | exact text, version, approval reference, effective time, content hash | `UNIQUE(tenant_id,version)`; live intake requires approved active row; immutable. |

### 4.2 Package, listing, and opening

| Table | Required columns and relationships | Key constraints / state |
| --- | --- | --- |
| `package_families` | creator staff FK, name, current version FK | Unique family name per tenant where required; current version is an approved exact version. |
| `package_versions` | family FK, version, policy-version FKs, role/skills/instructions, fair-pack, attempts, stage weights, submitted snapshot/hash, creator FK, status | `UNIQUE(tenant_id,family_id,version)`; immutable after submission; approved only through `package_reviews`. |
| `package_stages` | package-version FK, ordinal, mode, weight, time/attempt limits, stage threshold | `UNIQUE(package_version_id,ordinal)`; mode online/live; stage weights sum to 100 by deferred constraint/approval transaction. |
| `package_sections` | stage FK, ordinal, title, duration, marks, instructions | `UNIQUE(stage_id,ordinal)`; online stage only. |
| `package_questions` | section FK, ordinal, response kind, prompt, competency, rubric, marks, required flag | `UNIQUE(section_id,ordinal)`; response kind MCQ/text/reading/work-sample; no media response in release. |
| `package_options` | question FK, ordinal, option text, protected answer-key metadata | `UNIQUE(question_id,ordinal)`; only MCQ; answer key never in guest projection. |
| `package_areas` | package-stage FK, optional same-stage section FK, name, weight, strict threshold, rubric | `UNIQUE(stage_id,name)`; online criteria and live areas use one versioned table; live-area weights total 100; composite FK ensures a section belongs to the same stage. |
| `package_reviews` | package-version FK, reviewer/approver staff FKs, recommendation/decision/reasons/times | `UNIQUE(package_version_id)`; distinct actors and creator self-approval blocked at commit/trigger. |
| `listings` | creator Manager FK, current approved version FK, lifecycle status | Stable parent; one opening via `openings.listing_id`. |
| `listing_versions` | listing FK, version, approved package-version FK, role/position count/department/location/type/skills, two eligibility questions, Docket criteria, INR budget/visibility, justification, creator FK, snapshot/hash, status | `UNIQUE(listing_id,version)`; submitted/approved version immutable; amount `>0`, positions `>0`, visibility check. |
| `listing_reviews` | listing-version FK, reviewer/approver staff FKs, recommendation/decision/reasons/times | `UNIQUE(listing_version_id)`; distinct actors, creator cannot approve, exact version pinned. |
| `openings` | unique listing FK, approved listing/package/policy FKs, advertised time, intake window, `target_count`, `reserved_count`, `filled_count`, state | `UNIQUE(tenant_id,listing_id)`; `target>0`, counts nonnegative, `reserved+filled≤target`; release keeps `filled=0` absent verified legacy data. |
| `posting_versions` | opening FK, version, title/body, application open/close, closing behavior, HR editor FK | `UNIQUE(opening_id,version)`; only five HR-editable fields; approved terms remain in listing version. |
| `lifecycle_requests` | opening FK, action/reason, HR requester, Reviewer/Approver actors/recommendation/decision, Manager executor, times | One active request/opening via partial unique; action suspend/reactivate/close; ordered distinct actor gates. |

### 4.3 Applicant intake, evidence, Docket, and shortlist

| Table | Required columns and relationships | Key constraints / state |
| --- | --- | --- |
| `applicant_profiles` | contact name/email, normalized identity key, optional Steward guest-person reference | Profile is distinct from staff and application; email is protected data, not a staff credential. |
| `applications` | profile/opening/listing-version/package-version/policy-version FKs; identity-key hash, submitted/closed times, status, prior application FK for retest, current stage FK | `UNIQUE(tenant_id,opening_id,identity_key_hash)` under approved identity rule; different openings remain separate; terminal status immutable except retention metadata. |
| `eligibility_answers` | application FK, question ordinal/version/text snapshot, answer, submitted time | `UNIQUE(application_id,question_ordinal)`; exactly two required answers before submission. |
| `privacy_acknowledgements` | application/notice-version FKs, exact displayed text/hash, form version, affirmative act/time | One immutable acknowledgement per application; live intake blocked without approved notice. |
| `evidence_objects` | storage provider, Docket object ID/version **or** HireScope storage key, SHA-256, MIME, size, access class, retention class, uploader, state | Provider/locator consistency check and provider-scoped unique locator; `state ∈ {pending,stored,quarantined,deleted}`; bytes outside SQL/public roots, no generic read. |
| `application_documents` | application/evidence-object FKs, kind, source version, Docket document/extraction reference | Unique document version within application; one current résumé reference via partial unique index; submitted applicant document must resolve to Docket-backed evidence. |
| `duplicate_reviews` | application FK, possible matching profile/application FK, signal, HR disposition/reason/time | Pair canonicalized and unique; disposition pending/link/keep_separate; no silent merge or delete. |
| `docket_requests` | opening/listing-version/criteria handoff FK, Docket workflow-run/correlation, source application/document references for returned results, status/error | `UNIQUE(tenant_id,correlation_id)`; pending/succeeded/failed/mismatched; each result is validated against its application/document lineage; wrong-lineage callback quarantined. |
| `docket_criteria_handoffs` | opening/listing-version FKs, approved criteria snapshot/hash, provider reference, correlation, state | `UNIQUE(opening_id,listing_version_id)`; publication queues exactly one Docket workflow criteria handoff/version, independently from applicant upload. |
| `docket_facts` | Docket request/application/document FKs, field/value, source span/reference, confidence, uncertainty, extraction version | Facts append-only; each batch fact binds one saved application and Docket document; only permitted fields projected; source required. |
| `docket_corrections` | fact FK, corrected value, verifying HR actor, reason, time | Append-only lineage; original fact retained. |
| `shortlist_results` | application/Docket-request/document FKs, listing criteria version, eligible/pending result, source evidence, validation status, time, current flag | One current result/application+criteria via partial unique; exact provider document/version required; only validated eligible sets invite-ready; uncertainty never becomes a fail. |

**Docket ownership and correlation:** Application form fields and the saved application live in HireScope PostgreSQL. Résumé/work-sample bytes are uploaded to Docket through the confirmed direct API; `application_documents` retains the Docket document ID/version, verified owner/application association, upload state, hash and extraction reference. `evidence_objects` is a provider-neutral metadata record: `storage_provider ∈ {docket,hirescope}`, external object ID/version or internal storage key as appropriate, MIME/hash/size, access/retention class and state. Exactly one locator is valid for each provider. A Docket-backed row never implies a second HireScope copy. Docket performs extraction and embeddings on upload. The approved criteria handoff configures Docket's candidate-search workflow; `docket_requests` correlates the triggered workflow run and its result set to the opening, criteria version and application/document source IDs. HireScope validates each returned candidate against its saved application and current source before marking invite-ready. The exact Docket upload, view, workflow trigger, result and deletion/restriction contract remains a Phase 01 verification input.

### 4.4 Invitations, assessment, and exceptions

| Table | Required columns and relationships | Key constraints / state |
| --- | --- | --- |
| `application_stages` | application/package-stage/package-version FKs, ordinal, pinned policy, current attempt FK, status | `UNIQUE(application_id,ordinal)`; one stage instance per configured step; future unstarted stage may receive a new approved version with history. |
| `invitations` | application/stage/guest-grant FKs, HR sender, token hash/ref, start/deadline/duration, package version, message FK, status | One active invitation/stage via partial unique; draft/sent/failed/expired/superseded; resend has new message attempt, not a new application. |
| `readiness_events` | stage FK, optional attempt FK, connection/device results, consent text/version, affirmative act/time | Append-only; stage start requires current passing checks and consent. |
| `accommodation_cases` | application/stage FK, confidential request evidence, hold clock FK, Reviewer/Approver actors/outcomes/reasons, HR communication | `status ∈ {requested,under_review,approved,denied,closed}`; sensitive fields omitted from interviewer view; distinct decision actors. |
| `deadline_clocks` | application/stage/invitation FKs, kind, start/deadline, generation, policy/package version, cancellation reason/state | Kind assessment/grievance; `UNIQUE(stage_id,kind,generation)`; active/cancelled/expired; fixed grievance deadline = missed assessment deadline + 24 hours. |
| `assessment_attempts` | stage/package-version FKs, attempt number, start/end, valid flag, superseded-by FK, state | `UNIQUE(stage_id,attempt_no)`; partial unique one valid attempt/stage; ready/in_progress/held/submitted/superseded/void. |
| `section_packets` | attempt/package-section FKs, submitted time, lock/hash, validation state | `UNIQUE(attempt_id,package_section_id)`; locked packet immutable. |
| `answers` | section-packet/package-question FKs, option FK or text/evidence-object FK, submitted time | `UNIQUE(section_packet_id,package_question_id)`; exactly one allowed response type; composite FK ensures MCQ option belongs to the question and question to the packet's section. |
| `final_packets` | attempt FK, section-set hash, package-version FK, locked time, submission reference | `UNIQUE(attempt_id)`; immutable; required sections complete before insert. |
| `ai_evaluations` | final-packet FK, model/version, request/response correlation, status, confidence/error, raw restricted evidence ref | One current successful evaluation/packet via partial unique; pending/complete/failed/quarantined; callback lineage checked. |
| `ai_area_scores` | evaluation/package-area FK, score, rationale, confidence, response evidence refs | `UNIQUE(evaluation_id,package_area_id)`; referenced area belongs to pinned online stage; score range approved (normally 0–100); missing required score blocks result. |
| `stage_results` | application-stage/final-packet/evaluation FKs, score and per-area comparisons, rule/package version, system actor/time, result, supersedes FK | One current result/stage via partial unique; pending/pass/fail/held; strict `>` checks with unrounded score; corrections append. |
| `interruption_cases` | stage/attempt FK, applicant report/evidence, hold, Reviewer/Approver remedy/reasons, valid-attempt choice, HR message | Open/recommended/approved/denied/closed; distinct actors, old attempt retained. |
| `grievances` | application/stage/missed-clock FK, submitted time/evidence, Reviewer/Approver retest decision/reason, eligibility date, status | Submission only within fixed 24-hour window; timely row blocks cancellation; original closes; linked new application cannot submit before eligibility. |
| `non_proceed_cases` | opening FK, requester/reason, Reviewer/Approver actors/decision, optional batch key, state | Requested/recommended/approved/rejected/executed; no generic bulk status write. |
| `non_proceed_targets` | case/application FKs, per-candidate effect, communication FK | `UNIQUE(case_id,application_id)`; each target's terminal change/audit explicit. |
| `manager_observations` | application/Manager staff FK, released-evidence reference, comment, time | Append-only; cannot reference or update a score/result as its decision. |

### 4.5 Live interview and ranking

| Table | Required columns and relationships | Key constraints / state |
| --- | --- | --- |
| `interview_plans` | application/live-stage FK, HR coordinator, attempt number, phone/email handoff references, optional tie-break rank-run FK, state | `UNIQUE(stage_id,attempt_no)`; planned/scheduled/awaiting_scorecards/complete/cancelled/superseded; only post-online-pass. |
| `interviewer_assignments` | plan/active staff FK, employee ID snapshot, invitation/expiry/revocation, status | `UNIQUE(plan_id,staff_id)`; assigned/accepted/revoked/replaced; stage/application/attempt scoped. |
| `interview_schedules` | plan FK, revision, modality, local time/zone and UTC instant, HR-entered link/location, reason, HR communication refs | `UNIQUE(plan_id,revision)`; history append-only; no meeting provider ID required. |
| `interview_scorecards` | plan/assignment FK, package-version FK, submitted/locked time, weighted score, evidence rationale | `UNIQUE(plan_id,assignment_id)` for a valid attempt; independent until lock; no peer content projection. |
| `interview_area_scores` | scorecard/package-area FKs, score, evidence rationale | `UNIQUE(scorecard_id,package_area_id)`; score 0–100; all configured areas present before lock. |
| `interview_evidence` | plan/evidence-object FKs, kind, HR recorder, validation/alternative reference | Unique required kind/plan; restricted `camera_panel` and `identity_image` or approved alternative; collection blocked until policy approved. |
| `interview_results` | plan FK, input scorecard hashes, panel-area means, live mean, threshold comparisons, valid flag, calculated time | `UNIQUE(plan_id)` for finalized version; all assignments and HR evidence complete; unrounded calculations. |
| `ranking_runs` | opening FK, cohort/version, rule/package version, trigger/time, status, top entry FK | `UNIQUE(opening_id,cohort_version)` and one current run/opening via partial unique; pending/held_tie/final/superseded; recalculation appends new run. |
| `ranking_entries` | rank-run/application/interview-result FKs, live mean, weighted online total, eligibility/threshold flags, rank, tie state | `UNIQUE(run_id,application_id)`; exactly one top offer-ready entry in final run; online tie-break used only for exact top live tie. |

The approved interview screenshots use Docket-backed `evidence_objects` and `interview_evidence` rows. Fastify checks HR/interviewer assignment and evidence policy before calling Docket's direct authenticated view API; Next.js receives only a permitted view projection. HireScope stores references, validation and audit, not screenshot bytes. An unavailable Docket object holds interview completion; a filename or local preview never proves capture.

### 4.6 Offer, capacity, messaging, and operations

| Table | Required columns and relationships | Key constraints / state |
| --- | --- | --- |
| `offer_template_versions` | approved template version/body reference, effective time, author/approval reference | `UNIQUE(tenant_id,version)`; immutable once used. |
| `offers` | application/opening/ranking-entry/listing-version/template-version FKs, HR score-comment acknowledgement, recipient, exact terms/body evidence FK, joining/signed-copy dates, HR actor, released time, status | One current offer/application via partial unique; `signed_copy_due < joining_date`; draft/released/sent/delivery_confirmed/delivery_failed. No second offer approval. |
| `reservations` | offer/opening FKs, position count 1, active/released state and reason/time | `UNIQUE(tenant_id,offer_id)`; active reservation created atomically at offer release; release after response is future. |
| `workflow_tasks` | typed target FK (package/listing/lifecycle/exception/interview), assignee staff FK, Steward task ID, exact target version, state | Exactly one typed target FK; unique live task/target/role; pending/completed/cancelled/failed; stale or revoked assignee cannot complete. |
| `outbound_messages` | application or staff-recipient context FK, `transition_audit_event_id` FK to `audit_events`, template/content/version, HR approver/sender, recipient, kind, status | Unique `(transition_audit_event_id,kind,recipient)`; intended/approved/sent/delivery_confirmed/failed; status cannot claim delivery from queue alone. |
| `message_attempts` | outbound-message FK, attempt number, provider/manual-send reference, timestamp, receipt/error, status | `UNIQUE(message_id,attempt_no)`; immutable attempt history; manually sent meeting email may carry HR-entered evidence. |
| `integration_attempts` | provider/kind, exactly one typed target FK (Docket criteria/request, evidence object for Docket upload/view/delete, AI evaluation, member/role request, message), request/response correlation, idempotency key, attempt, status/error | Unique provider+idempotency+attempt; Docket/AI/Steward outcomes reconciled to expected lineage; no direct domain write. |
| `timers` | deadline-clock FK or retention-deletion FK, due time, generation, lease, idempotency key, state | Exactly one target; `UNIQUE(target,generation,kind)`; scheduled/leased/fired/cancelled/failed; stale generation has no effect. |
| `legal_holds` | exact application/opening/evidence scope FK, Admin actor, reason, opened/released time, state | Exactly one target per row; active hold blocks deletion; history retained. |
| `export_requests` | requester Admin, scope and reason, second Admin decision/time for broad export, artifact FK, execution status | Different approver required for broad export; requested/approved/rejected/running/completed/failed; output only after authorised execution. |
| `deletion_jobs` | application/evidence target FK, due time, hold check, attempts, proof/reference, state | Unique active target/due rule; scheduled/blocked/running/completed/failed; six calendar months from closure, never 180 days. |
| `recovery_actions` | failed integration/message/timer/export/deletion target FK, operator staff FK, reason, prior/new attempt, correlation, result | Exactly one typed target; append-only; retry idempotent and audited. |
| `audit_events` | tenant, actor staff/guest/system policy, role/assignment snapshot, entity/related IDs, version, action, reason, correlation, optional business-event ID, occurred time, outcome, metadata | Append-only and access restricted; optional business-event ID unique for idempotent transition audit, while sensitive reads/denials may share a correlation. |

### 4.7 Database constraints and transaction boundaries

TypeORM entity relations describe the composite FKs; migrations add all `CHECK`, partial unique, exclusion/deferrable, and append-only protections. Use `ON DELETE RESTRICT` for recruitment history; retention/deletion is an explicit audited process, not cascading deletion. FKs that point from a parent to its current child (current package version, stage, ranking top) are deferred in a transaction or maintained as validated IDs after child insert. Avoid generic polymorphic targets without a type check: task, timer, hold, and recovery rows use named nullable FKs with `CHECK (num_nonnulls(...) = 1)`.

- **Pente isolation:** every tenant-owned FK includes `tenant_id`; all external callbacks bind tenant, application, object, request correlation, and source version before acceptance. Docket object references are bound to tenant/application and verified against Docket ownership; HireScope-owned storage keys carry tenant and evidence-object identity.
- **Version approval:** one review row per submitted version; Reviewer/Approver/creator separation enforced in the approval transaction and a database trigger. An approved version and its question/rubric children cannot update in place.
- **Applicant identity:** same-opening duplicate identity-key hash is unique under the approved identity rule. Different openings may share a profile. A possible cross-opening match is only a `duplicate_reviews` item.
- **Assessment:** one active invitation and one valid attempt per stage; one answer per required question; final packet requires all required locked sections. AI scores and rule results must match the pinned package/attempt. Failure/low confidence is pending, never score zero.
- **Interview:** each active assignment submits one locked scorecard containing every approved area; only a complete plan produces `interview_results`. Scorecards cannot be read by peer interviewers. Ranking snapshots use unrounded means and immutable input IDs. A top tie cannot insert an offer-ready entry until resolved.
- **Capacity:** transaction locks `openings` (`SELECT … FOR UPDATE`), verifies current top-ranked offer-ready entry and `target_count - filled_count - reserved_count > 0`, inserts one offer/reservation/outbound intent/audit event, and increments reserved count. A partial unique index permits at most one pending offer/opening. Replays return the existing offer. Database checks prevent `reserved+filled>target`.
- **Time and deletion:** a stage/clock hold and opening suspension cancel affected timer generations. Worker checks current state under lock; no-response cancellation occurs only after assessment deadline plus the fixed 24-hour grievance period and with no timely grievance/hold/attempt. A legal hold blocks deletion even after the six-calendar-month due time.
- **Atomic event trail:** domain transition, its `audit_events` row, and `outbound_messages`/provider intent commit in the same transaction. Each outbound row has an FK to that transition audit event. Provider receipts update delivery/integration rows later; a failed email does not roll back a score, cancellation, or offer. Where a real delivery receipt is unavailable, retain `sent`/unconfirmed rather than marking delivered.

### 4.8 Deferred post-offer extension (not first-release tables)

The following named tables complete the **future** workflows in `MR-015`, `MR-058`–`MR-069`, and the joined-person portion of `MR-070`. They are designed with the same tenant/FK convention but are not created or used to claim first-release acceptance. Provider and legal contracts must be settled before their migrations.

| Future table | Relationships and purpose | Main constraint/state |
| --- | --- | --- |
| `verification_policy_versions` | tenant/role/listing policy for post-acceptance checks | Immutable approved version; no listing/offer gate in release. |
| `offer_responses` | offer FK, signed-copy evidence, HR recorder, response/deadline | One final response/offer; accepted/declined/cancelled/expired. |
| `verification_cases` | accepted offer, consent, policy version, provider case reference | One active case/offer; pending/in_review/cleared/failed. |
| `verification_results` | case FK, provider evidence, Reviewer/Approver disposition | Provider result advisory; separate human decision. |
| `onboarding_cases` | accepted/cleared offer, external case reference | One case/offer; pending/complete/failed/cancelled. |
| `onboarding_tasks` | case FK, external task ID, owner, result | Unique external task/case; append status history. |
| `employee_records` | completed onboarding case, Steward work identity | One limited record/person; no broad HRMS fields. |
| `employment_documents` | employee-record/evidence-object FKs | Restricted references and field ownership. |
| `position_fills` | completed onboarding case/opening/reservation FKs | One fill/case; only verified completion increments filled count. |
| `offboarding_events` | employee-record FK and verified trigger | Opens future joined-application retention countdown. |

## 5. Workflow-to-table access map

`R` means a workflow reads the listed tables; `W` means it inserts or changes them. Every mutation also writes `audit_events` and may write `integration_attempts` or `outbound_messages` when it has an external effect; these are repeated where central to the workflow. Queries also read `tenants` and current Steward authority through `staff_projections`/`guest_grants` as applicable. A table in the catalog is intentionally tied to at least one workflow below.

| Workflow and source | Reads (`R`) | Changes (`W`) |
| --- | --- | --- |
| Steward sign-in, fragment access, grants (`FS-01`, `MR-001`, `MR-005`–`MR-006`) | `tenants`, `staff_projections`, `guest_grants`, `steward_nonces`, `steward_event_deliveries` | `steward_nonces`, `steward_event_deliveries`, `staff_projections`, `audit_events` |
| Member invitation/lifecycle and recruitment roles (`FS-02`, `MR-002`, `MR-007`–`MR-010`) | `staff_projections`, `member_requests`, `role_requests`, `workflow_tasks` | `member_requests`, `role_requests`, `integration_attempts`, `workflow_tasks`, `audit_events` |
| Owner policy, privacy notice, governance (`FS-03`, `MR-003`–`MR-004`, `MR-011`–`MR-012`) | `policy_versions`, `privacy_notice_versions`, `staff_projections` | `policy_versions`, `privacy_notice_versions`, `audit_events` |
| Package draft, review, version approval (`FS-04`, `MR-014`, `MR-020`) | `policy_versions`, `package_families`, `package_versions`, `package_stages`, `package_sections`, `package_questions`, `package_options`, `package_areas`, `staff_projections` | `package_families`, `package_versions`, `package_stages`, `package_sections`, `package_questions`, `package_options`, `package_areas`, `package_reviews`, `workflow_tasks`, `audit_events` |
| Listing, approval, publication, posting edits (`FS-05`, `MR-013`, `MR-016`–`MR-018`, `MR-022`, `MR-055`) | `package_versions`, `package_reviews`, `policy_versions`, `listings`, `listing_versions`, `listing_reviews`, `staff_projections` | `listings`, `listing_versions`, `listing_reviews`, `openings`, `posting_versions`, `workflow_tasks`, `docket_criteria_handoffs`, `integration_attempts`, `audit_events` |
| Opening suspension/reactivation/closure (`FS-06`, `MR-023`, `MR-071`) | `openings`, `lifecycle_requests`, `applications`, `deadline_clocks`, `timers`, `reservations` | `lifecycle_requests`, `openings`, `deadline_clocks`, `timers`, `workflow_tasks`, `outbound_messages`, `audit_events` |
| Careers, intake, privacy, duplicate handling (`FS-07`, `MR-024`–`MR-026`, `MR-028`) | `openings`, `posting_versions`, `listing_versions`, `package_versions`, `privacy_notice_versions`, `applicant_profiles`, `applications` | `applicant_profiles`, `applications`, `eligibility_answers`, `privacy_acknowledgements`, Docket-backed `evidence_objects`, `application_documents`, `duplicate_reviews`, `guest_grants`, `integration_attempts`, `audit_events` |
| Docket shortlist and invite-all (`FS-08`, `MR-027`, `MR-029`–`MR-031`) | `applications`, `application_documents`, `docket_criteria_handoffs`, `docket_requests`, `docket_facts`, `docket_corrections`, `shortlist_results`, `listing_versions`, `package_versions` | `docket_requests`, `docket_facts`, `docket_corrections`, `shortlist_results`, `application_stages`, `invitations`, `deadline_clocks`, `timers`, `outbound_messages`, `message_attempts`, `integration_attempts`, `audit_events` |
| Readiness, consent, accommodation (`FS-09`, `MR-032`–`MR-033`) | `invitations`, `application_stages`, `policy_versions`, `deadline_clocks`, `guest_grants` | `readiness_events`, `accommodation_cases`, `deadline_clocks`, `timers`, `workflow_tasks`, `outbound_messages`, `audit_events` |
| Missed deadline, grievance, retest (`FS-10`, `MR-034`–`MR-036`) | `invitations`, `deadline_clocks`, `timers`, `assessment_attempts`, `accommodation_cases`, `grievances`, `applications` | `grievances`, `applications`, `deadline_clocks`, `timers`, `workflow_tasks`, `outbound_messages`, `audit_events` |
| Online attempts and immutable submissions (`FS-11`, `MR-037`–`MR-038`, `MR-042`) | `application_stages`, `invitations`, `readiness_events`, `package_stages`, `package_sections`, `package_questions`, `package_options`, `deadline_clocks` | `assessment_attempts`, `section_packets`, `answers`, `final_packets`, `evidence_objects`, `applications`, `audit_events` |
| Interruption, withdrawal, non-proceed (`FS-12`, `MR-039`, `MR-041`, `MR-048`) | `assessment_attempts`, `applications`, `deadline_clocks`, `reservations`, `interview_plans` | `interruption_cases`, `non_proceed_cases`, `non_proceed_targets`, `applications`, `assessment_attempts`, `deadline_clocks`, `timers`, `workflow_tasks`, `outbound_messages`, `audit_events` |
| AI scoring, threshold result, Manager observation (`FS-13`, `MR-043`–`MR-047`) | `final_packets`, `ai_evaluations`, `ai_area_scores`, `package_areas`, `package_stages`, `application_stages`, `applications` | `ai_evaluations`, `ai_area_scores`, `stage_results`, `application_stages`, `applications`, `manager_observations`, `integration_attempts`, `outbound_messages`, `message_attempts`, `audit_events` |
| Live interview coordination and independent scoring (`FS-14`, `MR-019`, `MR-021`, `MR-049`–`MR-053`) | `stage_results`, `applications`, `staff_projections`, `package_areas`, `interview_plans`, `interviewer_assignments`, `interview_schedules` | `interview_plans`, `interviewer_assignments`, `interview_schedules`, `interview_scorecards`, `interview_area_scores`, `interview_evidence`, Docket-backed `evidence_objects`, `integration_attempts`, `interview_results`, `outbound_messages`, `message_attempts`, `workflow_tasks`, `audit_events` |
| Mean score, rank, tie hold, capacity (`FS-15`, `MR-054`, `MR-068`) | `interview_results`, `interview_scorecards`, `interview_area_scores`, `stage_results`, `package_areas`, `package_stages`, `applications`, `openings`, `reservations` | `ranking_runs`, `ranking_entries`, `applications`, `interview_plans` (tie-break only), `audit_events` |
| HR offer preparation, release, delivery (`FS-16`, `MR-056`–`MR-057`) | `ranking_runs`, `ranking_entries`, `interview_results`, `interview_scorecards`, `listing_versions`, `offer_template_versions`, `openings`, `reservations` | `offer_template_versions` (authoring), `offers`, `reservations`, `openings`, `evidence_objects`, `outbound_messages`, `message_attempts`, `applications`, `audit_events` |
| Retention, holds, exports, history (`FS-17`, `MR-070`–`MR-071`) | `policy_versions`, `applications`, `openings`, `evidence_objects`, `legal_holds`, `export_requests`, `deletion_jobs`, `audit_events` | `legal_holds`, `export_requests`, `deletion_jobs`, `evidence_objects`, `integration_attempts`, `audit_events` |
| Reporting, tasks, notifications, recovery, audit (`FS-18`, `MR-072`–`MR-075`) | `openings`, `applications`, `stage_results`, `ranking_entries`, `offers`, `reservations`, `workflow_tasks`, `outbound_messages`, `message_attempts`, `integration_attempts`, `timers`, `audit_events` | `workflow_tasks`, `outbound_messages`, `message_attempts`, `integration_attempts`, `recovery_actions`, `timers`, `audit_events` |
| Deferred signed response, verification, onboarding, fill, employee record (`MR-015`, `MR-058`–`MR-069`, joined part of `MR-070`) | `offers`, `reservations`, `applications`, `openings`, `evidence_objects`, `verification_policy_versions`, `offer_responses`, `verification_cases`, `onboarding_cases`, `employee_records` | `verification_policy_versions`, `offer_responses`, `verification_cases`, `verification_results`, `onboarding_cases`, `onboarding_tasks`, `employee_records`, `employment_documents`, `position_fills`, `offboarding_events`, `reservations`, `openings`, `audit_events` — **future migrations only** |

## 6. TypeORM implementation and migration sequence

The migration is a planned change to the **existing Fastify service**, not a new backend. Add TypeORM and the PostgreSQL driver to `pente_hirescope_be`; create one `DataSource` for schema `app`, typed repositories per domain, and explicit transaction services using a shared `QueryRunner`/manager for each command. No React/Next.js process connects to PostgreSQL. Disable TypeORM schema synchronization in every environment; version SQL migrations and run them through a deploy gate. Test the actual PostgreSQL constraints, not just entity decorators. Keep provider DTOs separate from entities and keep sensitive evidence bytes outside relational rows.

1. **Baseline and inventory:** record existing Prisma migration history and data for `organizations`, `identities`, `memberships`, `membership_roles`, `auth_sessions`, `auth_signin_attempts`, `steward_nonces`, and `steward_event_deliveries`. The installed fragment receiver currently depends on the last two replay tables. Confirm the seven product staff-role mapping because current code exposes `recruiter` and does not implement Reviewer/Approver authority.
2. **Receiver continuity:** map or migrate `steward_nonces` and `steward_event_deliveries` into TypeORM without losing replay protection. Migrate the active Fastify `FragmentStore` to the new repository before retiring Prisma writes. Retain linked-mode auth tables read-only until deliberate archival/retirement; do not make them active fragment sessions.
3. **Foundation and governance:** create `tenants`, staff references, request tables, policy/privacy versions, audit/outbox/integration/recovery tables, evidence metadata, and the composite FK/index conventions. Backfill the single Pente tenant from the verified Steward business ID; never infer it from sample data.
4. **All release domain tables:** migrate package/listing/opening, intake/Docket, assessment/exceptions, interview/ranking, offer/capacity, and retention tables from §4 in a reviewed sequence. Circular current pointers use deferred constraints or are set after child insertion. Add partial indexes, checks, triggers for immutable approved data, and a database test fixture for each invariant.
5. **Application cutover:** preserve the Phase 01 working Steward sign-in/role guard while replacing its replay repository with TypeORM. Phase 03 adds signed fragment forms/actions and private Next.js fragment rendering; subsequent phases add careers/intake, direct authenticated Docket adapters, workers and domain projections. Route all commands through Fastify and TypeORM transactions. Stop Prisma domain/replay writes only after read and replay continuity checks pass; avoid simultaneous writers for the same table. No automatic schema generation in production.
6. **Steward lifecycle reconciliation:** current `business.purged`/`module.disabled` handling deletes only foundation rows. Before recruitment data goes live, define and test the event's effect on permanent listing history, active legal holds, application retention, restricted blobs, and deletion receipts. Do not acknowledge a deletion that did not occur or blindly cascade through held records.

The indexes most likely to require raw SQL migrations are active policy/version pointers, current shortlist/result/rank, one active invitation, one valid attempt, one pending offer/opening, one live task/target, and one active timer generation. Cross-row approvals, package weight totals, scorecard completeness, and capacity are transaction checks backed by constraints/triggers where feasible. Use `EXPLAIN`/indexes for `(tenant_id,status,updated_at)`, application/opening/stage lookups, due timers, outbox retries, and audit by entity/correlation. Encrypt secrets at the service boundary and never persist Steward access tokens or local applicant passwords.

## 7. External contracts, time, privacy, and recovery

| Boundary | Required connected behavior | Safe blocked state |
| --- | --- | --- |
| Steward | Verify signed fragment page/form/event bytes and current member/guest grants; confirm member/role write route, directory reads, task/mail and revocation semantics. | Deny protected command or leave request pending; no local credential substitute. |
| Public careers/intake | Fastify serves candidate-safe active openings and validates approved privacy notice, application window, capacity, guest scope, rate/abuse controls, and CSRF before intake. | No live intake while notice/legal basis or guest trust boundary is unapproved. |
| Docket | Direct Steward-authenticated upload/view/query/restrict APIs for document and screenshot bytes; Docket extraction/embeddings and criteria-pinned candidate-search workflow. Bind run/results to Pente/opening/application/document/version and return source-linked shortlist/facts/confidence. | Upload/view/workflow failures and uncertain or mismatched results stay pending; no second HireScope document store or shortlist engine. |
| AI evaluator | Return permitted version-bound online area scores, rationale, confidence, and evidence references. | Partial/invalid result stays awaiting score; no zero fallback or progression. |
| Email | HR initiates approved invitation/result/offer messages; store per-recipient attempts and actual supported receipt. HR manually sends meeting details and records reference. | `sent` remains unconfirmed without receipt; failure is visible and retryable. No direct Gmail mailbox or Meet API. |
| Evidence stores | Docket owns résumé/work-sample and approved interview screenshots; HireScope owns only approved non-Docket artifacts such as offer bodies. Both expose authenticated access, hashes/status, hold and deletion/restriction proof under their contracts. | No live sensitive collection until its basis/alternative/readers/retention and provider lifecycle APIs are approved. |

Database UTC instants and clock generations govern assessment windows. HR may configure an approved invitation deadline (for example 24 hours), which is distinct from the **fixed 24-hour grievance window after a missed assessment deadline**. A timely grievance, accommodation hold, suspension, withdrawal, or started/submitted attempt blocks no-response cancellation. Only a current timer generation under row lock may close the original application with policy actor/reason; a six-calendar-month retest decision links to a **new** application. Suspended clocks are cancelled with history and only an approved reactivation issues new generations.

Files and restricted applicant evidence use role-specific Fastify checks and direct authenticated Docket view/restrict APIs for Docket-owned bytes; no Steward media relay or browser Docket credential. The intake acknowledgement pins exact approved notice text/version and time. Interview identity evidence needs its approved collection basis and alternative before activation. Permanently retain approved listing/decision history; schedule closed non-joining application evidence for deletion six **calendar months** after closure, subject to holds. Selected/offer-pending evidence remains active. Broad export needs a second Admin. Reports count distinct source IDs and event times, use the same projection policy as details, and never perform a transition.

Workers lease due outbox/timer/deletion rows, use stable idempotency keys, and commit attempt/receipt history. Provider callbacks authenticate and match expected request, tenant, object, version, and correlation. A late callback on a withdrawn or closed application may update integration history but cannot alter its hiring result. A named operator's recovery action records the reason and previous/new attempt. Audit is append-only and records actor or system policy, current authority/assignment, tenant, object/version, action, reason, timestamp, correlation, and outcome. Seeded mockup events are never production evidence.

## 8. Architecture verification and unresolved gates

| Verification group | Connected proof |
| --- | --- |
| Fragment and authority | Steward signed page/form/event verification, nonce replay denial, role revocation, guest/application scope, direct-command denial, and field-level projections. |
| Version/publication | Returned package/listing tasks cannot approve a later version; one final listing approval creates one opening, posting, and Docket criteria handoff. |
| Intake/shortlist | Approved notice and two eligibility answers pinned; same-opening duplicate blocked; wrong-document/tenant Docket result quarantined; every validated eligible applicant appears once on HR's invitation roster. |
| Assessment | Readiness/consent before Start; immutable sections/final packet; invalid AI output stays pending; exact `score > threshold` pass/fail and HR email intent; deadline/grievance/hold races. |
| Interview/rank | Two interviewers × three applicants produce six locked scorecards and three means; panel-area/live thresholds use unrounded values; exact top tie uses weighted online total, remaining tie holds; manual meeting reference has no Meet API call. |
| Offer/capacity | HR acknowledgement precedes release; two concurrent releases cannot make two pending offers or over-reserve; delivery failure does not undo offer/reservation; no fill on send. |
| Retention/recovery | Six-calendar-month due date, active hold blocks deletion, second Admin approves broad export, actual deletion/delivery receipts, stale provider callback and operator retry cannot duplicate transitions. |

The target still depends on approved live privacy text, Steward signed form/guest and grant contracts, Docket/AI score and evidence contracts, ordinary email receipt semantics, approved non-demo score scales/thresholds/weights, interview identity-image policy, restricted storage, and lifecycle purge handling. These are explicit activation gates, not reasons to omit their tables or silently use mockup defaults. The release migration plan must account for every table in §4.1–§4.6, retaining or migrating the two existing replay tables and creating the remaining tables; §4.8 remains a future extension. The detailed specification's `J-01`–`J-22` journeys provide the end-to-end acceptance set.



