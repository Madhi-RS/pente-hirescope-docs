# HireScope — Mockup Implementation Map

**Visual and interaction reference:** [hirescope-steward-mockup.html](<../mockup update/hirescope-steward-mockup.html>)  
**Inspected snapshot:** 8 December 2026; 1,400 lines; SHA-256 `D5DF2B0D32D33E35D1ACB15BBAFB590D9C15B85B1CF28959459E4F0257D295A9`.  
**Use:** Open the HTML locally to inspect each role, screen and responsive state while implementing the numbered phases. **Do not edit this mockup.**

## Source precedence

The [Master Requirements](./Master_Requirements.md) and [Detailed Feature Specifications](./detailed_feature_specifications.md) define the approved behavior. [Architecture.md](../Architecture/Architecture.md) defines service, database, state and trust boundaries. This mockup supplies screen hierarchy, content grouping, navigation, interaction vocabulary and visual direction. When the local demo disagrees with a requirement, implement the requirement and keep the closest useful visual pattern. Record any unresolved design change in the phase handoff rather than silently copying the demo behavior.

The HTML is a single-file, localStorage-backed simulation. Its role switch, seeded candidate scores, switchboard messages, Steward shell, Docket/AI placeholders, timestamps and audit rows do **not** prove authentication, delivery, provider calls or durable database state. Some function names are redeclared later in the file; inspect the **last effective declaration** when tracing runtime behavior (notably `applicantAssessmentPage`, `submitAptitude`, `saveStageScores` and `candidateJourney`). Function names and line numbers below locate reference code in this pinned snapshot; line numbers may shift if a different snapshot is supplied.

The [8 December demo transcript](<../mockup update/0812demome.m4a.md>) additionally makes real Steward sign-in/current roles the Phase 01 deliverable and places applicant documents, interview screenshots, extraction/embeddings and candidate search in Docket. HireScope saves application form fields, packages and Docket references. Direct Docket media/query calls use Steward-backed authentication under the verified contract; the mockup's local data does not establish that integration.

## Shared visual and interaction direction

| Reference in mockup | Implementation use | Boundary |
| --- | --- | --- |
| Lines 7–42: Steward alignment notes | Keep compact, task-oriented staff screens with a clear list/detail workflow and role-specific navigation. | Steward owns real sign-in, shell, services and grants; do not duplicate a fake shell as authority. |
| Lines 45–67: Geist/Instrument Serif, semantic colours, spacing and size variables | Reuse the observed visual hierarchy and semantic token roles where compatible with the installed fragment host. | Verify fonts/assets and host CSS/CSP before copying literal paths or token values. |
| Lines 73–130: skip link, focus, rail/module nav, status pills, tables, master/detail | Build consistent controls, selected state and status language across role screens. | Screen-level role filtering comes from Fastify projections, not CSS or hidden DOM. |
| Lines 147–183: responsive, reduced-motion and forced-colour rules | Check staff/guest layouts at desktop, about 820px and about 400px; keep dense tables scrollable, forms stacked and actions reachable. | Actual browser/keyboard/zoom checks are required; the source CSS alone is not acceptance evidence. |
| `pages`, `subnav`, `moduleNav`, `phoneNav` (400–409) | Preserve role-specific information architecture and mobile navigation intent. | Omit future routes from first-release production navigation. |
| `serviceLayout`, `serviceMailDetail`, `serviceTaskDetail` (452–458) | Keep task/mail list-and-detail affordances where confirmed Steward services expose them. | Local switchboard previews are not a production mail or task API. |
| `flowSteps`, `flowGuidePage` (502–513) | Use as a walkthrough and screen discovery aid. | Its older decision steps are subordinate to current MR/FS rules. |

## Screen-to-phase index

