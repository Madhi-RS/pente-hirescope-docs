# HireScope — simple workflow diagrams

Reference: [hirescope-steward-mockup.html](hirescope-steward-mockup.html). Reviewed in Chrome and checked against the HTML logic on 2 December 2026. The HTML file was not edited.

These flows describe the current local mockup. Each box names the action and the responsible role. **System** means an automatic action inside the mockup.

For your notebook: draw rectangles for actions, diamonds for questions, and arrows for the next step. Start with the overview, then draw each small workflow separately. A **requisition** is a request to hire; an **assessment package** contains the assessment stages and questions.

## Overall flow — draw this first

```text
[Create and submit hiring request — Hiring Manager]
                         |
                         v
[Review and recommend — Hiring Reviewer]
                         |
                         v
[Give final requisition approval — Hiring Approver]
                         |
                         v
[Mark Approved for Publishing — System]
                         |
             +-----------+------------+
             |                        |
             v                        v
[Create job draft and       [Reuse approved package OR
 publish internally — HR]    prepare package — Hiring Manager]
             |                        |
             |              [If new/changed: recommend —
             |               Hiring Reviewer; approve —
             |               Hiring Approver]
             |                        |
             |              [Attach approved package;
             |               mark Approved for Interviewing
             |               — System]
             |                        |
             +-----------+------------+
                         |
                         v
<Job published AND approved package attached? — System>
                         | Yes, and role is active
                         v
[Record interviewing started — HR]
```

The two branches can happen independently. Publishing does not require an assessment package. **Approved for Interviewing** means ready; HR must separately record that interviewing has started. A suspended or closed role cannot start interviewing.

## 1. Request hiring approval

```text
[Enter role, positions, requirements, priority,
 joining date, reviewer and approver — Hiring Manager]
                         |
                         v
[Save draft, then submit — Hiring Manager]
                         |
                         v
[Pending Review — System]
                         |
                         v
<Recommendation? — Hiring Reviewer>
    |
    +-- Request changes --> [Edit and resubmit — Hiring Manager]
    |                                      |
    |                                      +--> Back to Pending Review
    |
    +-- Recommend approval OR rejection
                         |
                         v
[Pending Approval — System]
                         |
                         v
<Final decision? — Hiring Approver>
    |
    +-- Request changes --> [Edit and resubmit — Hiring Manager]
    |
    +-- Reject --> [Rejected — System]
    |              [May edit and resubmit — Hiring Manager]
    |
    +-- Approve --> [Approved for Publishing;
                    create HR publication task — System]
```

Both resubmission paths restart with the Hiring Reviewer. A recommendation to reject still goes to the Hiring Approver. Changes and rejection require a reason. The reviewer and approver must be different people, and the creator cannot approve their own request.

## 2. Create and publish the job

```text
[Approved requisition appears in Open Roles — System]
                         |
                         v
[Enter posting wording and application dates — HR]
                         |
                         v
[Save job draft — HR]
                         |
                         v
[Assign job ID — System]
                         |
                         v
[Publish internally — HR]
                         |
                         v
[Record advertised time; show in In Progress;
 notify Hiring Manager locally — System]
```

The job ID stays the same after editing or publishing. Publication is inside HireScope. HR can edit posting wording; changing the approved hiring requirements uses workflow 4.

## 3. Make the assessment ready

```text
[Open package library from approved requisition — Hiring Manager]
                         |
                         v
<Reuse an unchanged approved version? — Hiring Manager>
    |
    +-- Yes --> [Select approved version — Hiring Manager]
    |                         |
    |                         v
    |           [Attach exact version; keep original approval — System]
    |
    +-- No --> [Create package or copy a version into a draft
                — Hiring Manager]
                              |
                              v
               [Set stages, sections, questions, answers,
                marks, duration and weights — Hiring Manager]
                              |
                              v
               [Submit package — Hiring Manager]
                              |
                              v
               [Review and recommend — Hiring Reviewer]
                              |
                              v
               [Make final package decision — Hiring Approver]
                              | Approved
                              v
               [Attach approved version — System]
                              |
Both successful paths --------+
                              v
               [Approved for Interviewing — System]
```

