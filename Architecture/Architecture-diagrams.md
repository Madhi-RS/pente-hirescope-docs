# HireScope — Architecture Diagrams

**Source:** [Architecture.md](./Architecture.md), version 2.1, 8 December 2026.  
**Status:** Target design; these diagrams do not claim the workflows or TypeORM schema are implemented.  
**Scope:** First release through HR offer release and delivery tracking. Section 10 is a deferred extension.

These diagrams are a visual index to the architecture. `Architecture.md` remains the authority for column definitions, exact constraints, role permissions, and workflow read/write mappings. In the data diagrams, every release domain table belongs to the `app` schema and, unless noted, has `id uuid` as primary key plus `tenant_id uuid` and a composite tenant-scoped foreign key to its parent. Lines show the main relationship or state dependency; they do not replace the full foreign-key catalog.

## 1. Runtime boundaries

```mermaid
flowchart LR
  staff[Staff] --> steward[Steward sign-in and shell<br/>identity, current roles, directory, tasks, mail]
  guest[Applicant] --> public[Next.js public careers]
  steward -->|signed page / form / event| api[Existing Fastify service<br/>fragment gateway + domain commands]
  api -->|safe projection + short-lived render token| renderer[Next.js fragment renderer]
  renderer -->|body-only HTML + approved assets| api
  api -->|fragment response| steward
  public -->|public read / protected intake| api
  api --> db[(PostgreSQL<br/>TypeORM + reviewed SQL migrations)]
  api --> objects[(HireScope restricted store<br/>offer/non-Docket artifacts)]
  api <-->|verified contracts| steward
  api <-->|direct Steward-authenticated API<br/>documents, images, view/query, workflow/results| docket[Docket storage<br/>extraction, embeddings, shortlist]
  api <-->|online score result| ai[AI evaluator]
  workers[Fastify-side workers] <--> db
  workers <--> steward
  workers <--> docket
  workers <--> ai
```

**Phase 01 establishes the working Steward sign-in, current-role guard and deny-by-default entry before domain work.** Fastify is the only recruitment command and database boundary. Next.js renders the fragment and public careers UI; it does not directly access PostgreSQL or decide hiring transitions. Steward remains the source of identity and current grants. Public careers browsing is the anonymous read-only exception; application submission and later actions use a confirmed applicant/guest scope. Docket API calls go directly to Docket with Steward-backed authentication; document/image bytes do not traverse Steward. The workers dispatch outbound intents, timers, provider retries, exports, and deletion under the same domain rules.

## 2. Signed fragment and command path

```mermaid
sequenceDiagram
  actor Staff
  participant Steward
  participant Fastify
  participant Next as Next.js renderer
  participant DB as PostgreSQL
  Staff->>Steward: Sign in, then open HireScope page
  Steward->>Fastify: Signed page envelope
  Fastify->>Fastify: Verify exact bytes, nonce, tenant, grant, assignment
  Fastify->>DB: Read role-filtered projection
  DB-->>Fastify: Authorized data
  Fastify->>Next: Projection + short-lived render token
  Next-->>Fastify: Body-only fragment
  Fastify-->>Steward: Fragment response
  Steward-->>Staff: Mounted page
  Staff->>Steward: Submit form/action
  Steward->>Fastify: Signed action envelope
  Fastify->>Fastify: Recheck scope, state, version, policy
  Fastify->>DB: Commit transition + audit + outbound intent
  DB-->>Fastify: New state/version
  Fastify-->>Steward: Fresh fragment/result
```

Phase 01 proves sign-in, current roles, role-filtered entry, and denied access against the installed Steward contract. Phase 03 adds the full fragment renderer and domain-specific scope on that foundation. Guest invitations and protected intake have their own scoped Fastify boundary. A browser role label or timer is advisory; the command transaction checks the current authority and clock generation. Replay records are retained during the planned Prisma-to-TypeORM cutover.

## 3. End-to-end recruitment workflow

