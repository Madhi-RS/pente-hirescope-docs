# HireScope mockup gaps against the master feature matrix

Compared on 4 December 2026: [master feature matrix](HireScope_Master_Feature_Matrix.tsv) (75 feature rows) and [Steward mockup](hirescope-steward-mockup.html). **The mockup is the latest vision when the two sources conflict.** Differences in decision authority, panel timing, automatic progression/publication, resume sharing, and position-fill timing are therefore not counted as gaps. This is a **mockup coverage** review, not a claim about the implemented backend. **Missing** means there is no usable mockup flow for the feature; **Partial** means a flow is shown but some non-conflicting information or behavior is still absent. Matrix row numbers use the TSV's feature order. Rows not listed below have no remaining material gap under this comparison rule.

## 1. Organisation setup, access, and governance

| Row | Feature | Coverage gap |
| --- | --- | --- |
| 001 | Authenticate user and establish session | **Missing:** Role switching is a local demo selector; there is no PKCE sign-in, session establishment, refresh, or sign-in refusal flow. |
| 002 | Invite/register a Pente staff member | **Missing:** Organisation Admin has no staff invitation or registration path. |
| 003 | Configure recruitment workflow templates and guardrails | **Missing:** No Organisation Owner role or Owner settings for reusable templates, stage order, defaults, panel rules, or guardrail inheritance. Package editing is per listing. |
| 004 | Configure assessment and interview delivery policy | **Missing:** No Owner-controlled delivery, consent, audio, retry, accommodation, or panel policy screen with versioned inheritance. |
| 005 | Enforce Pente workspace isolation | **Partial:** Pente is shown and some views filter by demo role, but there is no authenticated tenant binding, denied-access state, or denial audit flow. |
| 006 | Synchronize organisation roles | **Missing:** Roles are hard-coded demo choices; Organisation Owner is absent and no Steward role-sync/revocation behavior is shown. |
| 007 | Read staff, units, and reporting lines | **Missing:** Names, departments, and reporting lines are typed or seeded; there is no current staff/unit/reporting-line directory lookup for assignments. |
| 008 | Maintain Pente member lifecycle | **Missing:** No active/inactive member list or reasoned deactivation and reinstatement flow. |
| 009 | Approve or revoke recruitment role access | **Missing:** No HR/Hiring Manager access requests, access decision record, revocation, or resulting scope change. |
| 010 | Assign or revoke Hiring Reviewer and Hiring Approver roles | **Missing:** Listing reviewer/approver selection exists, but no organisation role grant/revoke flow with reason and no-self-assignment check. |
| 011 | Configure retention, legal hold, and audit policy | **Missing:** No retention schedule, legal-hold controls, or hold-overrides-deletion configuration. |

## 2. Requisition and hiring-plan approval

| Row | Feature | Coverage gap |
| --- | --- | --- |
| 015 | Configure role-specific background-verification policy | **Missing:** No per-role required/optional verification setting, permitted scope, consent wording, approval, or pinned policy version. |

## 3. Applicant discovery and application intake

| Row | Feature | Coverage gap |
| --- | --- | --- |
| 025 | Create or select applicant workspace context | **Partial:** The mockup now states that HireScope staff upload profiles and resumes to Docket and receive matching profiles after an approved listing triggers screening. This is not connected; the local demo still uses one applicant identity, with no identity-bound separation of profile, application, and employee membership. |
| 026 | Submit application and resume | **Partial:** Candidate details and eligibility answers are collected, but the resume is a Docket reference/text explanation; there is no actual resume/document submission, application consent, or visibly pinned intake-form version. |
| 027 | Extract relevant resume facts | **Missing:** Docket extraction and RAG are described, but no extracted facts, source references, or advisory review display is shown. |
| 028 | Detect/resolve duplicate candidate/application | **Partial:** Exact applicant/email duplicates for the same job are blocked, and a planned duplicate-review flow is stated. There is no working possible-duplicate queue, cross-application detection, Reviewer resolution, or preserved merge decision. |

## 4. Pre-screen, assessment access, and exceptions

| Row | Feature | Coverage gap |
| --- | --- | --- |
| 029 | Create AI relevance summary | **Missing:** No criteria-linked advisory AI relevance summary or flags are generated for submitted applicant evidence. |
| 031 | Issue assessment invitation | **Partial:** A local candidate message and deadline are created after shortlisting; the invitation does not show a start time, duration, full instructions, pinned version, or delivery state. |
| 032 | Capture readiness, permissions, and consent | **Partial:** Connection readiness and consent are captured for the online assessment; live-interview camera/microphone readiness and related permissions are not. |
| 033 | Request and decide accommodation | **Partial:** The candidate can request an accommodation and HR can decide it, but there is no role-limited display of sensitive request details or structured handoff of only necessary instructions to an interviewer. |
| 034 | Treat an unattempted assessment as automatic cancellation | **Partial:** Deadline plus 24-hour grievance logic exists, but Owner-configured policy, a mandatory structured reason code, and the suspension guard are not fully represented. |
| 036 | Decide retest eligibility after timely grievance | **Partial:** HR can approve or decline and record a retest date, but the later application is not linked to the prior grievance or checked against the eligibility date. |

## 5. Assessment delivery, submission, and grievances

