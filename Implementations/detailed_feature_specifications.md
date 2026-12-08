# HireScope — Detailed Feature Specifications

**Version:** 1.4 · **Prepared:** 8 December 2026  
**Product:** HireScope in the single Pente workspace  
**First-release boundary:** Steward-connected recruitment from member sign-in and job listing through HR release and delivery tracking of a candidate-specific offer letter.  
**Status:** Product specification for architecture and build planning; no connected service or acceptance test is claimed to exist by this document.

## 1. Source order and interpretation

1. The [8 December demo transcript](<../mockup update/0812demome.m4a.md>) confirms that Steward sign-in and roles must work in the first phase; Docket stores/processes applicant documents and interview screenshots and runs candidate search; HireScope saves application form data and assessment packages. The product-owner correction of 8 December 2026 controls Docket shortlist invitations, AI-scored online progression, live-interview ranking, and HR offer release. For other product behavior, `../mockup update/hirescope-steward-mockup.html` takes precedence over older TSV workflow descriptions. Seeded data, local storage, simulated switchboard rows, and sample scores are demonstrations, not production authorisation or proof of delivery.
2. `../mockup update/HireScope_Master_Feature_Matrix.tsv` supplies the 75-row feature inventory, intended responsibility boundaries, and candidate Steward interactions where the mockup does not supersede them. A listed Steward operation remains subject to confirmation against the actual connected contract.
3. `Master_Requirements.md` supplies stable `MR-001`–`MR-075` IDs. This file expands them into `FS-01`–`FS-18` and checkable `AC-xx.y` criteria. The later product-owner correction takes precedence for its named workflows; otherwise a contradiction with the controlling mockup must be corrected before implementation uses this file.
4. `../mockup update/HireScope_Mockup_Feature_Gaps_v4.md` identifies remaining connected-work gaps and the release boundary. This specification states the required behavior and marks dependencies; it does **not** resolve those gaps, approve legal text, choose service contracts, or turn preview data into real evidence. Gap resolution belongs to the later architecture and delivery work.

### 1.1 Scope vocabulary

| Label | Meaning |
| --- | --- |
| **Release** | Must work end to end for recruitment through offer-letter release, subject to the named live-use decisions and connected contracts. |
| **Reconciled** | The TSV feature is implemented through the mockup's different flow; it must not become an extra approval or publication step. |
| **Future prototype** | May be displayed for review in the mockup but is excluded from first-release implementation and acceptance. |
| **Pending decision/contract** | A required rule or integration cannot be safely activated until its named input is confirmed. Its dependent acceptance remains blocked, not silently waived. |

The release **ends when HR has issued the approved-template offer letter and its actual delivery state is tracked**. Candidate signed acceptance/decline, SpringVerify/background verification, onboarding, employee records, position fill, and offboarding are outside this release. No future prototype's demo state may satisfy a release check.

### 1.2 Actors and authority

| Actor | Allowed responsibility in the release | Boundary |
| --- | --- | --- |
| Organisation Owner | Publish versioned recruitment, delivery, retention, and audit policy; view aggregate governance/SLA metadata. | Does not read individual applicant evidence, scores, offer amounts, or employee profiles by virtue of Owner role. |
| Organisation Admin | Maintain Pente staff access through the approved Steward path; administer reasoned holds and exports; view permitted operations metadata. | Cannot publish Owner policy or decide applicant outcomes. Broad export needs another Admin's approval. |
| Hiring Manager | Draft/revise own job listing and assessment package; execute an approved listing lifecycle action; see released evidence and add a separate observation. | Cannot approve own listing/package, access another manager's job, or turn an observation into a candidate decision. |
| Hiring Reviewer | Review assigned listing/package and discretionary candidate exceptions; recommend human outcomes where this specification requires them. | Does not review each Docket shortlist, AI score, stage pass/fail, or interview rank. |
| Hiring Approver | Make assigned, reasoned final listing/package, lifecycle, and discretionary exception decisions. | Must be a different person from the Reviewer and relevant creator; does not decide routine score progression or top rank. |
| HR | Review Docket shortlist exceptions, invite every validated eligible applicant, coordinate schedules/panel, send applicant email, review scores/comments, and release the offer. | Cannot alter stored scores or ranked eligibility; must review candidate-facing wording before sending. |
| Interviewer | Read one approved application/stage brief and submit an independent locked scorecard. | No previous-stage score, peer score/comment, confidential accommodation reason, or unrelated application. |
| Applicant guest | Explore available jobs, submit own application, use assigned guest assessment, report exceptions, withdraw, and read own status. | No internal evidence, scores, approval notes, other candidates, or in-app offer negotiation. |
| System under approved package/policy | Validate Docket shortlist eligibility, apply complete AI-scored online threshold results, calculate live scores/rank, and cancel no-response applications after the grievance window. | Every automatic transition cites approved rule and package version, input evidence, calculation, time, and system actor; exceptions remain pending. |
| AI/Docket | Docket returns an evidence-linked eligible shortlist; AI returns evidence-linked online assessment scores. | Neither service grants access, sends a message, or writes recruitment status directly. |

One Steward identity may have several roles. Switching the active view changes navigation only; each request still checks the current grant, Pente context, record assignment, and action authority. A revoked or inactive member loses access immediately under the connected session/role contract.

### 1.3 Shared product rules

- **Record identity and snapshots.** Every listing, approved package version, published opening, application, attempt, decision, message, offer, and audit event has a stable ID and relevant version/time provenance. Application and attempt evidence stay bound to the version actually shown or used. Later approved package changes affect only unstarted future stages, with prior evidence retained.
- **Separation of duties.** Reviewer recommendation and Approver decision are distinct records. The assigned actors must be current members with the required grants; the Approver cannot be the listing creator or the same person as the Reviewer. Do not infer authority from a UI label or email address.
- **Scored decision invariant.** HireScope applies approved, version-pinned threshold and ranking rules only to complete, validated Docket/AI/interviewer evidence. It may mark online pass/fail and the top eligible candidate offer-ready without per-candidate Reviewer/Approver decisions. A missing, uncertain, mismatched, tied, or failed input stays pending for resolution. Only HR releases applicant email and the offer. The no-response rule in FS-10 is a separate system terminal action.
- **Applicant visibility.** The guest area shows application stage/status, assigned instructions, deadlines, and permitted own responses. Internal rationale, confidential notes, AI scores, peer scorecards, accommodation details, and offer terms remain outside the guest area. Offer negotiation and signed response are by HR email, with response handling reserved for a future release.
- **Time and reversibility.** Store event timestamps with an unambiguous time zone; display the intended local time consistently. A deadline check uses the stored instant and the applicable approved policy. A late or replayed action cannot reverse a terminal outcome. Suspension cancels existing active clocks and records their old values; only an authorised reactivation creates new clocks.
- **Messaging.** Record the business transition and its intended communication together. Delivery is a separate state; failure or retry does not reverse the hiring decision, create a second decision, or imply that the applicant received the message.
- **Audit.** Denied access, sensitive reads, policy changes, human decisions, system cancellation, evidence changes, holds/exports, offers, and operator recovery include actor, authority, Pente scope, object/related IDs, version, reason, time, outcome, and correlation. Preview history is not production audit evidence.
- **Privacy and accessibility.** Expose only fields required for the actor's task. Assessment alternatives preserve the evaluated competency. Form validation must identify the affected field and allow correction; keyboard/focus and narrow-screen navigation must preserve the same permitted actions. The final privacy notice and interview identity-evidence treatment remain pending decisions.

### 1.4 Canonical record relationships and state boundaries

| Record | Required links and lifecycle rule |
| --- | --- |
| Owner policy | Published immutable version plus optional draft. New package submission cites the active version; existing approved packages and in-progress application evidence keep their own pinned history. |
| Assessment package | Family/version, author, stages/sections/areas, policy version, submission snapshot, Reviewer record, Approver record, approval reference. Only an approved exact version may attach to a listing. |
| Job listing | Hiring Manager, Pente, submitted versions, approved budget/visibility, named Reviewer/Approver, approved package reference, decision history, and closure request history. Draft → Pending Review → Pending Approval → Approved or returned/rejected; resubmission makes a new version. |
| Published opening | Stable job ID produced by final listing approval; approved listing/package/Owner-policy snapshots, advertised time, application window, operational status, capacity. Interview start is a separate event. |
| Applicant profile and application | Profile may identify a person; each opening has its own application ID. The application pins intake notice/form/listing/package/policy versions and has its own evidence, clocks, status, possible-match review, decisions, and retention state. Different openings never silently merge applications. |
| Assessment attempt | Application, stage, attempt number, version, readiness/consent, section progress, final locked responses, exception/valid-attempt history, AI scores and rule-applied outcome. A replacement attempt never deletes the earlier one. |
| Interview plan/scorecard | Application/stage/attempt, HR coordinator, named panel employee IDs, schedule, phone/email confirmation, required evidence, each independent final scorecard. |
| Offer | Top-ranked offer-ready application, HR score/comment review, approved listing terms, offer/template version, HR sender, recipient, letter body, signed-copy due instant, send attempts and delivery reference. Offer release reserves capacity; it does not mark a position filled. |

Display labels may differ from persisted state names, but the state machine must distinguish draft, submitted/review, approved, published, suspended, closed, awaiting Docket shortlist, invite-ready, invited/assessment in progress, awaiting evidence evaluation, held for exception, stage passed/failed, offer-ready/withdrawn/cancelled, and offer pending. A terminal application cannot be silently reopened. Historical approval and evidence remain inspectable according to retention and role policy.

## 2. Detailed release features

### FS-01 — Steward sign-in, Pente scope, and role projection

**Covers:** MR-001, MR-005, MR-006. **Owner of decision:** Steward identity for authentication; HireScope for application authorisation.

**Entry and flow.** **Phase 01 delivers this working sign-in and role foundation before other modules.** A staff member begins Steward's confirmed authorisation-code/PKCE or signed-fragment entry flow. HireScope accepts only a verified Steward identity, active Pente membership, module access and current role grant, then exposes only that member's granted HireScope workspaces. If the installed Steward contract uses a session/callback, bind it to the initiated transaction and supported sign-out; if it uses a signed fragment on each request, preserve the verified request context rather than inventing a local login. A member with several roles may choose an active workspace view among existing grants. Applicant guests use a separate approved application-scoped invitation/session path. Public vacancy browsing is the only anonymous read-only route; application submission and later candidate actions require the confirmed applicant/guest scope.

**Permissions and failure.** Every route checks the signed/trusted identity, active Pente membership, current role grant, record relationship, and action assignment. Module disablement, inactive membership, role revocation, expired session, or invalid callback denies access. No request accepts a client-supplied Pente ID, role, or assignment as authority. Denial is audited without exposing the inaccessible record's contents. A guest key is not treated as a staff identity or universal applicant account until its actual contract confirms that use.

**Acceptance criteria.**

- **AC-01.1:** A member with valid Steward identity and current HireScope grant reaches only a permitted Pente role view; failed/disabled sign-in creates no usable HireScope session.
- **AC-01.2:** Switching role navigation does not grant a missing role or another listing/application; direct route/API attempts remain denied and audited.
- **AC-01.3:** Session expiry, sign-out, member deactivation, and grant revocation block the next protected request, including a stale open browser page.
- **AC-01.4:** No HireScope flow stores or verifies a local staff password; guest access cannot read another guest's application.
- **AC-01.5:** Before Phase 02 starts, connected Phase 01 evidence shows a valid Steward sign-in opening a permitted role entry, a multi-role member switching only among granted views, and unauthenticated, revoked, disabled, wrong-Pente and missing-role requests denied by Fastify. Later modules reuse this guard.

### FS-02 — Staff directory, member administration, and role assignments

**Covers:** MR-002, MR-007–MR-010. **User surfaces:** Steward Settings/Members, Organisation Admin member/role controls, assigned-work views.

**Entry and flow.** The Admin locates an existing Pente employee or initiates an invitation through the approved Steward identity process. The connected record shows pending/active/inactive status and current module roles. The Admin requests or records reasoned access changes, including Hiring Reviewer/Approver grants, and sees their effect on open work. Authorised listing/interview flows use Steward people, units, reporting lines, and current roles to pick eligible actors. A deactivated/revoked actor's pending tasks are flagged for authorised reassignment before dependent decisions continue.

**Boundary.** The TSV documents read/events but no module member-write or role-grant API. The mockup's local invite and role switchboard are previews. A connected implementation must use a confirmed Steward operation or documented human Steward administration; it must not fabricate a success event or create a second credential directory. A staff member's organisation role does not create a job-specific Interviewer assignment.

**Acceptance criteria.**

- **AC-02.1:** Staff invitation and role/lifecycle changes show a real accepted/rejected/pending result from the approved process, the responsible actor, reason, and audit correlation; no duplicate credential is created.
- **AC-02.2:** Directory selectors omit ineligible/inactive people; a stale selection is revalidated on submission.
- **AC-02.3:** Revocation prevents further reads/actions and leaves open tasks identified for reassignment rather than completed under the former actor.
- **AC-02.4:** Reviewer and Approver are distinct, current authorised people; self-assignment and creator self-approval fail even if attempted directly through an API.

### FS-03 — Owner policy and human/AI governance

**Covers:** MR-003, MR-004, MR-011, MR-012. **User surfaces:** Governance, Workflow policy, Delivery policy, Retention & audit.

**Entry and flow.** Only the Organisation Owner may save a policy draft or publish a new immutable version. Workflow policy records listing/package Reviewer/Approver targets, Docket shortlist handling, automatic score progression and ranking boundaries, fair-pack and equivalent-accommodation rules. Delivery policy records invitation-window configuration, attempt and stage-duration caps, panel cap, connection/consent requirements, live camera/microphone readiness, and no-response grievance policy. Retention/audit policy records the six-calendar-month rule, permanent job-listing history, legal-hold effect, and sensitive access classes. Publishing records the Owner, version, change note, and time and applies to new package submissions.

**Validation.** Required policy text must be present; numeric settings must be valid positive whole values within approved limits. A package that breaches active Owner caps cannot submit. An existing approved package or already started stage is not rewritten merely because the Owner publishes a new policy. No policy option may enable audio/video assessment answers or interview recording in this release. The mockup's numeric defaults are demonstration data unless separately approved; the fixed 24-hour no-response grievance behavior is specified in FS-10.

**Acceptance criteria.**