```mermaid
flowchart TD
  package[Package version<br/>draft → review → approved] --> listing[Listing version<br/>draft → review → approved]
  listing --> opening[Publish opening + posting<br/>handoff approved criteria to Docket]
  opening --> intake[Applicant submits two eligibility answers,<br/>privacy acknowledgement, résumé]
  intake --> saved[HireScope stores form/application;<br/>Docket stores résumé and extracts/embeds]
  saved --> docket[Docket candidate-search workflow<br/>returns source-bound eligible shortlist]
  docket -->|validated eligible| roster[HR invite-all roster]
  docket -->|uncertain / mismatched| pending[Pending exception<br/>no automatic rejection or invitation]
  roster --> invite[HR sends invitation<br/>configured assessment deadline]
  invite --> ready[Applicant opens link<br/>readiness + consent]
  ready --> assess[Online stages, sections,<br/>questions, locked submission]
  assess --> ai[AI scores configured areas]
  ai -->|incomplete / invalid| scorepending[Awaiting score]
  ai -->|complete| threshold{Unrounded score strictly<br/>above each required threshold?}
  threshold -->|no| failed[Online failed<br/>HR result email]
  threshold -->|yes| passed[Online passed<br/>HR result email]
  passed --> schedule[HR manually arranges live interview<br/>and sends date/time/link]
  schedule --> scorecards[Assigned interviewers<br/>submit independent scorecards]
  scorecards --> ranking[System averages scores,<br/>checks thresholds, ranks eligible candidates]
  ranking -->|unique top| offerready[Top candidate offer-ready]
  ranking -->|tie survives online tie-break| tiehold[Hold for structured<br/>tie-break interview]
  offerready --> hr[HR reviews scorecards/comments<br/>and releases offer]
  hr --> reservation[Reserve one position<br/>create outbound intent]
  reservation --> delivery[Send and track delivery]
```

Routine shortlist, online progression, and ranking have no per-applicant Reviewer/Approver gate. Package/listing approval and specified lifecycle or exception decisions retain separate Reviewer and Approver actors. HR manually supplies any remote meeting link; no Meet integration or direct Gmail mailbox access is designed.

## 4. Assessment, deadlines, and exception states

```mermaid
flowchart LR
  invited[Invitation sent] --> ready[Readiness checks<br/>and affirmative consent]
  ready --> attempt[Attempt in progress]
  attempt --> sections[Section packets locked]
  sections --> final[Final packet immutable]
  final --> awaiting[Awaiting AI score]
  awaiting -->|complete matching scores| result{Strict score > threshold}
  result -->|yes| pass[Passed]
  result -->|no| fail[Failed]
  awaiting -->|invalid / partial| awaiting
  invited -->|missed deadline| grievance[Fixed 24-hour grievance window]
  grievance -->|timely grievance| hold[Hold and decision]
  grievance -->|no attempt / grievance / hold| cancel[Policy cancellation]
  hold -->|approved retest| newapp[New linked application<br/>after eligibility date]
  attempt -->|interruption| interruption[Interruption case<br/>preserve prior attempt]
  interruption -->|approved remedy| attempt
```

The invitation deadline is configurable; the grievance window after a missed assessment deadline is fixed at 24 hours. Accommodation, suspension, withdrawal, a started attempt, or a timely grievance blocks the no-response cancellation rule. Holds preserve evidence and prior state; a retest creates a linked new application. A late provider callback cannot reopen a terminal application.

## 5. Interview scoring, tie handling, and offer release

```mermaid
flowchart TD
  plan[HR interview plan and manual schedule] --> assignments[Assigned interviewers]
  assignments --> cards[Each interviewer submits and locks<br/>all configured area scores]
  cards --> individual[Interviewer score = sum of<br/>area score × area weight / 100]
  individual --> mean[Applicant live score = sum of<br/>interviewer scores / interviewer count]
  cards --> area[Panel-area score = mean of<br/>interviewers' score for that area]
  mean --> eligible{Live score and required<br/>panel areas exceed thresholds?}
  area --> eligible
  eligible -->|no| ineligible[Not eligible for offer ranking]
  eligible -->|yes| rank[Rank eligible applicants<br/>on unrounded live score]
  rank -->|unique top| top[System marks top candidate offer-ready]
  rank -->|exact top live tie| online[Compare approved weighted<br/>online totals]
  online -->|unique top| top
  online -->|still tied| tie[Hold for HR-arranged<br/>structured tie-break interview]
  top --> review[HR reviews locked scorecards<br/>and interviewer comments]
  review --> release[HR releases offer]
  release --> reserve[Atomic one-position reservation<br/>+ audit + outbound intent]
  reserve --> receipt[Delivery attempt and receipt tracked]
```

