# HireScope mockup feature gaps — v3

Compared on 7 December 2026: [master feature matrix](HireScope_Master_Feature_Matrix.tsv) (75 feature rows) against the updated [Steward mockup](hirescope-steward-mockup.html). The earlier [v1](HireScope_Mockup_Feature_Gaps.md) and [v2](HireScope_Mockup_Feature_Gaps_v2.md) reviews remain unchanged. Row numbers follow the matrix's feature order.

The mockup is the latest planned behavior when it conflicts with the matrix. Existing employees receive recruitment roles through their employment records under one login; only new Organisation Admins and applicants need the shown invitation paths. This review does not request a senior-role offer gate, a separate offer approval, HireScope-run Docket screening, live-interview questions in the package, audio/video assessment in this release, in-product HR email, or HireScope-managed onboarding tasks. **Missing** means no usable mockup flow is present. **Partial** means a local flow, field, or statement exists but a non-conflicting part of the feature is absent. These are mockup and integration gaps, not verified backend defects. Rows omitted below are covered at mockup level or superseded by that latest plan. No live Steward or mail API is called.

## 1. Organisation setup, access, and governance

| Row | Feature | Remaining gap |
| --- | --- | --- |
| 001 | Authenticate user and establish session | **Partial:** The mockup has named employee and invited-guest sign-in, email refusal, a local session, and a right-side role switch. Steward PKCE, refresh/expiry, and server-side session validation are not connected. |
| 002 | Invite/register a Pente staff member | **Partial:** The Owner reaches Settings → Members and previews an Organisation Admin invitation; Admin assigns recruitment roles to existing employees from their employment records. Actual Steward invitation, activation, and membership sync are not connected. |
| 003 | Configure recruitment workflow templates and guardrails | **Partial:** The Owner has versioned workflow policy settings and listing packages retain stages, weights, and fair-pack fields. Reusable assessment templates, inherited defaults, and enforcement of every guardrail across decisions are not shown. |
| 004 | Configure assessment and interview delivery policy | **Partial:** The Owner has a delivery-policy screen for attempts, timing, panel, readiness, and grievance settings. Package inheritance and enforcement of every organization-wide limit are not shown. |
| 005 | Enforce Pente workspace isolation | **Partial:** Local role and assignment checks filter some views, but there is no authenticated tenant binding, cross-context denial state, or denial audit. |
| 006 | Synchronize organisation roles | **Partial:** Existing employee records hold multiple assigned roles under one login, including Owner and Admin, and the member can switch roles. Steward role sync, refresh, and revocation are not connected. |
| 007 | Read staff, units, and reporting lines | **Partial:** Sample employment records, member cards, departments, and reporting lines can be inspected. There is no scoped live Steward staff/unit/reporting-line lookup. |
| 008 | Maintain Pente member lifecycle | **Partial:** Settings → Members shows active sample members and assigned roles. Reasoned deactivation/reinstatement and live membership updates are absent. |
| 009 | Approve or revoke recruitment role access | **Partial:** Admin can assign or remove recruitment roles on an existing employment record, changing its local role switch. Access requests, recorded decisions/reasons, and server-side revocation are absent. |
| 010 | Assign or revoke Hiring Reviewer and Hiring Approver roles | **Partial:** Admin can assign Reviewer and Approver roles on an employee record, and listings identify people for those roles. Grant/revoke reasons, no-self-assignment checks, and live Steward role sync are absent. |
| 011 | Configure retention, legal hold, and audit policy | **Partial:** The Owner can preview versioned retention/audit policy and legal holds. Connected hold enforcement, authorised export, and deletion scheduling are absent. |
| 012 | Define human review and AI decision boundaries | **Partial:** The page describes Reviewer, Approver, HR, and advisory-AI boundaries, and some local role checks exist. There are no live Steward task/correlation IDs or consistently enforced separation-of-duties and conflict checks across applicant decisions. |

## 2. Requisition and hiring-plan approval