- **AC-03.1:** Owner can save a draft without changing the active version, then publish a traceable new version; a non-Owner cannot do either.
- **AC-03.2:** Package submission against a breached active safety cap or missing required readiness/consent is rejected with the specific rule; older pinned evidence remains unchanged.
- **AC-03.3:** Owner's governance views expose aggregate/audit metadata without candidate evidence, scores, offer amount, or employment profile.
- **AC-03.4:** AI and task-service replies cannot publish policy or directly change application state; HireScope applies only approved shortlist/score/rank rules to validated evidence. Discretionary human decisions record actor, role, version, reason, and outcome.

### FS-04 — Assessment package library and approval

**Covers:** MR-014, MR-020 (package half). **Primary actor:** Hiring Manager; assigned Reviewer and Approver decide the exact package version.

**Entry and flow.** A Hiring Manager may create a package or select an already approved version from the organisation library. A draft contains name, role/skills, description, fair-pack mode/rules, Owner-policy reference, stage sequence and weights, online section names/questions, question type (MCQ or permitted text/reading/work sample), competency, guidance, marks and duration, section thresholds/time limits, stage attempt/time limits, candidate instructions, and live-interview evaluation areas/weights/thresholds. The live rule uses the arithmetic mean of assigned interviewers' weighted scores, panel mean per area, strict-above thresholds, and the fixed tie sequence in FS-15. The Manager submits the exact snapshot to the named Reviewer; the Reviewer recommends approval, changes, or rejection; the different Approver decides. A return unlocks a new proposed version. Reusing an approved version preserves its original approval reference and does not manufacture a fresh approval.

**Validation and change.** At least one stage is required. Stage weights total 100%; live area weights total 100%. Online stages require named sections with prompts, rubrics, marks, durations, and valid MCQ options where relevant. A panel live stage needs enough independent score submissions. Owner caps and required readiness apply. Approved versions are immutable; replacement of a pending proposal withdraws its obsolete review task. A newly approved version may update only unstarted future stages for active applications, preserving earlier version, result, submission, and audit history. A revised attached package on an approved listing triggers the relevant listing resubmission, rather than silently changing a published approval.

**Acceptance criteria.**

- **AC-04.1:** An incomplete package, wrong weight total, unsafe attempt/duration, missing required readiness, or invalid live-area configuration cannot submit.
- **AC-04.2:** Reviewer and Approver act only on the current submitted version in order; return/reject reason and approval reference are retained.
- **AC-04.3:** An approved library version can be reused with its original approval provenance; an obsolete pending proposal cannot later approve the replacement.
- **AC-04.4:** In-progress evidence remains bound to the version used; a later version changes only future unstarted stages and records the effective-stage boundary.

### FS-05 — Job listing, approval, automatic publication, and budget

**Covers:** MR-013, MR-016–MR-018, MR-020 (listing half), MR-022, MR-055. **Primary actor:** creating Hiring Manager; assigned Reviewer/Approver decide.

**Required draft fields.** Position title and count; department; location; work mode; employment type (with explanation for “Others”); experience; priority; target joining date; accountable reporting line (plus internal sponsor where relevant for contract work); required skills; role description; business justification; two eligibility questions; Docket shortlisting criteria; named Reviewer and Approver; approved budget amount in INR; budget visibility of either **Show in job listing** or **Offer letter only**; and approved assessment package. Salary range and education expectation are optional where relevant. The approved amount is restricted to authorised staff and appears to applicants only under the approved visibility setting; interviewers never receive it.

**Workflow.** Manager saves a draft, submits a locked version, and receives a Reviewer task. Reviewer recommends; Approver makes the final decision. Changes requested or rejection require reason and enable a corrected resubmission with a new version. An earlier approved snapshot remains the live one during revision. Final approval validates that the selected package is approved, preserves the approved budget/listing snapshot, creates or updates the stable opening, automatically publishes it to the HireScope careers page, records advertised time, and queues a Docket criteria handoff. No additional requisition, opening/panel, manual publication, senior-role, or offer-content approval gate is inserted. HR may update a published opening's posting title, posting wording, application open date, application close date, and closing behavior. Posting title and wording are required; the closing date cannot precede the opening date. Each saved edit increments the opening version and is audited. This edit does not change the approved package, budget, position count, eligibility, selection criteria, or other approved terms; those require an authorised listing revision.

**Failure and concurrency.** An unauthorised, stale-version, self-approved, or incomplete submission fails without changing the active listing. Repeated approval/publication for the same version must not create duplicate openings or duplicate advertised events. If Docket or outbound notification fails after approval, the approved/published state and failed handoff are both visible; a retry must not republish a second job.

**Acceptance criteria.**

- **AC-05.1:** Required-field, positive headcount/budget, package approval, reviewer/approver separation, and filled-capacity constraints are enforced at submission.
- **AC-05.2:** Submitted content is locked; a return and resubmission creates a new inspectable version while any prior approved version remains in force.
- **AC-05.3:** One final Approver approval produces one published opening with stable ID and exact approved package/listing/policy snapshots, advertised time, and Docket handoff state.
- **AC-05.4:** Budget is displayed on careers only for the approved “Show in job listing” choice; otherwise HR first discloses the approved amount in the offer email. Interviewer and unassigned users cannot read it.
- **AC-05.5:** A repeated approval/callback or failed downstream handoff cannot duplicate publication, change the budget, or claim successful external delivery.
- **AC-05.6:** HR can save the five mockup-supported published-posting fields only while the opening is published and not closed; the required text and date-order checks run, the version increments, the change is audited, and the approved package and restricted terms remain intact.

### FS-06 — Listing suspension, reactivation, closure, and historical access

**Covers:** MR-023, MR-071. **Entry:** HR opens a reasoned action request for an approved listing/opening.

**Workflow.** Reviewer recommends and Approver decides a suspension, reactivation, or closure request; the creating Hiring Manager executes an approved action with a reason. A pending conflicting action blocks another pending request. HR communicates the applicant-visible result after the decision/execution. Suspension prevents new applications and stage actions, cancels active assessment and grievance clocks with their prior deadlines/reasons retained, and stops affected pending work. Reactivation requires approved execution and issues new clocks only through that action. Closure records fulfilled or cancelled reason, prevents new intake/progression, and applies historical access rules. Requested “fulfilled” closure cannot claim all positions filled without real fill evidence; offer reservations are not fills.

**Acceptance criteria.**

- **AC-06.1:** HR request, Reviewer recommendation, Approver decision, and creator execution are distinct recorded actions; no role can skip its assigned gate.
- **AC-06.2:** Suspended/closed listings cannot receive applications or continue active stage clocks; old clock values and cancellation reasons remain inspectable.
- **AC-06.3:** Only authorised reactivation creates new deadline instants; a stale timer cannot cancel an application after suspension or reopen a closed one.
- **AC-06.4:** After closure, Interviewer access to historical evidence ends; Owner receives metadata only; HR, Reviewer/Approver, and assigned Manager see only their policy-permitted historical projection.

### FS-07 — Careers, guest context, application intake, and duplicate review

**Covers:** MR-024–MR-026, MR-028. **Primary actor:** Applicant; HR resolves possible matches.

**Careers view.** Show only approved, automatically published, unsuspended openings that are within their configured application window and have capacity available for new intake. Search/detail views present approved candidate-safe role, location, work mode, employment type, experience/skills, posting, and the approved budget only when visibility is “Show in job listing.” Display an unavailable/closed state rather than accepting a form after publication, window, suspension, or capacity changes.

**Guest and form.** A public visitor may inspect eligible vacancies. Submission requires the confirmed applicant/guest scope and creates a Pente-scoped application with a distinct application ID; an invited guest sees only their own project/application(s). Applicant enters name, email, the two approved eligibility answers, and a permitted résumé/document upload or reference, then acknowledges the **exact displayed** privacy notice. HireScope saves form fields, notice text/version/time, form version, approved listing/package/Owner-policy versions, eligibility answers, application ID and Docket document reference. Docket stores document bytes, extracts text and builds embeddings. An upload failure cannot leave a submitted application falsely claiming a usable document; reconcile a pending intake with its application/correlation. An applicant must not be given a fictitious acknowledgement for older sample records. The mockup notice is `v2-draft` with a sample contact; live submission is blocked until exact notice, basis, contact, rights/grievance route, retention wording, Docket disclosure, and any separate consent rule are approved.

**Duplicate behavior.** An existing application for the same opening under the confirmed identity/email matching rule blocks a second submission. A permitted retest creates a **new linked application** only at/after its eligibility instant and for an eligible open position. Applications for different openings stay separate. Possible cross-opening matches enter HR's queue with record IDs, evidence, and a choice to link as one applicant or keep separate. HR must give a reason; neither a signal nor an AI suggestion silently merges or cancels applications.

**Acceptance criteria.**

- **AC-07.1:** Only currently accepting openings appear as actionable; the server rechecks availability at submit time, including boundary dates, suspension, closure, and full capacity.
- **AC-07.2:** Missing required identity/eligibility input or notice acknowledgement blocks submission with a field-level error and no application record.
- **AC-07.3:** A new application persists the exact approved notice/version/time and approved source snapshots; the draft sample notice cannot be used for live intake.
- **AC-07.4:** Same-opening duplicate submission is denied without a second application; cross-opening possible matches remain separate until HR's reasoned decision.
- **AC-07.5:** Guest access cannot infer or open another applicant's record; an approved retest links a new application and never rewrites the original.
- **AC-07.6:** HireScope retains submitted form data and a verified Docket document ID/version; Docket holds uploaded résumé bytes. Failed upload or denied cross-applicant Docket view cannot expose or qualify the document.

### FS-08 — Docket shortlist and HR invitation

**Covers:** MR-027, MR-029–MR-031. **Operational actor:** HR invites all validated shortlisted applicants.

**Docket/evidence path.** Docket stores/extracts/embeds the uploaded document. HireScope provides the approved criteria/version and triggers or consumes Docket's candidate-search workflow under the confirmed API contract; it does not build a second vector repository or shortlist engine. Bind each returned candidate to the correct Pente application, Docket document/version and opening. Return the eligible shortlist and role-relevant facts against approved listing criteria, with document/source references, confidence, processing version and error state; keep corrected facts and who verified them. Direct Docket upload/view/query/workflow calls use Steward-backed authentication, while the bytes/results do not travel through Steward. Do not score protected/context-only data. A missing, ambiguous, wrong-tenant or low-confidence result stays pending for HR verification rather than becoming a negative outcome.

**Shortlist and invitation.** A validated Docket eligible result marks the application invite-ready. There is no per-applicant Reviewer recommendation or Approver pre-screen decision. HR sees the eligible roster and unresolved exceptions, then sends an invitation to every eligible applicant. Each invitation contains assigned guest access, the pinned approved package version, configurable start/deadline (such as an approved 24-hour window), duration, readiness instructions, and support details. Track each recipient's send attempt and delivery/failure separately. The student receives ordinary email at their registered address; direct Gmail mailbox integration is not required, and a queued message is not proof of receipt.

**Acceptance criteria.**

- **AC-08.1:** Docket results cannot be applied to a different Pente tenant, source document, application, or listing; mismatch/uncertainty leaves the review pending and preserves correction history.
- **AC-08.2:** Only a validated Docket eligible result against the approved criteria makes an application invite-ready; missing/uncertain results remain pending and are not silently rejected.
- **AC-08.3:** HR's invitation roster contains every validated eligible applicant once; a reasoned correction/exclusion preserves the original result, actor, and evidence. No routine Reviewer/Approver task is required.
- **AC-08.4:** Each invitation has exact version, start/deadline/duration, access instructions, recipient, send attempts, and a real delivery state or visible failure.
- **AC-08.5:** A Docket workflow result is accepted only when the run, approved criteria, application and Docket document IDs/versions match HireScope's saved records; HireScope does not repeat Docket extraction or embedding.

### FS-09 — Readiness, consent, and equivalent accommodation

**Covers:** MR-032–MR-033. **Entry:** an approved assessment invitation or live interview stage.

**Stage start.** Show the candidate the stage purpose, version, time limit, response method, readiness checks, consent, and support route before an attempt starts. Capture the candidate's affirmative readiness/consent event and the relevant policy/version/time. If the Owner policy requires a connection test, it must complete before each stage. Live interviews may require camera/microphone readiness for the meeting, but no audio/video assessment answer or interview recording is enabled. A failed check or missing consent leaves the stage unstarted and explains next action.

**Accommodation.** Candidate may request a reasonable equivalent path before or during an affected stage. Place the attempt/deadline under a recorded hold when the request requires review. Keep request details and decision rationale confidential to HR and the designated decision actors. Reviewer records recommendation; Approver chooses an allowed equivalent, modified timing, or reasoned denial. HR communicates it; an interviewer receives only the instruction needed to conduct the approved interview. Preserve prior policy and attempt evidence.

**Acceptance criteria.**

- **AC-09.1:** An attempt cannot start without the required per-stage readiness and consent events; a client-side bypass fails.
- **AC-09.2:** A failed connectivity/live-device readiness check offers a clear retry/support route without consuming an assessment attempt unless the approved policy explicitly defines that result.
- **AC-09.3:** Accommodation details cannot be read from Interviewer, Manager, Applicant-other, or Owner projections; the assigned interviewer receives only approved operational instructions.
- **AC-09.4:** A pending accommodation hold prevents no-response cancellation and preserves the original deadline/attempt evidence until a reasoned decision sets a permitted continuation.

### FS-10 — Missed assessment, fixed grievance window, and retest eligibility

**Covers:** MR-034–MR-036. **System exception:** no-response cancellation is separate from automatic threshold-based stage failure.

**Clock sequence.** For an invited but unattempted assessment, the configured assessment deadline is the first cutoff. If the applicant has not attended/submitted and no blocking accommodation, withdrawal, or suspension applies, open an in-product grievance period lasting **24 hours from the missed deadline**. A timely submitted grievance form stops the automatic rule. Without one, the system records terminal cancellation only after both cutoffs, using the Owner-policy version, system actor, mandatory `no_attendance_no_grievance`-type reason code, effective time, and the evaluated evidence. HR communicates the recorded result. A late form cannot silently reverse the terminal state.

**Grievance outcome.** The only remedy for a timely no-response grievance is a later retest eligibility decision. Reviewer assesses the form/evidence; Approver decides with reason whether a six-calendar-month eligibility date applies. The original application closes and retains grievance/decision/attempt history in either outcome. A later retest is a newly submitted, linked application for an eligible open position at/after the eligibility date; it does not reopen or overwrite the original. Other technical interruptions follow FS-12.