| Phase | Role and mockup entry points | Follow for UI | Replace demo behavior with |
| --- | --- | --- | --- |
| 01 | `loginShell` (410), `profileRoleControl` (420), `shell` (421), `pages` (400), `flowSteps` (502–509) | Implement real sign-in, granted-role entry and denied access first; inventory later external surfaces. | Connected Steward identity/current roles and Fastify guard; demo role switch has no authority. |
| 02 | `migrate` (281), `capacity` (380), `audit` (383), localStorage setup (236–245) | Identify visible record IDs/status/counts needing data projections. | Architecture's PostgreSQL/TypeORM 74-table model; no localStorage persistence. |
| 03 | `shell` (421), `pages` (400), `phoneNav` (409), `applicantShell` (905) | Extend Phase 01 access with full staff/guest fragment layout, navigation and responsive behavior. | Reuse verified Steward identity/grants and private Next.js fragments. |
| 04 | `ownerPage` (442), `stewardSettingsPage` (480), `organisationPage` (625), `adminRecordsPanel` (622) | Governance cards, policy drafts/history and member/role task presentation. | Current Steward operations and versioned policies; employee records remain future. |
| 05 | `libraryPage` (649), `packageForm` (664), `stageEditor` (665), `sectionEditor` (666), `questionEditor` (667), `queuePage` (628) | Package library, nested editor, weights and exact review task. | Server validation, immutable versions and real distinct actors. |
| 06 | `requestList` (531), `requestDetail` (636), `jobDetail` (639), `jobsPage` (563), `hrPage` (535), `actionsPage` (692) | Listing filters/detail, approvals, posting preview and lifecycle requests. | One approved opening and Docket handoff; server clock/state. |
| 07 | `careersPage` (906), `applicantJobPage` (909), `applicantApplicationsPage` (910), `collectApplication` (922) | Applicant discovery, job detail, two-question form, résumé/notice and status. | HireScope form save plus Docket document upload/reference and scoped intake. |
| 08 | `candidatesPage` (626), `hrPossibleMatchesPanel` (560), `assessmentInvitationPanel` (1164), `serviceMailDetail` (456) | HR candidate list/detail, source exceptions, invitation and mail status. | Validated Docket roster and HR invite-all; true send/receipt. |
| 09 | `applicantStageStatus` (1181), `stageReadinessForm` (1184), later `applicantAssessmentPage` (1197), later `submitAptitude` (1203) | Readiness/consent before Start, section progression and status-only guest view. | Server-timed, immutable attempts and packets. |
| 10 | `applyDeadlines` (1027), `applicantExceptions` (1080), `hrExceptions` (1084), `accommodationDecisionPanel` (1087), `exceptionDecisionPanel` (1088) | Exception forms, confidential decision panels and visible holds. | Fixed grievance clock, distinct actors, terminal safeguards. |
| 11 | `onlineEvidencePanel` (1325), `saveAiAdvisory` (1330), `saveHumanAreaReview` (1338), `managerObservationPanel` (1318) | Evidence/score layout and separate Manager observation only. | Valid AI scores and automatic strict-threshold result; **no per-score Reviewer/Approver form**. |
| 12 | `interviewPlanPanel` (1094), `interviewScoreForm` (1129), `interviewerPage` (1146), `saveInterviewEvidence` (1123) | HR plan/schedule, assignment-scoped brief, own scorecard and evidence. | Manually arranged meeting, restricted images, no Meet API. |
| 13 | `rankedCandidates` (948), `scoreSummary` (963), `hrOfferSection` (1223), `releaseOfferLetter` (1228), `saveOfferDelivery` (1239) | Cumulative score display, HR offer form and delivery state. | Unrounded mean/tie rule, one reservation, actual delivery receipt; stop before signed response. |
| 14 | `retentionPanel` (1321), `adminRecordsPanel` (622), `operationsPanel` (630), `activityPage` (631) | Hold/export/recovery views, real-ID reporting and audit history presentation. | Connected deletion/export/receipts; no future employee/onboarding workflows. |

## Required corrections when translating the mockup

1. **Identity and navigation:** `loginShell`, `switchRole` and localStorage are preview mechanisms. Real staff use Steward sign-in and current grants; applicant guest access is application-scoped. Render only permitted role/navigation/data through Fastify.
2. **Docket:** the mockup previews criteria/profile processing without a connected Docket API. Bind the approved criteria, correct application, document and source evidence before accepting an eligible result. HR invites all validated eligible applicants; unresolved results remain pending.
3. **Online score decision:** `onlineEvidencePanel` and `flowSteps` still show Reviewer advice/Approver score confirmation. Current `MR-044`–`MR-046` and `FS-13` require stored complete AI area scores and HireScope's strict `>` threshold progression, followed by HR result email. Do not implement those legacy score-review forms as the routine gate.
4. **Meeting:** HR manually arranges the live interview and sends confirmed date, time/time zone and link; retain the schedule/message UI. Do not add Google Meet/calendar API or direct Gmail mailbox access.
5. **Interview ranking:** mockup score displays are presentation references. Use the pinned weighted interviewer score, arithmetic interviewer mean, required panel-area means, exact online tie-break and structured tie hold from `MR-054`/`FS-15`.
6. **Offer:** the mockup includes signed response, demo BGV clearance and onboarding continuation in `hrOfferSection` and employee views. First-release production stops at HR offer release and delivery tracking. Sending reserves one position; it does not fill one.
7. **Mail and audit:** `switchboardMail`, notification previews and `data.audit` are local demonstrations. Implement durable outbound intent, per-recipient attempts/receipts and append-only audit through Fastify/PostgreSQL.
8. **Admin/employee:** `employeeRecordsPage` and completed-onboarding employee records are deferred. Admin member/role governance and release retention/hold/export screens remain in scope.
9. **Evidence:** a demo upload or screenshot is a layout reference. Docket stores résumé/work-sample documents and interview screenshots, then serves authenticated view/query APIs; HireScope stores scoped references and audit. HireScope's restricted store holds approved non-Docket artifacts such as offer bodies. Enforce approved collection, access, retention and deletion in both providers.

## Screen verification to include in each phase handoff

- List the mockup function/role/page inspected and the corresponding implemented route/component; state where the approved workflow required a visible change.
- Compare content hierarchy, labels, status pills, tables/forms, primary action and secondary recovery action against the mockup for the implemented state.
- Exercise default, empty, loading, validation/error, denied, pending and success states where applicable; do not represent a mockup-only preview as a real provider outcome.
- Inspect desktop, approximately 820px and approximately 400px widths; preserve access to dense-table columns and primary actions on narrow screens.
- Check keyboard focus, labels, error summary, modal focus return, contrast, zoom/reflow and reduced-motion behavior in the **implemented** UI. Mockup source inspection alone does not prove accessibility.
- Record screenshot/browser evidence only as visual proof; pair it with API/DB/event/receipt evidence for each connected workflow. Never write generated screenshots or test output into the mockup file.