- Reusing an unchanged approved version needs no new approval.
- New or changed packages need review and final approval. Stage weights must total 100%.
- Changes requested go back to the Hiring Manager. Reviewer rejection is a recommendation to the approver; final rejection leaves the draft available for editing and resubmission.
- Editing an approved package creates a separate draft revision. Its original version and existing attachments stay intact; a pending revision does not replace the active approved package.

After both this flow and publishing are complete: **[Record interview start — HR]**.

## 4. Change an already approved hiring requirement

```text
[Request requirement change — Hiring Manager]
                         |
                         v
[Edit revision and submit — Hiring Manager]
                         |
                         v
[Review and recommend — Hiring Reviewer]
                         |
                         v
<Approve revision? — Hiring Approver>
    |
    +-- Yes --> [Use revised approved requirements — System]
    |
    +-- Changes / rejection --> [Edit and resubmit — Hiring Manager]
```

The previous approved requirements and publishing permission remain available while the revision is pending or rejected. Resubmission goes through the reviewer again.

## 5. View candidate progress and evidence

This workflow starts from **existing demo candidates**. The mockup does not provide a candidate application form, assessment-taking flow, evaluator submission form, or working candidate selection/progression controls.

```text
[Open job and applicant list — Hiring Manager / HR / Organisation Admin]
                         |
                         v
[View recorded candidate stage and status
 — Hiring Manager / HR / Organisation Admin]
                         |
                         v
<Evidence released for assigned hiring staff? — System>
    |
    +-- No --> [Keep detailed evidence hidden — System]
    |
    +-- Yes --> [Read evidence and scorecards
                 — Hiring Manager / Hiring Reviewer / Hiring Approver]
                              |
                              v
                [Optionally save an observation — Hiring Manager]
```

An observation does not change selection or progression. HR and Organisation Admin do not receive detailed scorecard access. Reviewer/approver access is limited to their assigned scope. For closed roles, HR's candidate detail view is limited to communication.

The screen describes this intended hiring handoff, but does not implement its candidate decision steps:

```text
[Recommend outcome — Hiring Reviewer]
                  --> [Decide outcome — Hiring Approver]
                  --> [Communicate approved outcome — HR]
```

For communication, the current working navigation is:

```text
[Open applicant communication panel — HR]
                  --> [Open Steward Mail / Out-Tray — HR]
```

The mockup only opens those Steward pages. It does not create or send a message. The panel describes separate human approval of outgoing drafts in Steward; that is separate from the hiring decision.

## 6. Suspend, reactivate or close a role

```text
[Request suspension / reactivation / closure with a reason — HR]
                         |
                         v
[Create pending action request — System]
                         |
                         v
<Execute requested change? — Assigned Hiring Manager>
    |
    +-- No --> [Reject with reason — Hiring Manager]
    |                         |
    |                         v
    |           [Keep current role state; notify HR — System]
    |
    +-- Yes --> [Execute with reason — Hiring Manager]
                              |
                              v
               [Update status; record decision; notify HR — System]
```

Write these outcomes beside the final box:

| Requested change | Result recorded by System |
| --- | --- |
| Suspend a published opening | Suspended |
| Reactivate a suspended opening | Published again |
| Close because all positions are filled | Closed — fulfilled |
| Cancel without proceeding further | Closed — cancelled |

“Fulfilled” closure requires all requested positions to be filled in the recorded data. An approved requisition can also be cancelled before a job opening exists. HR proposes the change; the assigned Hiring Manager executes or rejects it.

## 7. Monitor deadlines and hiring activity

Draw these as small supporting flows beside the main diagram:

```text
[Set publication time targets by priority — HR]
                  --> [Calculate deadline from requisition approval — System]
                  --> [Track due / overdue publication — HR]

[View jobs, filled/remaining positions and candidate counts
 — Organisation Admin]
                  --> [Inspect recorded activity — Organisation Admin]

[Perform a workflow action — Responsible role shown above]
                  --> [Record local activity and relevant handoff previews — System]
                  --> [Open assigned preview / review item — Receiving role]
```

The receiving role depends on the step: Hiring Reviewer, Hiring Approver, Hiring Manager or HR. Activity and handoff previews are stored locally; they do not confirm delivery to Steward. Changing publication targets recalculates deadlines for pending publication tasks.