**Race rules.** Deadline, grievance submission, withdrawal, accommodation hold, suspension, and retry may arrive near the cutoff. Persist one authoritative outcome; the cancellation task must recheck current state at commit. Suspension cancels both clocks, preserving the old values and reason. Only approved reactivation creates new clocks, so a previously scheduled timer cannot cancel the resumed application.

**Acceptance criteria.**

- **AC-10.1:** Before the assessment deadline, or inside the following 24-hour grievance window, the system does not apply no-response cancellation.
- **AC-10.2:** A timely form, pending accommodation, suspension, or candidate withdrawal prevents that automatic cancellation even when a stale timer fires.
- **AC-10.3:** After both cutoffs with no blocker, one terminal cancellation is recorded with system actor, policy version, mandatory reason, and HR communication state; repeat timer runs do not duplicate it.
- **AC-10.4:** Reviewer/Approver retest records have distinct actors and evidence; the original stays closed, and a linked replacement is blocked before its eligibility instant.

### FS-11 — Online assessment delivery, response lock, and version integrity

**Covers:** MR-037–MR-038, MR-042. **Modes in release:** online MCQ, text, reading response, and work sample; live interview is FS-14.

**Attempt.** Applicant clicks Start from the authorised, unheld invitation. FS-09 readiness/consent is shown and completed before the attempt begins. Show the pinned package version, stage/section names, instructions, time limits, number of permitted attempts, and required questions. Each section collects a response for every required prompt, with the correct choice domain for MCQ. Store application/attempt/section/prompt evidence references and a server time. Lock a section when submitted; move to the next section without editing earlier answers. At final section, lock the complete submission, record version/attempt/time, and place the application in awaiting-AI-evaluation state. The applicant sees completion/status, not an internal grade.

**Version change.** If an approved replacement package becomes effective, keep already started/current stages and responses on their original version; apply the new version only to future unstarted stages, with a version-history record. A rejected draft package cannot alter an application. Do not store answer keys in an exposed candidate package projection.

**Failure/boundary.** Missing answer, invalid MCQ choice, exhausted attempt count, expired section/stage time, suspended opening, revoked guest, or stale application state blocks final submission with a specific message and no partial final lock. Recoverable interruption is routed to FS-12 rather than silently extending time. Duplicate submit/reload must not create another final packet. Audio/video response upload and scripted-speech evaluation are future prototypes (MR-038 media portion, MR-040).

**Acceptance criteria.**

- **AC-11.1:** Only the assigned guest can start an eligible stage after required readiness/consent, within the approved attempts and time limits.
- **AC-11.2:** A section with missing/invalid responses cannot lock; a locked section or final submission cannot be edited by replaying the form/API.
- **AC-11.3:** The final packet retains exact question/response evidence references, application, attempt, section, and package version, and queues AI evaluation. Progression waits for complete validated scores and the approved rule calculation.
- **AC-11.4:** An approved version change preserves prior evidence and affects only future unstarted stages; a duplicate final submission yields one packet.

### FS-12 — Technical interruption, candidate withdrawal, and company non-proceed

**Covers:** MR-039, MR-041, MR-048. **All outcomes retain prior evidence.**

**Interruption.** Candidate files a reasoned technical-interruption report linked to stage/attempt/time; affected work is held without erasing responses. Reviewer recommends an outcome from the recorded explanation and evidence. A different Approver decides reattempt, alternative, or denial with rationale and marks which attempt is valid for progression. HR communicates the result. A new attempt has a new ID/clock; the previous attempt remains readable to authorised decision actors.

**Candidate withdrawal.** Applicant may withdraw an unsubmitted assessment or their entire non-terminal application. Require reason, confirm affected scope, terminate active attempt/clocks and pending decision/AI tasks, preserve submitted evidence, and release a real unfilled reservation only once if one exists. Withdrawal is the candidate's own action and does not need Reviewer/Approver approval. It cannot be undone by a delayed AI/provider callback.

**Company non-proceed.** For an obsolete role or other company reason, an authorised request identifies affected application(s), existing stage and reason. Reviewer recommends; Approver makes a reasoned decision per candidate or explicit batch; HR communicates each resulting status. Prevent further tasks/progression and release only actual unfilled reservations. Candidate withdrawal and company non-proceed remain distinguishable in history and retention.

**Acceptance criteria.**

- **AC-12.1:** An interruption preserves the original attempt and blocks continuation until the recorded Reviewer/Approver path decides a valid attempt.
- **AC-12.2:** Applicant withdrawal creates one terminal own-action record, cancels dependent work, retains evidence, and cannot be overwritten by a late callback.
- **AC-12.3:** Company non-proceed cannot occur without a reasoned human recommendation/decision and applicant communication state; bulk action retains each affected application ID.
- **AC-12.4:** Release of an unfilled reservation is idempotent; neither action makes filled capacity available or erases the former decision/evidence.

### FS-13 — Blind evidence, AI scoring, rule-based progression, and Manager observation

**Covers:** MR-043–MR-047. **Evidence rule:** source version, evidence references, scores, and rule calculation travel with every stage result.

**Blind/release gate.** Docket may process the résumé for approved shortlisting. During configured blind scoring, résumé and context-only fields are hidden from AI inputs and unrelated projections. HR receives the score/result view needed for communication and offer preparation. After score lock, the assigned Hiring Manager may see specifically released evidence/status and append an observation. That observation cannot alter scores or stage results. Applicant sees status only.

**AI scoring.** Once the online final packet is locked, submit approved-version evidence to the permitted AI evaluator. Expect one result per configured area: score, confidence, rationale, source references, model/request correlation, and failure status. Store the exact returned score. A missing result, invalid reference, low confidence, or provider failure leaves progression pending for reasoned operator recovery. A corrected result is separately attributed; the original remains inspectable. The AI provider cannot write application status or send a candidate message.

**Threshold progression and email.** When every required area score is valid, HireScope compares each score and configured stage total with the pinned package thresholds. A required strict-above check passes only when the score is **greater than** its threshold; equality fails. An average cannot hide a failed required area. Store calculation inputs, rule/package version, result, time, and system actor. A pass advances to the configured next stage; a fail records the unsuccessful outcome. HR reviews the result and sends professionally worded pass/next-stage or unsuccessful email. For a live next stage, HR confirms the schedule, manually creates or obtains the meeting link outside HireScope, and includes the date, time/time zone, and link in the email. Delivery failure leaves the stored result intact. No meeting-service API or per-score Reviewer/Approver adjudication is required.

**Acceptance criteria.**

- **AC-13.1:** Blind projections hide résumé/context-only data from AI scoring and unrelated actors; a Manager cannot read evidence before result lock or change a result through a comment.
- **AC-13.2:** An AI output with mismatched application/attempt/version, missing evidence reference, low confidence, or failure remains pending and cannot progress or fail the applicant.
- **AC-13.3:** A complete valid score set produces one server-calculated stage result. Every required area and stage threshold uses strict greater-than comparison; a high average cannot bypass a failed required area.
- **AC-13.4:** AI score, system calculation, HR-reviewed applicant email, and Manager observation are separately attributed, timed, versioned, and linked. Email failure does not reverse the result.

### FS-14 — Candidate-specific live interview and independent evaluation

**Covers:** MR-019, MR-021, MR-049–MR-053. **Lead coordinator:** HR; interviewer task is stage/application scoped.

**Panel and schedule.** Once the configured online stage has a validated threshold pass, HR confirms eligible senior interviewer availability by phone, records it, tags the configured interviewer **employee IDs** to the application/stage, and names the coordinating HR employee. The detailed listing and permitted candidate résumé are emailed to confirmed interviewers under the approved process; record the email reference. HR manually arranges the remote meeting outside HireScope, then records its date, time/time zone, link, modality, instructions, panel, attempt, and communication status. HR manually sends these details to the applicant and panel. HireScope does not create a Google Meet meeting or require its API. Camera readiness does not imply recording. Reschedule/cancel events preserve earlier schedule history.

**Brief and scoring.** The assigned interviewer sees their own candidate ID/name, relevant job/listing, schedule, permitted résumé reference/brief, approved evaluation areas/weights/strict-above thresholds, and only an approved accommodation instruction. They prepare their own live questions; the package does not disclose previous-stage answers/scores or peer marks. After the candidate's live-stage readiness/consent, each interviewer enters every area score (0–100) and evidence rationale and submits once. The scorecard locks with interviewer employee ID, application, stage, attempt, package version, and time. Other interviewers see only whether peers have completed.

**Completion evidence.** HR records the coordinating HR employee ID and the two required screenshot references described by the mockup: a three-person camera screenshot and a candidate-holding-Aadhaar screenshot. Docket stores the screenshot bytes and exposes authenticated view access; HireScope stores scoped Docket IDs/versions, validation and audit, not a duplicate image. Neither filename alone nor mockup preview is proof of a valid uploaded/retained image. The collection, permitted viewers, retention, and alternative identity route require approval before live use. The live stage cannot complete until every required scorecard, candidate readiness, coordinator identity, and both approved screenshot records are present. A missing evaluator/cancelled meeting follows a reasoned Reviewer recommendation and Approver replacement/retake decision; retain earlier attempts and mark the valid one. HR communicates the change.

**Acceptance criteria.**

- **AC-14.1:** HR cannot schedule a candidate before the rule-validated online-stage pass, eligible tagged employee IDs, coordinator, and recorded phone/email handoffs; stale/inactive assignments are rejected.
- **AC-14.2:** An interviewer can read/submit only their own assigned application and valid attempt; prior scores, peers' score/comment, confidential accommodation rationale, budget, and unrelated applications are absent from API/UI projections.
- **AC-14.3:** A scorecard requires all configured areas and rationale, locks after one submission, and remains distinct from other scorecards and HR evidence.
- **AC-14.4:** Completion requires the configured number of scorecards, readiness, named HR coordinator, and both valid HR evidence records; missing one leaves the stage pending.
- **AC-14.5:** Replacement/retake preserves prior schedule, scorecards, evidence, reason, decision, and valid-attempt marker; no late former interviewer submission can overwrite the selected attempt.
- **AC-14.6:** Each required screenshot has a validated Docket object reference and scoped access; missing, inaccessible or wrong-application Docket evidence holds interview completion.

### FS-15 — Cumulative interview ranking and offer capacity

**Covers:** MR-054, MR-068 (release portion). **Entry:** all configured stages, valid interviewer scorecards, and required live evidence are complete.

**Decision.** For each applicant, each interviewer's live score is `Σ(area score × approved area weight) / 100` (area weights total 100%). The cumulative live score is the arithmetic mean of all assigned interviewers' weighted scores: `(I1 + … + In) / n`; for two interviewers `(I1 + I2) / 2`, for three `(I1 + I2 + I3) / 3`. Calculate each required area's panel score as the mean of that area's interviewer scores. Compare each panel area score and the cumulative live score with its approved strict-above threshold using unrounded values; equality fails. Three applicants with two interviewers produce six locked scorecards and three applicant scores. Rank eligible applicants by cumulative live score. If the top live scores tie exactly, the higher weighted online total ranks first: `Σ(online stage score × approved stage weight) / Σ(online stage weights)`; with one online stage, this is its score. If still tied, hold offer readiness while HR arranges a structured tie-break interview under the approved rubric; do not use application time or ID order. HireScope automatically marks the unique top eligible applicant **offer-ready**. HR reviews scores and comments before offer release; no per-candidate Reviewer/Approver score analysis is required. Offer readiness **does not reserve or fill** a position.

**Capacity.** Track approved target, already filled positions (if historical data exists), active offer reservations, and available capacity under one opening. The first-release offer workflow permits the top eligible offer-ready candidate to receive an offer only when capacity is available and no other offer is pending for that opening. **Offer release** creates one reservation. Replaying the release cannot reserve twice. Filled capacity is a future onboarding outcome, never an inference from ranking or a sent email.

**Acceptance criteria.**

- **AC-15.1:** No offer-ready selection occurs before all required online results, independent live scorecards, readiness, and HR identity evidence are complete and valid; no routine Reviewer/Approver score gate exists.
- **AC-15.2:** Each candidate has one auditable mean of all assigned interviewers' weighted scores and a panel mean for each required area. Unrounded means must exceed approved thresholds. An exact top live-score tie uses the approved weighted online total; a remaining tie stays pending for a structured tie-break interview.
- **AC-15.3:** Offer-ready status alone leaves reserved/filled counts unchanged. One HR offer release with available capacity reserves exactly one position; concurrent or repeated release cannot over-reserve or produce parallel pending offers for one opening.

### FS-16 — Candidate-specific offer letter, HR email, and delivery state

**Covers:** MR-055–MR-057. **Entry:** the top-ranked offer-ready candidate and one available opening position.

**Offer preparation.** The listing's approved budget and visibility were already decided with the listing; there is **no second pre-offer budget/senior-role or offer-content review**. HR opens the top-ranked offer-ready candidate, reviews online/live scores and interviewer comments, records review acknowledgement, confirms recipient, uses the approved offer template version, adds permitted terms and joining date, and sets a future signed-copy deadline earlier than joining. The letter must fill title, department, reporting line/Hiring Manager, employment type, location, and approved INR amount from the **approved listing snapshot**, not from an unapproved draft or manually retyped stale amount. Associate the exact letter body, application/job/listing IDs, template/offer versions, HR actor, and release time. If approved terms have changed, require the listing revision/approval route first.

**Release and communication.** HR issues the candidate-specific email, creating an offer-pending state and one capacity reservation. Record the email request/message ID, queued state, provider delivery/failure receipt, send attempts, and any reconciliation note. Notify the Hiring Manager of release and signed-copy deadline without exposing a different candidate's offer. The applicant guest view remains status-only; questions, conflict, and negotiation go to HR email. A delivery failure leaves the offer and reservation visible for an authorised retry/recovery; it must not automatically mark accepted/declined or send a different letter. Signed-copy response, expiry handling, BGV, and onboarding are Future (section 4).

**Acceptance criteria.**

- **AC-16.1:** HR cannot issue for a candidate who is not current top-ranked offer-ready, belongs to another opening, has stale approved terms, was already offered, or has no available capacity; repeat/concurrent requests yield one offer/version and reservation.
- **AC-16.2:** The released letter contains the exact approved role, department, manager/reporting line, employment type, location, INR budget, joining date, terms, recipient, template version, and a future signed-copy deadline before joining.
- **AC-16.3:** HR's score/comment review acknowledgement precedes release. No per-score or offer-content Reviewer/Approver task is required. Only HR sends; AI draft text cannot self-send. The Manager receives the specified notification, and the guest sees only status, not internal offer terms or scores.
- **AC-16.4:** Queued, delivered, and failed are distinct, evidence-backed delivery states. A failed/retried message neither reverses selection nor duplicates the offer/reservation or claims a receipt that has not arrived.

