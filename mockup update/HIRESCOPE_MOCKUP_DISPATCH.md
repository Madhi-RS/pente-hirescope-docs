# HireScope mockup implementation dispatch

Created 2026-12-02. This is a complete task specification for a coding agent, not a shell script.

## Run instruction and authorised scope

When asked to run this dispatch, update hirescope-steward-mockup.html in this directory and implement ALL 75 feature contracts below, unless the user explicitly requests an existing-flow correction pass. Read this document, the whole matrix, handbook and current HTML first. This is the complete future build scope, NOT a claim that all these flows currently exist.

For this document's 2026-12-02 authoring pass only: create this document first, then correct the existing HTML's assessment hierarchy, internal review notifications and Steward-owned HR communication surfaces. Do not add absent applicant, offer, onboarding, employee, Owner or interviewer workflows. Only this Markdown file and the target HTML may change. Do not edit the matrix, handbook, fonts, other documentation, repository configuration or live Steward.

Target: C:/Users/MadhiarasiRS/PROJECTS/pente-hirescope-workspace/pente-hirescope-docs/mockup update/hirescope-steward-mockup.html

Sources:

- [Feature matrix](HireScope_Master_Feature_Matrix.tsv):75 features,14 columns,13 phases. Every nonempty cell is a requirement, including dependencies and AI limits.
- [Steward handbook](HANDBOOK.md): concrete API, page-mode and delivery contracts. Never infer an API from a desired feature.
- [Existing prototype](hirescope-steward-mockup.html): preserve working screens, flows and data; it is not authoritative where it conflicts with the matrix.
- [Live visual reference](https://sandbox.runsteward.ai/): inspect read-only before visual changes, in a separate tab. Leave the user's sandbox unchanged. Report authentication limitations. Do not register modules, send messages or mutate sandbox data.

Precedence: latest user scope > matrix business responsibilities > handbook API constraints > existing mockup. If matrix capability shorthand exceeds the handbook, show a labelled local simulation and report the missing integration. Match ledger entries by exact feature name when sources change; local F001–F075 IDs are traceability IDs only. Reconcile new/removed rows explicitly; no omission because a cell is blank or marked Outside/Partial.

Source SHA-256 at authoring:

- TSV: b984f72d2a578b6f7d5504caeffb1327275783b57fa77e09662e3e307914ffbd
- Handbook: ad4529cca785d3af7c4e65489ffd01dd9ce430081be7d09989a83f495f49713d
- HTML before correction: 3a875eaaaeef06146bc41ea611c8fb58414bdeb2ae5cc0841385c5dde5bcccda

## Architecture and truthfulness

Keep a linked application. Handbook section6 says fragments strip scripts/styles/frames; framed mode is unavailable. Timed assessments, media, guest flows and interactive editing need the linked site. Steward Apps opens it with Steward sign-in. A static HTML only simulates this; never claim registration, actual sign-in or embedding inside live Steward. A declared ask may later need a small read-only review fragment, not an iframe of the whole app.

Production needs PKCE, sign-in check, fixed Pente context, secure server-side sessions, declared operations/events, viewer token reads and server-side authorization. Sign-in-only registration grants no mail/task/notice/AI capabilities. No credentials/tokens in HTML, localStorage or logs. Current role switch is a local demo only.

Steward owns identity/directory, Mail and Out-Tray delivery, notices, accepted tasks, calendar surface, AI gateway and agreed audit/record APIs. HireScope owns recruitment objects, evidence, versions, gates, attempts, reservations, domain provenance, outbox and employment fields not owned by Steward. Keep Steward references, not independent master copies. Do not build a second mailbox, generic task manager, calendar, directory or role administration API.

## Visual contract: all ten dimensions

1. Consistency:64px desktop core rail,56px header, Steward / HireScope context and local module navigation. Grouped left lists/right details; comparison tables for candidates, jobs and employees.
2. Typography: local Geist variable14px UI/body,13px secondary,12px metadata; Instrument Serif30px page/20px section headings. Preserve font files/licences.
3. Colour: white surfaces; foreground #1a1714, muted #5c564f, faint #666059, border #e6e1d8, strong #cfc8bc; accent #b93a12,hover #9e300d,link #a8330f; success #1f6b3a,warning #7f5208,danger #a3220f,info #2b5788. Preserve existing dark tokens.
4. Spacing:4/8/12/16/20/24/32/40 scale, compact toolbars/dividers, consistent form/table dimensions; no gratuitous cards.
5. Components: pill buttons/search/counts, restrained borders/no decorative shadows, consistent tabs/statuses/dialogs/forms/pagination; bold primary list text, muted context, rust selected rule.
6. Icons: observed inline SVGs,24viewBox/16px/stroke2. No emoji/mixed libraries. Preserve core names In-Tray, Mail, Desk, Calendar, Projects, Contacts, Playbooks, Team, Company, Apps, Flows, Out-Tray.
7. Responsive: below768 separate list/detail with visible Back to list; bottomnav/More replaces rail; stack forms; scroll modals and wide tables without losing columns. Test1280/820/390px.
8. Accessibility: semantic controls, accessible labels, focus, aria-current/pressed/expanded, keyboard navigation, dialog trap/restore/Escape, error association, contrast,44px touch, reduced motion.
9. States: default/hover/focus/selected/disabled/loading/empty/error/success/confirmation. Separate business state from delivery state. Theme must preserve dirty forms.
10. Tokens: one shared CSS foundation, reuse variables/dimensions/breakpoints, no conflicting per-screen overrides. Future screens use the same shell.

## Existing baseline and preservation

Five current demo roles: Hiring Manager, Hiring Reviewer, Hiring Approver, HR, Organisation Admin. Screens: Manager dashboard; requisitions seven views/three approved groups, create/edit/revise; requisition and package review/approval queues; HR open/in-progress/closed roles, job draft/publication/interview-start marker; Manager jobs/candidates/evidence/observations; package library/reuse/revision/edit; lifecycle requests; SLA; Admin overview/jobs/activity; notifications, filters/search/dialogs/themes.

Preserve IDs, original approved versions, attachment references, independent publication/assessment/interview states, timestamps, manager scope and localStorage key hirescope-steward-demo-v1. Migrations repeat safely, preserve unknown fields and user data, never invent approvals or missing answers. A fixture label is not authority.

Missing/incomplete baseline: real auth/registrations, Owner settings, member administration, opening/panel approval, interviewer portal, applicant intake/attempts, candidate decisions, scheduling, offers, verification, onboarding, employee records, retention and real delivery. Full mode must implement realistic local flows and blocked/error states, not generic placeholders.

Full-run conflicts requiring actual behavioral work: HR opening creation versus matrix Manager ownership; HR lifecycle request→Manager execution versus Reviewer→Approver→creator; administrative evidence visibility; post-closure ACL; true candidate decision locks; budget/seniority gate. Do not claim these fixed by relabelling. Limited authoring pass must not invent missing decision screens; preserve them as explicit gaps.

## Role authority

| Actor | Permitted | Forbidden |
|---|---|---|
| Owner | Versioned templates/delivery/consent/retention policies; SLA/audit metadata | Candidate evaluation by ownership; retroactive attempt edits |
| Admin | Approved invitations/member lifecycle/manual Steward role administration | Owner policies or candidate decisions |
| Manager | Own requisitions/openings/panel nominations/scheduling; released evidence and separate observation; execute approved lifecycle action | Self-approval or unilateral progression |
| Reviewer | Assigned evidence review/rationale/recommendation/exception assessment | Final approval or applicant communication as HR |
| Approver | Assigned final human decisions after recommendation, budget/senior gates | Same-person review/approval or creator self-approval |
| HR | Approved applicant communications, operational publication in baseline, consent coordination, onboarding/employment duties | Evidence scoring/review, overrides, selection, progression, cancellation approval |
| Interviewer | Approved assigned stage brief and independent section scorecard | Peer scores/unassigned stages/confidential notes/historical evidence after closure |
| Applicant | Own application/consent/attempt/grievance/withdrawal/offer response | Staff access or other applicants |
| System | Timers/durable delivery/capacity and specified Owner-policy cancellation/fill | AI hiring decisions or invented human approval |

Check tenant, actor, role, assignment, object/version and status in handlers, not only buttons. Scope counts/search/notifications. Named reviewer/approver map to Steward person IDs, not role broadcasts. Reassignment invalidates open tasks; past decisions immutable. Revoked roles deny stale deep links.

## Mandatory Steward handoffs

### Manager → reviewer → approver

1. Validated submission persists immutable version, actor, named reviewer, SLA and outbox intent atomically.
2. askPerson targets that eligible named person using registered kind/choices/page. Their Steward In-Tray and Out-Tray Needs your OK hold the ask. notifyMember separately supplies an action-needed notice on Home From your apps and system email. It is not applicant mail or a generic role-wide bell.
3. Deep link exact object/version: package review opens package, not merely parent requisition. Retain ask/notice/correlation IDs, recipient, key and delivery state. Static prototype displays a LOCAL Steward handoff preview, no fabricated real receipt/delivery.
4. On ask.answered fetch getAsk, verify actor/tenant/assignment/current round/version/status; record recommendation once. Ignore duplicate/stale/withdrawn answers. ask.withdrawn closes the round. Marking a notice read/done never approves anything.
5. Recommendation creates separate named approver ask/notice. Rejection recommendation still needs final decision; changes return a draft/revision with reasons. Existing approved version remains effective while a revision waits.
6. Accepted authorised approver response permits guarded HireScope transition once; notify Manager and HR with appropriate context. No HR review task. HR sees approved operational/applicant-safe material only.
7. Generic createProposal routes to owner/admin Modules review, NOT automatically Hiring Reviewer. Use askPerson unless a documented person-routed proposal is verified. task.create waits for owner/admin acceptance before task exists in assignee Next actions; accepting task creation is not a recruitment approval.
8. Stable object/version/purpose/recipient keys, retries and withdrawal prevent duplicate notices/tasks. Invalid recipient, module_off, unavailable and429 remain visible. Never label delivery successful merely because a local outbox row exists. Notices/asks have separate lifecycles.

### HR → applicant: Steward Mail

- Steward Mail is the channel; outgoing drafts wait in Steward Out-Tray. No HireScope SMTP, separate inbox or mailto substitute. Use existing core links and clear ownership text.
- HR prepares approved applicant-safe subject/body after decision. Exclude confidential note, peer scores, private budget rationale, accommodation details and undisclosed flags. Resolve authorised contact_channel pointer; do not guess from email text.
- createMessage returns awaiting_approval and outbound ID. Only getMessage confirmed sent permits Sent. Human approval sends; discarded is not sent and is not a candidate decision. AI never sends. Business-decision approval and message approval are separate.
- Replies require authorised getEmail and in_reply_to captured ID; Steward derives checked From/threading. One open reply per email. Do not infer contact existence from status/timing.
- Show recipient/purpose/application/job/decision/version/author/draft time/status/confirmed timestamp and safe retry. Preserve correlated outbox history; No messages recorded when absent, not fake history. Failed delivery never reverses a business transition.
- Guest notices require confirmed guest contract; staff notifyMember cannot address outside applicants. Internal system-mail notices must not contain sensitive candidate information.
- Limited pass: correct existing HR candidate surface with Mail/Out-Tray links and truthful handoff explanation. Do not add a new compose/send workflow where none exists. Full run: implement local simulation of awaiting_approval/sent/discarded/failure, without actual live sends.

### Other integrations

Directory: listPeople/listUnits/listReportingLines/listModuleRoles, no assumed writes. Calendar: getFreeBusy for permitted availability, not automatic meeting creation; declared date contributions follow handbook. AI: completeAi advisory only; outside service via declared/accepted sendOutside, minimal data. SpringVerify remains unconfirmed. Onboarding callModule requires declared owner-accepted operation, otherwise manual reference. fileRecord is declared immutable final PDF, not e-sign/offer generation/general storage/deletion. createDeletionReceipt only acknowledges completed module-held deletion. createAudit complements domain audit. All operations/events require manifest purposes and actual enabled permissions.

## Assessment package: required hierarchy

Package(version/status) → Stage(order/type/weight/delivery/evaluators/completion rule) → Section(order/name/instructions) → Question(order/prompt/type/competency/difficulty/marks/duration/options/correct answer/rubric).

- Submitted package needs stage(s), each stage named section(s), each section complete question(s). Draft can be incomplete. Stage weights total100%; marks/durations finite positive; aggregate nested totals without legacy double counting.
- Online assessment examples: Aptitude quantitative MCQ; Verbal language MCQ/descriptive; Technical MCQ choices/key. These are editable examples, not mandatory identical content for all roles. Live discussion also has sections such as Technical discussion/Collaboration.
- Single-answer MCQ: at least2 distinct nonblank options, explicit 1-based correct option and corresponding answer text for authorised staff. Validate integer/range. Changed options must not silently remap an answer. Do not infer a key from free-text rationale. Multiple-answer support requires a separate explicit type/set validation.
- Written/descriptive answer: expected answer/rubric, no fake MCQ key. Preserve Coding exercise, Spoken response, Portfolio review and guidance. No video recording/question type.
- Add/remove/reorder stages, sections and questions; preserve unsaved form values. Clear removal controls and draft recovery/confirmation. Save/reload, library, reviewer/approver preview and linked job stages must show identical hierarchy.
- Legacy flat stage.questions migrate losslessly to one named section, all properties retained. Never fabricate historical keys. Approved edits create new revision; old version/ref/attachments unchanged until authorised approval. Incomplete legacy MCQ can remain historical but must be corrected before new submission.
- Submission freezes configuration. Exact approved reuse records attachment without new approval. Pending proposal never replaces active approved package. Attempts pin exact approved version; ongoing attempts never change under later edits.
- Answers/rubrics remain staff configuration; never expose to applicants prematurely. HR communication needs no confidential scorecard. AI/evaluator/reviewer/approver/Manager observations remain separate.

## Domain invariants and exceptions

- Keep requisition approval, opening approval/publication, package readiness, actual interviewing, progression, selection, reservation, fill and closure distinct. Package attachment does not start interview; publication is not evaluation.
- Full lifecycle: Reviewer recommends→Approver decides with reason→creating Manager executes→HR communicates. Historical pending action is never silently approved. Obsolete-role cancellation stops tasks and needs authorised candidate/batch decisions. Fulfilled closure needs filled target, cancellation reason required.
- Applicant progression needs immutable recommendation/final decision and exactly one confidential internal note; separate applicant wording. HR must not inherit internal-note access from communication duties.
- available=target-reserved-filled. Selection reserves; completed onboarding converts once to fill; decline/cancel/expire/failure releases only unfilled reservation once. Legacy committed includes filled, so reserved=max(0,committed-filled). Reject oversubscription/stale updates. Final fill closes once and prepares remaining-applicant communications without auto-sending.
- No-response: unattempted deadline opens fixed24-hour grievance window. Cancellation only after window without timely grievance and without pending accommodation/suspension/withdrawal; exact reason code 'no attendance and no grievance within 24 hours'. Timely grievance blocks automatic cancellation; Reviewer assesses/Approver may grant six-month retest. Original always terminal; later replacement links to eligible open position, never reopens original. Technical interruption during attempt is separate.
- Candidate own withdrawal needs reason but no company approval; preserves evidence, stops attempts/AI/tasks, releases eligible reservation and blocks advance. Company non-proceed needs review/approval/reason.
- Offer draft blocked until selected plus budget/senior gate; content separately approved. Acceptance precedes required verification consent; clearance or approved no-verification policy precedes onboarding. Provider cannot automatically reject. Employee record once, only after completed onboarding.
- Historical access: HR communication only; Manager permitted released evidence/status; Reviewer/Approver policy-bound; interviewer no historical evidence; Owner metadata only. Hold prevents deletion, not privacy. Employee scope excludes payroll/leave/attendance/performance/mobility/offboarding.

## Full implementation sequence

1. Read all sources and inspect actual sandbox read-only. Inventory every handler/screen/role/storage key. Record source differences/auth limitations.
2. Build75-entry coverage map: Existing partial / Implemented and tested / Contract gap. Empty screens and descriptive paragraphs do not count as implemented.
3. Establish versioned schemas/migrations, scoped predicates, event/outbox state machines and deterministic fixtures. No data resets or fabricated approvals.
4. Extend existing shell and roles in dependency order: governance→requisitions/openings/panels→intake→assessment/exceptions→evidence/decisions→interviews→offers/verification→onboarding→employee/capacity/retention→reporting/operations.
5. Per feature: entry point, actor, required fields, prerequisites, valid/blocked transitions, handoff, success/error/empty/loading, back/deep links, persistence and audit. Include happy and denied/exception examples. No real personal data or secrets.
6. Execute validation below, fix regressions, reconcile every card. All live operations mocked. No deployment or registration authorised by this dispatch.
7. Report files, feature IDs complete/partial/gaps, role/privacy decisions, tested workflows/sizes and genuine limitations. Never report all75 complete while placeholders remain.

## Validation and completion evidence

- Every nav/filter/search/tab/list/detail/back/form/save/cancel/role/dialog/notification/pagination/theme; keyboard focus; reload and repeat migration.
- Desktop1280/tablet820/phone390; long text/nested sections/table overflow/mobile back; theme with dirty form.
- Own draft→named Reviewer handoff→recommend→named Approver→decide→Manager/HR; wrong actor denied. Repeat packages, returns/reject/resubmit/stale round; notice read never approves.
- Assessment two stages/multiple sections/MCQ+descriptive; reorder/add/remove/save/reload; invalid choices/key/empty sections block submit; draft allowed; copied approved original unchanged; all previews/totals match.
- HR candidate surface identifies Steward Mail/Out-Tray; no false Sent. Full mode tests awaiting_approval/sent/discarded/failure independent from candidate state; hidden note never leaks.
- All75 acceptance cards below, plus duplicate/stale events, role revocation, failure/recovery, legal hold/post-closure ACL and concurrent capacity scenarios. Single-file race tests are simulations; real transactions are backend work.
- JS syntax/no browser errors, escaped inputs, safe links, unique IDs, persistence and diff. No changes outside authorised files.

## Complete feature ledger

All75 cards mandatory in full mode. All14 source columns retained. Unspecified cells do not waive the shared contract. Acceptance additions are implementation checks, not undocumented API claims.
### F001 — Authenticate user and establish session

**Phase:** 1. Organisation setup, access & governance

**Feature:** Authenticate user and establish session

**Module:** Identity & session

**What it does:** Authenticates a user and establishes the HireScope session without a local password store.

**In Steward:** In Steward

**Steward Capability:** StewardSignIn: authorization-code flow with PKCE, sign-in check, and refresh/session helpers

**Request packet:** StewardSignIn.start() authorization request; callback code exchange through StewardSignIn.finish()

**Answer packet:** Authenticated identity, permitted businesses, viewer and refresh tokens, or a documented sign-in refusal

**Event packet:** module.disabled ends sessions for that business; role changes are rechecked on refresh

**How it maps to Steward:** Use the Steward PKCE callback, create a HireScope session only after the sign-in check succeeds, and pass the Steward viewer token on authorised calls.

**HireScope Responsibility:** Validate the returned session, bind it to the tenant context, enforce application authorization, and audit denied access.

**Dependencies:** Steward linked-module enablement; registered redirect URI; authorization middleware

**Human responsibility:** Organisation Admin and authorised staff establish their own session; HireScope enforces access.

**AI responsibility and limits:** AI takes no part in authentication or access decisions.

**Acceptance check:** Refused sign-in creates no session; sign-out/disable ends access; Pente only.

**Full-run evidence:** screen/entry point; allowed and denied actors; object/version; valid and blocked transitions; handoff or explicit contract gap; test result.

### F002 — Invite/register a Pente staff member

**Phase:** 1. Organisation setup, access & governance

**Feature:** Invite/register a Pente staff member

**Module:** Organisation Admin member management

**What it does:** The Pente Organisation Admin initiates staff invitation/registration through the approved identity path. HireScope never creates a duplicate credential account.

**In Steward:** HireScope

**Steward Capability:** Not specified in matrix.

**Request packet:** Not specified in matrix.

**Answer packet:** Not specified in matrix.

**Event packet:** role.changed can indicate that a person's business access changed

**How it maps to Steward:** Not specified in matrix.

**HireScope Responsibility:** Keep only application participant references and pending workflow invitations; never store passwords.

**Dependencies:** Pente-managed member identity and invitation process; role mapping

**Human responsibility:** Organisation Admin invites and manages staff membership; HireScope never creates credentials.

**AI responsibility and limits:** Not specified in matrix.

**Acceptance check:** Invitation stores a pending reference, never a password or duplicate identity.

**Full-run evidence:** screen/entry point; allowed and denied actors; object/version; valid and blocked transitions; handoff or explicit contract gap; test result.

### F003 — Configure recruitment workflow templates and guardrails

**Phase:** 1. Organisation setup, access & governance

**Feature:** Configure recruitment workflow templates and guardrails

**Module:** Organisation Owner settings

**What it does:** The Pente Organisation Owner defines reusable stage templates, evidence/rubric templates, allowed stage order, timing/attempt defaults, panel requirements, and weights. Hiring Managers may refine an approved template per requisition but cannot bypass Owner guardrails. Hiring Reviewer recommends and Hiring Approver makes every progression decision. HR communicates applicant-facing outcomes only.

**In Steward:** Outside

**Steward Capability:** None

**Request packet:** Not specified in matrix.

**Answer packet:** Not specified in matrix.

**Event packet:** Not specified in matrix.

**How it maps to Steward:** No Steward recruitment-configuration capability is evidenced.

**HireScope Responsibility:** Own settings/version model, Owner-only administration, default inheritance, change history, and prevention of retroactive changes to active applicant stages.

**Dependencies:** Fixed Pente owner; requisition/opening versioning; policy middleware

**Human responsibility:** Organisation Owner configures guardrails; Hiring Reviewer reviews evidence; Hiring Approver makes required decisions; HR sends applicant communications.

**AI responsibility and limits:** AI may draft or summarise only. It cannot change a candidate state, approve a workflow, or replace a human review.

**Acceptance check:** Owner-only edit; active attempt retains its pinned policy and stage order.

**Full-run evidence:** screen/entry point; allowed and denied actors; object/version; valid and blocked transitions; handoff or explicit contract gap; test result.

### F004 — Configure assessment and interview delivery policy

**Phase:** 1. Organisation setup, access & governance

**Feature:** Configure assessment and interview delivery policy

**Module:** Organisation Owner settings

**What it does:** The Pente Organisation Owner enables the permitted assessment/interview modes, readiness and consent requirements, audio recording rules, retry limits, accommodation defaults, and live-interview panel rules. Video assessment/interview recording is explicitly unavailable in this scope.

**In Steward:** Outside

**Steward Capability:** None

**Request packet:** Not specified in matrix.

**Answer packet:** Not specified in matrix.

**Event packet:** Not specified in matrix.

**How it maps to Steward:** No Steward assessment-delivery configuration capability is evidenced.

**HireScope Responsibility:** Own Owner-only settings, versioning, opening inheritance, consent policy, and hard disablement of video configuration.

**Dependencies:** Fixed Pente owner; assessment configuration; privacy policy

**Human responsibility:** Organisation Owner configures policy; Hiring Reviewer reviews and recommends; Hiring Approver approves its use where required.

**AI responsibility and limits:** AI may draft policy text only; it cannot enable a delivery mode or waive consent.

**Acceptance check:** Video configuration unavailable; consent cannot be waived by AI or HR.

**Full-run evidence:** screen/entry point; allowed and denied actors; object/version; valid and blocked transitions; handoff or explicit contract gap; test result.

### F005 — Enforce Pente workspace isolation

**Phase:** 1. Organisation setup, access & governance

**Feature:** Enforce Pente workspace isolation

**Module:** Tenant & access

**What it does:** Ensures every read and mutation is scoped to Pente and unauthorised/cross-context access is denied and audited; no multi-business selection is offered in this release.

**In Steward:** In Steward

**Steward Capability:** listModuleRoles; role.changed; module_roles.changed

**Request packet:** listModuleRoles request

**Answer packet:** ModuleRoleList

**Event packet:** role.changed (RoleChangedV1); module_roles.changed (ModuleRolesChangedV1)

**How it maps to Steward:** Resolve actor identity/roles from Steward; do notinfer scope from UI input.

**HireScope Responsibility:** Enforce the fixed Pente scope and object relationships in every API/query; append denial audit.

**Dependencies:** Pente membership mapping; policy middleware

**Human responsibility:** System administrators configure tenant controls; authorised staff work only in their tenant scope.

**AI responsibility and limits:** AI cannot make or alter access or tenant decisions.

**Acceptance check:** Cross-Pente or mismatched object request fails without leaking counts.

**Full-run evidence:** screen/entry point; allowed and denied actors; object/version; valid and blocked transitions; handoff or explicit contract gap; test result.

### F006 — Synchronize organisation roles

**Phase:** 1. Organisation setup, access & governance

**Feature:** Synchronize organisation roles

**Module:** Member access

**What it does:** Recognises authorised Organisation Admin, Organisation Owner, HR, Hiring Manager, Hiring Reviewer, Hiring Approver, and Interviewer access without recreating Steward role management.

**In Steward:** In Steward

**Steward Capability:** listModuleRoles; module_roles.changed; role.changed

**Request packet:** listModuleRoles request

**Answer packet:** ModuleRoleList

**Event packet:** role.changed (RoleChangedV1); module_roles.changed (ModuleRolesChangedV1)

**How it maps to Steward:** Read current module roles and consume signed role-change events; reconcile the application's scoped authorization projection.

**HireScope Responsibility:** Map Steward role identifiers to HireScope permissions and job-opening assignments; keep workflow assignments separate.

**Dependencies:** Steward role contract; membership mapping

**Human responsibility:** Hiring Reviewer has review/recommend authority; Hiring Approver has approval/decision authority; HR can communicate with applicants but cannot review or approve.

**AI responsibility and limits:** AI cannot grant, revoke or alter access.

**Acceptance check:** Revoked role loses access; job assignments do not grant organisation-wide rights.

**Full-run evidence:** screen/entry point; allowed and denied actors; object/version; valid and blocked transitions; handoff or explicit contract gap; test result.

### F007 — Read staff, units, and reporting lines

**Phase:** 1. Organisation setup, access & governance

**Feature:** Read staff, units, and reporting lines

**Module:** People directory

**What it does:** Supplies current organisation people, departments/units, and manager relationships for approvers, panel selection, and employee context.

**In Steward:** In Steward

**Steward Capability:** listPeople; listUnits; listReportingLines

**Request packet:** listPeople request; listUnits request; listReportingLines request with optional as_of/cursor

**Answer packet:** PeopleList; UnitList; paginated dated reporting-line list

**Event packet:** reporting_line.changed

**How it maps to Steward:** Query on demand or maintain a minimal event-driven projection; do not treat copied directory fields as independent master data. Reporting lines carry IDs and dates only, so resolve display names from listPeople.

**HireScope Responsibility:** Use the returned people only where recruitment requires them; constrain results to authorised tenant/workflow context.

**Dependencies:** Steward directory access; organisation mapping

**Human responsibility:** Authorised users select eligible people, units, and managers for workflow assignments.

**AI responsibility and limits:** AI may not infer reporting lines or assign people.

**Acceptance check:** Directory names resolve from IDs; reporting-line as-of dates are respected.

**Full-run evidence:** screen/entry point; allowed and denied actors; object/version; valid and blocked transitions; handoff or explicit contract gap; test result.

### F008 — Maintain Pente member lifecycle

**Phase:** 1. Organisation setup, access & governance

**Feature:** Maintain Pente member lifecycle

**Module:** Organisation Admin member management

**What it does:** The Pente Organisation Admin views member status and maintains active/inactive recruitment membership, including a reasoned deactivation/reinstatement. The admin cannot change Organisation Owner settings or make candidate decisions.

**In Steward:** Partial - documented read/event support only

**Steward Capability:** listPeople; listModuleRoles; role.changed; module_roles.changed. No member-write operation is documented for attached modules.

**Request packet:** listPeople request; listModuleRoles request

**Answer packet:** PeopleList; ModuleRoleList

**Event packet:** role.changed; module_roles.changed

**How it maps to Steward:** Read current people and module roles from Steward and consume the signed events. Keep HireScope access effects as an application projection; do not create an independent member directory or assume a member-update API.

**HireScope Responsibility:** Own HireScope staff-to-workflow references, job-specific access effects, deactivation consequences, and audit projection.

**Dependencies:** Pente-managed membership; Steward directory/role reads; audit

**Human responsibility:** Organisation Admin activates, deactivates, or reinstates recruitment members with a reason.

**AI responsibility and limits:** AI cannot activate, deactivate or reinstate a member.

**Acceptance check:** Deactivate with reason; preserve records and revoke affected workflow access.

**Full-run evidence:** screen/entry point; allowed and denied actors; object/version; valid and blocked transitions; handoff or explicit contract gap; test result.

### F009 — Approve or revoke recruitment role access

**Phase:** 1. Organisation setup, access & governance

**Feature:** Approve or revoke recruitment role access

**Module:** Organisation Admin member management

**What it does:** The Pente Organisation Admin approves/rejects authorised HR or Hiring Manager access requests and revokes organisation-level recruitment access with a reason; job-specific interviewer access remains created only by the approved opening/panel workflow.

**In Steward:** Partial - manual Steward role administration

**Steward Capability:** listModuleRoles; module_roles.changed; askPerson. Steward business owners or admins assign module roles in Steward; no module role-write API is documented.

**Request packet:** listModuleRoles request; askPerson request; no module role-write request

**Answer packet:** ModuleRoleList; ask answer via getAsk; no module role-write response

**Event packet:** module_roles.changed; ask.answered; ask.withdrawn

**How it maps to Steward:** Use an ask only to gather a review response. Apply a role change through Steward's owner/admin interface, then consume module_roles.changed; do not treat an ask as an authority change.

**HireScope Responsibility:** Own the access-request record, evidence, decision UI, workflow-scope validation, revocation impact, and audit history.

**Dependencies:** Pente member; Steward owner/admin role administration; job-opening assignment rules

**Human responsibility:** A Steward business owner or admin approves or revokes module-role access; workflow roles remain assignment-scoped.

**AI responsibility and limits:** AI cannot approve, reject, grant or revoke access.

**Acceptance check:** An ask response does not grant a role; await manual Steward change and signed event.

**Full-run evidence:** screen/entry point; allowed and denied actors; object/version; valid and blocked transitions; handoff or explicit contract gap; test result.

### F010 — Assign or revoke Hiring Reviewer and Hiring Approver roles

**Phase:** 1. Organisation setup, access & governance

**Feature:** Assign or revoke Hiring Reviewer and Hiring Approver roles

**Module:** Organisation Admin member management

**What it does:** Grants or revokes the Hiring Reviewer and Hiring Approver roles for recruitment workflow assignments, with a required reason and no self-assignment.

**In Steward:** Partial - manual Steward role administration

**Steward Capability:** listModuleRoles; module_roles.changed. Steward business owners or admins assign module roles in Steward; no module role-write API is documented.

**Request packet:** listModuleRoles request; no module role-write request

**Answer packet:** ModuleRoleList; no module role-write response

**Event packet:** module_roles.changed

**How it maps to Steward:** Read current module roles and consume signed role-change events. Keep the required reason, no-self-assignment rule, and opening-specific separation-of-duties checks in HireScope.

**HireScope Responsibility:** Own role-assignment records, required reason, no self-assignment rule, and audit history.

**Dependencies:** Pente member; Steward owner/admin role administration

**Human responsibility:** A Steward business owner or admin assigns with a reason; no self-assignment.

**AI responsibility and limits:** AI cannot assign, grant or revoke roles.

**Acceptance check:** Prevent self-assignment; require reason; reviewer and approver must differ.

**Full-run evidence:** screen/entry point; allowed and denied actors; object/version; valid and blocked transitions; handoff or explicit contract gap; test result.

### F011 — Configure retention, legal hold, and audit policy

**Phase:** 1. Organisation setup, access & governance

**Feature:** Configure retention, legal hold, and audit policy

**Module:** Governance

**What it does:** Defines retention rules and legal holds for recruitment records; holds override scheduled deletion.

**In Steward:** Partial - audit and sealed-record support only

**Steward Capability:** createAudit; fileRecord for declared sealed PDF records; createDeletionReceipt for deletion duties concerning module-held data. Steward legal hold can defer a deletion duty, but no retention/legal-hold configuration API is documented.

**Request packet:** AuditRequest; RecordFiling + PDF; DeletionReceiptRequest referencing the deletion event

**Answer packet:** AuditReceipt; FiledRecord; DeletionReceipt

**Event packet:** business.purged and module.disabled can create deletion duties; legal hold defers delete-mode delivery

**How it maps to Steward:** Append cross-system governance events, file only declared final PDF record kinds, and send deletion receipts only after deleting module-held data. Do not claim that Steward configures or retains all HireScope records.

**HireScope Responsibility:** Own record retention schedule, legal-hold access restrictions, purge jobs, and domain audit events.

**Dependencies:** Retention policy; legal review; object storage

**Human responsibility:** Organisation Owner and authorised legal/compliance staff define retention and legal-hold rules.

**AI responsibility and limits:** AI cannot configure retention, place a hold, or delete records.

**Acceptance check:** Legal hold blocks deletion; no claim that fileRecord provides retention administration.

**Full-run evidence:** screen/entry point; allowed and denied actors; object/version; valid and blocked transitions; handoff or explicit contract gap; test result.

### F012 — Define human review and AI decision boundaries

**Phase:** 1. Organisation setup, access & governance

**Feature:** Define human review and AI decision boundaries

**Module:** Workflow governance

**What it does:** Defines the sister-module workflow: Steward assigns, tracks, and audits human review/approval tasks and provides the metered AI gateway; HireScope owns recruitment state, evidence, gates, and applicant-facing workflow. Every AI output is advisory and every review, approval, progression, selection, exception, and cancellation decision has an accountable human actor, except the rule-based automatic cancellation of an unattempted assessment, whose accountable actor is the Owner-configured policy executed by the system, with a mandatory reason code.

**In Steward:** In Steward

**Steward Capability:** createProposal/getProposal; askPerson/getAsk; createAudit; completeAi

**Request packet:** CompletionRequest; ProposalRequest; getProposal request; AuditRequest; askPerson request; getAsk request

**Answer packet:** Completion; Proposal; Proposal; AuditReceipt; askPerson answer; getAsk answer

**Event packet:** proposal.decided (ProposalDecidedV1); ask.answered; ask.withdrawn

**How it maps to Steward:** Create Steward tasks/proposals for Hiring Reviewer and Hiring Approver, preserve task/audit status, and invoke approved AI through the Steward gateway only.

**HireScope Responsibility:** Own role-based task creation, immutable recommendation/decision records, decision gates, applicant-state transitions, and correlation to Steward task/audit IDs. Enforce separation of duties: the same person cannot hold both recommend and approve on one item; a requisition creator cannot approve their own requisition; a declared conflict blocks evaluation.

**Dependencies:** Role mapping; task/proposal contract; audit policy; AI gateway

**Human responsibility:** Hiring Reviewer reviews evidence and submits a recommendation. Hiring Approver approves/rejects budget, senior-role, progression, selection, exception, and cancellation decisions. HR communicates approved applicant-facing outcomes only.

**AI responsibility and limits:** AI may extract, summarise, compare evidence, and produce advisory scores/flags. AI cannot approve, reject, select, advance, cancel, decide access, send applicant communications, or change a workflow state.

**Acceptance check:** AI cannot decide; author cannot approve own requisition; conflicts block evaluation.

**Full-run evidence:** screen/entry point; allowed and denied actors; object/version; valid and blocked transitions; handoff or explicit contract gap; test result.

### F013 — Create requisition draft

**Phase:** 2. Requisition & hiring-plan approval

**Feature:** Create requisition draft

**Module:** Requisition

**What it does:** Captures workforce need, headcount, job information, criteria, stages, sections, questions, weights, role seniority flag, and approved budget amount.

**In Steward:** Outside

**Steward Capability:** None

**Request packet:** Not specified in matrix.

**Answer packet:** Not specified in matrix.

**Event packet:** Not specified in matrix.

**How it maps to Steward:** HireScope-owned:

**HireScope Responsibility:** Own versioned requisition data, validations, draft state, raising-manager authority, role seniority flag, approved budget amount, and headcount.

**Dependencies:** Staff directory; requisition/version schema

**Human responsibility:** Hiring Manager creates the draft; Hiring Reviewer and Hiring Approver later review and approve it.

**AI responsibility and limits:** AI may assist with drafting only; it cannot submit or approve a requisition.

**Acceptance check:** Required job, headcount, budget, seniority, ownership and criteria fields validate.

**Full-run evidence:** screen/entry point; allowed and denied actors; object/version; valid and blocked transitions; handoff or explicit contract gap; test result.

### F014 — Generate/edit assessment and interview configuration

**Phase:** 2. Requisition & hiring-plan approval

**Feature:** Generate/edit assessment and interview configuration

**Module:** Requisition

**What it does:** Drafts and edits the fair-pack/evidence areas, questions, stages, timing, attempts, modalities, and weights before approval.

**In Steward:** Supported

**Steward Capability:** completeAi may be used for advisory drafting

**Request packet:** CompletionRequest

**Answer packet:** Completion

**Event packet:** Not specified in matrix.

**How it maps to Steward:** If AI drafting is enabled, call the metered Steward AI gateway; no AI output can decide a candidate or bypass review.

**HireScope Responsibility:** Own prompts/configuration, human edits, versioning, validation, and approved configuration lock. Create requisition draft holds the basic fields; this row holds the AI-assisted fair-pack, rubric, and configuration editing.

**Dependencies:** AI gateway; requisition configuration; Hiring Approver approval

**Human responsibility:** Hiring Manager drafts; Hiring Reviewer checks fairness and suitability; Hiring Approver approves the configuration.

**AI responsibility and limits:** AI may suggest draft content only; a human must edit and approve it.

**Acceptance check:** Stage → section → question hierarchy survives save, reload, copy and revision.

**Full-run evidence:** screen/entry point; allowed and denied actors; object/version; valid and blocked transitions; handoff or explicit contract gap; test result.

### F015 — Configure role-specific background-verification policy

**Phase:** 2. Requisition & hiring-plan approval

**Feature:** Configure role-specific background-verification policy

**Module:** Requisition

**What it does:** For each role, configures whether background/reference verification is required after offer acceptance, the permitted verification scope, consent wording, and the onboarding gate. The approved policy is pinned to the requisition/opening.

**In Steward:** Outside

**Steward Capability:** None

**Request packet:** Not specified in matrix.

**Answer packet:** Not specified in matrix.

**Event packet:** Not specified in matrix.

**How it maps to Steward:** HireScope-owned. Steward only carries the Hiring Reviewer and Hiring Approver review tasks through the requisition approval rows.

**HireScope Responsibility:** Own policy versioning, role-level enable/disable control, consent content, opening inheritance, and immutable policy reference on the offer.

**Dependencies:** Requisition configuration; privacy/legal policy; Hiring Approver authorization

**Human responsibility:** Hiring Reviewer checks the proposed policy; Hiring Approver approves it.

**AI responsibility and limits:** AI cannot enable, disable or approve a verification policy.

**Acceptance check:** Verification policy pinned through opening and offer; cannot change retroactively.

**Full-run evidence:** screen/entry point; allowed and denied actors; object/version; valid and blocked transitions; handoff or explicit contract gap; test result.

### F016 — Submit requisition for Hiring Reviewer review

**Phase:** 2. Requisition & hiring-plan approval

**Feature:** Submit requisition for Hiring Reviewer review

**Module:** Requisition

**What it does:** Locks the submitted version and routes it to a Hiring Reviewer for evidence, scope, and policy review without changing any previously approved version, if one exists.

**In Steward:** In Steward

**Steward Capability:** askPerson; notifyMember

**Request packet:** askPerson request; NoticeRequest

**Answer packet:** askPerson answer; NoticeReceipt

**Event packet:** ask.answered; ask.withdrawn; notice.done

**How it maps to Steward:** Create a Hiring Reviewer task or proposal in Steward; HireScope changes the requisition only after the authorised approval decision.

**HireScope Responsibility:** Create immutable submission version, review queue, SLA, recommendation history, and transition history.

**Dependencies:** Requisition draft; Hiring Reviewer role; notifications

**Human responsibility:** Hiring Reviewer reviews the requisition and records a recommendation.

**AI responsibility and limits:** AI may flag missing configuration or draft a summary. It cannot approve or return a requisition.

**Acceptance check:** One immutable submission routes to the assigned reviewer in Steward, not a role broadcast.

**Full-run evidence:** screen/entry point; allowed and denied actors; object/version; valid and blocked transitions; handoff or explicit contract gap; test result.

### F017 — Approve, return, or withdraw requisition and budget

**Phase:** 2. Requisition & hiring-plan approval

**Feature:** Approve, return, or withdraw requisition and budget

**Module:** Requisition

**What it does:** A Hiring Approver approves the requisition and budget, returns it with a reason, or the authorised creator withdraws it. Returned resubmissions create a new version.

**In Steward:** In Steward

**Steward Capability:** createProposal/getProposal or askPerson/getAsk; createAudit

**Request packet:** ProposalRequest; getProposal request; no Steward requisition-withdrawal request; AuditRequest

**Answer packet:** Proposal; Proposal; no Steward requisition-withdrawal response; AuditReceipt

**Event packet:** proposal.decided; ask.answered; ask.withdrawn

**How it maps to Steward:** Use a Steward Hiring Approver approval task/proposal for approve or return; record creator withdrawal as a HireScope audit entry only; apply the decision in HireScope after acceptance.

**HireScope Responsibility:** Enforce lifecycle transitions, immutable review/approval records, budget gate, return/resubmission, and creator-only withdrawal rules.

**Dependencies:** Requisition versions; Hiring Reviewer/Hiring Approver authorization

**Human responsibility:** Hiring Reviewer verifies budget context and recommends; Hiring Approver approves the requisition and budget. The creator may withdraw their own draft or submitted requisition.

**AI responsibility and limits:** AI cannot approve, return or withdraw a requisition or budget.

**Acceptance check:** Reviewer recommendation is not approval; returned resubmission preserves older approval.

**Full-run evidence:** screen/entry point; allowed and denied actors; object/version; valid and blocked transitions; handoff or explicit contract gap; test result.

### F018 — Create opening from approved requisition

**Phase:** 3. Opening setup, approval & publication

**Feature:** Create opening from approved requisition

**Module:** Job opening

**What it does:** Creates an opening only from an approved requisition and carries forward its approved configuration.

**In Steward:** Outside

**Steward Capability:** None

**Request packet:** Not specified in matrix.

**Answer packet:** Not specified in matrix.

**Event packet:** Not specified in matrix.

**How it maps to Steward:** No Steward opening capability is evidenced.

**HireScope Responsibility:** Own opening draft/version, requisition linkage, operational posting fields, target capacity, and inherited configuration.

**Dependencies:** Approved requisition; opening/version schema

**Human responsibility:** Hiring Manager creates the opening from an approved requisition.

**AI responsibility and limits:** Not specified in matrix.

**Acceptance check:** Only approved requisition creates an opening; retain source version and stable job ID.

**Full-run evidence:** screen/entry point; allowed and denied actors; object/version; valid and blocked transitions; handoff or explicit contract gap; test result.

### F019 — Nominate stage-specific interviewers

**Phase:** 3. Opening setup, approval & publication

**Feature:** Nominate stage-specific interviewers

**Module:** Panel management

**What it does:** Selects eligible employees for a specific opening/stage panel rather than granting broad interviewer access.

**In Steward:** In Steward

**Steward Capability:** listPeople; listUnits; listReportingLines; listModuleRoles

**Request packet:** listPeople request; listUnits request; listReportingLines request with optional as_of/cursor; listModuleRoles request

**Answer packet:** PeopleList; UnitList; paginated dated reporting-line list; ModuleRoleList

**Event packet:** reporting_line.changed

**How it maps to Steward:** Read employee directory/eligibility from Steward. Reporting-line names must be resolved from listPeople; module-role changes are performed by a Steward owner/admin, not by a module API.

**HireScope Responsibility:** Persist nominations, conflict/eligibility checks, stage scope, Hiring Reviewer eligibility check, and Hiring Approver approval requirement.

**Dependencies:** Opening draft; staff directory; Hiring Reviewer review

**Human responsibility:** Hiring Manager nominates. Hiring Reviewer checks eligibility/conflicts. Hiring Approver approves the panel.

**AI responsibility and limits:** AI may flag declared conflicts or missing panel coverage; it cannot appoint or approve interviewers.

**Acceptance check:** Panel eligibility/conflict checks are stage-specific; no broad interviewer role grant.

**Full-run evidence:** screen/entry point; allowed and denied actors; object/version; valid and blocked transitions; handoff or explicit contract gap; test result.

### F020 — Approve or return opening and panel package

**Phase:** 3. Opening setup, approval & publication

**Feature:** Approve or return opening and panel package

**Module:** Opening approval

**What it does:** Hiring Reviewer reviews the opening configuration and nominated panels. Hiring Approver approves or returns the package with a reason; return requires correction and resubmission.

**In Steward:** In Steward

**Steward Capability:** createProposal/getProposal or askPerson/getAsk; createAudit

**Request packet:** ProposalRequest; getProposal request; AuditRequest; askPerson request; getAsk request

**Answer packet:** Proposal; Proposal; AuditReceipt; askPerson answer; getAsk answer

**Event packet:** proposal.decided (ProposalDecidedV1); ask.answered; ask.withdrawn

**How it maps to Steward:** Route the Hiring Reviewer and Hiring Approver tasks through Steward and update the opening only after the approver decision.

**HireScope Responsibility:** Enforce separate review and approval records, immutable history, return/resubmission, and the approved-to-publish gate.

**Dependencies:** Opening version; panel nominations; Hiring Reviewer/Hiring Approver authorization

**Human responsibility:** Hiring Reviewer reviews the package. Hiring Approver makes the publish-gate decision. HR does not review or approve.

**AI responsibility and limits:** AI may provide an advisory completeness check only; it cannot approve, return, or publish.

**Acceptance check:** Returned panel/opening stays unpublished; accepted decision pins panel and configuration.

**Full-run evidence:** screen/entry point; allowed and denied actors; object/version; valid and blocked transitions; handoff or explicit contract gap; test result.

### F021 — Activate interviewer assignment and invite

**Phase:** 3. Opening setup, approval & publication

**Feature:** Activate interviewer assignment and invite

**Module:** Interviewer activation

**What it does:** After package approval, creates a restricted stage assignment and sends an invitation; expiry/replacement remains visible.

**In Steward:** Partial - role read and member notification only

**Steward Capability:** listModuleRoles; module_roles.changed; notifyMember. No module API is documented to assign roles or create a membership invitation.

**Request packet:** listModuleRoles request; NoticeRequest

**Answer packet:** ModuleRoleList; NoticeReceipt

**Event packet:** module_roles.changed; notice.done

**How it maps to Steward:** Keep the stage assignment and invitation lifecycle in HireScope. Use notifyMember only for an existing eligible business member; Steward owner/admin role changes arrive through module_roles.changed.

**HireScope Responsibility:** Own invitation record, 24-hour activation status, stage access, replacement flow, and audit trail.

**Dependencies:** Approved panel; in-app stage assignment; Steward notices configuration

**Human responsibility:** Hiring Manager activates approved assignments; interviewers accept their scoped task.

**AI responsibility and limits:** AI cannot activate or assign an interviewer.

**Acceptance check:** No interviewer access before accepted panel decision; revocation removes assignment access.

**Full-run evidence:** screen/entry point; allowed and denied actors; object/version; valid and blocked transitions; handoff or explicit contract gap; test result.

### F022 — Publish approved opening

**Phase:** 3. Opening setup, approval & publication

**Feature:** Publish approved opening

**Module:** Publication

**What it does:** The opening creator publishes the Hiring Approver-approved version to the configured channels; publication activates candidate intake.

**In Steward:** Supported

**Steward Capability:** createBoardPost is informational only

**Request packet:** BoardPostRequest

**Answer packet:** BoardPost

**Event packet:** Not specified in matrix.

**How it maps to Steward:** Optionally publish an internal board announcement; no public job-board posting connector is evidenced.

**HireScope Responsibility:** Enforce creator-only publish, state transition, channel publication integrations, public opening page, and audit.

**Dependencies:** Approved opening; careers/job-board connectors

**Human responsibility:** The creator publishes only the approved version. Hiring Approver controls the approval gate.

**AI responsibility and limits:** AI cannot publish, unpublish, or approve an opening.

**Acceptance check:** Only approved active opening is discoverable; publication is separate from assessment readiness.

**Full-run evidence:** screen/entry point; allowed and denied actors; object/version; valid and blocked transitions; handoff or explicit contract gap; test result.

### F023 — Request suspension, reactivation, or closure

**Phase:** 3. Opening setup, approval & publication

**Feature:** Request suspension, reactivation, or closure

**Module:** Opening controls

**What it does:** A Hiring Reviewer raises a controlled request and a Hiring Approver approves or rejects it with a reason. The creating Hiring Manager executes an approved action. HR communicates applicant-visible effects only.

**In Steward:** In Steward

**Steward Capability:** askPerson/getAsk; notifyMember; createAudit

**Request packet:** AskRequest; NoticeRequest; AuditRequest

**Answer packet:** Ask via getAsk; NoticeReceipt; AuditReceipt

**Event packet:** ask.answered; ask.withdrawn; notice.done

**How it maps to Steward:** Use an ask to collect a named person's response and read it with getAsk; keep the controlled action, authority checks, and state change in HireScope.

**HireScope Responsibility:** Own action-request state, execution authority, opening lifecycle, reason, applicant effects, and communication outbox. On suspension, assessment deadlines and the 24-hour grievance window are paused, no automatic void occurs, open tasks are held, and evidence is preserved. On closure, active applicants follow the company non-proceed process.

**Dependencies:** Opening; Hiring Reviewer/Hiring Approver and creator roles; audit

**Human responsibility:** Hiring Reviewer recommends, Hiring Approver decides, and the creator executes. HR sends the approved applicant message.

**AI responsibility and limits:** AI may identify downstream impact; it cannot suspend, reactivate, close, or notify applicants.

**Acceptance check:** Reviewer recommends, approver decides, creator executes; HR communicates only.

**Full-run evidence:** screen/entry point; allowed and denied actors; object/version; valid and blocked transitions; handoff or explicit contract gap; test result.

### F024 — Discover/open a published vacancy

**Phase:** 4. Applicant discovery & application intake

**Feature:** Discover/open a published vacancy

**Module:** Public openings

**What it does:** Shows only published active openings and candidate-safe job details.

**In Steward:** Outside

**Steward Capability:** None

**Request packet:** Not specified in matrix.

**Answer packet:** Not specified in matrix.

**Event packet:** Not specified in matrix.

**How it maps to Steward:** No public vacancy discovery capability is evidenced.

**HireScope Responsibility:** Own public search/detail endpoints, opening visibility, accessibility, and closing/suspension behavior.

**Dependencies:** Published opening; public web delivery

**Human responsibility:** Candidates discover vacancies; the opening owner controls which approved openings are published.

**AI responsibility and limits:** Not specified in matrix.

**Acceptance check:** Draft, suspended and closed jobs cannot accept applications.

**Full-run evidence:** screen/entry point; allowed and denied actors; object/version; valid and blocked transitions; handoff or explicit contract gap; test result.

### F025 — Create or select applicant workspace context

**Phase:** 4. Applicant discovery & application intake

**Feature:** Create or select applicant workspace context

**Module:** Applicant identity

**What it does:** Associates an applicant with the Pente opening while keeping applicant profile, application, and employee membership distinct.

**In Steward:** Partial - guest identity/session support

**Steward Capability:** Steward linked sign-in with PKCE; requestGuestKey/listGuestKeys/revokeGuestKey for an external person limited to a module-owned scope

**Request packet:** GuestKeyRequest; listGuestKeys request; revokeGuestKey request

**Answer packet:** Guest key with awaiting_approval/active lifecycle; guest identity and scope in the sign-in check

**Event packet:** guest.accepted; guest.ended

**How it maps to Steward:** Use a guest key only for a clearly defined HireScope applicant scope. The guest can use only HireScope's permitted scope and cannot read Steward business records; HireScope still owns the applicant profile and application model.

**HireScope Responsibility:** Own applicant profile/application separation, tenant scoping, opening eligibility, and applicant-safe access.

**Dependencies:** Linked-module guest registration; applicant-profile schema; owner/admin guest-key approval

**Human responsibility:** The applicant creates or selects their own workspace context; support staff assist only with identity issues.

**AI responsibility and limits:** AI cannot create an applicant identity or expand a guest's scope.

**Acceptance check:** Applicant identity is not employee membership; cannot switch to staff role via UI.

**Full-run evidence:** screen/entry point; allowed and denied actors; object/version; valid and blocked transitions; handoff or explicit contract gap; test result.

### F026 — Submit application and resume

**Phase:** 4. Applicant discovery & application intake

**Feature:** Submit application and resume

**Module:** Application

**What it does:** Captures the version-pinned intake form, candidate details, resume/documents, and consent.

**In Steward:** Supported

**Steward Capability:** fileRecord may seal final legal artefacts, not intake storage

**Request packet:** RecordFiling + PDF

**Answer packet:** FiledRecord

**Event packet:** Not specified in matrix.

**How it maps to Steward:** Keep candidate documents in HireScope-authorised storage; use fileRecord only if legal policy calls for a sealed artefact.

**HireScope Responsibility:** Own application form/version, duplicate checks, document access control, consent, and application creation.

**Dependencies:** Published opening; document storage; privacy notice

**Human responsibility:** The applicant submits their own application, documents, and consent.

**AI responsibility and limits:** AI may not submit, alter, or decide an application.

**Acceptance check:** Submission pins configuration and consent, validates files, rejects duplicate active intake.

**Full-run evidence:** screen/entry point; allowed and denied actors; object/version; valid and blocked transitions; handoff or explicit contract gap; test result.

### F027 — Extract relevant resume facts

**Phase:** 4. Applicant discovery & application intake

**Feature:** Extract relevant resume facts

**Module:** Resume processing

**What it does:** Parses resume content into role-relevant facts for advisory review without using protected/context-only data as a score.

**In Steward:** In Steward

**Steward Capability:** completeAi; sendOutside for approved parser provider

**Request packet:** CompletionRequest; OutsideSendRequest

**Answer packet:** Completion; OutsideSend

**Event packet:** outside.answered (OutsideAnsweredV1)

**How it maps to Steward:** Route AI/provider calls through Steward gateway/relay where enabled; retain only permitted evidence and provider correlation.

**HireScope Responsibility:** Own parser orchestration, evidence model, confidence/failure handling, human review, and privacy controls.

**Dependencies:** Applicant document; AI/provider; evidence policy

**Human responsibility:** Hiring Reviewer validates extracted facts before relying on them.

**AI responsibility and limits:** AI may extract role-relevant facts only; it must not score protected information or decide eligibility.

**Acceptance check:** Resume extraction is advisory; protected/context-only facts never become scores.

**Full-run evidence:** screen/entry point; allowed and denied actors; object/version; valid and blocked transitions; handoff or explicit contract gap; test result.

### F028 — Detect/resolve duplicate candidate/application

**Phase:** 4. Applicant discovery & application intake

**Feature:** Detect/resolve duplicate candidate/application

**Module:** Duplicate handling

**What it does:** Flags possible duplicate profiles or applications for controlled Hiring Reviewer resolution without silently merging records.

**In Steward:** Outside

**Steward Capability:** None

**Request packet:** Not specified in matrix.

**Answer packet:** Not specified in matrix.

**Event packet:** Not specified in matrix.

**How it maps to Steward:** No Steward candidate-resolution capability is evidenced.

**HireScope Responsibility:** Own matching rules, Hiring Reviewer recommendation and Hiring Approver approval UI, merge/link audit, and privacy-safe candidate communication.

**Dependencies:** Applicant profiles; applications; Hiring Reviewer role

**Human responsibility:** Hiring Reviewer reviews and recommends link, merge, or cancel. Hiring Approver approves any merge or cancellation with a reason. HR communicates the approved outcome only.

**AI responsibility and limits:** AI may flag similarity only. It cannot merge profiles or cancel an application.

**Acceptance check:** No silent merge; preserve source profiles and decisions; cancellation requires authority.

**Full-run evidence:** screen/entry point; allowed and denied actors; object/version; valid and blocked transitions; handoff or explicit contract gap; test result.

### F029 — Create AI relevance summary

**Phase:** 5. Pre-screen, assessment access & exceptions

**Feature:** Create AI relevance summary

**Module:** Advisory pre-screen

**What it does:** Compares submitted evidence to configured criteria and records advisory flags; AI never qualifies, rejects, advances, or selects.

**In Steward:** In Steward

**Steward Capability:** completeAi

**Request packet:** CompletionRequest

**Answer packet:** Completion

**Event packet:** Not specified in matrix.

**How it maps to Steward:** Use metered AI calls for advisory output only; capture usage/correlation through the gateway.

**HireScope Responsibility:** Own rule boundary, immutable AI result, evidence references, confidence, review queue, and failure retry.

**Dependencies:** Application; approved criteria; AI gateway

**Human responsibility:** Hiring Reviewer considers the advisory summary; Hiring Approver makes any configured progression decision.

**AI responsibility and limits:** AI may produce relevance flags only; it cannot qualify, reject, advance, or select.

**Acceptance check:** Show evidence sources and uncertainty; no AI auto-shortlist or reject.

**Full-run evidence:** screen/entry point; allowed and denied actors; object/version; valid and blocked transitions; handoff or explicit contract gap; test result.

### F030 — Record Hiring Reviewer pre-screen recommendation

**Phase:** 5. Pre-screen, assessment access & exceptions

**Feature:** Record Hiring Reviewer pre-screen recommendation

**Module:** Pre-screen review

**What it does:** A Hiring Reviewer reviews resume and AI evidence and records qualified, pending, or not-currently-qualified recommendation with required human rationale. A Hiring Approver makes the progression decision.

**In Steward:** In Steward

**Steward Capability:** createAudit; createMessage/getMessage; notifyMember; askPerson; createProposal

**Request packet:** AuditRequest; MessageRequest; getMessage request; NoticeRequest; askPerson request; ProposalRequest

**Answer packet:** AuditReceipt; MessageReceipt; Message; NoticeReceipt; askPerson answer; Proposal

**Event packet:** notice.done; ask.answered; ask.withdrawn; proposal.decided (ProposalDecidedV1)

**How it maps to Steward:** Assign the Hiring Reviewer task in Steward; create a Hiring Approver task when approval is required. HR drafts applicant-facing email with createMessage and treats it as sent only after getMessage confirms it.

**HireScope Responsibility:** Own recommendation/decision batches, internal note versus applicant-visible status, progression gate, and access restrictions.

**Dependencies:** AI evidence; Hiring Reviewer/Hiring Approver authority; notification outbox

**Human responsibility:** Hiring Reviewer reviews and recommends. Hiring Approver makes the progression decision. HR communicates the approved applicant-visible status only.

**AI responsibility and limits:** AI provides advisory relevance evidence only. It cannot qualify, reject, advance, or select a candidate.

**Acceptance check:** Reviewer rationale required; approver alone changes progression state.

**Full-run evidence:** screen/entry point; allowed and denied actors; object/version; valid and blocked transitions; handoff or explicit contract gap; test result.

### F031 — Issue assessment invitation

**Phase:** 5. Pre-screen, assessment access & exceptions

**Feature:** Issue assessment invitation

**Module:** Assessment invitation

**What it does:** HR communicates the approved assessment invitation to a qualified candidate with start/deadline/duration, instructions, and a version-pinned assessment.

**In Steward:** In Steward

**Steward Capability:** createMessage/getMessage; notifyGuest for an active registered guest key

**Request packet:** MessageRequest; getMessage request; GuestNoticeRequest

**Answer packet:** MessageReceipt; Message; GuestNoticeReceipt

**Event packet:** Not specified in matrix.

**How it maps to Steward:** Stage an external-contact invitation in Steward Out-Tray only where the candidate is an eligible contact. For a HireScope guest, notifyGuest is a delivered system notice; track approval/delivery separately from HireScope workflow state.

**HireScope Responsibility:** Own invitation state, attempt entitlement, time controls, version pinning, and delivery outbox/retry.

**Dependencies:** Hiring Approver decision; assessment config; communications contract; active guest key when notifyGuest is used

**Human responsibility:** Hiring Approver approves the stage before HR sends. HR sends and tracks the applicant invitation; the candidate decides whether to attempt it.

**AI responsibility and limits:** AI cannot send an invitation or change an applicant state.

**Acceptance check:** Invitation shows time zone, deadline, duration, attempt and immutable package version; sent only after Steward confirmation.

**Full-run evidence:** screen/entry point; allowed and denied actors; object/version; valid and blocked transitions; handoff or explicit contract gap; test result.

### F032 — Capture readiness, permissions, and consent

**Phase:** 5. Pre-screen, assessment access & exceptions

**Feature:** Capture readiness, permissions, and consent

**Module:** Readiness & consent

**What it does:** Checks camera/microphone/connectivity where required for live-interview connectivity only (no video assessment or recording exists in this scope), captures informed consent, and provides an accessibility/accommodation path before attempt start.

**In Steward:** Outside

**Steward Capability:** None

**Request packet:** Not specified in matrix.

**Answer packet:** Not specified in matrix.

**Event packet:** Not specified in matrix.

**How it maps to Steward:** No consent/readiness API is evidenced.

**HireScope Responsibility:** Own consent record, readiness checks, candidate instructions, accessibility-safe states, and attempt-start gate.

**Dependencies:** Assessment invitation; accessibility policy

**Human responsibility:** The applicant provides consent and completes readiness steps; HR communicates support instructions.

**AI responsibility and limits:** Not specified in matrix.

**Acceptance check:** No attempt before required consent/readiness; camera use is connectivity only, not video recording.

**Full-run evidence:** screen/entry point; allowed and denied actors; object/version; valid and blocked transitions; handoff or explicit contract gap; test result.

### F033 — Request and decide accommodation

**Phase:** 5. Pre-screen, assessment access & exceptions

**Feature:** Request and decide accommodation

**Module:** Accommodation

**What it does:** Lets a candidate request an equivalent alternative. Hiring Reviewer sees the sensitive details, Hiring Approver decides the exception, and interviewers receive only required operational instructions. HR communicates the approved outcome.

**In Steward:** In Steward

**Steward Capability:** askPerson or createProposal can support reviewer/approver tasks; createAudit

**Request packet:** ProposalRequest; AuditRequest; askPerson request

**Answer packet:** Proposal; AuditReceipt; askPerson answer

**Event packet:** proposal.decided (ProposalDecidedV1); ask.answered; ask.withdrawn

**How it maps to Steward:** Assign private Hiring Reviewer and Hiring Approver tasks in Steward, limiting sensitive details to authorised reviewers.

**HireScope Responsibility:** Own accommodation record, least-privilege projection, recommendation/decision, configured equivalent path, communication outbox, and audit. Pause the no-response clock while a request is open.

**Dependencies:** Application; Hiring Reviewer/Hiring Approver roles; privacy controls

**Human responsibility:** Hiring Reviewer assesses the request; Hiring Approver decides; HR communicates the result; interviewers receive only the implementation instructions.

**AI responsibility and limits:** AI must not see sensitive details and cannot decide an accommodation.

**Acceptance check:** Sensitive accommodation details hidden from interviewers; approved instructions alone released.

**Full-run evidence:** screen/entry point; allowed and denied actors; object/version; valid and blocked transitions; handoff or explicit contract gap; test result.

### F034 — Treat an unattempted assessment as automatic cancellation

**Phase:** 5. Pre-screen, assessment access & exceptions

**Feature:** Treat an unattempted assessment as automatic cancellation

**Module:** Assessment no-response

**What it does:** When an invited applicant neither attends nor submits the assessment by the configured deadline, HireScope opens a 24-hour in-product grievance window. The application is automatically cancelled/void only after the deadline passes and the 24-hour window ends with no grievance form submitted. The system actor, under the Owner-configured policy, applies the cancellation with reason code 'no attendance and no grievance within 24 hours'. A pending accommodation, suspension, withdrawal, or timely grievance prevents the cancellation. Any unfilled reservation is released only if present, and no automatic progression or reopening occurs.

**In Steward:** Supported

**Steward Capability:** createAudit; createMessage/getMessage

**Request packet:** AuditRequest; MessageRequest; getMessage request

**Answer packet:** AuditReceipt; MessageReceipt; Message

**Event packet:** Not specified in matrix.

**How it maps to Steward:** HireScope-owned: Append the automatic-cancellation audit and stage the applicant-visible outcome through the approved communications path.

**HireScope Responsibility:** Own deadline job, attendance/submission check, 24-hour grievance-window check, automatic cancellation/void state applied by the system under the Owner-configured policy with reason code 'no attendance and no grievance within 24 hours', conditional reservation release, immutable evidence trail, and HR communication outbox.

**Dependencies:** Assessment invitation; assessment attempt; grievance window; capacity transaction

**Human responsibility:** The candidate must submit the grievance form within 24 hours to prevent automatic cancellation. HR communicates the recorded outcome; no HR review/approval changes the automatic rule.

**AI responsibility and limits:** AI cannot cancel, void, or communicate.

**Acceptance check:** At deadline open exactly 24 hours; grievance/accommodation/suspension/withdrawal blocks automatic cancellation.

**Full-run evidence:** screen/entry point; allowed and denied actors; object/version; valid and blocked transitions; handoff or explicit contract gap; test result.

### F035 — Record no-response grievance

**Phase:** 5. Pre-screen, assessment access & exceptions

**Feature:** Record no-response grievance

**Module:** Assessment no-response grievance

**What it does:** Lets a no-response candidate submit a grievance form within the fixed 24-hour in-product window after an unattempted assessment. The only permitted outcome is retest eligibility.

**In Steward:** Outside

**Steward Capability:** None

**Request packet:** Not specified in matrix.

**Answer packet:** Not specified in matrix.

**Event packet:** Not specified in matrix.

**How it maps to Steward:** No Steward grievance-form capability is evidenced; HireScope owns the form.

**HireScope Responsibility:** Own the fixed 24-hour no-response grievance form, submission timestamp, and handoff to retest eligibility.

**Dependencies:** Unattempted assessment; 24-hour grievance window

**Human responsibility:** The candidate submits the grievance form within 24 hours. HR communicates the recorded outcome only.

**AI responsibility and limits:** AI cannot file or decide a no-response grievance.

**Acceptance check:** Submit grievance within fixed window; record timestamp and one durable acknowledgement.

**Full-run evidence:** screen/entry point; allowed and denied actors; object/version; valid and blocked transitions; handoff or explicit contract gap; test result.

### F036 — Decide retest eligibility after timely grievance

**Phase:** 5. Pre-screen, assessment access & exceptions

**Feature:** Decide retest eligibility after timely grievance

**Module:** Assessment cancellation exception

**What it does:** After automatic cancellation is prevented by a timely grievance, a Hiring Reviewer reviews the explanation and a Hiring Approver may approve a six-month retest eligibility date. This creates a later linked replacement application for an eligible open position and never reopens the original application. The original application moves to a closed terminal state in every outcome.

**In Steward:** In Steward

**Steward Capability:** createAudit; createMessage/getMessage; askPerson; createProposal

**Request packet:** AuditRequest; MessageRequest; getMessage request; askPerson request; ProposalRequest

**Answer packet:** AuditReceipt; MessageReceipt; Message; askPerson answer; Proposal

**Event packet:** ask.answered; ask.withdrawn; proposal.decided (ProposalDecidedV1)

**How it maps to Steward:** Assign Hiring Reviewer and Hiring Approver retest tasks in Steward and send the resulting applicant notice through Steward after the decision.

**HireScope Responsibility:** Own evidence reference, recommendation/decision, `retest_eligible_at`, duplicate/position checks, linked replacement application, original-application closed terminal state, access controls, and HR communication outbox.

**Dependencies:** Timely grievance; assessment attempt window; Hiring Reviewer/Hiring Approver authority; evidence record; open position

**Human responsibility:** Hiring Reviewer assesses the timely grievance; Hiring Approver decides retest eligibility; HR communicates the decision.

**AI responsibility and limits:** AI may summarise a grievance only. It cannot decide eligibility or reopen an application.

**Acceptance check:** All original outcomes terminal; six-month retest is a linked replacement for an eligible opening, never reopen original.

**Full-run evidence:** screen/entry point; allowed and denied actors; object/version; valid and blocked transitions; handoff or explicit contract gap; test result.

### F037 — Start configured assessment attempt

**Phase:** 6. Assessment delivery, submission & grievances

**Feature:** Start configured assessment attempt

**Module:** Assessment delivery

**What it does:** Delivers version-pinned work sample, reading/spoken items, structured questions, timing, attempts, and required sections.

**In Steward:** Outside

**Steward Capability:** None

**Request packet:** Not specified in matrix.

**Answer packet:** Not specified in matrix.

**Event packet:** Not specified in matrix.

**How it maps to Steward:** No assessment delivery capability is evidenced.

**HireScope Responsibility:** Own attempt creation, timer, section/item rendering, response capture, and immutable version references.

**Dependencies:** Readiness; assessment configuration; media storage

**Human responsibility:** The applicant starts the permitted attempt after consent and readiness checks.

**AI responsibility and limits:** Not specified in matrix.

**Acceptance check:** Server-trusted timers/attempt limits; stage and section order pinned; no skipped mandatory section.

**Full-run evidence:** screen/entry point; allowed and denied actors; object/version; valid and blocked transitions; handoff or explicit contract gap; test result.

### F038 — Submit text/media response

**Phase:** 6. Assessment delivery, submission & grievances

**Feature:** Submit text/media response

**Module:** Response capture

**What it does:** Captures each answer and media version within permitted retry rules; final submission is immutable.

**In Steward:** Supported

**Steward Capability:** sendOutside may relay approved media/transcription service

**Request packet:** OutsideSendRequest

**Answer packet:** OutsideSend

**Event packet:** outside.answered (OutsideAnsweredV1)

**How it maps to Steward:** Use relay only for an approved external processor; HireScope remains system of record for submission and media metadata.

**HireScope Responsibility:** Own response/media records, upload security, retry limits, final lock, and audit.

**Dependencies:** Assessment attempt; secure media storage

**Human responsibility:** The applicant submits responses; authorised staff access only the permitted final evidence.

**AI responsibility and limits:** AI may process approved media only; it cannot edit or submit a response.

**Acceptance check:** Final response immutable; allowed retries retain versions; no video upload or recording.

**Full-run evidence:** screen/entry point; allowed and denied actors; object/version; valid and blocked transitions; handoff or explicit contract gap; test result.

### F039 — Record technical interruption and grievance

**Phase:** 6. Assessment delivery, submission & grievances

**Feature:** Record technical interruption and grievance

**Module:** Interruption & grievance

**What it does:** Lets a candidate report a technical interruption during an attempt; locks the affected attempt for Hiring Reviewer review and Hiring Approver decision. The outcome may be a reattempt, decided by the Hiring Approver after a Hiring Reviewer recommendation.

**In Steward:** In Steward

**Steward Capability:** askPerson; createAudit; createMessage/getMessage

**Request packet:** askPerson request; AuditRequest; MessageRequest; getMessage request

**Answer packet:** askPerson answer; AuditReceipt; MessageReceipt; Message

**Event packet:** ask.answered; ask.withdrawn

**How it maps to Steward:** Create private reviewer/approver tasks for the grievance and use Steward audit/message primitives for the outcome.

**HireScope Responsibility:** Own technical-interruption grievance policy/window, evidence, locked state, recommendation/decision, reattempt, and HR applicant-message outbox.

**Dependencies:** Attempt; Hiring Reviewer/Hiring Approver authority; notification outbox

**Human responsibility:** Hiring Reviewer assesses the grievance; Hiring Approver decides reattempt or other exception; HR communicates the outcome.

**AI responsibility and limits:** AI may summarise submitted evidence only. It cannot decide a grievance or reattempt.

**Acceptance check:** Interrupted attempt locked and unscored until authorised exception; no silent reset.

**Full-run evidence:** screen/entry point; allowed and denied actors; object/version; valid and blocked transitions; handoff or explicit contract gap; test result.

### F040 — Flag possible scripted delivery

**Phase:** 6. Assessment delivery, submission & grievances

**Feature:** Flag possible scripted delivery

**Module:** Voice integrity

**What it does:** Compares permitted speech baselines defined in the approved assessment configuration against submitted audio for advisory integrity flagging, with an accommodation exemption for speech or accent differences; cannot auto-fail or decide progression.

**In Steward:** Supported

**Steward Capability:** completeAi; sendOutside

**Request packet:** CompletionRequest; OutsideSendRequest

**Answer packet:** Completion; OutsideSend

**Event packet:** outside.answered (OutsideAnsweredV1)

**How it maps to Steward:** Use approved AI/service relay where needed; retain provider failure/correlation data.

**HireScope Responsibility:** Own consent gate, limited-purpose analysis, flag/result immutability, human review, and deletion schedule.

**Dependencies:** Consent; media recordings; privacy/retention policy; approved speech baselines

**Human responsibility:** Hiring Reviewer assesses an integrity flag; Hiring Approver decides any permitted follow-up.

**AI responsibility and limits:** AI may create an advisory integrity flag only; it cannot fail a candidate or decide progression.

**Acceptance check:** Integrity flag advisory; speech/accent accommodations exempt where required; no automatic failure.

**Full-run evidence:** screen/entry point; allowed and denied actors; object/version; valid and blocked transitions; handoff or explicit contract gap; test result.

### F041 — Candidate withdrawal

**Phase:** 6. Assessment delivery, submission & grievances

**Feature:** Candidate withdrawal

**Module:** Candidate withdrawal

**What it does:** Lets a candidate withdraw their own assessment before final submission, or withdraw the whole application at any non-terminal stage. Post-submission withdrawal preserves submitted evidence, stops any in-flight AI evaluation, and cancels open Hiring Reviewer and Hiring Approver tasks. The withdrawal records a mandatory reason, stops the active attempt, releases any unfilled reservation where applicable, and prevents later progression.

**In Steward:** Supported

**Steward Capability:** createAudit; createMessage

**Request packet:** AuditRequest; MessageRequest

**Answer packet:** AuditReceipt; MessageReceipt

**Event packet:** Not specified in matrix.

**How it maps to Steward:** Use Steward audit for the candidate-initiated withdrawal and Steward messaging for the HR applicant communication.

**HireScope Responsibility:** Own self-service withdrawal control, reason capture, attempt lock, immutable withdrawal record, capacity release, and applicant-status transition.

**Dependencies:** Active assessment/application; communication outbox

**Human responsibility:** The candidate initiates withdrawal. HR communicates confirmation if required; no reviewer or approver decision is needed for a candidate's own withdrawal.

**AI responsibility and limits:** AI cannot initiate or decide a candidate withdrawal.

**Acceptance check:** Own withdrawal needs reason, stops attempts/AI/tasks, releases only unfilled reservation and forbids later advance.

**Full-run evidence:** screen/entry point; allowed and denied actors; object/version; valid and blocked transitions; handoff or explicit contract gap; test result.

### F042 — Lock submission and report completion status

**Phase:** 6. Assessment delivery, submission & grievances

**Feature:** Lock submission and report completion status

**Module:** Assessment completion

**What it does:** Marks completion state, prevents edits, and makes the packet available for authorised review without auto-progression.

**In Steward:** Outside

**Steward Capability:** None

**Request packet:** Not specified in matrix.

**Answer packet:** Not specified in matrix.

**Event packet:** Not specified in matrix.

**How it maps to Steward:** No assessment state capability is evidenced.

**HireScope Responsibility:** Own completion rules, immutable final submission, status, audit, and Hiring Reviewer queue projection.

**Dependencies:** Required responses; timer; response records

**Human responsibility:** Hiring Reviewer receives the completed packet for review. HR has no review or approval task.

**AI responsibility and limits:** AI may evaluate evidence only through the advisory process; it cannot progress a candidate.

**Acceptance check:** Submission completion locks evidence but never auto-advances; reviewer receives task.

**Full-run evidence:** screen/entry point; allowed and denied actors; object/version; valid and blocked transitions; handoff or explicit contract gap; test result.

### F043 — Control resume/context reveal

**Phase:** 7. Evidence review, progression & Hiring Manager input

**Feature:** Control resume/context reveal

**Module:** Blind review

**What it does:** Keeps resume and context-only information hidden during the blind review and scoring stages until the configured score lock, then reveals only to authorised roles. The pre-screen is exempt because it necessarily reviews the resume before scoring.

**In Steward:** Outside

**Steward Capability:** None

**Request packet:** Not specified in matrix.

**Answer packet:** Not specified in matrix.

**Event packet:** Not specified in matrix.

**How it maps to Steward:** No Steward blind-review capability is evidenced.

**HireScope Responsibility:** Own release gate, projections by role, access audit, and server-side redaction.

**Dependencies:** Blind-stage definitions; AI/human review locks; policy middleware

**Human responsibility:** Hiring Reviewer and Hiring Approver follow the configured release gate; Hiring Manager sees only released evidence.

**AI responsibility and limits:** AI cannot reveal or withhold applicant information or change the blind-review gate.

**Acceptance check:** Blind stage hides context before decision lock; pre-screen exception explicit; Manager sees released projection only.

**Full-run evidence:** screen/entry point; allowed and denied actors; object/version; valid and blocked transitions; handoff or explicit contract gap; test result.

### F044 — Score configured evidence with rationale

**Phase:** 7. Evidence review, progression & Hiring Manager input

**Feature:** Score configured evidence with rationale

**Module:** AI evaluation

**What it does:** Produces area-level, evidence-pinned advisory scores and low-confidence indicators against the approved version.

**In Steward:** In Steward

**Steward Capability:** completeAi

**Request packet:** CompletionRequest

**Answer packet:** Completion

**Event packet:** Not specified in matrix.

**How it maps to Steward:** Use Steward AI gateway for metering/provider access; output must be tagged advisory and never execute a workflow decision.

**HireScope Responsibility:** Own rubric mapping, immutable AI evaluations/areas, provenance, retry/failure recovery, and data minimisation.

**Dependencies:** Locked assessment; criteria; AI gateway

**Human responsibility:** Hiring Reviewer reviews evidence and validates or overrides advisory results; Hiring Approver makes a configured decision.

**AI responsibility and limits:** AI may generate evidence-pinned advisory scores and confidence flags only; it cannot decide an outcome.

**Acceptance check:** Scores retain criteria/version/evidence/rationale/confidence, separate from human scores.

**Full-run evidence:** screen/entry point; allowed and denied actors; object/version; valid and blocked transitions; handoff or explicit contract gap; test result.

### F045 — Confirm or override AI evidence

**Phase:** 7. Evidence review, progression & Hiring Manager input

**Feature:** Confirm or override AI evidence

**Module:** Human review

**What it does:** An authorised reviewer confirms or overrides each advisory result, retaining human rationale separate from the AI record.

**In Steward:** In Steward

**Steward Capability:** createAudit; askPerson/getAsk

**Request packet:** AuditRequest; askPerson request; getAsk request

**Answer packet:** AuditReceipt; askPerson answer; getAsk answer

**Event packet:** ask.answered; ask.withdrawn

**How it maps to Steward:** Assign Hiring Reviewer confirmation/override and, where required, Hiring Approver decision tasks through Steward; HireScope records the rationale and workflow state.

**HireScope Responsibility:** Own review and approval records, immutable separation, confidence handling, role-based access, and decision gates.

**Dependencies:** AI evaluation; Hiring Reviewer/Hiring Approver roles; audit store

**Human responsibility:** Hiring Reviewer validates or overrides advisory evidence. Hiring Approver makes the configured decision. HR does not review evidence.

**AI responsibility and limits:** AI results remain advisory and immutable. AI cannot override a human or decide progression.

**Acceptance check:** Human override retains original AI output and reason; HR cannot review or override.

**Full-run evidence:** screen/entry point; allowed and denied actors; object/version; valid and blocked transitions; handoff or explicit contract gap; test result.

### F046 — Advance, hold, reject, or invite next stage

**Phase:** 7. Evidence review, progression & Hiring Manager input

**Feature:** Advance, hold, reject, or invite next stage

**Module:** Progression decision

**What it does:** A Hiring Approver records the human decision after a Hiring Reviewer recommendation and exactly one confidential internal note. HR sends the resulting applicant-visible status message.

**In Steward:** In Steward

**Steward Capability:** createMessage/getMessage; createAudit; createProposal/getProposal or askPerson/getAsk

**Request packet:** ProposalRequest; getProposal request; AuditRequest; MessageRequest; getMessage request; askPerson request; getAsk request

**Answer packet:** Proposal; Proposal; AuditReceipt; MessageReceipt; Message; askPerson answer; getAsk answer

**Event packet:** proposal.decided (ProposalDecidedV1); ask.answered; ask.withdrawn

**How it maps to Steward:** Route review and approval through Steward tasks/proposals and deliver every applicant status email through Steward.

**HireScope Responsibility:** Own recommendation/decision record, stage transition, visibility boundary, outbox payload, and delivery failure handling.

**Dependencies:** Hiring Reviewer/Hiring Approver decision; applicant status; notification outbox

**Human responsibility:** Hiring Reviewer recommends; Hiring Approver advances, holds, rejects, or invites; HR communicates the approved outcome.

**AI responsibility and limits:** AI may provide advisory evidence only. It cannot change a stage or communicate an outcome.

**Acceptance check:** One confidential internal note per decision; HR receives only approved applicant-safe wording.

**Full-run evidence:** screen/entry point; allowed and denied actors; object/version; valid and blocked transitions; handoff or explicit contract gap; test result.

### F047 — Read released applicant evidence and add a separate comment

**Phase:** 7. Evidence review, progression & Hiring Manager input

**Feature:** Read released applicant evidence and add a separate comment

**Module:** Hiring Manager review

**What it does:** After the relevant Hiring Approver decision locks, the assigned Hiring Manager may read the permitted applicant evidence/status for that opening and add a Hiring Manager observation. The comment is separate from every AI/evaluator/HR record and can never become a progression or selection decision.

**In Steward:** Supported

**Steward Capability:** createAudit

**Request packet:** AuditRequest

**Answer packet:** AuditReceipt

**Event packet:** Not specified in matrix.

**How it maps to Steward:** Append the comment and released-view access to the agreed audit trail; no Steward recruitment-decision capability is used.

**HireScope Responsibility:** Own release gate, read-only projection, comment record, comment immutability/history, and server-side denial of confidential Hiring Reviewer and Hiring Approver notes.

**Dependencies:** Locked Hiring Approver decision; opening assignment; policy middleware

**Human responsibility:** Hiring Manager may observe only after the decision gate. Hiring Reviewer/Hiring Approver retain their separate records; HR has no decision task.

**AI responsibility and limits:** AI may summarise permitted evidence only; it cannot act as the Hiring Manager or change the release gate.

**Acceptance check:** Manager observation available only for assigned opening after decision lock; cannot alter outcome.

**Full-run evidence:** screen/entry point; allowed and denied actors; object/version; valid and blocked transitions; handoff or explicit contract gap; test result.

### F048 — Cancel or decide not to proceed with a candidate

**Phase:** 7. Evidence review, progression & Hiring Manager input

**Feature:** Cancel or decide not to proceed with a candidate

**Module:** Candidate cancellation

**What it does:** Lets the company decide not to proceed with a candidate at any non-terminal stage, including when the role becomes obsolete or an unavoidable situation prevents continuation; a stage is non-terminal until the application is closed. A required reason is retained. The action stops future tasks, releases any unfilled reservation, preserves evidence, and prevents automatic progression. For an obsolete role, affected candidates follow a bulk non-proceed path with one Hiring Reviewer recommendation and one Hiring Approver decision per candidate or batch, then opening closure. Candidate-initiated cancellation is handled by the Candidate withdrawal feature.

**In Steward:** In Steward

**Steward Capability:** createProposal/getProposal or askPerson/getAsk; createAudit; createMessage

**Request packet:** ProposalRequest; getProposal request; AuditRequest; MessageRequest; askPerson request; getAsk request

**Answer packet:** Proposal; Proposal; AuditReceipt; MessageReceipt; askPerson answer; getAsk answer

**Event packet:** proposal.decided (ProposalDecidedV1); ask.answered; ask.withdrawn

**How it maps to Steward:** Assign the non-proceed recommendation/decision tasks to Hiring Reviewer and Hiring Approver in Steward; use Steward messaging for HR applicant communication.

**HireScope Responsibility:** Own cancellation reason taxonomy (including 'role obsolete'), stage-aware eligibility, immutable recommendation/decision, task cancellation, capacity release, applicant-state transition, and notification outbox.

**Dependencies:** Active application; Hiring Reviewer/Hiring Approver authority; capacity transaction; communication outbox

**Human responsibility:** Hiring Reviewer recommends a non-proceed action; Hiring Approver decides it. The candidate can cancel their own application; HR communicates the approved company decision.

**AI responsibility and limits:** AI may identify a workflow exception for human review. It cannot cancel, reject, or mark a candidate as non-proceed.

**Acceptance check:** Mandatory non-proceed reason; stop tasks and preserve evidence; company cancellation needs review/approval.

**Full-run evidence:** screen/entry point; allowed and denied actors; object/version; valid and blocked transitions; handoff or explicit contract gap; test result.

### F049 — Schedule live interview

**Phase:** 8. Live interview coordination & evaluation

**Feature:** Schedule live interview

**Module:** Scheduling

**What it does:** Creates a candidate/interviewer schedule for a configured stage, including modality, instructions, and reschedule/cancel status. HR communicates the approved schedule to the applicant.

**In Steward:** In Steward

**Steward Capability:** getFreeBusy; createProposal; createMessage

**Request packet:** getFreeBusy request; ProposalRequest; MessageRequest

**Answer packet:** FreeBusy; Proposal; MessageReceipt

**Event packet:** Not specified in matrix.

**How it maps to Steward:** Use getFreeBusy for permitted availability, then create delegated interview tasks and approved candidate/staff messages in Steward.

**HireScope Responsibility:** Own interview attempt, selected time, meeting details, stage rules, candidate eligibility, cancellation/reschedule record, and communication outbox.

**Dependencies:** Hiring Approver stage decision; panel; calendar access

**Human responsibility:** Hiring Reviewer recommends and Hiring Approver decides stage eligibility. The Hiring Manager schedules the interview. HR sends candidate scheduling communications; interviewers evaluate only their assigned stage.

**AI responsibility and limits:** AI may assist scheduling suggestions only. It cannot decide eligibility or send applicant messages.

**Acceptance check:** Manager selects schedule; conflicts/reschedule/cancel preserved; HR sends approved details via Steward.

**Full-run evidence:** screen/entry point; allowed and denied actors; object/version; valid and blocked transitions; handoff or explicit contract gap; test result.

### F050 — Expose assignment-scoped brief

**Phase:** 8. Live interview coordination & evaluation

**Feature:** Expose assignment-scoped brief

**Module:** Interviewer brief

**What it does:** Gives each interviewer only authorised candidate information, schedule, prior applicant-visible HR messages, and scoring criteria.

**In Steward:** In Steward

**Steward Capability:** listPeople/listModuleRoles support identity/assignment verification

**Request packet:** listPeople request; listModuleRoles request

**Answer packet:** PeopleList; ModuleRoleList

**Event packet:** Not specified in matrix.

**How it maps to Steward:** Resolve participant identity from Steward; do notuse it to expose peer scores or confidential HR material.

**HireScope Responsibility:** Own least-privilege data projection, stage assignment check, and access audit.

**Dependencies:** Stage interviewer assignment; policy middleware

**Human responsibility:** Interviewer reviews only the assigned stage. Hiring Reviewer/Hiring Approver decisions remain hidden unless released by policy.

**AI responsibility and limits:** Not specified in matrix.

**Acceptance check:** Interviewer sees assigned stage only, no peer scores or confidential internal note.

**Full-run evidence:** screen/entry point; allowed and denied actors; object/version; valid and blocked transitions; handoff or explicit contract gap; test result.

### F051 — Submit independent interviewer evaluation

**Phase:** 8. Live interview coordination & evaluation

**Feature:** Submit independent interviewer evaluation

**Module:** Evaluation

**What it does:** Captures each interviewer's independent section-level score/comments and locks it after submission.

**In Steward:** Supported

**Steward Capability:** createAudit

**Request packet:** AuditRequest

**Answer packet:** AuditReceipt

**Event packet:** Not specified in matrix.

**How it maps to Steward:** Append immutable submission metadata to Steward audit if governance policy requires it.

**HireScope Responsibility:** Own scorecard, validation, immutability, deadline, and separation from peer evaluations/HR decision.

**Dependencies:** Configured interview criteria; assigned interviewer

**Human responsibility:** Interviewers evaluate only their assigned stage. Hiring Reviewer and Hiring Approver receive only the permitted decision view; HR does not review the scorecard.

**AI responsibility and limits:** AI may summarise permitted evidence for review but cannot alter an interviewer evaluation or decide an outcome.

**Acceptance check:** Independent section scores validate and lock on submit; another interviewer cannot read them.

**Full-run evidence:** screen/entry point; allowed and denied actors; object/version; valid and blocked transitions; handoff or explicit contract gap; test result.

### F052 — Track completion without peer-score exposure

**Phase:** 8. Live interview coordination & evaluation

**Feature:** Track completion without peer-score exposure

**Module:** Panel completion

**What it does:** Shows completion status but never another interviewer's score/comments; hands the completed set to the Hiring Reviewer.

**In Steward:** In Steward

**Steward Capability:** notifyMember

**Request packet:** NoticeRequest

**Answer packet:** NoticeReceipt

**Event packet:** notice.done

**How it maps to Steward:** Send overdue internal reminders through Steward notifications when supported.

**HireScope Responsibility:** Own completion aggregation without composite decision, Hiring Reviewer handoff state, and deadline/escalation logic.

**Dependencies:** Individual evaluations; Hiring Reviewer queue

**Human responsibility:** Hiring Reviewer receives the completed set for review. Interviewers remain independent; Hiring Approver has no peer-score exposure beyond the permitted decision view.

**AI responsibility and limits:** AI may summarise completed evidence for the reviewer but cannot produce a composite decision.

**Acceptance check:** Completion counts show status only; missing panel members do not imply zero score.

**Full-run evidence:** screen/entry point; allowed and denied actors; object/version; valid and blocked transitions; handoff or explicit contract gap; test result.

### F053 — Replace missing evaluator or create authorised retake

**Phase:** 8. Live interview coordination & evaluation

**Feature:** Replace missing evaluator or create authorised retake

**Module:** Replacement/retake

**What it does:** Hiring Reviewer records a valid reason and recommends a new attempt/panel where needed. Hiring Approver authorises the replacement/retake, preserves originals, and makes only the valid retake eligible for progression. HR communicates the outcome.

**In Steward:** In Steward

**Steward Capability:** askPerson; notifyMember; createAudit

**Request packet:** AuditRequest; NoticeRequest; askPerson request

**Answer packet:** AuditReceipt; NoticeReceipt; askPerson answer

**Event packet:** ask.answered; ask.withdrawn; notice.done

**How it maps to Steward:** Create or reassign the authorised evaluator task in Steward and route reviewer/approver authorization through a task/proposal.

**HireScope Responsibility:** Own reason, new assignment/attempt, immutable history, confidential retake note, SLA escalation, and applicant-message outbox.

**Dependencies:** Interview attempt; panel; Hiring Reviewer/Hiring Approver roles

**Human responsibility:** Hiring Reviewer recommends; Hiring Approver authorises; HR communicates; interviewers evaluate their assignment only.

**AI responsibility and limits:** AI cannot replace an evaluator or authorise a retake.

**Acceptance check:** Retake/replacement needs human decision and new linked attempt; original retained, only valid attempt used.

**Full-run evidence:** screen/entry point; allowed and denied actors; object/version; valid and blocked transitions; handoff or explicit contract gap; test result.

### F054 — Record final selection

**Phase:** 9. Selection, verification & offer management

**Feature:** Record final selection

**Module:** Selection

**What it does:** A Hiring Reviewer records a recommendation after all required stages. A Hiring Approver records the final human disposition; selection reserves capacity atomically but does not itself fill a position.

**In Steward:** In Steward

**Steward Capability:** createAudit; createProposal/getProposal or askPerson/getAsk

**Request packet:** ProposalRequest; getProposal request; AuditRequest; askPerson request; getAsk request

**Answer packet:** Proposal; Proposal; AuditReceipt; askPerson answer; getAsk answer

**Event packet:** proposal.decided (ProposalDecidedV1); ask.answered; ask.withdrawn

**How it maps to Steward:** Assign final reviewer and approver tasks in Steward; HireScope applies the accepted decision and reservation transaction.

**HireScope Responsibility:** Own recommendation/decision records, capacity reservation, internal/applicant messages, and audit.

**Dependencies:** All required stages; Hiring Reviewer/Hiring Approver roles; opening capacity

**Human responsibility:** Hiring Reviewer recommends final disposition; Hiring Approver selects or declines. HR communicates the approved applicant outcome only.

**AI responsibility and limits:** AI may provide advisory evidence and cannot select, decline, reserve capacity, or draft a final decision.

**Acceptance check:** Two simultaneous selections cannot over-reserve; selection reserves but never fills.

**Full-run evidence:** screen/entry point; allowed and denied actors; object/version; valid and blocked transitions; handoff or explicit contract gap; test result.

### F055 — Approve budget and senior role before offer drafting

**Phase:** 9. Selection, verification & offer management

**Feature:** Approve budget and senior role before offer drafting

**Module:** Pre-offer approval

**What it does:** Before an offer draft is created, a Hiring Approver confirms the approved budget and, for a role marked senior, approves the selected candidate and proposed offer path. This is a blocking pre-offer gate.

**In Steward:** In Steward

**Steward Capability:** createProposal/getProposal or askPerson/getAsk; createAudit

**Request packet:** ProposalRequest; getProposal request; AuditRequest; askPerson request; getAsk request

**Answer packet:** Proposal; Proposal; AuditReceipt; askPerson answer; getAsk answer

**Event packet:** proposal.decided (ProposalDecidedV1); ask.answered; ask.withdrawn

**How it maps to Steward:** Create and track the budget/senior-role approval task in Steward; retain the accepted decision and audit context.

**HireScope Responsibility:** Own role-seniority rule, budget check, blocking gate, immutable approval/return record, expiry/reapproval rules, and offer-draft enablement. If returned or rejected, no offer draft is created and the candidate stays selected-pending; the reservation is released only after a Hiring Approver decision not to proceed.

**Dependencies:** Final selection; approved requisition budget; role seniority flag from the requisition; Hiring Approver authority

**Human responsibility:** Hiring Reviewer verifies supporting evidence and budget context and recommends. Hiring Approver approves the budget and senior-role gate before offer drafting. HR has no review or approval task.

**AI responsibility and limits:** AI may summarise approved evidence but cannot approve a budget, senior role, or offer draft.

**Acceptance check:** Missing budget/senior-role approval blocks offer drafting; return leaves selected-pending reservation.

**Full-run evidence:** screen/entry point; allowed and denied actors; object/version; valid and blocked transitions; handoff or explicit contract gap; test result.

### F056 — Create candidate-specific offer

**Phase:** 9. Selection, verification & offer management

**Feature:** Create candidate-specific offer

**Module:** Offer management

**What it does:** Creates an offer for a selected candidate only after the mandatory pre-offer budget/senior-role approval, with role, department, manager, employment type, compensation, joining date, location, expiry, and template/version. Offer content (compensation and terms) requires Hiring Reviewer recommendation and Hiring Approver approval before it is prepared for the candidate.

**In Steward:** Supported

**Steward Capability:** fileRecord can seal a final PDF record; no offer API/e-sign capability evidenced

**Request packet:** RecordFiling + PDF

**Answer packet:** FiledRecord

**Event packet:** Not specified in matrix.

**How it maps to Steward:** HireScope-owned: Optionally file an approved final offer PDF/hash as legal record; do not infer e-signature, offer approval, or offer generation capabilities.

**HireScope Responsibility:** Own offer data/template, pre-offer gate, human review/approval policy, versioning, expiry, candidate link, and access controls.

**Dependencies:** Selection; approved budget and, for a senior role, senior-role approval (mandatory, blocking); legal/template policy; document generation

**Human responsibility:** Hiring Reviewer reviews the offer content and recommends; Hiring Approver approves it. HR prepares the approved candidate-visible document only.

**AI responsibility and limits:** AI may draft standard language under human control; it cannot generate a final offer, approve it, or send it.

**Acceptance check:** Approved content/version required; draft only after gate; no invented Steward offer/e-sign API.

**Full-run evidence:** screen/entry point; allowed and denied actors; object/version; valid and blocked transitions; handoff or explicit contract gap; test result.

### F057 — Send/track offer communication

**Phase:** 9. Selection, verification & offer management

**Feature:** Send/track offer communication

**Module:** Offer communication

**What it does:** Delivers the approved candidate-visible offer and tracks message approval/delivery. Outcome recording belongs to the next row.

**In Steward:** In Steward

**Steward Capability:** createMessage/getMessage; fileRecord

**Request packet:** MessageRequest; getMessage request; RecordFiling + PDF

**Answer packet:** MessageReceipt; Message; FiledRecord

**Event packet:** Not specified in matrix.

**How it maps to Steward:** Stage the outward offer message in Steward Out-Tray and check message status; file final artefact if required. Candidate action method/e-sign remains a gap.

**HireScope Responsibility:** Own offer lifecycle, candidate portal/action capture or external-result ingestion, reminder/expiry job, and applicant status.

**Dependencies:** Offer record; communications approval; candidate response method

**Human responsibility:** Hiring Approver approves the offer content; HR sends and tracks the applicant communication; the candidate accepts, declines, or withdraws.

**AI responsibility and limits:** AI cannot send or approve an offer communication.

**Acceptance check:** Out-Tray awaiting_approval is not sent; cancelled or stale offer cannot be sent as current.

**Full-run evidence:** screen/entry point; allowed and denied actors; object/version; valid and blocked transitions; handoff or explicit contract gap; test result.

### F058 — Record accepted, declined, cancelled, or expired offer

**Phase:** 9. Selection, verification & offer management

**Feature:** Record accepted, declined, cancelled, or expired offer

**Module:** Offer outcome

**What it does:** Acceptance triggers consent and the post-acceptance verification case where the role policy requires it, or releases the onboarding gate directly where it does not. Onboarding is released only after the verification review is complete. Decline/cancellation/expiry releases unfilled reservation and communicates the resulting status.

**In Steward:** In Steward

**Steward Capability:** createAudit; createMessage/getMessage

**Request packet:** AuditRequest; MessageRequest; getMessage request

**Answer packet:** AuditReceipt; MessageReceipt; Message

**Event packet:** Not specified in matrix.

**How it maps to Steward:** Append outcome audit and send only applicant-visible notices via staged messages where applicable.

**HireScope Responsibility:** Own outcome state, atomic reservation release, onboarding trigger, and closure/suspension rules.

**Dependencies:** Offer; capacity transaction; post-acceptance verification case where required; notification outbox

**Human responsibility:** The candidate records their own response. Hiring Reviewer recommends and Hiring Approver decides any company withdrawal of an offer, with a mandatory reason. HR communicates the recorded outcome and onboarding status.

**AI responsibility and limits:** AI cannot record or decide an offer outcome.

**Acceptance check:** Accept/decline/expire idempotent; no onboarding before required verification clearance.

**Full-run evidence:** screen/entry point; allowed and denied actors; object/version; valid and blocked transitions; handoff or explicit contract gap; test result.

### F059 — Create post-acceptance background/reference verification case

**Phase:** 9. Selection, verification & offer management

**Feature:** Create post-acceptance background/reference verification case

**Module:** Conditional verification

**What it does:** After the candidate accepts the offer, and only where the approved role-level policy requires it, HR obtains/records the required consent after acceptance and initiates a SpringVerify background/reference verification case using permitted data. If the candidate refuses consent, the resulting action is a human decision by Hiring Reviewer recommendation and Hiring Approver decision. The provider case is linked to the application/accepted offer and is not a candidate decision. SpringVerify is an unconfirmed provider dependency.

**In Steward:** In Steward

**Steward Capability:** sendOutside; createAudit

**Request packet:** AuditRequest; OutsideSendRequest

**Answer packet:** AuditReceipt; OutsideSend

**Event packet:** outside.answered (OutsideAnsweredV1)

**How it maps to Steward:** Use sendOutside for the approved SpringVerify integration and createAudit for the verification request trail.

**HireScope Responsibility:** Own accepted-offer and role-policy gate, consent, verification-case state, minimum-data payload, provider correlation, retry/error handling, authorised result access, retention policy, and onboarding gate.

**Dependencies:** Accepted offer; role-specific verification policy; candidate consent; SpringVerify API contract; privacy/legal review

**Human responsibility:** HR communicates and records consent after acceptance only.

**AI responsibility and limits:** AI cannot start, approve or act on a verification.

**Acceptance check:** Consent after acceptance only; provider unconfirmed; failed provider call is not candidate rejection.

**Full-run evidence:** screen/entry point; allowed and denied actors; object/version; valid and blocked transitions; handoff or explicit contract gap; test result.

### F060 — Review verification outcome and record authorised action

**Phase:** 9. Selection, verification & offer management

**Feature:** Review verification outcome and record authorised action

**Module:** Conditional verification

**What it does:** A Hiring Reviewer reviews the returned SpringVerify result and records a recommendation. A Hiring Approver records any permitted action or exception. A provider result never automatically rejects, selects, accepts, or declines an applicant/offer; HR communicates the approved outcome.

**In Steward:** In Steward

**Steward Capability:** createAudit; createMessage; createProposal/getProposal or askPerson/getAsk

**Request packet:** ProposalRequest; getProposal request; AuditRequest; MessageRequest; askPerson request; getAsk request

**Answer packet:** Proposal; Proposal; AuditReceipt; MessageReceipt; askPerson answer; getAsk answer

**Event packet:** proposal.decided (ProposalDecidedV1); ask.answered; ask.withdrawn

**How it maps to Steward:** Assign reviewer/approver verification tasks in Steward; the human decision, never the provider response, controls the HireScope outcome.

**HireScope Responsibility:** Own outcome ingestion, result access controls, recommendation/decision rationale, adverse-result process where applicable, onboarding gate, and HR communication outbox.

**Dependencies:** SpringVerify case/result; Hiring Reviewer/Hiring Approver authority; legal policy

**Human responsibility:** Hiring Reviewer reviews; Hiring Approver decides a permitted action/exception; HR communicates. No HR review or approval task exists.

**AI responsibility and limits:** AI may summarise permitted result data only. It cannot make an adverse action or automatically change offer/onboarding status.

**Acceptance check:** Provider result advisory to humans; adverse result cannot automatically reject or release onboarding.

**Full-run evidence:** screen/entry point; allowed and denied actors; object/version; valid and blocked transitions; handoff or explicit contract gap; test result.

### F061 — Create onboarding case after verification clearance

**Phase:** 10. Onboarding handoff & coordination

**Feature:** Create onboarding case after verification clearance

**Module:** Onboarding handoff

**What it does:** Creates exactly one recruitment-side onboarding case after verification clearance and retains external-onboarding reference/status.

**In Steward:** Partial - documented inter-module call, no onboarding offer evidenced

**Steward Capability:** callModule can invoke an owner-accepted operation offered by another module; no specific onboarding operation is documented in Steward.

**Request packet:** callModule request with the provider's declared input and, for a write, an idempotency key

**Answer packet:** Provider-defined declared output

**Event packet:** No generic module-call completion event

**How it maps to Steward:** Call an onboarding operation only when an onboarding module has declared and the business owner has accepted that operation. Otherwise retain a manual/external handoff reference.

**HireScope Responsibility:** Own onboarding record, one-case invariant, external reference, capacity reservation continuity, and applicant-visible status.

**Dependencies:** Accepted offer; verification review complete, or verification not required by role policy; accepted onboarding module offer or external handoff contract

**Human responsibility:** HR/IT onboarding owners create and work the post-acceptance case.

**AI responsibility and limits:** AI cannot create or approve an onboarding case.

**Acceptance check:** Exactly one onboarding case per accepted/cleared application; manual handoff if no accepted module operation.

**Full-run evidence:** screen/entry point; allowed and denied actors; object/version; valid and blocked transitions; handoff or explicit contract gap; test result.

### F062 — Track onboarding tasks, owners, and exceptions

**Phase:** 10. Onboarding handoff & coordination

**Feature:** Track onboarding tasks, owners, and exceptions

**Module:** Onboarding coordination

**What it does:** Tracks requested HR/IT/account tasks, due dates, status, notes, and authorised exceptions without claiming a full HRMS workflow.

**In Steward:** In Steward

**Steward Capability:** createProposalPlan/getProposalPlan; listModuleTasks/getTask/updateTaskStatus; notifyMember

**Request packet:** ProposalPlanRequest; getProposalPlan request; listModuleTasks request; getTask request; TaskStatusRequest; NoticeRequest

**Answer packet:** ProposalPlan; ProposalPlan; TaskList; Task; Task; NoticeReceipt

**Event packet:** proposal_plan.decided (ProposalPlanDecidedV1); notice.done; task.changed

**How it maps to Steward:** Use Steward tasks/proposal plan where adopted for staff work; synchronize linked task IDs/statuses rather than duplicating task truth.

**HireScope Responsibility:** Own onboarding-case context, task-to-case links, completion gate, external handoff, and access rules.

**Dependencies:** Accepted offer; verification review complete or not required; task contract; HR/IT owners

**Human responsibility:** Assigned HR, IT, and business owners update their tasks; the Hiring Approver or onboarding owner approves authorised exceptions.

**AI responsibility and limits:** AI may remind or summarise tasks only; it cannot complete, reassign, or approve an exception.

**Acceptance check:** Task truth stays in Steward; synchronise IDs and status; completion requires all mandatory tasks/exceptions.

**Full-run evidence:** screen/entry point; allowed and denied actors; object/version; valid and blocked transitions; handoff or explicit contract gap; test result.

### F063 — Coordinate secure employee-account activation

**Phase:** 10. Onboarding handoff & coordination

**Feature:** Coordinate secure employee-account activation

**Module:** Secure work account activation

**What it does:** Requests/provisions a work account through the approved identity process and sends a secure activation notice without a password in email.

**In Steward:** Partial - member notification only

**Steward Capability:** notifyMember for an existing eligible member. No member/account-provision write API is documented for attached modules.

**Request packet:** NoticeRequest

**Answer packet:** NoticeReceipt

**Event packet:** notice.done

**How it maps to Steward:** Use notifyMember only after the person is already an eligible Steward member. Keep account provisioning and activation status outside Steward's module API; do not store or send credentials.

**HireScope Responsibility:** Own onboarding task, requested account attributes, activation status reference, and exception trail.

**Dependencies:** Identity/account-provision process; onboarding case; Steward notices configuration

**Human responsibility:** The Organisation Admin owns member identity creation via the approved invitation path; IT provisions the work account attributes; HR coordinates employee communication without exposing passwords.

**AI responsibility and limits:** AI cannot provision or activate an employee account.

**Acceptance check:** No password by email; existing-member notify only; actual provisioning outside module API.

**Full-run evidence:** screen/entry point; allowed and denied actors; object/version; valid and blocked transitions; handoff or explicit contract gap; test result.

### F064 — Record completed, failed, or cancelled onboarding

**Phase:** 10. Onboarding handoff & coordination

**Feature:** Record completed, failed, or cancelled onboarding

**Module:** Onboarding outcome

**What it does:** Records recruitment-side status. Completion triggers the 'Create fill and close vacancy' row. Failure/cancellation releases reservation and routes any resulting application decision to Hiring Reviewer recommendation then Hiring Approver decision with a mandatory reason.

**In Steward:** In Steward

**Steward Capability:** createAudit; createMessage/getMessage

**Request packet:** AuditRequest; MessageRequest; getMessage request

**Answer packet:** AuditReceipt; MessageReceipt; Message

**Event packet:** Not specified in matrix.

**How it maps to Steward:** Append outcome audit and send status communication through Steward where applicable.

**HireScope Responsibility:** Own onboarding status transition, capacity transaction, application closure/suspension, and notification outbox. Completion triggers 'Create fill and close vacancy'.

**Dependencies:** Onboarding case; selection; capacity transaction

**Human responsibility:** Authorised onboarding owners record the verified outcome. Any resulting application decision goes to Hiring Reviewer recommendation then Hiring Approver decision with a mandatory reason; HR communicates any applicant-visible status.

**AI responsibility and limits:** AI cannot record or decide an onboarding outcome.

**Acceptance check:** Completed/failed/cancelled idempotent; release or fill capacity once, decision consequences human-authorised.

**Full-run evidence:** screen/entry point; allowed and denied actors; object/version; valid and blocked transitions; handoff or explicit contract gap; test result.

### F065 — Create employment record from completed onboarding

**Phase:** 11. Employee record creation & maintenance

**Feature:** Create employment record from completed onboarding

**Module:** Employee directory

**What it does:** Creates one permanent employee profile from verified onboarding data only after onboarding completion; does not create a duplicate during the case.

**In Steward:** Outside

**Steward Capability:** listPeople/listUnits/listReportingLines; no employee-write API evidenced

**Request packet:** listPeople request; listUnits request; listReportingLines request

**Answer packet:** PeopleList; UnitList; listReportingLines answer

**Event packet:** reporting_line.changed

**How it maps to Steward:** Reconcile/display Steward people/org context if it is the source. No direct employee-record write to Steward is evidenced; treat write synchronisation as a gap.

**HireScope Responsibility:** Own the scoped employee profile, source-onboarding link, uniqueness check, creation audit, and document references.

**Dependencies:** Completed onboarding; employee schema; directory contract; source-of-truth field map approved before build

**Human responsibility:** HR creates the record after verified onboarding completion.

**AI responsibility and limits:** AI cannot create or alter an employment record.

**Acceptance check:** Employee created once after completed onboarding, not at offer acceptance or case creation.

**Full-run evidence:** screen/entry point; allowed and denied actors; object/version; valid and blocked transitions; handoff or explicit contract gap; test result.

### F066 — Maintain limited employment profile

**Phase:** 11. Employee record creation & maintenance

**Feature:** Maintain limited employment profile

**Module:** Employee profile

**What it does:** Lets HR maintain scoped name, work email, designation, department, manager, employment status, joining date, location, documents, and history. Excludes payroll, leave, attendance, performance, mobility, and offboarding. HireScope owns only fields that Steward does not own.

**In Steward:** Outside

**Steward Capability:** listPeople; listUnits; listReportingLines

**Request packet:** listPeople request; listUnits request; listReportingLines request

**Answer packet:** PeopleList; UnitList; listReportingLines answer

**Event packet:** reporting_line.changed

**How it maps to Steward:** Read/reconcile directory values from Steward as agreed. No documented employee profile update API means HireScope must not overwrite Steward master data.

**HireScope Responsibility:** Own fields explicitly approved for current scope, validation, provenance, change history, and access control; define source-of-truth field map before build.

**Dependencies:** Employee profile; HR policy; data ownership decision

**Human responsibility:** HR maintains approved employment fields and history.

**AI responsibility and limits:** AI cannot create, alter, or delete employment profile fields.

**Acceptance check:** Field-level ownership enforced; no payroll/leave/attendance/performance/mobility/offboarding expansion.

**Full-run evidence:** screen/entry point; allowed and denied actors; object/version; valid and blocked transitions; handoff or explicit contract gap; test result.

### F067 — Maintain employment document references

**Phase:** 11. Employee record creation & maintenance

**Feature:** Maintain employment document references

**Module:** Employee documents

**What it does:** Associates verified onboarding/employment document records with the employee profile and records history.

**In Steward:** Partial - sealed final-record and deletion-duty support only

**Steward Capability:** fileRecord for declared, immutable final PDF records; createDeletionReceipt only after deleting module-held copies required by a Steward deletion duty.

**Request packet:** RecordFiling + PDF; DeletionReceiptRequest referencing the deletion event

**Answer packet:** FiledRecord; DeletionReceipt

**Event packet:** business.purged/module.disabled and record-related deletion duties where the accepted manifest requires deletion

**How it maps to Steward:** File a legally sealed final PDF only when its declared record kind applies. Keep ordinary document metadata/storage in HireScope; a deletion receipt is not a delete operation for Steward's immutable records.

**HireScope Responsibility:** Own document metadata/access policy, link to employee record, retention/legal-hold enforcement, and audit.

**Dependencies:** Employee record; document storage; legal policy

**Human responsibility:** Authorised records staff link verified documents and enforce retention/access policy.

**AI responsibility and limits:** AI cannot link, alter or delete employment documents.

**Acceptance check:** Only declared final PDFs sealed; ordinary documents remain scoped references with history.

**Full-run evidence:** screen/entry point; allowed and denied actors; object/version; valid and blocked transitions; handoff or explicit contract gap; test result.

### F068 — Maintain reserved, filled, and available capacity

**Phase:** 12. Position fulfilment, closure & record retention

**Feature:** Maintain reserved, filled, and available capacity

**Module:** Headcount

**What it does:** Calculates available capacity as target minus (reserved + filled); completed onboarding increases filled and does not reopen capacity.

**In Steward:** Outside

**Steward Capability:** None

**Request packet:** Not specified in matrix.

**Answer packet:** Not specified in matrix.

**Event packet:** Not specified in matrix.

**How it maps to Steward:** No recruitment-capacity capability is evidenced.

**HireScope Responsibility:** Own row-locked/transactional capacity logic, selection reservation, release triggers, and audit.

**Dependencies:** Opening target; selection; onboarding records

**Human responsibility:** Hiring Manager and authorised approvers manage capacity within approved headcount rules; any headcount increase goes through requisition and budget approval.

**AI responsibility and limits:** Not specified in matrix.

**Acceptance check:** Available = target - reserved - filled; committed legacy count includes filled and must be converted correctly.

**Full-run evidence:** screen/entry point; allowed and denied actors; object/version; valid and blocked transitions; handoff or explicit contract gap; test result.

### F069 — Create fill and close vacancy

**Phase:** 12. Position fulfilment, closure & record retention

**Feature:** Create fill and close vacancy

**Module:** Position close

**What it does:** Creates a position-fill record at onboarding completion; when the final vacancy is filled, closes the opening and notifies remaining active applicants. On auto-closure, remaining active applicants follow a documented system policy with a reason (company non-proceed).

**In Steward:** Outside

**Steward Capability:** createMessage/getMessage; createAudit

**Request packet:** MessageRequest; getMessage request; AuditRequest

**Answer packet:** MessageReceipt; Message; AuditReceipt

**Event packet:** Not specified in matrix.

**How it maps to Steward:** Stage applicant-visible closure notices via Steward message flow and append governance event.

**HireScope Responsibility:** Own position-fill record, auto-close rule, opening/application transitions, and read-only historical opening.

**Dependencies:** Onboarding completion; capacity; notification outbox

**Human responsibility:** The system creates the fill after completed onboarding. Manual closure follows 'Request suspension, reactivation, or closure': Hiring Reviewer recommends, Hiring Approver decides, and the creator executes; HR communicates applicant-visible closure.

**AI responsibility and limits:** AI cannot create a fill or close a vacancy.

**Acceptance check:** Final fill auto-closes once; remaining applicants get documented non-proceed reason and approved channel messages.

**Full-run evidence:** screen/entry point; allowed and denied actors; object/version; valid and blocked transitions; handoff or explicit contract gap; test result.

### F070 — Retain, export, legal-hold, and delete records

**Phase:** 12. Position fulfilment, closure & record retention

**Feature:** Retain, export, legal-hold, and delete records

**Module:** Record retention

**What it does:** Executes the retention and legal-hold policy defined in 'Configure retention, legal hold, and audit policy': provides append-only provenance, authorised audit/report export, scheduled retention deletion, and legal-hold override.

**In Steward:** Partial - audit, sealed-record, and deletion-duty support only

**Steward Capability:** createAudit; fileRecord for declared immutable PDF record kinds; createDeletionReceipt after a Steward deletion duty. A legal hold defers relevant delete-mode duties, but no retention/legal-hold administration API is documented.

**Request packet:** AuditRequest; RecordFiling + PDF; DeletionReceiptRequest referencing the deletion event

**Answer packet:** AuditReceipt; FiledRecord; DeletionReceipt

**Event packet:** business.purged/module.disabled and applicable deletion-duty events; legal hold can defer delete-mode delivery

**How it maps to Steward:** Write cross-system audit entries, file declared sealed reports where policy requires, and acknowledge deletion only after HireScope deletes module-held data. Do not treat Steward as retention administration or general recruitment storage.

**HireScope Responsibility:** Own retention jobs, legal-hold ACL, domain audit store, export controls, and deletion execution.

**Dependencies:** All domain records; legal policy; storage lifecycle

**Human responsibility:** Authorised records staff manage retention, export, and deletion; authorised legal/compliance staff place and release legal holds.

**AI responsibility and limits:** AI cannot place a hold, export, or delete.

**Acceptance check:** Held record cannot be purged; receipt only after module-held data deletion; export authorised and audited.

**Full-run evidence:** screen/entry point; allowed and denied actors; object/version; valid and blocked transitions; handoff or explicit contract gap; test result.

### F071 — Apply historical access rules after manual opening closure

**Phase:** 12. Position fulfilment, closure & record retention

**Feature:** Apply historical access rules after manual opening closure

**Module:** Manual closure access

**What it does:** During retention/legal hold after a manual Hiring Manager closure: HR accesses only the communication history required to support the applicant; Hiring Reviewer and Hiring Approver retain policy-bound historical access; the assigned Hiring Manager sees only permitted historical evidence and applicant-visible decisions; interviewers lose historical evidence/decision access; the Organisation Owner receives SLA/audit metadata only. Access after auto-closure follows the same policy-bound rules.

**In Steward:** Supported

**Steward Capability:** createAudit

**Request packet:** AuditRequest

**Answer packet:** AuditReceipt

**Event packet:** Not specified in matrix.

**How it maps to Steward:** Append access-policy changes and historical access to the agreed governance audit where required.

**HireScope Responsibility:** Own post-closure ACL projection, server-side redaction, access-log events, legal-hold override, and retention deletion transition.

**Dependencies:** Closed opening; retention/legal hold; actor role and opening assignment

**Human responsibility:** Hiring Reviewer/Hiring Approver historical access is policy-bound. HR accesses only communication history required to support the applicant.

**AI responsibility and limits:** Not specified in matrix.

**Acceptance check:** Closed HR view communication-only; interviewers lose historical evidence; Owner sees metadata only.

**Full-run evidence:** screen/entry point; allowed and denied actors; object/version; valid and blocked transitions; handoff or explicit contract gap; test result.

### F072 — Report funnel, SLA, headcount, and workflow health

**Phase:** 13. Reporting, workflow operations & audit

**Feature:** Report funnel, SLA, headcount, and workflow health

**Module:** Recruitment reporting

**What it does:** Reports vacancy/application funnel, drop-off, stage/SLA, capacity, delivery failure, and staffing operations without automated hiring decisions.

**In Steward:** Partial - documented usage reporting only

**Steward Capability:** listUsage; listUsageSources

**Request packet:** listUsage request; listUsageSources request

**Answer packet:** Usage counts by source, event, and day with exact distinct-person totals; usage-source list

**Event packet:** Not specified in matrix.

**How it maps to Steward:** Use Steward usage/source-health data for integrations only; keep recruitment metrics and calculations in HireScope.

**HireScope Responsibility:** Own operational reporting model, fair-use metrics, report authorization, and exports.

**Dependencies:** Domain event data; accepted usage pull; source health; audit policy

**Human responsibility:** Authorised operations owners interpret reports and decide any action.

**AI responsibility and limits:** AI may summarise reporting data only; it cannot make hiring or staffing decisions.

**Acceptance check:** Funnel/SLA/capacity calculated consistently; reports cannot initiate hiring decisions.

**Full-run evidence:** screen/entry point; allowed and denied actors; object/version; valid and blocked transitions; handoff or explicit contract gap; test result.

### F073 — Deliver/retry workflow notifications

**Phase:** 13. Reporting, workflow operations & audit

**Feature:** Deliver/retry workflow notifications

**Module:** Notification operations

**What it does:** Writes applicant-visible state and outbox record atomically, sends through approved channel, retries failures without reversing the business transition.

**In Steward:** In Steward

**Steward Capability:** createMessage/getMessage; notifyMember; notifyGuest only if confirmed

**Request packet:** MessageRequest; getMessage request; NoticeRequest; GuestNoticeRequest

**Answer packet:** MessageReceipt; Message; NoticeReceipt; GuestNoticeReceipt

**Event packet:** notice.done

**How it maps to Steward:** Use Steward messaging/alerts where applicable and retain message IDs/status; candidate guest delivery requires contract confirmation.

**HireScope Responsibility:** Own notification templates/context, transactional outbox, retries, dead-letter handling, delivery provenance, and confidentiality filtering.

**Dependencies:** Outbox worker; communications contract

**Human responsibility:** HR communicates applicant-facing messages; authorised operations staff manage retry exceptions.

**AI responsibility and limits:** AI may draft approved language only; it cannot send, retry, or alter a business transition.

**Acceptance check:** Retry same logical delivery without duplicates; failed send never reverses domain transition.

**Full-run evidence:** screen/entry point; allowed and denied actors; object/version; valid and blocked transitions; handoff or explicit contract gap; test result.

### F074 — Monitor AI, calendar, and external service failures

**Phase:** 13. Reporting, workflow operations & audit

**Feature:** Monitor AI, calendar, and external service failures

**Module:** Integration resilience

**What it does:** Tracks health, retries recoverable failures, surfaces safe human action, and preserves submitted evidence/state.

**In Steward:** In Steward

**Steward Capability:** sendOutside; setSourceState; completeAi; getFreeBusy

**Request packet:** CompletionRequest; OutsideSendRequest; setSourceState request; getFreeBusy request

**Answer packet:** Completion; OutsideSend; setSourceState answer; FreeBusy

**Event packet:** outside.answered (OutsideAnsweredV1)

**How it maps to Steward:** Route approved providers through Steward relay/gateway and report connector health; do not mutate candidate outcome on provider failure.

**HireScope Responsibility:** Own workflow retry policy, idempotency, failure UI, recovery authorisation, and preserved domain evidence.

**Dependencies:** External-provider contracts; worker queue; audit

**Human responsibility:** Authorised operations owners assess failures and approve recovery actions.

**AI responsibility and limits:** AI may report its own failure state but cannot authorise retries or recover workflow state.

**Acceptance check:** Unavailable/rate-limited service preserves evidence and exposes recoverable state; no synthetic success.

**Full-run evidence:** screen/entry point; allowed and denied actors; object/version; valid and blocked transitions; handoff or explicit contract gap; test result.

### F075 — Audit sensitive access and business transitions

**Phase:** 13. Reporting, workflow operations & audit

**Feature:** Audit sensitive access and business transitions

**Module:** Security & provenance

**What it does:** Records actor, authority, tenant, object, reason, correlation, timestamp, and outcome for sensitive actions and access denials.

**In Steward:** In Steward

**Steward Capability:** createAudit

**Request packet:** AuditRequest

**Answer packet:** AuditReceipt

**Event packet:** Not specified in matrix.

**How it maps to Steward:** Append agreed cross-system events to Steward audit; HireScope retains sufficient domain-levelaudit history to explain its own decisions.

**HireScope Responsibility:** Own append-only domain audit, access logging, trace correlation, report export, and evidence retention.

**Dependencies:** Policy middleware; all workflow services

**Human responsibility:** Authorised users perform actions; governance staff review the immutable audit trail.

**AI responsibility and limits:** Not specified in matrix.

**Acceptance check:** Every sensitive read/transition/denial records actor, role, tenant, object, version, reason, correlation and result.

**Full-run evidence:** screen/entry point; allowed and denied actors; object/version; valid and blocked transitions; handoff or explicit contract gap; test result.

## Authoring-pass completion record — 2026-12-02

Only this dispatch and hirescope-steward-mockup.html were changed by this task. Matrix and handbook remain unchanged. No live sandbox state, message, notice, task, role or registration was changed.

Implemented in EXISTING screens:

- Assessment stage/section/question editor, section/question ordering and add/remove; Aptitude, Verbal and Technical MCQ examples for newly created packages; explicit MCQ options/key and descriptive rubric; validation and nested totals in library/package/job-stage views. Changing MCQ options clears the key. Legacy flat stages are projected losslessly into a section; saving an editable draft persists nested sections. Approved originals stay unchanged.
- Existing notification dialog now identifies intended named Steward recipient, Home/system-email destination and review request; distinguishes local preview from delivery; package handoff opens the exact package. Assigned reviewer/approver checks protect decisions and queues.
- Existing HR candidate page points to Steward Mail/Out-Tray, shows no confirmed delivery when none exists, and explains separate hiring-decision/message approval. HR/Admin no longer receive candidate scorecards from this surface; Manager observation requires the existing released-evidence flag. Package answer keys/rubrics are hidden in HR/Admin operational previews.
- Existing legacy HR-review wording is corrected in displayed candidate/assessment context without rewriting historical stored records.

Validation: JavaScript syntax passed; 220 existing role/screen/detail render cases passed; targeted requisition/package submit→named reviewer→named approver→attachment tests passed, including wrong-actor denial and package deep link. Nested save/read/reload, invalid key/duplicate options/empty sections, legacy preservation, section reorder and question add/remove passed. Native browser checks covered nested controls, key invalidation, HR Mail surface and notification dialog; desktop and390px mobile inspected; console showed no errors. Every nonempty matrix cell and all75 ledger cards verified present.

Remaining FULL-dispatch work: all missing baseline features and known behavioral conflicts above remain open, especially opening/panel authority, lifecycle Reviewer→Approver→creator sequence, production auth/delivery, actual candidate decision-lock records, complete historical ACL, budget/offer/verification/onboarding/employment flows. No new absent workflow screens were added in this pass. Local mock role checks/evidence flags are not production security or confirmed Steward decisions.

Suggested future invocation: “Run HIRESCOPE_MOCKUP_DISPATCH.md in full mode. Implement all75 matrix features in the existing HTML, preserve existing data and Steward design, simulate integrations locally, leave sandbox and all other files untouched, and report feature-by-feature validation and remaining gaps.”