With two assigned interviewers, the live score is `(I₁ + I₂) / 2`; with three it is `(I₁ + I₂ + I₃) / 3`. Three applicants and two interviewers yield six locked scorecards and three applicant means. Use unrounded values for threshold and tie decisions. An exact remaining tie is held; application time or ID is not a tie-breaker. Sending an offer does not fill a position.

## 6. Data relationships: identity, governance, package, and opening

```mermaid
erDiagram
  tenants ||--o{ staff_projections : scopes
  tenants ||--o{ policy_versions : owns
  tenants ||--o{ privacy_notice_versions : owns
  staff_projections ||--o{ member_requests : requests
  staff_projections ||--o{ role_requests : requests
  applications ||--o{ guest_grants : scopes
  steward_nonces {
    string nonce PK
    timestamptz expiry
  }
  steward_event_deliveries {
    string event_id PK
    boolean processed
  }
  tenants {
    uuid id PK
    string steward_business_id UK
  }
  staff_projections {
    uuid id PK
    uuid tenant_id FK
    string steward_person_id UK
  }
  policy_versions {
    uuid id PK
    uuid tenant_id FK
    string type
    int version
  }
  privacy_notice_versions {
    uuid id PK
    uuid tenant_id FK
    int version
  }
```

The two existing Steward replay tables keep their SDK keys and are the exceptions to the tenant-key convention. `staff_projections` is a revocable reference cache; current Steward grants still govern access. Member and role requests take effect only after Steward confirms the change.

```mermaid
erDiagram
  staff_projections ||--o{ package_families : creates
  package_families ||--o{ package_versions : versions
  policy_versions ||--o{ package_versions : pins
  package_versions ||--o{ package_stages : defines
  package_stages ||--o{ package_sections : contains
  package_sections ||--o{ package_questions : contains
  package_questions ||--o{ package_options : offers
  package_stages ||--o{ package_areas : scores
  package_sections o|--o{ package_areas : optionally_scopes
  package_versions ||--o| package_reviews : reviewed_by
  staff_projections ||--o{ listings : creates
  listings ||--o{ listing_versions : versions
  package_versions ||--o{ listing_versions : selected_by
  listing_versions ||--o| listing_reviews : reviewed_by
  listings ||--o| openings : publishes
  listing_versions ||--o{ openings : pins
  openings ||--o{ posting_versions : presents
  openings ||--o{ lifecycle_requests : changes
  openings ||--o{ docket_criteria_handoffs : sends_criteria
```

Package and listing decisions pin exact immutable versions. Stages have ordered online/live modes; online stages contain sections, questions, and options. Online criteria and live score areas are versioned in `package_areas`. Stage weights and live-area weights must total 100 at approval. One final listing approval creates one opening, posting, and Docket criteria handoff. Posting edits are limited to the HR fields listed in the source architecture.

## 7. Data relationships: intake, Docket, and online assessment

```mermaid
erDiagram
  applicant_profiles ||--o{ applications : submits
  openings ||--o{ applications : receives
  listing_versions ||--o{ applications : pins
  package_versions ||--o{ applications : pins
  applications ||--o{ eligibility_answers : answers
  applications ||--o| privacy_acknowledgements : acknowledges
  privacy_notice_versions ||--o{ privacy_acknowledgements : displayed_as
  applications ||--o{ application_documents : references
  evidence_objects ||--o{ application_documents : docket_metadata
  applications ||--o{ duplicate_reviews : checks
  openings ||--o{ docket_requests : searches
  docket_criteria_handoffs ||--o{ docket_requests : configures
  applications ||--o{ docket_facts : described_by
  application_documents ||--o{ docket_facts : sourced_from
  docket_requests ||--o{ docket_facts : returns
  docket_facts ||--o{ docket_corrections : corrected_by
  docket_requests ||--o{ shortlist_results : supports
  application_documents ||--o{ shortlist_results : sourced_from
  applications ||--o{ shortlist_results : receives
  openings ||--o{ docket_criteria_handoffs : sends
```