### FS-17 — Retention, holds, exports, and post-closure projections

**Covers:** MR-011, MR-070–MR-071. **Governance roles:** Owner publishes policy; Admin administers permitted records actions.

**Retention classes.** Preserve approved job listings and their approval history permanently. Retain a closed, non-joining application and its evidence for six **calendar months** after its closure instant, including failed, withdrawn, cancelled, and later declined/expired outcomes when those future states become active. A selected/offer-pending application remains active hiring evidence rather than being purged by a prior timer. A future joined employee's application is retained until a real offboarding trigger under a later connected specification. A hold blocks deletion of the named records while active, including records whose scheduled date passes. Record the deletion due date with the source closure instant and calendar rule; do not use an arbitrary 180-day substitution.

**Administration and access.** Organisation Admin places/releases a reasoned, scoped hold and requests a reasoned export. Broad export requires a different Admin's approval and a recorded scope/reference before execution. Record immutable audit/export/deletion evidence and any provider receipt, without claiming the mockup actually exports or deletes files. After manual or automatic opening closure, apply the role-specific historical projections from FS-06. Sensitive applicant evidence, identity images, and private accommodation records cannot leak through generic report/export endpoints.

**Acceptance criteria.**

- **AC-17.1:** Closed non-joining retention due date uses six calendar months from the recorded closure instant; permanent listing history is not scheduled for application purge.
- **AC-17.2:** An active hold blocks deletion even after the due date; releasing it does not erase the hold/reason/audit history.
- **AC-17.3:** Export requires authorised scope/reason, and a broad export needs another Admin's approval; denied or failed export cannot be represented as completed.
- **AC-17.4:** Closed-record projections respect HR/Reviewer/Approver/Manager/Interviewer/Owner boundaries and audit sensitive reads/denials.

### FS-18 — Reporting, notifications, recovery, and durable audit

**Covers:** MR-072–MR-075. **User surfaces:** HR/Manager worklists, Organisation Admin operations/activity, Steward In-Tray/Mail/Out-Tray integration, Owner aggregate governance.

**Reports.** Count distinct opening and application IDs for vacancies, funnel stages, drop-off, SLA, headcount target/reserved/available, offer delivery, and workflow failures. Keep advertised, interview-start, decision, delivery, and recovery times separate. Restrict report detail by role and Pente assignment. A report is observation only, not a hiring decision.

**Tasks and messages.** Assign listing/package and exception review/approval work to the named eligible actor, correlate the Steward task with HireScope entity/version, and show pending/completed/failed state. On a human decision or validated system stage result, write the business event and intended applicant-facing communication together, then let HR review/send the approved message. Preserve message ID, sender/recipient, template/version, content reference, approval, attempts, provider receipt where available, and failure/retry history. HR manually arranges and sends live-meeting details; no Google Meet or direct Gmail mailbox API is required. `createMessage`/`getMessage` or notifications from the TSV do not prove actual email delivery. A revoked assignee's task cannot silently complete under their former grant.

**Failure/recovery.** Surface Docket extraction, AI evaluator, Steward task/mail, calendar, and external service failures with affected entity, stage, safe reason, event time, and retryability. Preserve already submitted evidence and human state. A named authorised operator supplies a reason and idempotency key/correlation to retry or reconcile; duplicate events do not duplicate decisions, messages, reservations, or audit outcomes. Sensitive secrets/provider payloads stay out of general logs and reports.

**Audit.** Durable events distinguish actor/system policy, current grant/assignment, Pente context, object/related IDs, version, action, reason, request correlation, timestamp, and success/denial/failure. Keep history append-only and link events to their source records. Label migrated/seeded preview records as such; never fabricate historical user acknowledgement or live provider receipt.

**Acceptance criteria.**

- **AC-18.1:** Funnel and capacity counts reconcile to distinct source IDs and their event times; role-restricted users cannot drill into forbidden records.
- **AC-18.2:** A committed decision with failed email/task delivery remains committed, shows a failure, and supports an authorised retry without a second decision or duplicate notification.
- **AC-18.3:** Duplicate/out-of-order provider callbacks and operator retries are idempotent and leave an inspectable attempt/reconciliation history.
- **AC-18.4:** Sensitive reads, denials, policy changes, human/system decisions, offer release, holds/exports, and recovery have durable provenance; a preview row is not accepted as a production event.

## 3. Permission and information projection checks

The table describes the minimum projections needed for F and A to agree. A broad organisation role alone never defeats a record-specific restriction.

| Resource/action | Owner | Admin | Manager | Reviewer | Approver | HR | Interviewer | Applicant |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Publish Owner policy | Yes | No | No | No | No | No | No | No |
| Staff membership/role administration | No, except Steward Owner's own permitted administration | Yes, under confirmed Steward process | No | No | No | No | No | No |
| Create/edit own listing/package draft | No | No | Yes | No | No | No | No | No |
| Recommend assigned listing/package or discretionary exception decision | No | No | No | Yes | No | No | No | No |
| Final assigned listing/package or discretionary exception decision | No | No | No | No | Yes | No | No | No |
| Invite validated Docket shortlist and send stage-result email | No | No | No | No | No | Yes | No | No |
| Review ranked scores/comments and release offer | No | No | No | No | No | Yes | No | No |
| Coordinate candidate invitation/interview/offer email | No | No | No | No | No | Yes | No | No |
| Submit own assigned scorecard | No | No | No | No | No | No | Yes | No |
| Submit own application/assessment/grievance/withdrawal | No | No | No | No | No | No | No | Yes |
| See confidential accommodation reason | No | No, unless separately authorised for records duty | No | Assigned review only | Assigned decision only | Assigned coordination only | No | Own request only |
| See peer interview score/comments | No | No | No, except released decision evidence permitted by policy | Assigned decision view | Assigned decision view | Coordination status only | No | No |
| See candidate offer amount | No | No, unless separately authorised for records duty | Own approved listing context | Assigned listing/decision context | Assigned listing/decision context | Candidate offer coordination | No | In job posting only if approved visibility; in HR email after release |
| Manage legal hold/export | Policy metadata only | Yes, reason and second approval where required | No | No | No | No | No | No |

“Yes” still requires current identity, Pente scope, the specific record/assignment, and action state. A denied API call must not reveal whether an inaccessible applicant exists. Historical access narrows after closure as FS-06/FS-17 specify.

## 4. Future prototypes retained in the 75-row inventory

These features remain visible in the mockup or TSV for continuity. Their connected behavior and acceptance criteria need a **later** specification. No first-release task may treat a demo value, mock status, or provisional provider call as proof of completion.

| MR ID | Later capability | Boundary for this release |
| --- | --- | --- |
| MR-015 | Role-specific post-acceptance background/reference verification policy | No BGV policy or consent gate blocks listing approval or offer-letter release. |
| MR-038 (media portion), MR-040 | Audio/video assessment answers, transcription, spoken baseline, scripted-delivery flag | Online text/MCQ/reading/work-sample and live interview only. Camera readiness for a remote live meeting is distinct from recording/assessing video. |
| MR-058 | Signed acceptance, decline, company cancellation, and offer expiry | HR can state a signed-copy deadline in the issued letter. Recording/responding to later outcomes is not release acceptance. |
| MR-059–MR-060 | SpringVerify case, post-acceptance consent, returned result, human decision | The mockup's “BGV cleared” is an explicit preview assumption, not a real case or clearance. |
| MR-061–MR-064 | External onboarding case, task coordination, work-account activation, completion/failure | No onboarding case or task may be generated merely because an offer was released. |
| MR-065–MR-067 | Limited employment record, profile, and document references | Employee screens are reviewable prototypes. HireScope is not a full HRMS. |
| MR-068 (filled/release portions), MR-069 | Post-offer reservation release, position-fill record, full-capacity auto-close | First release handles approved target, offer reservation, and availability. Fill follows verified future onboarding completion only. |
| MR-070 (joined/offboarding portion) | Retention of a joined person's application until a real offboarding trigger | The future trigger and field ownership need later connected design. First-release non-joining retention and legal holds still apply. |

## 5. Mockup-over-TSV resolutions that must survive architecture

| Conflict | Controlling interpretation and consequence |
| --- | --- |
| TSV separates requisition, opening approval, and creator publication; mockup presents a Job Listing and automatically publishes on final approval. | FS-04/FS-05 specify separate package approval plus one listing Reviewer/Approver chain and automatic opening publication. Do not create extra gates. |
| TSV nominates an opening-wide panel in advance; mockup tags interviewers after online Stage 1 for an individual application. | FS-14 uses HR phone confirmation, candidate-specific employee IDs, HR schedule/email, and stage-scoped access. |
| TSV assigns duplicate link/merge to Reviewer/Approver; mockup gives HR a possible-match queue with link/keep-separate. | FS-07 requires HR's reasoned cross-opening link decision and never an automatic merge; any future destructive identity merge needs a separate policy. |
| TSV gives the Hiring Manager interview scheduling; mockup gives HR panel/schedule/logistics. | FS-14 assigns scheduling and applicant/panel communication to HR; Interviewers evaluate only. |
| TSV requires an additional senior/budget and offer-content approval; mockup uses the already approved listing budget and HR-issued offer. | FS-05/FS-16 have no second offer review. Unapproved budget/term changes still require listing revision. |
| TSV describes media responses and voice integrity; mockup delivery policy says audio/video assessment responses are later. | FS-11 excludes media uploads for assessment answers; MR-040 is future. Remote live video meeting readiness remains in scope. |
| The later product-owner correction replaces mockup per-candidate screening, score, and selection gates. | FS-08 uses validated Docket shortlist and HR invitations; FS-13 applies approved online thresholds to stored AI scores; FS-15 ranks complete interview scores and marks the top eligible applicant offer-ready. HR reviews scores/comments and releases the offer. Future BGV remains excluded. |
| TSV extends through offer response, verification, onboarding, employee profile, and position fill; mockup's release ends at offer-letter release. | Section 4 defers post-offer features while retaining their MR IDs; release checks stop at real email delivery tracking. |

## 6. Pending decisions and connected-service inputs

The v4 gaps are deliberately not solved here. These are the **smallest named inputs** F/A and the later delivery plan must track before the dependent behavior goes live:

1. **Privacy/legal approval for application intake (FS-07):** final notice text/version and lawful basis; any separate consent; actual Pente contact, access/correction/withdrawal/grievance route; Docket disclosure; six-calendar-month/offboarding wording. Until decided, AC-07.3 live-intake execution is blocked.
2. **Steward identity/member/guest contract (FS-01/02/08/14):** Phase 01 must verify and implement staff sign-in, signed tenant/member claims, current module roles and immediate revocation before later domain work. Confirm applicant guest scope, invitation and role-write process, assignment/task correlation, and real message/delivery events for later phases. Read/event support in the TSV does not prove a member-write API.
3. **Docket/AI contract (FS-07/08/12/13/17):** confirm direct Steward-backed authenticated Docket document/screenshot upload, view/query and delete/restrict APIs; extraction/embedding status; candidate-search workflow trigger/run/result; source application/document/criteria binding; facts/confidence and correction path. Confirm evaluator score scale/version, allowed data and failure states. The transcript settles ownership, but exact API shapes and receipt semantics still require connected proof.
4. **Score, invitation, and clock policy (FS-03/04/08/10/13/15):** approve non-demo score scale, required thresholds and weights, invitation-window configuration, and caps/targets. The interviewer mean, weighted online tie-break total, and tie sequence are fixed in FS-15. Enforce the fixed 24-hour grievance window server-side; specify suspension/restart and durable timer/retry races. No browser clock can be authoritative.
5. **Interview and mail handling (FS-08/13/14):** confirm ordinary outbound email delivery/receipts to student addresses and HR's manual scheduling, link recording, and message evidence. No Google Meet or direct Gmail mailbox integration is required. Approve handling of the camera and candidate-holding-Aadhaar screenshots, acceptable alternative, permitted readers, storage, and retention before live capture.
6. **Retention/exports/operations (FS-17/18):** approved holds/export authority, broad-export second Admin, deletion and provider receipt semantics, named operator retry, and monitoring fields. Mockup records do not execute an export or deletion.
7. **Future-only contracts:** signed response, SpringVerify, onboarding provider, employee source-of-truth, offboarding trigger, and position-fill lifecycle require a later scoped specification; they must not be assumed to exist for this release.

The architecture may choose implementation details once these inputs are known. This document does not select a database schema, queue, API transport, identity-provider extension, legal basis, or retention storage mechanism.

## 7. Traceability from every Master Requirement

Each source row appears in the mapping below. A **Future** mapping is deliberate exclusion from first-release acceptance; a **Reconciled** mapping points to the mockup's replacement flow.

| MR ID(s) | Detailed section | Release treatment |
| --- | --- | --- |
| MR-001, MR-005–MR-006 | FS-01 | Release: Steward session, trusted Pente scope, role projection. |
| MR-002, MR-007–MR-010 | FS-02 | Release: member/directory/grant process with confirmed Steward boundary. |
| MR-003–MR-004, MR-011–MR-012 | FS-03; MR-011 also FS-17 | Release: Owner policy, human/AI boundary, retention governance. |
| MR-013, MR-016–MR-018, MR-020, MR-022, MR-055 | FS-05; MR-020 also FS-04; MR-055 also FS-16 | Release/Reconciled: one approved listing and automatic publication; no extra offer approval. |
| MR-014 | FS-04 | Release: versioned assessment package. |
| MR-015 | Section 4 | Future: role-specific BGV policy. |
| MR-019, MR-021 | FS-14 | Release/Reconciled: candidate-specific interviewer assignment. |
| MR-023 | FS-06 | Release: suspension, reactivation, closure. |
| MR-024–MR-026, MR-028 | FS-07 | Release: careers, guest, intake, duplicate review. |
| MR-027, MR-029–MR-031 | FS-08 | Release: validated Docket eligible shortlist and HR invitation to every eligible applicant. |
| MR-032–MR-033 | FS-09 | Release: readiness, consent, accommodation. |
| MR-034–MR-036 | FS-10 | Release: missed deadline, grievance, retest. |
| MR-037–MR-038, MR-042 | FS-11; MR-038 media in section 4 | Release: text/MCQ assessment and immutable packet; media Future. |
| MR-039, MR-041, MR-048 | FS-12 | Release: interruption, withdrawal, company non-proceed. |
| MR-040 | Section 4 | Future: spoken integrity. |
| MR-043–MR-047 | FS-13 | Release: blind evidence, stored AI scores, strict threshold progression, HR email, observation. |
| MR-049–MR-053 | FS-14 | Release: HR-coordinated live interview and independent scorecards. |
| MR-054, MR-068 | FS-15; MR-068 future portions in section 4 | Release: cumulative interview ranking, automatic offer readiness, HR offer reservation/available capacity. |
| MR-056–MR-057 | FS-16 | Release: HR offer letter and real delivery state. |
| MR-058–MR-060 | Section 4 | Future: response and verification. |
| MR-061–MR-067 | Section 4 | Future: onboarding and employee records. |
| MR-069 | Section 4 | Future: verified fill and auto-closure. |
| MR-070–MR-071 | FS-17; MR-071 also FS-06 | Release: non-joining retention, holds/exports, historical ACL; joined trigger Future. |
| MR-072–MR-075 | FS-18 | Release: reporting, notifications, recovery, audit. |