| Row | Feature | Coverage gap |
| --- | --- | --- |
| 037 | Start configured assessment attempt | **Partial:** The applicant can start a versioned five-question MCQ attempt; configured work samples, reading/spoken items, structured questions, section timing, and retry limits are not delivered. |
| 038 | Submit text/media response | **Missing:** The applicant submission UI accepts MCQ choices only; no text/audio/media answer capture, media versions, or permitted re-record flow. |
| 040 | Flag possible scripted delivery | **Partial:** A seeded/demo advisory flag can be raised manually; there is no speech-baseline comparison, accommodation exemption, or evidence-based low-confidence review path. |
| 041 | Candidate withdrawal | **Partial:** A reasoned withdrawal closes the local application, but cancellation of in-flight AI work and post-submission evidence handling are not shown. |

## 6. Evidence review, progression, and Hiring Manager input

| Row | Feature | Coverage gap |
| --- | --- | --- |
| 044 | Score configured evidence with rationale | **Missing:** MCQ answer-key scoring exists, but no area-level, evidence-pinned advisory AI scores or low-confidence indicators against an approved version. |
| 047 | Read released applicant evidence and add a separate comment | **Missing:** Hiring Manager can see stage summaries, but no post-decision released evidence view or separate Manager observation workflow is presented in the active candidate screen. |
| 048 | Cancel or decide not to proceed with a candidate | **Partial:** Per-candidate Reviewer recommendation and Approver approval are previewed; there is no obsolete-role bulk path, full downstream task cancellation, or batch decision record. |

## 7. Live interview coordination and evaluation

| Row | Feature | Coverage gap |
| --- | --- | --- |
| 049 | Schedule live interview | **Partial:** HR records time, panel, coordinator, and instructions; there is no explicit modality control or applicant schedule-message delivery state. |
| 050 | Expose assignment-scoped brief | **Partial:** The interviewer sees the assigned application, time, panel, and scoring criteria, but prior applicant-visible HR messages are not included in the brief. |

## 8. Selection, verification, and offer management

| Row | Feature | Coverage gap |
| --- | --- | --- |
| 055 | Approve budget and senior role before offer drafting | **Missing:** No budget amount, senior-role marker, or blocking pre-offer approval. The offer screen mentions a budget gate but does not enforce one. |
| 056 | Create candidate-specific offer | **Partial:** Compensation, joining date, and terms can be drafted and reviewed; drafting is not blocked by pre-offer budget/senior approval, and structured department, manager, employment type, location, and template/version terms are incomplete. |
| 057 | Send/track offer communication | **Partial:** A local offer release/message is recorded; no actual delivery, delivery receipt, or failure state is shown. |
| 058 | Record accepted, declined, cancelled, or expired offer | **Partial:** Acceptance, decline, and expiry are simulated; there is no separate authorised offer-cancellation action. The offer screen says any required verification must clear before onboarding, but acceptance starts onboarding immediately. |
| 059 | Create post-acceptance background/reference verification case | **Missing:** No post-acceptance consent, provider case, permitted-data handoff, refusal decision, or case link to offer/application. |
| 060 | Review verification outcome and record authorised action | **Missing:** No provider result, Reviewer recommendation, Approver action, exception, or approved applicant communication. |

## 9. Onboarding handoff and coordination

| Row | Feature | Coverage gap |
| --- | --- | --- |
| 061 | Create onboarding case after verification clearance | **Partial:** The mockup mentions clearance for any required verification, but there is no clearance gate before onboarding starts, single onboarding case record, or external onboarding reference. |
| 062 | Track onboarding tasks, owners, and exceptions | **Missing:** No HR/IT/account task list, owner, due date, task status, note, or exception workflow. |
| 063 | Coordinate secure employee-account activation | **Missing:** No identity provisioning request or secure activation notice. |
| 064 | Record completed, failed, or cancelled onboarding | **Partial:** HR can mark onboarding complete, but there is no failure/cancellation action or recorded reason. |

## 10. Employee record creation and maintenance

| Row | Feature | Coverage gap |
| --- | --- | --- |
| 065 | Create employment record from completed onboarding | **Missing:** No permanent employee-record creation after verified onboarding. |
| 066 | Maintain limited employment profile | **Missing:** No scoped HR employment-profile view/edit/history. |
| 067 | Maintain employment document references | **Missing:** No employee-profile document references or document history. |

## 11. Position fulfilment, closure, and record retention

| Row | Feature | Coverage gap |
| --- | --- | --- |
| 070 | Retain, export, legal-hold, and delete records | **Missing:** No retention execution, authorised export, legal-hold override, or scheduled deletion flow. |
| 071 | Apply historical access rules after manual opening closure | **Missing:** Closed records remain in broad role views; no matrix-specific historical access restrictions or interviewer access removal. |

## 12. Reporting, workflow operations, and audit

| Row | Feature | Coverage gap |
| --- | --- | --- |
| 072 | Report funnel, SLA, headcount, and workflow health | **Partial:** Overview counts, simple stage counts, and some SLA labels exist; no consolidated funnel/drop-off, delivery failures, or staffing/workflow-health report. |
| 073 | Deliver/retry workflow notifications | **Missing:** Notices are explicitly local previews; there is no atomic outbox, send result, failed-delivery state, or retry flow. |
| 074 | Monitor AI, calendar, and external service failures | **Missing:** No service-health, failure, retry, or safe human-action dashboard. |
| 075 | Audit sensitive access and business transitions | **Partial:** Local activity records actor, role, object and time; they do not capture authenticated authority, tenant, access denials, correlation IDs, outcomes, or an append-only audit service. |