| Row | Feature | Remaining gap |
| --- | --- | --- |
| 014 | Generate/edit assessment and interview configuration | **Partial:** Structured stages, sections, prompts, timing, attempts, modalities, fair-pack fields, and interview-area weights are editable. AI draft generation and enforceable inherited Owner guardrails are not shown. |
| 016 | Submit requisition for Hiring Reviewer review | **Partial:** The submitted version locks and return/resubmission history is retained, but the reviewer notification and assignment are local previews without a live Steward task reference. |
| 023 | Request suspension, reactivation, or closure | **Partial:** The lifecycle request and decision flow is shown, and automatic no-response cancellation skips suspended openings. The clock is not shifted on reactivation, so an expired assessment/grievance window can become due immediately; held downstream Steward tasks are not represented. |

## 3. Applicant discovery and application intake

| Row | Feature | Remaining gap |
| --- | --- | --- |
| 025 | Create or select applicant workspace context | **Partial:** HR can invite a Docket-shortlisted applicant through a sample Steward Clients and sharing path; the guest sees only the HireScope project and their own application. The guest context is local, without authenticated separation or a live Docket identity binding. |
| 026 | Submit application and resume | **Partial:** The application form collects candidate details and eligibility answers, but records a resume reference rather than a Docket upload/API result; application consent and a visible pinned intake-form version are absent. |
| 027 | Extract relevant resume facts | **Missing:** Docket processing is described, but the mockup does not display extracted role-relevant facts, source references, confidence, or human review of those facts. |
| 028 | Detect/resolve duplicate candidate/application | **Partial:** Exact same-job duplicates are blocked and possible-duplicate review is stated. There is no cross-application queue, Reviewer resolution, or retained link/merge decision. |

## 4. Pre-screen, assessment access, and exceptions

| Row | Feature | Remaining gap |
| --- | --- | --- |
| 031 | Issue assessment invitation | **Partial:** HR has a Clients and sharing guest-invite flow and an assessment email preview with start, deadline, duration, instructions, guest link, and package version. Sending, receipt/failure, and retry remain local previews. |
| 032 | Capture readiness, permissions, and consent | **Partial:** Package-controlled connection/camera/microphone/consent checkboxes appear before each stage. They do not perform an actual device, browser-permission, or connection check. |
| 033 | Request and decide accommodation | **Partial:** Requests, holds, a decision, and an interviewer-only instruction are previewed. Sensitive request details are not consistently projected by the matrix's least-privilege roles, and no live decision-task handoff exists. |
| 034 | Treat an unattempted assessment as automatic cancellation | **Partial:** The deadline, reason code, suspension guard, and Owner-configurable grievance window exist locally. There is no durable deadline job or delivery outbox. |

## 5. Assessment delivery, submission, and grievances

| Row | Feature | Remaining gap |
| --- | --- | --- |
| 039 | Record technical interruption and grievance | **Partial:** The applicant can report an interruption and the attempt is held locally. The required Reviewer recommendation, Approver decision, and linked Steward task history for a replacement attempt are not shown as an executable flow. |
| 041 | Candidate withdrawal | **Partial:** Withdrawal captures a reason, closes the application, cancels pending AI work, and preserves evidence for retention. Open Steward review/approval tasks are not cancelled through a connected task flow. |

## 6. Evidence review, progression, and Hiring Manager input

| Row | Feature | Remaining gap |
| --- | --- | --- |
| 044 | Score configured evidence with rationale | **Partial:** The submitted answer packet has evidence references and a local form for area scores, rationale, and confidence. No AI evaluator actually produces or retries the advisory result. |
| 045 | Confirm or override AI evidence | **Partial:** The Approver can confirm progression or request follow-up after a Reviewer-entered advisory preview. There is no per-area human confirmation/override with separate, retained rationale. |
| 046 | Advance, hold, reject, or invite next stage | **Partial:** Local progression/follow-up and applicant status exist. A separate confidential Reviewer recommendation, one decision note, and delivery-failure handling are not consistently captured for each stage transition. |
| 047 | Read released applicant evidence and add a separate comment | **Partial:** After a decision, the assigned Hiring Manager can see released evidence and save a separate observation. Re-saving overwrites that observation; immutable comment history and server-side denial of confidential notes are not shown. |
| 048 | Cancel or decide not to proceed with a candidate | **Partial:** A reasoned per-candidate recommendation/approval and application closure are previewed. Pending Steward tasks and notification outbox entries are not cancelled or correlated with the closed application. The matrix's bulk obsolete-role path is superseded by the mockup's per-candidate approach. |