An application is unique for an opening and approved identity key. Exactly two eligibility answers and one approved-notice acknowledgement are required before submission. HireScope stores form fields and Docket document references, not résumé bytes. Docket stores/extracts/embeds the upload and its triggered candidate-search workflow returns candidates; workflow requests/results bind opening, criteria version, application, document and correlation. Only a validated eligible `shortlist_results` row enters HR's invite-all roster; uncertainty remains pending.

```mermaid
erDiagram
  applications ||--o{ application_stages : follows
  package_stages ||--o{ application_stages : instantiates
  application_stages ||--o{ invitations : invites
  guest_grants ||--o{ invitations : grants_access
  application_stages ||--o{ readiness_events : checks
  application_stages ||--o{ accommodation_cases : may_hold
  application_stages ||--o{ deadline_clocks : times
  invitations ||--o{ deadline_clocks : starts
  deadline_clocks ||--o{ timers : schedules
  application_stages ||--o{ assessment_attempts : attempts
  assessment_attempts ||--o{ section_packets : locks
  package_sections ||--o{ section_packets : defines
  section_packets ||--o{ answers : contains
  package_questions ||--o{ answers : defines
  assessment_attempts ||--o| final_packets : finalizes
  final_packets ||--o{ ai_evaluations : evaluated_by
  ai_evaluations ||--o{ ai_area_scores : scores
  package_areas ||--o{ ai_area_scores : defines
  application_stages ||--o{ stage_results : decides
  ai_evaluations ||--o{ stage_results : supports
  assessment_attempts ||--o{ interruption_cases : may_interrupt
  deadline_clocks ||--o{ grievances : missed_deadline
  applications ||--o{ grievances : raises
  openings ||--o{ non_proceed_cases : requests
  non_proceed_cases ||--o{ non_proceed_targets : applies_to
  applications ||--o{ non_proceed_targets : targeted
  applications ||--o{ manager_observations : observed_by
```

One active invitation, one valid attempt, and one current result per stage are enforced with partial unique indexes. Section and final packets are immutable after lock. AI scores must match the pinned package and include all required areas before a stage result is written. The result uses strict `score > threshold`; neither a missing score nor low confidence becomes zero. Exceptions retain their own decisions and history.

## 8. Data relationships: interview, ranking, offer, and capacity

```mermaid
erDiagram
  application_stages ||--o{ interview_plans : live_stage
  applications ||--o{ interview_plans : interviews
  interview_plans ||--o{ interviewer_assignments : assigns
  staff_projections ||--o{ interviewer_assignments : interviewer
  interview_plans ||--o{ interview_schedules : schedules
  interview_plans ||--o{ interview_scorecards : receives
  interviewer_assignments ||--o| interview_scorecards : submits
  interview_scorecards ||--o{ interview_area_scores : contains
  package_areas ||--o{ interview_area_scores : defines
  interview_plans ||--o{ interview_evidence : requires
  evidence_objects ||--o{ interview_evidence : docket_metadata
  interview_plans ||--o{ interview_results : calculates
  openings ||--o{ ranking_runs : ranks
  ranking_runs ||--o{ ranking_entries : contains
  applications ||--o{ ranking_entries : ranked
  interview_results ||--o{ ranking_entries : supports
  ranking_entries ||--o| offers : selects
  applications ||--o{ offers : receives
  offer_template_versions ||--o{ offers : renders
  openings ||--o{ offers : releases
  offers ||--o| reservations : reserves
  openings ||--o{ reservations : capacity
```