## 8. Verification handoff and completeness review

For each first-release `AC-xx.y`, the later verification file must name the actual test/review method, affected MR ID(s), checked build/revision, expected and observed result, and evidence. At minimum, test normal operation, wrong-role/wrong-record denial, stale version, duplicate request, deadline boundary, downstream failure, and recovery where applicable. A visual mockup check is design evidence only; local seeded records, queued preview mail, and a simulated role switch do not verify connected behavior.

**Inventory check:** all 75 TSV rows and `MR-001`–`MR-075` remain mapped in section 7. **Correction check:** the 8 December product-owner update supersedes the mockup's per-applicant screening, scoring, and selection gates and is reflected in FS-08, FS-13, FS-15, related contracts, transitions, and journeys. **Dependency check:** live privacy, Steward/Docket/AI, approved score scale/weights, ordinary email evidence, interview identity evidence, clocks, retention/export, and later provider gaps remain explicit pending inputs. The live interviewer mean and tie sequence are specified here.

## 9. Detailed interaction and state contracts

The clauses below refine FS-01–FS-18. They describe observable product behavior and persisted facts; they do not prescribe an endpoint name, database schema, or unconfirmed Steward operation. A clause marked **pending contract** remains an implementation dependency until the actual service behavior is verified. Each clause must be interpreted with the source order in section 1.

### 9.1 FS-01 contract — access, session, and workspace

- **FS01-C01:** Staff sign-in starts from Steward; HireScope does not ask staff to create a HireScope password.
- **FS01-C02:** If the confirmed Steward flow uses a callback, accept it only for the initiated sign-in transaction and expected return destination; signed-fragment entry verifies its exact envelope, audience and replay instead.
- **FS01-C03:** The resulting staff identity is a stable Steward member reference, not the display name or typed email.
- **FS01-C04:** The verified session or signed request context resolves the single Pente organisation scope before a HireScope record is queried.
- **FS01-C05:** Module-disabled or inactive members receive a denied state with no protected HireScope content.
- **FS01-C06:** Current organisation role grants are resolved for each protected action under the connected contract.
- **FS01-C07:** Role switching changes the user's working view, but does not add a grant or expand record scope.
- **FS01-C08:** A person with several grants may see each authorised workspace without using separate identities.
- **FS01-C09:** A bookmarked detail URL is reauthorised on open; earlier navigation is not proof of access.
- **FS01-C10:** A staff grant and a candidate-specific Interviewer assignment are both required for an interview task.
- **FS01-C11:** Guest access is scoped to the invited applicant/application relationship, independently of staff roles.
- **FS01-C12:** Guest invitation acceptance does not silently create an employee/member account.
- **FS01-C13:** Expiry, revocation, deactivation, and sign-out invalidate subsequent protected reads and writes.
- **FS01-C14:** Access-denied responses reveal neither the target record nor whether a different applicant exists.
- **FS01-C15:** Authentication failure and HireScope authorisation failure are distinguishable for support and audit.
- **FS01-C16:** The local sample-person selector in the mockup is a preview affordance and cannot be a production login route.

### 9.2 FS-02 contract — directory and member administration

- **FS02-C01:** Organisation Admin can inspect member status and existing recruitment role grants in an authorised Pente view.
- **FS02-C02:** An invitation records requested person/contact, requesting Admin, time, and actual Steward outcome.
- **FS02-C03:** A request pending in Steward remains pending in HireScope; the UI must not call it activated.
- **FS02-C04:** Existing employees are selected by stable directory ID; duplicate names remain distinct people.
- **FS02-C05:** Department, reporting line, and active employment status are refreshed before an assignment is saved.
- **FS02-C06:** Reviewer and Approver selectors show only people eligible for their respective roles.
- **FS02-C07:** The creator cannot choose themselves as their listing/package Approver.
- **FS02-C08:** The same person cannot occupy Reviewer and Approver on one decision chain.
- **FS02-C09:** Interviewer assignment is limited to the specific candidate/stage/attempt and never becomes an organisation-wide grant by implication.
- **FS02-C10:** Deactivation/reinstatement and access revocation carry a required Admin reason and actual Steward reference.
- **FS02-C11:** Revocation stops new work and identifies unfinished tasks requiring reassignment or cancellation.
- **FS02-C12:** A task assigned to a now-inactive person cannot be completed using a cached screen.
- **FS02-C13:** Role changes cannot make an already recorded historical decision appear to have a different actor.
- **FS02-C14:** If only a read/event feed exists, member and grant writes remain a documented Steward-admin procedure (**pending contract**).
- **FS02-C15:** UI feedback distinguishes requested, accepted, rejected, failed, and awaiting synchronisation.
- **FS02-C16:** Directory and grant errors do not create a local substitute identity or silently waive separation of duties.

### 9.3 FS-03 contract — published Owner guardrails

- **FS03-C01:** The Owner sees the active policy version and any separate draft version.
- **FS03-C02:** Saving a draft changes neither new-submission validation nor an in-progress stage.
- **FS03-C03:** Publishing a draft requires an explicit Owner action and records its effective instant.
- **FS03-C04:** Published policy versions are immutable and may be superseded by a later version.
- **FS03-C05:** The workflow policy states stage order, fair-pack rule, evidence/rubric expectations, Docket shortlist handling, automatic score/ranking rules, and human exception boundaries.
- **FS03-C06:** The delivery policy states permitted response modes, timing, attempts, readiness, consent, panel constraints, and accommodation principle.
- **FS03-C07:** The retention policy states application and listing retention, hold override, audit access, and export controls.
- **FS03-C08:** Every submitted package records the active Owner-policy version used for validation.
- **FS03-C09:** Policy publication never edits an approved package, past attempt, or past human decision in place.
- **FS03-C10:** A newly submitted package that breaches current limits is blocked with the offending rule identified.
- **FS03-C11:** A policy change affecting an existing listing requires an explicit migration/reapproval decision if the product proposes to use it there.
- **FS03-C12:** No policy field enables recorded video assessment or uploaded audio answers. Automated shortlist progression, online threshold outcomes, and interview ranking require approved, versioned rules and complete valid evidence.
- **FS03-C13:** The fixed no-response grievance period is 24 hours after the missed assessment deadline.
- **FS03-C14:** Owner governance counts do not provide a back door to candidate evidence or offer values.
- **FS03-C15:** A failed publish leaves the previous active version in force and the draft recoverable.
- **FS03-C16:** Numeric demo defaults are not silently adopted as production policy without an Owner decision.

### 9.4 FS-04 contract — package content and approval

- **FS04-C01:** A package has an organisation-scoped stable identity and separately identifiable submitted versions.
- **FS04-C02:** The Manager can save an incomplete draft without turning it into a review task.
- **FS04-C03:** Package submission evaluates the current Owner guardrails and names each invalid field.
- **FS04-C04:** The stage sequence and stage weights are recorded in the submitted snapshot.
- **FS04-C05:** Each online section records prompt, response type, guidance, marks, duration, and evaluated competency.
- **FS04-C06:** MCQ sections record valid option identifiers without exposing answer keys to applicants.
- **FS04-C07:** Each live evaluation area records weight and panel-mean threshold in the approved package version; the live-stage threshold is recorded separately.
- **FS04-C08:** Stage weights and live-area weights each total exactly 100 in their respective scope.
- **FS04-C09:** Attempt limits, time limits, and panel count satisfy the active Owner guardrails.
- **FS04-C10:** Fair-pack and permitted equivalent-path instructions are present before submission.
- **FS04-C11:** The Reviewer receives one task linked to the submitted package/version and records recommendation and reason.
- **FS04-C12:** The distinct Approver sees the same version plus recommendation and records a final approval/return/rejection.
- **FS04-C13:** A return or rejection leaves the prior submitted snapshot, decision, and reason inspectable.
- **FS04-C14:** Editing after return creates a new candidate version; an older task cannot approve it.
- **FS04-C15:** Reuse of an approved library package carries its original approval ID and exact version.
- **FS04-C16:** A changed package is never treated as the previously approved version merely because its name matches.
- **FS04-C17:** A replacement version applies only at the explicitly recorded future unstarted-stage boundary.
- **FS04-C18:** The application continues to reference the package version actually delivered for prior attempts.
- **FS04-C19:** An approved listing cannot silently switch package versions; listing revision is required when its approved configuration changes.
- **FS04-C20:** Review/approval task delivery failure is visible without turning a draft into an approved package.

### 9.5 FS-05 contract — listing approval and publication

- **FS05-C01:** The Manager can save a listing draft with incomplete content; submit performs complete validation.
- **FS05-C02:** The submitted listing points to one approved assessment-package version, not a draft name.
- **FS05-C03:** Submitted title, headcount, department, location, mode, type, priority, experience, skills, criteria, and business need are versioned.
- **FS05-C04:** The accountable reporting line and contract sponsor where applicable resolve to current directory IDs.
- **FS05-C05:** The two candidate eligibility questions and Docket shortlisting criteria are part of the approved snapshot.
- **FS05-C06:** The approved INR budget amount and its one visibility choice are captured separately from offer text.
- **FS05-C07:** Optional salary range and education expectation do not bypass the approved amount or required selection rules.
- **FS05-C08:** The Reviewer sees the exact submitted version and records a recommendation before the Approver acts.
- **FS05-C09:** The Approver decision cites that version and cannot be the creator or Reviewer.
- **FS05-C10:** Return and resubmission retain the old decision while producing a new submitted version.
- **FS05-C11:** The previously approved snapshot stays live while a revised version awaits decision.
- **FS05-C12:** Final approval creates one stable opening and publishes it automatically; no separate creator publish click is required.
- **FS05-C13:** Publication records the advertised instant, active window, package, policy, budget visibility, and Docket handoff status.
- **FS05-C14:** Failed Docket sync is a visible failed handoff on a still-approved opening, not another approval gate.
- **FS05-C15:** HR can update published title, wording, open date, close date, and closing behavior while the opening is not closed.
- **FS05-C16:** HR's published-posting update validates required title/wording and date order, increments version, and records an audit event.
- **FS05-C17:** That operational posting edit cannot change approved budget, package, headcount, eligibility, or selection criteria.
- **FS05-C18:** Duplicate final-approval or publication callbacks yield the same opening and advertised event.
- **FS05-C19:** A candidate sees the budget on careers only when its approved visibility is **Show in job listing**.
- **FS05-C20:** Interviewer and unauthorised projections never expose the approved amount or hidden offer-only budget.

### 9.6 FS-06 contract — lifecycle control

- **FS06-C01:** HR records the target listing, action type, reason, and requested closure outcome where relevant.
- **FS06-C02:** A conflicting pending lifecycle action on that listing blocks a second request.
- **FS06-C03:** The connected flow routes a Reviewer recommendation and distinct Approver decision through Steward before execution.
- **FS06-C04:** The creating Hiring Manager executes an approved action or rejects the request with a reason.
- **FS06-C05:** The local mockup's direct Manager resolve action is a preview of this connected chain, not proof the gates occurred.
- **FS06-C06:** Suspending a published opening makes it unavailable to new intake immediately on execution.
- **FS06-C07:** Suspension records every affected active assessment and grievance deadline before cancelling its clock.
- **FS06-C08:** A timer scheduled before suspension cannot cancel an application after suspension.
- **FS06-C09:** Reactivation records its authorised decision and creates fresh windows only for eligible affected applications.
- **FS06-C10:** Reactivation does not discard earlier cancelled-window history or revive terminal applications.
- **FS06-C11:** Closure records whether the outcome is cancelled or positions fulfilled, with Manager reason and time.
- **FS06-C12:** **Positions fulfilled** is invalid unless every required position has real fill evidence; an offer reservation is insufficient.
- **FS06-C13:** Closure stops new applications, future progression, and interviewer access to historical evidence.
- **FS06-C14:** HR communicates applicant-visible effects from the approved lifecycle action; send state is tracked separately.
- **FS06-C15:** Historical HR, Reviewer, Approver, Manager, Owner, and Interviewer projections follow FS-17 after closure.
- **FS06-C16:** A rejected action leaves the opening in its prior state and preserves request/recommendation/decision history.

### 9.7 FS-07 contract — careers, intake, and duplicate handling

- **FS07-C01:** Careers lists only openings whose publication, status, dates, and intake capacity permit application.
- **FS07-C02:** The detail page uses candidate-safe fields from the approved published version.
- **FS07-C03:** A hidden-budget listing does not reveal the amount through search, detail, form, or page data.
- **FS07-C04:** The application form records the chosen stable opening ID and version shown to the applicant.
- **FS07-C05:** The applicant enters name, email, required eligibility answers, and a résumé/document reference.
- **FS07-C06:** The form displays the exact approved privacy notice text/version before acknowledgement.
- **FS07-C07:** The current `v2-draft` sample notice cannot support a live submission until its pending approvals are resolved.
- **FS07-C08:** Submission captures acknowledgement text/version, time, applicant context, and intake form version.
- **FS07-C09:** The server rechecks the opening at commit, including closing boundary and suspension.
- **FS07-C10:** A now-unavailable opening yields a non-success result without a half-created application.
- **FS07-C11:** The application gets its own stable ID even if the person has applied to another opening.
- **FS07-C12:** One identity's second application to the same opening is blocked under the approved matching rule.
- **FS07-C13:** A possible match across openings is a review item, not an automatic merge or rejection.
- **FS07-C14:** HR's match review records compared IDs, evidence, decision to link or keep separate, reason, and time.
- **FS07-C15:** Linking profiles does not combine separate opening applications, attempts, or decisions.
- **FS07-C16:** A permitted retest uses a newly linked application ID and preserves its old closed record.
- **FS07-C17:** A guest may see only their own application status, assigned instructions, and permitted forms.
- **FS07-C18:** Revoked guest access cannot submit an attempt, grievance, or withdrawal using a stale page.
- **FS07-C19:** Applicant form fields and submitted application state persist in HireScope; uploaded résumé/document bytes persist in Docket, with an application-bound Docket ID/version and recoverable upload state.