## 7. Live interview coordination and evaluation

| Row | Feature | Remaining gap |
| --- | --- | --- |
| 050 | Expose assignment-scoped brief | **Partial:** The interviewer receives assigned applications, schedule, job information, Docket resume context, and category weights without prior scores/comments. Prior applicant-visible HR schedule/instruction messages are not included in the brief. |
| 053 | Replace missing evaluator or create authorised retake | **Partial:** HR can mark a missing interviewer and create a new attempt with prior marks/evidence in local history. The Reviewer recommendation, Approver authorisation, and explicit valid-attempt gate are not shown. |

## 8. Selection, verification, and offer management

| Row | Feature | Remaining gap |
| --- | --- | --- |
| 057 | Send/track offer communication | **Partial:** HR prepares a candidate-specific email preview and records delivered/failed receipt references. The mockup does not send the email or ingest an actual delivery receipt. |

## 9. Onboarding handoff and coordination

| Row | Feature | Remaining gap |
| --- | --- | --- |
| 061 | Create onboarding case after verification clearance | **Partial:** Signed acceptance creates one local onboarding case with an application ID, BGV-cleared preview flag, and an external reference field. The stated third-party onboarding API and its case correlation are not connected. |
| 063 | Coordinate secure employee-account activation | **Partial:** An existing employment record links the selected applicant's personal email to a company email and multiple assignable member roles. The Admin assigns roles there without another invitation, per the latest mockup; secure identity provisioning and activation results are not connected. |

## 10. Employee record creation and maintenance

| Row | Feature | Remaining gap |
| --- | --- | --- |
| 066 | Maintain limited employment profile | **Partial:** Organisation Admin can edit title, department, manager, type, location, reporting line, company email, and assigned roles from the employee record with change history. Name, employment status, and joining date are not editable there, and a field-by-field source-of-truth map is not shown. Organisation Admin maintenance supersedes the matrix's HR editor. |

## 11. Position fulfilment, closure, and record retention

| Row | Feature | Remaining gap |
| --- | --- | --- |
| 070 | Retain, export, legal-hold, and delete records | **Partial:** Closed rejected/withdrawn/cancelled applications receive a six-calendar-month date; onboarded applications are retained until offboarding. The Owner can preview legal holds, but authorised export, hold enforcement, and scheduled deletion are not connected. |
| 071 | Apply historical access rules after manual opening closure | **Partial:** Named hiring roles retain historical application access, Organisation Admin can see all, and interviewer access ends at closure. This is local view filtering, without authenticated server-side projection, access-denial logging, or the matrix's narrower HR communication-only history. |

## 12. Reporting, workflow operations, and audit

| Row | Feature | Remaining gap |
| --- | --- | --- |
| 072 | Report funnel, SLA, headcount, and workflow health | **Partial:** The mockup shows capacity, simple candidate counts, and activity/SLA labels; it lacks a consolidated funnel/drop-off, delivery-failure, staffing, and workflow-health report. |
| 073 | Deliver/retry workflow notifications | **Partial:** Invites, review requests, approvals, interview scheduling, decisions, and offer mail create visible local Steward notices or email previews with recipients and simulated status. A transactional outbox, live send result, failed-delivery queue, and retry are absent. |
| 074 | Monitor AI, calendar, and external service failures | **Missing:** No service-health/failure queue, idempotent retry, or safe human recovery dashboard for AI, calendar, Docket, mail, or onboarding connections. |
| 075 | Audit sensitive access and business transitions | **Partial:** Local activity records actor, demo role, object, and time. It lacks authenticated authority/tenant, access-denial events, task/provider correlation, outcome, and an append-only audit service. |