Each assigned interviewer submits one valid locked scorecard for a plan, with every configured area present. Interview screenshot bytes reside in Docket; `interview_evidence` and `evidence_objects` retain provider references and access/validation state. `interview_results` records the unrounded panel means and threshold comparisons. A final ranking run has one offer-ready top entry; an unresolved exact tie remains `held_tie`. HR's release transaction creates the offer, one active reservation, audit event, and outbound intent while locking opening capacity. The release invariant is `reserved_count + filled_count ≤ target_count`; first-release offer delivery does not increment `filled_count`.

## 9. Data relationships: tasks, delivery, audit, and retention

```mermaid
erDiagram
  audit_events ||--o{ outbound_messages : transition_intent
  outbound_messages ||--o{ message_attempts : delivery_history
  staff_projections ||--o{ workflow_tasks : assigned_to
  docket_requests ||--o{ integration_attempts : provider_attempt
  ai_evaluations ||--o{ integration_attempts : provider_attempt
  outbound_messages ||--o{ integration_attempts : provider_attempt
  deadline_clocks ||--o{ timers : due_clock
  applications ||--o{ legal_holds : held_scope
  openings ||--o{ legal_holds : held_scope
  evidence_objects ||--o{ legal_holds : held_scope
  applications ||--o{ deletion_jobs : retention_target
  evidence_objects ||--o{ deletion_jobs : retention_target
  staff_projections ||--o{ export_requests : requests
  evidence_objects o|--o{ export_requests : artifact
  integration_attempts o|--o{ recovery_actions : retries
  message_attempts o|--o{ recovery_actions : retries
  timers o|--o{ recovery_actions : retries
  deletion_jobs o|--o{ recovery_actions : retries
  export_requests o|--o{ recovery_actions : retries
```

Typed-target tables such as `workflow_tasks`, `integration_attempts`, `timers`, `legal_holds`, and `recovery_actions` have exactly one applicable target per row; this diagram shows representative edges. Each business transition commits its `audit_events` row and outbound intent atomically. Message attempts and receipts are separate, append-only delivery evidence. A six-calendar-month deletion due date for a closed non-joining application is blocked by an active legal hold. Broad exports require a second Admin.

## 10. Deferred post-offer extension

The following relationships are planned only. They are **not** first-release migrations or acceptance claims.

```mermaid
erDiagram
  offers ||--o| offer_responses : receives
  offer_responses ||--o| verification_cases : accepted_offer
  verification_policy_versions ||--o{ verification_cases : governs
  verification_cases ||--o{ verification_results : produces
  verification_cases ||--o| onboarding_cases : cleared_case
  onboarding_cases ||--o{ onboarding_tasks : tracks
  onboarding_cases ||--o| employee_records : joins
  employee_records ||--o{ employment_documents : holds
  evidence_objects ||--o{ employment_documents : stores
  onboarding_cases ||--o| position_fills : verifies_fill
  openings ||--o{ position_fills : fills
  reservations ||--o| position_fills : converts
  employee_records ||--o{ offboarding_events : ends_employment
```

Signed offer response, verification, onboarding, employee record, position fill, and offboarding depend on later provider and legal contracts. Position fill follows verified onboarding completion, not offer send.

## 11. Workflow-to-diagram index

| Workflows in `Architecture.md` | Diagram sections |
| --- | --- |
| `FS-01`–`FS-03`: Steward access, member/role governance, policy | 1, 2, 6, 9 |
| `FS-04`–`FS-06`: package, listing, opening lifecycle | 3, 6, 9 |
| `FS-07`–`FS-08`: careers, intake, Docket shortlist, invite-all | 3, 7 |
| `FS-09`–`FS-13`: readiness, deadlines, attempts, exceptions, AI scoring | 3, 4, 7, 9 |
| `FS-14`–`FS-16`: interview, rank, offer | 3, 5, 8, 9 |
| `FS-17`–`FS-18`: retention, reporting, tasks, notification, recovery | 9 |
| Deferred `MR-015`, `MR-058`–`MR-069`, joined part of `MR-070` | 10 |