### 9.8 FS-08 contract — Docket shortlist and invitation

- **FS08-C01:** Extraction request identifies Pente, application, opening, résumé document/version, and correlation.
- **FS08-C02:** A Docket response is applied only if all source identifiers match the outstanding request.
- **FS08-C03:** Extracted facts retain source reference, processing status, and confidence/uncertainty where supplied.
- **FS08-C04:** Corrected facts retain the original value and the authorised human correction record.
- **FS08-C05:** Missing or failed extraction is visible as unresolved evidence, not a negative qualification result.
- **FS08-C06:** Docket shortlist results cite approved shortlisting criteria/version and source facts.
- **FS08-C07:** Protected or context-only data is excluded from Docket shortlist criteria and AI scoring inputs and outputs.
- **FS08-C08:** A validated Docket eligible result marks the matching application invite-ready without a Reviewer recommendation.
- **FS08-C09:** The shortlist result cites current application/listing criteria and source evidence IDs.
- **FS08-C10:** HR sees all eligible applicants and unresolved exceptions; a correction/exclusion records actor, reason, and original result.
- **FS08-C11:** Changed source or criteria version makes a pending shortlist result stale for invitation.
- **FS08-C12:** HR sends one invitation to every current validated eligible applicant; no per-candidate Approver decision is required.
- **FS08-C13:** Invitation records guest access reference, pinned package, start, deadline, duration, instructions, and recipient.
- **FS08-C14:** The applicant-facing message remains queued/failed until a real delivery outcome is known.
- **FS08-C15:** Failed mail creation appears in operations without changing invite-ready state.
- **FS08-C16:** A missing or uncertain Docket result cannot qualify, reject, or invite an applicant; an exact validated eligible result can mark invite-ready.
- **FS08-C17:** The Docket candidate-search workflow run/criteria version and every returned application/document source are correlated before HireScope accepts a shortlist row; document view/query uses direct Steward-authenticated Docket APIs.

### 9.9 FS-09 contract — readiness, consent, and accommodation

- **FS09-C01:** The candidate sees the exact assigned stage, instructions, duration, attempt allowance, and response method before starting.
- **FS09-C02:** The readiness screen names every check required by the pinned policy/package version.
- **FS09-C03:** A per-stage affirmative consent/readiness event precedes attempt creation.
- **FS09-C04:** A missing required event blocks the start on the server even if the browser proceeds.
- **FS09-C05:** A failed connection test shows a retry/support route without claiming an attempt was completed.
- **FS09-C06:** Camera/microphone readiness applies only to a live meeting when required; no media answer upload is inferred.
- **FS09-C07:** A candidate can submit an accommodation request linked to the affected application/stage.
- **FS09-C08:** Request text, evidence, and sensitive rationale are confined to HR and authorised decision actors.
- **FS09-C09:** A pending request creates a documented hold on the affected deadline/attempt if review is required.
- **FS09-C10:** The Reviewer records an equivalent-path or timing recommendation with reason.
- **FS09-C11:** The different Approver records an allowed path, modified time, or reasoned denial.
- **FS09-C12:** HR sends the outcome and records delivery independently of the decision.
- **FS09-C13:** An Interviewer sees only a necessary operational accommodation instruction, not its private basis.
- **FS09-C14:** The original instruction, clock, request, and decision stay in history after an alternative is applied.
- **FS09-C15:** An accommodation hold is checked before any no-response cancellation commits.
- **FS09-C16:** The alternative must preserve the assessed competency under the published Owner policy.

### 9.10 FS-10 contract — no-response and retest

- **FS10-C01:** The assessment invitation stores the authoritative deadline instant and relevant policy version.
- **FS10-C02:** A stage counts as unattempted only under the approved attendance/submission rule.
- **FS10-C03:** At a missed deadline, a 24-hour in-product grievance window opens for an eligible unattempted application.
- **FS10-C04:** The grievance start and end instants are stored, not recalculated from browser time.
- **FS10-C05:** The guest view shows the form and precise cutoff while the grievance window is open.
- **FS10-C06:** A timely form stores its receipt instant, application, explanation, and evidence reference.
- **FS10-C07:** A grievance submitted exactly at the configured boundary follows one documented inclusive/exclusive rule in the implementation contract.
- **FS10-C08:** Pending accommodation, suspension, withdrawal, timely grievance, or a real attempt blocks automatic cancellation.
- **FS10-C09:** The cancellation worker rechecks authoritative state and both cutoffs in the committing operation.
- **FS10-C10:** One system decision records the Owner policy, `no attendance and no grievance within 24 hours` reason, clock evidence, and time.
- **FS10-C11:** A repeated or late worker cannot create a second cancellation or overturn a human/guest terminal outcome.
- **FS10-C12:** HR receives a communication task; a failed send is visible without undoing cancellation.
- **FS10-C13:** A timely grievance goes to Reviewer and Approver for retest eligibility only.
- **FS10-C14:** The Approver can approve a six-calendar-month eligibility instant or deny with reason.
- **FS10-C15:** The original application is closed regardless of retest decision and retains its attempt/clock/grievance history.
- **FS10-C16:** An approved later application checks both the eligibility instant and availability of an eligible open position.
- **FS10-C17:** The later application has a new ID and explicit link to the original, not a reopened state.
- **FS10-C18:** A suspension cancels both current windows and records their previous values and cause.

### 9.11 FS-11 contract — online assessment and immutable packet

- **FS11-C01:** A stage is startable only for the assigned guest, current application, and pinned approved package.
- **FS11-C02:** The start operation checks opening status, hold state, readiness/consent, time window, and attempt allowance.
- **FS11-C03:** Attempt creation records a unique attempt ID, start instant, stage version, and allowed end instant.
- **FS11-C04:** The candidate sees section order, prompt text, response method, and remaining permitted time.
- **FS11-C05:** MCQ answers reference one of the offered option IDs; free text is stored as submitted text evidence.
- **FS11-C06:** Every required prompt must have a valid response before its section can lock.
- **FS11-C07:** Section lock records the complete section packet and prevents editing on reload or direct request.
- **FS11-C08:** The next section cannot unlock by skipping an incomplete required prior section.
- **FS11-C09:** Final submission locks all completed sections under one application/stage/attempt/version.
- **FS11-C10:** The final packet includes question and response references, submission time, and integrity status.
- **FS11-C11:** The applicant sees completion status but not answer key, AI grade, or internal human notes.
- **FS11-C12:** A duplicate final submit returns the existing completed packet/result and creates no new attempt.
- **FS11-C13:** An expired timer, suspended opening, revoked guest, or held attempt rejects a new submission with a specific reason.
- **FS11-C14:** A recoverable technical failure is routed to the interruption process without silently extending the deadline.
- **FS11-C15:** A later approved package version cannot alter the prompts or responses of an already started stage.
- **FS11-C16:** Only a future unstarted stage may adopt the later version, with an effective-boundary record.
- **FS11-C17:** Text/MCQ/reading/work sample are the release response modes; media response upload remains future.
- **FS11-C18:** Successful final lock queues AI evaluation; only a later complete valid score set and approved threshold calculation applies pass/fail progression.

### 9.12 FS-12 contract — interruption, withdrawal, and non-proceed

- **FS12-C01:** A technical interruption report identifies the application, stage, attempt, occurrence time, and candidate explanation.
- **FS12-C02:** Reporting an interruption preserves already saved response evidence and marks the affected attempt for review.
- **FS12-C03:** A pending exception prevents ordinary continuation/automatic cancellation when it affects the same clock.
- **FS12-C04:** Reviewer recommends a reattempt, equivalent alternative, or denial from recorded evidence.
- **FS12-C05:** Approver makes the distinct reasoned decision and identifies which attempt may count.
- **FS12-C06:** An authorised reattempt creates a new ID and window; the former attempt remains historical evidence.
- **FS12-C07:** A candidate can withdraw an unsubmitted assessment attempt or their non-terminal application.
- **FS12-C08:** Withdrawal confirms scope and requires the candidate's reason before commit.
- **FS12-C09:** The withdrawal terminal event cancels open attempt, clocks, and dependent review/AI tasks.
- **FS12-C10:** A submitted packet remains in evidence after whole-application withdrawal.
- **FS12-C11:** A delayed AI, Docket, mail, or task callback cannot advance a withdrawn application.
- **FS12-C12:** An actual unfilled offer reservation, if present, is released once; filled capacity is never reduced by withdrawal.
- **FS12-C13:** Company non-proceed identifies the company reason and each affected application.
- **FS12-C14:** Reviewer/Approver decision provenance is retained per application or explicitly linked batch.
- **FS12-C15:** HR records applicant-facing communication separately for every affected candidate.
- **FS12-C16:** Non-proceed closes future progression while retaining prior attempts, scores, and messages.
- **FS12-C17:** Candidate withdrawal and company non-proceed have different reason categories in reports and audit.
- **FS12-C18:** Duplicate cancellation/withdrawal requests cannot release capacity or send outcome twice.

### 9.13 FS-13 contract — blind scoring and automatic threshold progression

- **FS13-C01:** Docket may process the résumé against approved criteria before scored assessment.
- **FS13-C02:** Scored blind-review projections exclude résumé and context-only fields until the configured lock/release gate.
- **FS13-C03:** The evidence packet names the application, valid attempt, package version, sections, and submitted response references.
- **FS13-C04:** The AI scoring request contains only permitted evidence and the matching approved package/criteria version.
- **FS13-C05:** Each returned area has score, rationale, evidence reference, confidence, and provider correlation; the threshold comes from the pinned approved package.
- **FS13-C06:** An AI result tied to the wrong application/attempt/version is quarantined and cannot be reviewed as current evidence.
- **FS13-C07:** Missing, low-confidence, or failed AI output appears as unresolved, never as a zero score or automatic fail.
- **FS13-C08:** The server validates each AI score against the correct application, attempt, area, evidence, scale, and package version.
- **FS13-C09:** Only a complete valid score set permits the server to finalise the stage under the approved rule.
- **FS13-C10:** Each score and derived stage total retains calculation inputs, source references, rule version, and time.
- **FS13-C11:** Passing requires every required score to be strictly greater than its approved threshold.
- **FS13-C12:** A failed required area cannot be rescued by an average, stage weight, or Manager comment.
- **FS13-C13:** The system stage outcome and HR applicant email have separate states and provenance.
- **FS13-C14:** Unresolved evaluation leaves the application pending and records missing evidence or recovery action.
- **FS13-C15:** After score/decision lock, the assigned Manager sees only the permitted released evidence for their opening.
- **FS13-C16:** A Manager observation is append-only commentary with its own author/time, never a score or stage result.
- **FS13-C17:** Guest status changes after the validated system result; internal scores/rationale remain withheld.
- **FS13-C18:** Later correction creates a new attributed record; the original AI output and prior calculation remain inspectable.

### 9.14 FS-14 contract — candidate-specific live interview

- **FS14-C01:** HR begins panel coordination only after the configured online stage has a validated threshold pass for that candidate.
- **FS14-C02:** The candidate-specific panel uses active employee IDs, not a job-wide permanent panel list.
- **FS14-C03:** HR records the phone availability confirmation for the proposed senior team interviewer(s).
- **FS14-C04:** HR records the allowed email handoff of the detailed listing and candidate résumé to confirmed interviewers.
- **FS14-C05:** HR identifies a coordinating HR employee before the schedule is confirmed.
- **FS14-C06:** The schedule identifies application, live stage, valid attempt, modality, date/time/time zone, HR-entered meeting link/reference, panel, and instructions.
- **FS14-C07:** HR manually sends applicant and interviewer meeting details; each communication record is tracked separately from the schedule.
- **FS14-C08:** A reschedule or cancellation retains the earlier schedule, actor, reason, and time.
- **FS14-C09:** Interviewer access is limited to their current assigned application/stage/attempt.
- **FS14-C10:** The brief may show the candidate's name, approved role detail, permitted résumé reference, schedule, and scoring areas.
- **FS14-C11:** The brief excludes prior scored answers, AI/human scores, peer scores/comments, budget, and confidential accommodation rationale.
- **FS14-C12:** Each interviewer composes their own live questions; the system does not require an automatic question generator.
- **FS14-C13:** Live-stage readiness/consent is captured before the valid interview attempt proceeds.
- **FS14-C14:** Every configured area on each scorecard has a score within 0–100 and an evidence rationale.
- **FS14-C15:** A scorecard locks with interviewer ID, candidate, stage, attempt, package version, and submission time.
- **FS14-C16:** An interviewer can see peer completion status but not another interviewer's content.
- **FS14-C17:** HR records the three-person camera screenshot and candidate-holding-Aadhaar screenshot as distinct evidence items.
- **FS14-C18:** The legal basis, permitted viewers, retention, and identity alternative for those images remain a live-use blocker.
- **FS14-C19:** Completion requires all required scorecards, readiness, named coordinator, and both valid HR evidence records.
- **FS14-C20:** A missing evaluator follows a reasoned Reviewer recommendation and Approver replacement/retake decision.
- **FS14-C21:** Replacement preserves the former panel, scorecards, screenshots, schedule, and reason.
- **FS14-C22:** Docket stores live-interview screenshot bytes; HireScope stores application/plan-bound provider references, validation and access audit and denies a wrong-scope or missing provider object.
- **FS14-C22:** Only the explicitly selected valid attempt is eligible for progression; a late prior scorecard cannot change it.

### 9.15 FS-15 contract — selection and capacity

- **FS15-C01:** The ranking worklist includes only candidates with final validated outcomes for every configured stage.
- **FS15-C02:** The worklist identifies the valid attempt for every stage and any superseded attempts.
- **FS15-C03:** All required live scorecards and HR evidence must be present before rank calculation.
- **FS15-C04:** Required area failures remain visible even when an aggregate or rank is high.
- **FS15-C05:** Each interviewer scorecard produces one weighted score; the arithmetic mean across all assigned interviewers produces one cumulative live score per applicant. Each area's panel score is also an arithmetic mean.
- **FS15-C06:** The highest-ranked applicant above every required panel-area and live-stage threshold is marked offer-ready. An exact top live-score tie uses the approved weighted online total; a remaining tie or unresolved input holds selection for a structured tie-break interview.
- **FS15-C07:** Offer readiness makes the candidate eligible for HR offer preparation; it creates no reservation or fill.
- **FS15-C08:** Capacity distinguishes approved target, real fills, active offer reservations, and available positions.
- **FS15-C09:** Available capacity is target minus filled and active reservations, never below zero.
- **FS15-C10:** An offer-ready candidate receives no offer when capacity is exhausted or another offer is pending for the opening.
- **FS15-C11:** The current top eligible candidate is identified using the approved ranking rule and current status.
- **FS15-C12:** Offer release, not selection, atomically creates exactly one unfilled reservation.
- **FS15-C13:** A concurrent offer release rechecks capacity and the one-pending-offer rule at commit.
- **FS15-C14:** A replay returns the existing reservation/offer reference rather than reserving again.
- **FS15-C15:** A release following a terminal withdrawal/non-proceed must fail even if a stale selection page remains open.
- **FS15-C16:** A sent offer is never treated as an onboarding completion or filled position in this release.

### 9.16 FS-16 contract — offer letter and delivery

- **FS16-C01:** HR starts from the current top-ranked offer-ready application and its approved listing/opening snapshot.
- **FS16-C02:** The offer identifies its exact candidate, recipient address, opening, listing version, and template version.
- **FS16-C03:** Title, department, reporting line/Manager, type, location, and INR amount derive from approved data.
- **FS16-C04:** Joining date and terms are recorded in the released letter body with the HR actor and time.
- **FS16-C05:** The signed-copy due instant is in the future and earlier than the joining date.
- **FS16-C06:** A changed approved term requires the listing revision path; HR cannot type around the approved budget.
- **FS16-C07:** No second offer-content Reviewer/Approver or senior-role budget gate is introduced.
- **FS16-C08:** HR previews the exact candidate-visible body before release.
- **FS16-C09:** Release commits the offer-pending record and one capacity reservation together.
- **FS16-C10:** The outbound email has its own request/message ID and immutable content reference.
- **FS16-C11:** Queued means accepted for delivery processing, not delivered to the recipient.
- **FS16-C12:** Delivered requires actual supported provider evidence; failed requires a visible retry/recovery state.
- **FS16-C13:** Retrying delivery uses the same released offer body unless a new authorised version process is completed.
- **FS16-C14:** Manager notification reports offer release and signed-copy deadline in the permitted scope.
- **FS16-C15:** Guest status stays limited to permitted status; negotiation and signed response remain through HR email.
- **FS16-C16:** A duplicate release or callback cannot create another offer, message, or reservation.
- **FS16-C17:** No acceptance, decline, expiry, BGV, or onboarding state is fabricated from delivery in this release.
- **FS16-C18:** Delivery failure leaves the ranked offer-ready result and offer reservation visible for operational recovery.

### 9.17 FS-17 contract — retention and historical projection

- **FS17-C01:** Each application has a closure instant and closure reason independent of opening status.
- **FS17-C02:** Closed non-joining evidence is due six calendar months from that application's closure instant.
- **FS17-C03:** The calculation uses calendar months in the selected authoritative time zone, not 180 days.
- **FS17-C04:** Approved listings and approval history remain permanent under the stated policy.
- **FS17-C05:** A selected/offer-pending application is active and is not purged by a prior no-response timer.
- **FS17-C06:** A future joined application's offboarding trigger cannot be assumed from an offer release.
- **FS17-C07:** A hold identifies exact records/scope, reason, Admin actor, start, and release event.
- **FS17-C08:** Active hold overrides scheduled deletion while preserving due-date history.
- **FS17-C09:** Releasing a hold records who/when/why and re-evaluates the due state without erasing the hold.
- **FS17-C10:** An export request records requester, purpose, scope, selected records, and execution state.
- **FS17-C11:** Broad export requires a different Admin's approval before its execution.
- **FS17-C12:** Failed/denied export has no success receipt and is visible in operations/audit.
- **FS17-C13:** HR's closed-case view is restricted to communication history needed to support the applicant.
- **FS17-C14:** Reviewer/Approver historical access remains within the approved retention policy.
- **FS17-C15:** Assigned Manager sees permitted historical evidence and applicant-visible decisions only.
- **FS17-C16:** Interviewer loses historical evidence/decision access after opening closure.
- **FS17-C17:** Owner sees SLA/audit metadata, not applicant evidence, image, score, or offer amount.
- **FS17-C18:** Report and export routes apply the same restrictions as detail screens; a generic query cannot bypass them.
- **FS17-C19:** Deletion execution requires durable proof or a visible failure; a scheduled row is not proof of deletion.
- **FS17-C20:** Interview identity images and accommodation evidence need their approved class-specific handling before live collection.

### 9.18 FS-18 contract — reporting, notifications, recovery, and audit

- **FS18-C01:** Vacancy and funnel counts derive from distinct opening/application IDs, not display rows.
- **FS18-C02:** A candidate with multiple applications is counted separately where the metric is application based.
- **FS18-C03:** SLA measures use recorded approval, advertised, interview-start, decision, and delivery instants as applicable.
- **FS18-C04:** Capacity reports display target, filled, reserved, and available as distinct values.
- **FS18-C05:** Role-specific report drill-down applies the same Pente and record assignment checks as detail pages.
- **FS18-C06:** A Steward task reference includes the entity, version, intended actor, and decision type.
- **FS18-C07:** A stale task cannot complete a superseded version or act under a revoked grant.
- **FS18-C08:** A human decision or validated system stage result and its intended notification are linked without conflating outcome and delivery.
- **FS18-C09:** HR reviews candidate-visible messages; AI drafts cannot self-send.
- **FS18-C10:** Each send attempt records recipient, sender, template/content reference, provider reference, state, and time.
- **FS18-C11:** Docket, AI, task, mail, calendar, and external failures surface a safe reason and affected record.
- **FS18-C12:** Recovery records the authorised operator, reason, previous attempt, new attempt, and correlation.
- **FS18-C13:** An out-of-order or duplicate provider event cannot overwrite a later authoritative state.
- **FS18-C14:** Retry cannot repeat a human decision, system score result, offer reservation, or applicant message already delivered.
- **FS18-C15:** Sensitive reads and denials record actor, grant, Pente, object, result, time, and correlation.
- **FS18-C16:** Policy, package, listing, candidate, offer, hold, export, and recovery events are linked to their stable IDs.
- **FS18-C17:** Audit/event records are append-only; correction is another event rather than an in-place rewrite.
- **FS18-C18:** Preview/seeded browser history is identified as such and cannot satisfy a production audit check.
- **FS18-C19:** Provider secrets, raw credentials, and unnecessary candidate details are excluded from generic logs.
- **FS18-C20:** Operations shows committed business state alongside pending, failed, or retried downstream handoffs.

## 10. State-transition catalog

This catalog names the minimum distinct business transitions. Architecture may use different internal state labels, but it must preserve these gates, actors, histories, and terminal protections. Every transition rechecks authority and current version at commit, not only when a screen first opens.

| Transition | Authorised trigger | Required prior condition | Committed result and prohibited shortcut |
| --- | --- | --- | --- |
| Policy absent → draft | Owner | Active Owner grant | Draft saved; active version unchanged. |
| Policy draft → published version | Owner | Complete valid draft | New immutable active version; old version remains readable historically. |
| Package absent → draft | Assigned Manager | Current Pente/grant | Draft ID/version; no review task. |
| Package draft → submitted | Package creator | Complete package and active Owner guardrails | Exact snapshot locked and Reviewer task requested. |
| Package submitted → recommended | Assigned Reviewer | Current version/task | Reasoned recommendation; no approval yet. |
| Package submitted/recommended → changes requested | Assigned decision actor | Current version, reason | Returned version and reason retained; edit produces a new version. |
| Package recommended → approved | Distinct Approver | Current recommendation/version | Exact version approved with reference; no later in-place edits. |
| Package recommended → rejected | Distinct Approver | Current recommendation/version | Reason retained; not selectable for new listing approval. |
| Listing absent → draft | Hiring Manager | Current Pente/grant | Draft job listing; no public opening. |
| Listing draft → submitted | Creator | Required fields, approved package, actor separation | Locked version and Reviewer task; old approved version still live. |
| Listing submitted → recommended | Assigned Reviewer | Current version/task | Reasoned recommendation; not public approval. |
| Listing submitted/recommended → changes requested | Assigned decision actor | Current version/reason | New correction path; old approval remains if one exists. |
| Listing recommended → approved/published | Distinct Approver | Valid current package/budget/version | One stable opening, advertised instant, Docket handoff; no manual publish gate. |
| Published opening → posting updated | HR | Open published opening | Five permitted posting fields/version/audit; approved restricted terms intact. |
| Published opening → lifecycle requested | HR | Approved unclosed role, reason, no conflicting request | Pending lifecycle action; opening state unchanged until execution. |
| Lifecycle requested → recommended | Assigned Reviewer | Current request | Reasoned recommendation; no status change. |
| Lifecycle recommended → approved/rejected | Distinct Approver | Current request/recommendation | Decision retained; rejected action cannot execute. |
| Approved lifecycle → suspended | Creating Manager | Approved suspension, reason | Intake and active clocks stopped; prior windows preserved. |
| Suspended opening → published/reactivated | Creating Manager | Approved reactivation, reason | Fresh eligible clocks only; terminal applications stay terminal. |
| Approved lifecycle → closed | Creating Manager | Closure outcome/reason; real fills if fulfilled | Intake/progression stopped and historical projections applied. |
| Public vacancy → submitted application | Applicant | Open eligible window/capacity, complete form, approved notice | One application ID and pinned source versions; Docket shortlist processing requested. |
| Submitted application → duplicate review | System signal | Possible cross-opening match | HR queue; applications remain separate until reasoned resolution. |
| Submitted application → invite-ready/pending | System on Docket result | Matching application/document/criteria and validated eligible result | Eligible result marks invite-ready; uncertain/missing result remains pending. |
| Invite-ready → assessment invited | HR | Validated Docket shortlist, guest access, approved package/window | One invite/outbox record per eligible applicant; delivery tracked separately. |
| Invited → readiness completed | Applicant | Assigned stage and required checks | Consent/readiness event; no score or attempt completion. |
| Ready → attempt in progress | Applicant | Valid window, attempts, no hold/suspension | Attempt ID and pinned stage version. |
| Attempt in progress → section locked | Applicant | Every required response in section valid | Immutable section packet; next section allowed. |
| Final section locked → awaiting evaluation | Applicant | All sections, time/window still valid | Immutable final packet; AI evaluation requested. |
| Unattempted deadline → grievance window | System clock | Missed deadline, no blocker | Form available for exactly 24 hours from deadline. |
| Grievance window → grievance under review | Applicant | Timely form | Cancellation blocked; Reviewer/Approver retest path. |
| Grievance window → cancelled | Owner-policy system actor | End of 24 hours, no form/attempt/hold/suspension/withdrawal | One terminal reasoned cancellation; HR message tracked. |
| Timely grievance review → retest eligible/denied | Reviewer then Approver | Original remains closed | Optional six-calendar-month eligibility instant; no reopening. |
| Active attempt → interruption hold | Applicant | Reasoned report | Evidence preserved; no silent retry. |
| Interruption hold → reattempt/alternative/denied | Reviewer then Approver | Evidence and reason | Valid-attempt marker and new window if approved. |
| Non-terminal application → withdrawn | Applicant | Reason and scope | Own-action terminal state; tasks stopped, unfilled reservation released if present. |
| Non-terminal application → company non-proceed | Reviewer then Approver | Reason and affected candidate IDs | Terminal state, HR messages, evidence retained. |
| Awaiting evaluation → scores complete/pending | AI service plus validation | Matching packet/version/references and every required area | Exact scores stored; invalid/partial result stays pending. |
| Scores complete → stage passed/failed | HireScope rule engine | Pinned approved thresholds, complete valid inputs | Strict-above result and calculation audited; HR email work queued. |
| Online stage passed → panel coordination | HR | Validated system pass | Candidate-specific senior interviewer phone/email handoff records. |
| Panel coordinated → live scheduled | HR | Eligible panel, coordinator, recorded handoffs | Schedule/communication state; no scorecard yet. |
| Live scheduled → scorecard submitted | Assigned Interviewer | Valid attempt and all required areas | One locked independent scorecard; peers' content hidden. |
| Live evidence incomplete → complete | HR and panel | All scorecards, readiness, coordinator, both approved images | Complete live packet eligible for ranking. |
| Missing evaluator → replacement/retake | Reviewer then Approver | Reason and prior attempt preserved | New valid assignment/attempt; former evidence retained. |
| Final evidence complete → ranked/offer-ready or tie hold | HireScope rule engine | Valid scorecards, interviewer mean, strict panel-area/live thresholds, online tie-break total | Per-applicant unrounded mean and unique top offer-ready result, or hold for a structured tie-break interview; no reservation. |
| Offer-ready → offer pending | HR | Score/comment review, top eligible candidate, current approved terms, available capacity | One offer plus one reservation and outbound request. |
| Offer queued → delivered/failed | Mail provider evidence | Matching message ID | Delivery state only; no acceptance, fill, or second offer. |
| Active record → held | Admin | Reason and exact scope | Deletion blocked; prior due date retained. |
| Hold active → released | Admin | Reason and current hold | Hold history retained; due state re-evaluated. |
| Retention due → deleted/failed | Authorised retention process | No active hold, applicable rule | Real deletion proof or visible failure; no fictitious success. |

### 10.1 Universal transition rejection rules

- A command targeting a different Pente context is denied and audited before returning the target record.
- A command targeting a missing or unassigned record does not disclose another person's candidate data.
- A stale version or superseded task cannot approve a later listing/package or apply an obsolete score/rank result.
- A required reason cannot be replaced with a blank, whitespace-only, or generic success flag.
- A direct API request cannot bypass a screen-only validation, actor separation, or pending hold.
- A duplicate command returns the existing committed outcome when safely identifiable; it does not append another business decision.
- A callback from a provider is evidence of that provider event only; it cannot exercise human authority.
- A late callback on a terminal application is recorded for reconciliation without reopening progression.
- A failed downstream task/message does not roll back a committed human decision or validated system result or falsely claim delivery.
- A local sample record, seeded activity line, or mockup toast does not count as an actual connected transition.

## 11. Required record facts and provenance

The groups below are logical product facts, not a prescribed physical database model. Sensitive fields must be kept out of projections where the actor does not need them. An architecture may split a group across services only if it preserves stable linkage, versioning, and auditable outcomes.

### 11.1 Organisation, people, and assignment facts

- **Organisation scope:** stable Pente ID; module enablement; relevant Steward contract/version reference.
- **Staff identity:** stable Steward member ID; current active/inactive status; current organisation grants.
- **Directory person:** employee ID; display name; unit; reporting line; active status; directory source/version.
- **Role change:** target member; grant; requested operation; Admin; reason; request time; actual accepted/rejected/pending result.
- **Reviewer/Approver assignment:** target entity and version; distinct employee IDs; assignment time; grant validity.
- **Interviewer assignment:** application, stage, attempt, employee ID, coordinator, effective/expiry state, replacement lineage.
- **Guest identity:** guest invitation/session reference; permitted application IDs; state and expiry under confirmed contract.
- **Task:** entity ID/version, task type, intended assignee, opened/completed/failed state, source decision reference.
- **Revocation consequence:** affected open tasks, reassignment status, and denial history for stale access.
- **Access audit:** requester member/guest ID, role/grant, target, action, Pente, result, time, correlation.

### 11.2 Governance, package, and listing facts

- **Owner policy draft:** author, prior active version, draft content, update time, validation errors.
- **Owner policy publication:** immutable version, author, change note, effective instant, policy category, audit reference.
- **Package family:** stable ID, creator, role/skills, description, fair-pack rule, current proposed version.
- **Package version:** stage/section/area configuration, response modes, marks, durations, thresholds, weights, caps, Owner policy version.
- **Package submission:** submitted snapshot hash/reference, submitter, time, Reviewer/Approver assignments, task correlation.
- **Package decision:** decision actor, role, recommendation or final outcome, reason, exact version, time, approval reference.
- **Listing draft/version:** creator, job facts, budget/visibility, two eligibility questions, criteria, package version, review actors.
- **Listing decision:** exact submitted version, Reviewer recommendation, Approver outcome, reasons, times, task references.
- **Published opening:** stable opening ID, approved listing/package/policy references, advertised instant, current status.
- **Posting edit:** prior version, five editable field values, new version, HR actor, time, change description.
- **Publication handoff:** criteria payload reference, Docket request/correlation, accepted/failed/retried state.
- **Capacity:** target, filled count with real fill references, active reservation IDs, available count as derived value.
- **Lifecycle request:** target, action, HR reason, requested closure kind, Reviewer/Approver records, Manager execution/rejection.
- **Clock cancellation:** affected application, old deadline(s), cause, cancellation actor/decision, time.

### 11.3 Applicant, assessment, and decision facts

- **Applicant profile:** stable person reference, contact fields, possible-match references; no forced merge of applications.
- **Application:** stable ID; opening; intake status; submitted time; pinned listing/package/policy/form/notice references.
- **Privacy acknowledgement:** exact displayed notice/version; affirmative act; time; applicant context; legal-approval status.
- **Eligibility answers:** question version and each candidate answer, kept separate from AI score.
- **Source document:** HireScope application and Docket document ID/version, upload/reference state, verified owner, hash and extraction reference; no résumé bytes in HireScope storage.
- **Duplicate review:** compared IDs, match signal, HR decision to link/keep separate, evidence, reason, time.
- **Docket fact:** fact value, source span/reference, confidence/uncertainty, extraction version, human correction lineage.
- **Docket shortlist result:** workflow-run, application/Docket-document/opening/Pente IDs, approved criteria/version, eligible/pending result, source evidence, confidence, processing time, and correction history.
- **Invitation roster:** every validated eligible application, HR sender, send attempt, reasoned exclusion/correction if any, and delivery status.
- **Invitation:** application/stage, package version, guest reference, start/deadline/duration, recipient, message state.
- **Readiness/consent:** stage/attempt, check results, policy/instruction version, affirmative action, time.
- **Accommodation:** affected stage/clock, confidential request, hold, recommendation, decision, permitted operational instruction.
- **Assessment clock:** authoritative start/end, grievance start/end where applicable, cancelled-window history, policy version.
- **Attempt:** unique ID, stage, attempt number, valid/superseded marker, start/end, held/interrupted/submitted state.
- **Section packet:** question/version IDs, option IDs or text response references, lock time, validation outcome.
- **Final packet:** immutable section references, package version, valid attempt, submission time, evaluation handoff.
- **No-response event:** evidence of non-attendance, both cutoff instants, blocker checks, system actor, policy/reason.
- **Grievance:** form receipt time, explanation, evidence, Reviewer/Approver retest records, eligibility date if approved.
- **AI score:** exact input packet/version, provider/model reference, area scores, confidence, rationale, evidence links, error.
- **Threshold calculation:** approved rule/package version, per-area and stage scores, thresholds, strict comparisons, result, system actor, time.
- **Stage result:** referenced score set and calculation, pass/fail/pending outcome, HR message state and provider receipt.
- **Manager observation:** assigned Manager, released evidence scope, comment, time; distinct from decision.
- **Withdrawal/non-proceed:** initiating actor, scope, reason, terminal time, stopped work, reservation consequence.

### 11.4 Interview, offer, retention, and operations facts

- **Interview coordination:** candidate/stage, senior interviewer IDs, phone confirmation, email handoff, HR coordinator.
- **Live schedule:** attempt, modality, local time plus authoritative instant, location/link reference, revisions and cancellations.
- **Interviewer brief:** permitted listing/candidate fields, package area version, operational accommodation instruction only.
- **Scorecard:** interviewer ID, each area score and evidence rationale, attempt/version, lock time, completion state.
- **HR interview evidence:** distinct three-person camera and candidate-holding-Aadhaar image references, capture/approval state.
- **Ranking/offer readiness:** complete evidence set, valid attempts, weighted interviewer scores, panel area means, one unrounded cumulative applicant mean, strict threshold checks, approved weighted online tie-break total, tie-hold history, top eligible offer-ready result, system actor/time, and HR score/comment review acknowledgement.
- **Offer:** application/opening/listing, approved terms, template/body version, joining/due dates, HR release actor/time.
- **Reservation:** opening, offer ID, one position, active/released state, transition reason and time.
- **Outbound message:** intended sender/recipient, content/template reference, queued/failed/delivered state, attempts and receipt.
- **Manager notice:** target Manager, permitted offer status/deadline, message attempt and receipt.
- **Retention schedule:** application closure instant, six-calendar-month due instant, class, policy version.
- **Hold:** record scope, reason, Admin, active/released times, decision/audit references.
- **Export:** requester, purpose, scope, second Admin for broad export, execution/receipt/failure.
- **Deletion:** selected records, hold check, actual execution outcome, evidence, operator/system reference.
- **Recovery:** affected entity, failing dependency, safe reason, prior/new attempts, operator, idempotency correlation.
- **Audit:** actor or Owner-policy system identity; grant; scope; object/related IDs; version; reason; outcome; time.

## 12. Screen coverage and verification scenarios

### 12.1 Role workspace and screen contract

These names follow the mockup's visible navigation. Architecture may group screens differently, provided the same tasks, fields, and restrictions remain reachable with keyboard and narrow-screen navigation.

| Actor / surface | Required view and actions | Information boundary |
| --- | --- | --- |
| Steward entry | Sign in, open HireScope, switch among actually granted roles, sign out. | Sample account chooser is preview only. |
| Organisation Owner — Governance | Active/draft policy summary, workflow guardrails, delivery, retention/audit, aggregate health. | Metadata/aggregates only; no candidate evidence or offer value. |
| Organisation Owner — Workflow policy | Edit draft, validate, publish version, inspect prior versions. | Owner only; no hiring outcome action. |
| Organisation Owner — Delivery policy | Configure approved timing, attempts, readiness, consent, panel limits, grievance rule. | Cannot enable future media/recording modes. |
| Organisation Owner — Retention & audit | Inspect policy, hold/export governance metadata and version history. | No underlying protected application content. |
| Organisation Admin — Organisation overview | Member state, role access, assignment consequences, operational metadata. | No policy publication or applicant decision. |
| Organisation Admin — Employee records | Directory/member lifecycle view as supported by Steward. | Future employment profile creation excluded. |
| Organisation Admin — Published jobs / Activity | Permitted opening metadata, holds/exports/recovery/audit work. | Role-filtered detail and reasoned actions. |
| Hiring Manager — Job Listing | All, In Review, Approved, Changes Requested, Rejected, Closed; draft, submit, revise. | Own assigned listings only. |
| Hiring Manager — Assessment package library | Create/edit draft, choose approved version, inspect approval status. | No self-approval or edited approved version. |
| Hiring Manager — Published jobs | Approved opening, capacity, advertised time, lifecycle history. | Budget only where authorised; no HR-only evidence. |
| Hiring Manager — Candidate pipeline | Released status/evidence, separate observation after decision lock. | No pre-lock blind evidence or progression button. |
| Hiring Manager — Action requests | Review approved lifecycle action and execute/reject with reason. | Connected Reviewer/Approver gates precede execution. |
| Hiring Reviewer — Review queue | Separate Job Listing and Assessment packages queues; discretionary exception tasks. | Only assigned current versions and permitted evidence; no routine applicant scoring queue. |
| Hiring Approver — Approval queue | Separate Job Listing and Assessment packages queues; lifecycle/exception decisions. | Only assigned current versions; no routine score or rank approval. |
| HR — Open Roles | Open, In Progress, Closed; posting edit, candidate coordination, lifecycle request. | Cannot change approved package rules or stored scores. |
| HR — Applications | Docket shortlist and exceptions, invite-all action, stage scores/results, email, schedule, interviewer comments, offer. | Candidate-specific scope and approved terms; no manual score overwrite. |
| Interviewer — My interviews | Own assignment, schedule, permitted brief, independent scorecard, completion status. | No peer content, prior scores, hidden budget, or unrelated candidate. |
| Applicant — Explore jobs | Search and inspect accepting published jobs and permitted budget. | No internal criteria or closed intake form. |
| Applicant — My applications | Own stage/status, permitted instructions, grievance, withdrawal. | No internal rationale, scores, or another applicant. |
| Applicant — Assessments | Readiness/consent, assigned attempt, sections, submit, exception route. | No answer key or internal grade. |
| Cross-role — Flow guide | Explain visible workflow and role handoffs using current approved terminology. | Guidance cannot grant access or claim demo actions occurred in production. |
| Steward In-Tray / Desk | Assigned review/approval work and status under confirmed contract. | A task preview is not a completed human decision. |
| Steward Mail / Out-Tray | Applicant/Manager message requests, attempts, and actual supported delivery states. | A queued row is not a delivered email. |

### 12.2 Minimum end-to-end acceptance journeys

- **J-01 Standard recruitment:** Owner policy → approved package → Manager listing → Reviewer recommendation → Approver approval → automatic publication → applications → validated Docket shortlist → HR invitations to all eligible applicants → readiness/consent → online assessment → AI scores and automatic threshold results → HR result email and live scheduling → independent scorecards/HR evidence → automatic cumulative ranking and offer readiness → HR score/comment review → HR offer release/delivery.
- **J-02 Returned package:** Reviewer/Approver returns a version; Manager edits and resubmits; the old task cannot approve the new version.
- **J-03 Returned listing:** A revised listing is pending while the former approved opening remains live; final new approval updates the approved snapshot without duplicating the job.
- **J-04 Docket failure:** Application remains pending with unresolved shortlist/extraction; no invitation, automatic negative decision, or fictitious synced state appears.
- **J-05 Duplicate across openings:** HR compares records, keeps them separate or links the person with reason; both application histories remain distinct.
- **J-06 Window boundary:** Apply at the last permitted instant and after the cutoff; the server produces one consistent availability result using its authoritative clock.
- **J-07 Missed assessment:** The 24-hour form window appears; only after it ends without blockers does one system cancellation occur.
- **J-08 Timely grievance:** A form prevents cancellation, distinct humans decide retest eligibility, and a later application has a new linked ID after six calendar months.
- **J-09 Suspension race:** A pending timer fires after suspension; it cannot cancel the application or restore the former window.
- **J-10 Accommodation hold:** A candidate request hides private details from interviewers and blocks no-response cancellation until a reasoned decision.
- **J-11 Interrupted attempt:** Old responses remain, a new authorised attempt is marked valid, and late results on the former attempt cannot progress the candidate.
- **J-12 Withdrawal after submit:** Evidence remains, open tasks stop, and a late AI response cannot reverse withdrawal.
- **J-13 Blind scoring:** Docket may process the résumé for shortlist; AI scoring excludes context-only data; Manager access begins only after result release and remains read/comment only.
- **J-14 Failed required area:** A high overall score with one required online area score or live panel-area mean equal to or below its strict threshold fails the relevant stage; HR sends the unsuccessful message.
- **J-15 Interview replacement:** A missing evaluator is replaced by the reasoned Reviewer/Approver route; old scorecards and schedule remain historical.
- **J-16 Offer concurrency:** Two HR releases race for one available position; at most one pending offer/reservation is committed.
- **J-17 Offer delivery failure:** The offer-ready/offer-pending record persists, failure is visible, and retry does not create a second letter or reservation.
- **J-21 Interview rank:** Three applicants and two interviewers yield six independent locked scorecards and three applicant means. The highest qualified mean is offer-ready; an exact top tie uses the approved weighted online total, and a remaining tie or missing scorecard stays pending.
- **J-22 Student email:** HR sends every eligible applicant an invitation and each completed applicant the correct result email. HR manually arranges a remote meeting and sends its confirmed date, time/time zone, and link; no meeting API is invoked, and delivery failures remain visible.
- **J-18 Closure and history:** Interviewer access ends; HR, Manager, Reviewer/Approver, Owner receive only their defined historical projections.
- **J-19 Hold at retention due date:** Due deletion is blocked while hold is active; release re-evaluates due work and preserves hold audit.
- **J-20 Cross-role denial:** Switching navigation or opening a direct URL cannot grant unassigned candidate, hidden budget, confidential accommodation, or peer scorecard data.

### 12.3 Acceptance evidence rule

Each journey must be checked against a connected build and recorded in the later verification file with input IDs, versions, actor grants, expected outcome, observed outcome, and event/message/provider references. A screenshot alone can verify presentation, but cannot establish that Steward identity, Docket, delivery, clock, retention, or audit behavior occurred. Where a pending legal or service decision blocks live use, verification records that blocker and tests the safe blocked state rather than inventing a successful result.



