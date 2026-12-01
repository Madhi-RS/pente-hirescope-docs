# Building an attached module for Steward

For module developers. Contract **1.38.0**, SDKs **1.40.0** (TypeScript `@pente-ai-inc/module-sdk` 1.40.0, Rust
`steward-module-sdk` 1.40.0), the `steward` command **1.40.0**, conformance **1.40.0**, Node **22.18 or newer**. Read [GUIDELINES.md](GUIDELINES.md) (AJ's *Attached Modules Guidelines*, rules M1 to M48) alongside this page;
where they differ, the Guidelines win (tell AJ so this page can be fixed). The deeper reference is
[README.md](README.md).

Paths in this handbook are relative to this folder (the root of the module developer's
repository).

## What changed in 1.40.0 (contract 1.38.0)

Pente's reviewer now reads your own answers to its three review questions (REVIEW-POINTERS, AJ's
decisions of 18 Nov 2026):

- **Every submission brings `review.json`** (contract 1.38.0, `ReviewNotes`): your answers to M4
  (how the module keeps businesses apart), M5 (what it stores, and any copies beyond
  `keeps_copies_of`) and M35 (how each business's data is sealed with its own key), each with 1 to
  5 places in the commit you submit (`src/app.rs:227`, `src/app.rs:77-83`).
  `steward modules submit … --review-notes review.json` sends it (without the flag, the
  `review.json` in the folder you run the command in). Without it, or with a problem in it, the
  command sends nothing and says why; the sandbox and staging and production refuse a submission
  without it the same way. Section 11, "Review notes (M4, M5, M35)".
- The command fills in `repo` (from `git remote get-url origin`) and `commit` (`git rev-parse HEAD`)
  where your file leaves them out, and checks each place exists at that commit when your checkout
  holds it.
- The answers travel beside your registration, never in it: your registration's hash is unchanged.
- On the review page each answer sits under its tick, its places linked at the commit (github.com),
  with the conformance checks that back it. A repository Pente's reviewers can't open is shown as
  "Not shared": share it with Pente (a warning only).
- **Conformance 1.40.0: `business-keys`** (M35), for a module whose storage statement says
  `encrypted_per_business: true`: a sandbox-only test hook seals a text in one business, opens it
  there, and must refuse it in another (`--business-keys-path`, default
  `/steward/test-business-keys`). Section 10, "The business-keys hook".
- **`business-keys` is required** for every module that says `encrypted_per_business: true`:
  submit a report of conformance 1.40.0 or later with it passed. A report from an older suite is
  refused at submit: "Run conformance 1.40.0 or later: the business-keys check is now required".
  A module that doesn't encrypt per business is unaffected.
- The SDKs: Rust `review_notes::problems`, TypeScript `reviewNotesProblems`: the same words as the
  command and Steward.
- **Before your next submission, Requests and Delivery (and every module that says
  `encrypted_per_business: true`) must add the `/steward/test-business-keys` hook (section 10)
  and `review.json` (section 11), and run conformance 1.40.0.** Without them the submission is
  refused.

## What changed in 1.39.0 (contract 1.37.0)

Three things Requests (and any module working on a project's plan) needed from Steward core (RC4,
AJ's decisions R12, R23, R28, O2 and R30):

- **Who applies a `plan.change` at once** (RC4-2 to RC4-7). Before, only the plan owner's applied
  at once. Now also: a placement (requests into or out of a milestone, the only items a module
  sends) by any **owner or admin** of the business, and any change by a person who **holds the
  project's owner role**. Everyone else's still waits for the plan owner. Nothing to change in your
  call: read `Proposal.plan_change.status` (`applied` with the new version, or `waiting`) as
  before. A module role (yours or another module's `leadership`) never makes someone an owner or
  admin. Section 4, "The project's owner role".
- **The project's owner role** (RC4-10 to RC4-19). While the business's setting "Owners and admins
  may take a project's owner role" is on (off by default), an owner or admin may take a project's
  owner role in Steward's plan area, alongside its owner, who stays accountable. `getPlan` now
  carries `owner_role_holders` (who holds it now) and `owner_role_allowed`. Your app's own settings
  page shows and changes the setting: `getOwnerRoleSetting` and `setOwnerRoleSetting` (an owner's or
  admin's viewer token; anyone else `viewer_forbidden`). Turning it off ends every taken role.
- **Another module's roles** (RC4-21 to RC4-26). Name them in your registration's `reads_roles`
  (`<slug>.<role>`, e.g. `delivery.leadership` for a granted Delivery Leader; never your own slug,
  unique, at most 10) and read them with `listModuleRoles?module=delivery`. Only those roles come
  back; nobody holds them while that module is off in the business; anything not declared is
  `not_registered`. Read them when you render, never keep them as a grant.
- The SDKs: Rust `CoreClient::owner_role_setting`, `set_owner_role_setting`,
  `other_module_roles`; `manifest::rc4_registration_problem`, `parse_role_read`,
  `declared_role_keys`. TypeScript `ownerRoleSetting`, `setOwnerRoleSetting`, `otherModuleRoles`;
  `rc4RegistrationProblem`, `parseRoleRead`, `declaredRoleKeys`. Both fake cores route a
  `plan.change` by these rules and play the setting (`set_owner_role_allowed` /
  `setOwnerRoleAllowed`, `take_owner_role` / `takeOwnerRole`, `step_out_owner_role` /
  `stepOutOwnerRole`) and another module's roles (`set_reads_roles`, `set_other_module_roles`,
  `set_other_module_on` and their TypeScript twins).
- The `steward` command checks `reads_roles` before anything is sent. Conformance 1.39.0:
  `roles-declared` (a registration with `reads_roles`) from the registration file alone.
- **Conformance `--shown-role <key>`.** `shown-not-stored` reads your `--shown-path` page as a
  member with no module role, as before, unless you name who may see it: one of your
  registration's role keys (they hold that role) or `owner` / `admin`. That person must be shown
  the page; a 403 for them fails the check. Section 4, "Shown text between Pente's own modules".

And two things for the pages your clients see in Steward's guest frame (B56.7 Part 2, rule GL1):

- **Labels for your guest pages** (B56.7 Part 2). `guest_page_labels` in your registration names a
  short label (1 to 40 characters) for any of your `guest_pages`: `{"/client": "Your requests",
  "/client/ask": "Ask for something new"}`. Steward draws them as the client's menu row in its guest
  frame, in `guest_pages`' order, the page shown marked current. A label for a path not in
  `guest_pages`, an empty or long one, or two the same: the registration is refused. Don't draw your
  own menu for clients.
- **A client person's name.** You never receive client people's names. Where you would show one
  (the requester of a request a client asked), write `<steward-name data-person="<user id>"></steward-name>`:
  Steward writes the name there as the viewer may see it (staff "Jordan Blake · Acme Health"; the
  client person themselves their name; another person of their client "Someone from Acme Health";
  anyone else "Someone").
- **"Does it work?" on your page.** Write `<steward-ask data-key="<KEY>"></steward-ask>` where the
  person who asked should answer: Steward draws its own box there for the person asked while their
  ask is open (one ask, also in their In-Tray, answered once), and nothing for anyone else. Its form
  posts to Steward, never to you; you hear `ask.answered` as before.

## What changed in 1.38.0 (contract 1.36.0)

- **A page form that changes anything is a POST** (B56.7, review rule M48). Steward now keeps a
  form's `method="post"`, puts the page's one-time intent token only into a POST form's action
  (`…/_sf/<token>/<path>`) and sends its fields to you only in the signed page request's body,
  `PageRequest.form` (urlencoded, at most 64 KB), never in the address. Read them with
  `SignedPage::fields()` / `page.fields` (Rust `forms::form_fields`). A GET form is a read: it
  carries no token (`viewer_intent` false) and should say `role="search"`; it never carries a
  hidden field named like a secret (`token`, `csrf`, `nonce`, `secret`). Steward refuses a form's
  token arriving by GET (405), so a GET form that saves stops working.
- **Post/Redirect/Get.** Answer a POST form 303 with a `Location` that is one of your own pages (a
  relative page path, as a link, such as `requests/POR-12`): Steward sends the browser there with
  no token. Any other `Location` is not followed ("not available"). An older Steward (before
  contract 1.36.0) turns every form into GET and sends no `form`: read the query then, and answer
  the page itself rather than 303.
- **Check it:** `forms::form_problems` / `formProblems` over every page you draw; conformance's
  `page-forms-post` runs it over your start page. A problem fails review.

## What changed in 1.37.1 (contract 1.35.0)

A patch: the contract is unchanged; only the `steward` command changed.

- **`steward login` works on Windows.** Windows Credential Manager holds at most 2,560 bytes in
  one entry and refused a sign-in longer than that ("…longer than platform limit of 2560
  chars"). The command now keeps a value too long for one entry in several entries, reads it back
  only when every part matches, and `steward logout` removes them all. Module keys and submission
  claims are kept the same way. A sign-in kept by an older command still reads. Nothing moves to
  a file unless you set `STEWARD_NO_KEYCHAIN=1` (section 3, "On Windows").

## What changed in 1.37.0 (contract 1.35.0)

- **The project plan** (RC3-17 to RC3-26). Read a project's plan in Steward Projects with `getPlan`
  and catch up on its versions with `listPlanChanges`; take dropped or moved requests out of their
  milestones with `recordPlanChange`. A milestone's name comes only with a person's viewer token:
  show it, never store it. Hear `project.plan_changed` and `plan_change.decided`. Section 4, "The
  project plan".
- **Proposals Steward routes to a person** (RC3-27 to RC3-38, RC3-57 to RC3-59): `plan.change` and
  `ask.remind`, filed with a person's viewer token only. Section 4, "Proposals Steward routes to a
  person".
- **Fragments on a project's pages** (RC3-39 to RC3-45): `project_fragments` in the registration
  (`project.tab`, `plan.milestone_lines`, `milestone.section`). Section 4, "Fragments on a project's
  pages".
- **The field type `event_name`** (RC3-46 to RC3-48) for published event fields and offer fields.
  The words for a refused type now name it: "events carry ids only; a field may be id, key, enum,
  integer, boolean, date, datetime or event_name". Section 4, "event_name".
- **An agent's call** (R2 item 5a): an operation's `viewer.kind` may be `agent`, with
  `viewer.agent`. Section 4, "Telling an agent's call from a person's".
- An offer's `callers` may name `steward` (Steward's own pages call it with the person's viewer
  token).
- The SDKs: Rust `CoreClient::get_plan`, `list_plan_changes`, `record_plan_change`,
  `propose_plan_change`, `propose_ask_remind`; `plan` (`plan_changed`, `plan_change_decided`,
  `PlanFollower`, `member_in`, `member_out`, `plan_change_payload`, `PLAN_CHANGE`, `ASK_REMIND`);
  `fragments` (`fragment_of`, `Fragment`, `milestone_lines`, `plain_line`) and
  `SignedPage::fragment`; `FieldType::EventName`, `manifest::is_event_name`,
  `rc3_registration_problem`; `CallViewer::is_agent`, `operations::is_agent_call`, `caller_kind`.
  TypeScript `getPlan`, `listPlanChanges`, `recordPlanChange`, `proposePlanChange`,
  `proposeAskRemind`; `planChanged`, `planChangeDecided`, `PlanFollower`, `memberIn`, `memberOut`,
  `planChangePayload`; `fragmentOf`, `milestoneLines`, `plainLine` and `SignedPage.fragment`;
  `"event_name"`, `isEventName`, `rc3RegistrationProblem`; `isAgentCall`, `callerKind`,
  `actingAgent`. Both fake cores play the plan, the two proposal kinds (with a test clock's week)
  and fragment requests, and refuse what Steward refuses.
- The `steward` command checks `project_fragments` before anything is sent.
- Conformance 1.37.0: `plan-follows` (a module that hears `project.plan_changed`), `fragments-scoped`
  (a module that declares project fragments) and `names-not-stored`'s milestone case (a module that
  reads the plan and draws a project tab or milestone section) are required where they apply;
  `events-ids-only` and `operations-isolated` know `event_name`.

## What changed in 1.36.1 (contract 1.34.0)

A patch: the contract is unchanged.

- **Conformance `shown-not-stored` runs in a live business.** In 1.36.0 the whole run checked it
  on the business the `purge` check had just removed, so Steward refused the module's
  `callModule` (`module_off`) and a module that calls another module (Delivery calling
  Requests) failed `shown-not-stored` through no fault of its own. The check now makes a fresh
  business of its own, switched on, with a member, as the other RC2 checks do. What it checks is
  unchanged: the text read through the other module shows on your page, a change at the provider
  shows on the next page, and the old text is never kept or sent to Steward.

## What changed in 1.36.0 (contract 1.34.0)

- **Optional event fields** (contract 1.34.0, RC2-61). A field you publish may be marked
  `"optional": true`: leave it out of a payload when you have no value for it. Never send it as
  `null` (refused `invalid`, as Steward does: "<field> is null (leave an optional field out
  instead)"); when it is there it has its declared type. Events still carry ids only: an optional
  field is an id, key, enum, integer, boolean, date or datetime. Every other field is required, and
  an undeclared field is refused as before. A subscriber must treat an optional field as possibly
  absent. Section 4, "Publishing and receiving events".
- The SDKs read it: `manifest::published_fields` / `publishedFields` (an optional field is
  `FieldType::Optional(..)` in Rust, `{ ..., optional: true }` in TypeScript),
  `payload_problem` / `payloadProblem`, the fake cores' `publishEvent` and conformance's
  `events-ids-only` all accept a left-out optional field and refuse a null one.
- `manifest::requests_offers()` / `requestsOffers()` (Steward Requests in your tests):
  `requests.lookup_key` and each `requests.lookup_keys` row also carry `asked_by` (who asked) and,
  only when a client person asked, `asked_by_client` (optional, left out otherwise).

## What changed in 1.35.1 (contract 1.33.0)

A patch: the contract is unchanged.

- **A fragments module with guest pages needs no guest keys** (RC2-22). In 1.35.0 the SDKs'
  registration check (`manifest::problems` / `manifestProblems`, `guests_needed` /
  `guestsNeeded`, so the `steward` command and conformance's manifest check too) still asked every
  module that declares `guests` for `requestGuestKey` and `page_mode` linked, while Steward
  already accepts a fragments module with `guests` and `guest_pages` without them. Now the SDKs say
  what Steward says: fragments with `guests` and `guest_pages` (not empty) is valid; a linked
  module keeps B24's rule (`guests` and `requestGuestKey` together); guest keys stay for linked
  modules only.
- Steward's submission check asks a fragments guest module for `guest-pages` and no longer for
  `guest-scope` (which conformance leaves to `guest-pages` for it); a linked guest module still
  needs `guest-scope`.

## What changed in 1.35.0 (contract 1.33.0)

- Contract 1.33.0 (B48, AJ's Q2): `reportAssignment` reports an open assignment's dates, which
  Steward shows on the Calendar of the person who handed you the work (a new hire's first day, a
  review). At most 4 dates, each a plain label and a day; the latest report replaces the earlier
  ones. See section 4, "Your dates on Steward's Calendar".
- Rust `CoreClient::report_assignment` with `StepReport::dates([...])`; TypeScript
  `client.reportAssignment` with `stepReport([...])`. Both check the report as Steward does before
  it is sent, and both fake cores take it.
- The data manifest's `report` return covers `reportAssignment` (as it covers `finishAssignment`
  and `answerRequest`); conformance 1.35.0's manifest check says so, and its optional check
  `assignment-dates` fails a module whose reported dates Steward refuses.

## What changed in 1.34.0 (contract 1.32.0)

**What Steward Delivery needs of Steward, and what Steward Requests' first build found missing
(RC2).** Everything is additive: a module built on 1.33 keeps working unchanged.

- **Calling another module** (`offers`, `calls`, `callModule`): a module offers operations ids
  only; another calls them through Steward, which checks both sides, the owner's acceptance, one
  business and the modes. Section 4, "Calling another module".
- **Modules that need another** (`requires`): switching on waits for every needed module; a
  needed module cannot be switched off while a module that needs it is on ("Steward Delivery
  needs Requests. Switch Delivery off first."). Section 4, "Modules that need another".
- **Steward writes your switch-off line**: `module.switched_off` (who, the mode, the window's end)
  in your audit, and the deletion's start and receipt. A module never audits its own switch-off
  (`createAudit` stays refused in the read-only window).
- **First names for client people** (`getFirstNames`), shown through a live share with "show
  owner's first name" on, never stored. Section 4, "Client people on your pages".
- **Fragments guests in conformance**: `guest-pages` checks a fragments module's client guests;
  `guest-scope` stays for linked modules. A guest page's JSON twin stays under its prefix
  (`/client/index.json`, never `/client.json`): `guest_twin_path` / `guestTwinPath`.
- **Asynchronous receiver stores**: `AsyncNonceStore`, `AsyncSeenStore`,
  `EventReceiver::with_async_stores` / `EventReceiver.withAsyncStores`, claims (a busy event
  answers 503), and `PgStores` (Rust, feature `pg-stores`). Section 4, "Async stores".
- **Usage events** from a business's own apps (`steward.usage.track`), the person hashed in the
  app; modules read daily counts and exact distinct people (`listUsage`). Section 4, "Usage
  events".
- **Asking a person** (`asks`, `askPerson`, `ask.answered`, `ask.withdrawn`). Section 4, "Asking a
  person".
- **Outside sources** a module reads itself (`manifest.outside_sources`, `setSourceState`).
  Section 4, "Outside sources".
- Conformance 1.34.0: `guest-pages`, `operations-isolated`, `shown-not-stored`, `names-not-stored`
  (each only where the registration says it applies); `--shown-path`, `--operations-seed`.
- `steward listen` forwards Steward's operation calls (relay frames of kind `operation`) to your
  module as it forwards events and pages.

## What changed in 1.33.0 (contract 1.31.0)

- Contract 1.31.0 (B45, AJ's Q2): the data manifest may list your module's own pages for Steward's
  **Apps** panel (`pages`: at most 8, each a `label` and a `path`, one `handed` page naming
  Steward's Handed to it page). Steward's Apps is now laid out like Mail: each app opens in the left
  panel to Overview, Handed to it and your pages; the chosen page is drawn on the right inside
  Steward's frame, as before. It is navigation only and never wider access. See section 4, "Your
  pages in Steward's Apps panel".
- Both SDKs check the line as Steward does (`manifest::pages_needed`, `pagesNeeded`), and so does
  conformance's manifest check (conformance 1.33.0).
- A linked module's pages open on its own site: Apps shows its Overview with "Open <app> ↗" in a
  new tab, never a frame; its `pages` line is not drawn.

## What changed in 1.32.0 (contract 1.30.0)

**What a requests module needs of Steward (RC, "Requests' core").** Everything is additive: a
module built on 1.31 keeps working unchanged.

- **Reporting lines, dated** (`listReportingLines`, `reporting_line.changed`): who reports to whom,
  from which day, as ids and dates. Build "My team" from them. Section 4, "Reporting lines and My
  team".
- **Projects and key prefixes** (`listProjects`, `getProject`, `project.changed`): the business's
  projects with their key prefix (`POR`), owner and client. Section 4, "Projects and key
  prefixes".
- **Clients and shares** (`listClientShares`, `client_share.changed`): which client sees which
  project. Section 4, "Clients and what they see".
- **Guests on plain pages**: a fragments-mode module may show client people its `guest_pages`;
  the page request says `viewer_kind: "guest"` and `guest.client`. Section 4, "Client people on
  your pages".
- **Notices you can take back**: a notice's `key` now replaces an open notice however old (it was
  24 hours); `withdrawNotice` ends one; `notice.done` tells you when the person marked it done.
  Section 4, "Taking a notice back".
- **"Make it a request"**: jobs may take `capture` and `message` items from a person's In-Tray;
  the assignment carries `source_ref` and Steward's `draft`; finish with `made` and the item says
  "Made into POR-506". Section 4, "Making something of an In-Tray item".
- **Events between modules** (`publishEvent`, `publishes`, `subscribes`): publish events of your
  own, ids only, which Steward relays to the modules that subscribe. Section 4, "Publishing and
  receiving events".
- **Read-only after switch-off** (`after_switch_off`, `module.read_only`, the refusal `read_only`):
  a window in which people still see your pages but nothing is written. Section 4, "Read-only
  after switch-off".
- **Conformance 1.32.0:** `events-ids-only`, required when your registration declares `publishes`.
- The `steward` command checks `publishes`, `subscribes`, `guest_pages` and `after_switch_off`
  before anything is sent, in Steward's words. Both fake cores serve all of the above.
- Section 11, "Notices in HIPAA businesses": how a Pente module's notices may reach a HIPAA
  business.

## What changed in 1.31.1 (contract 1.29.0)

- TypeScript `proposeTask()` now sends `context`, `time_minutes` and `energy` with the task. In 1.31.0 it dropped them, so a task proposed through the helper landed without them; `propose()` with the full payload, and the Rust `propose_task`, were not affected. Nothing else changed; conformance stays 1.31.0.

## What changed in 1.31.0 (contract 1.29.0)

**An accepted `task.create` lands as a next action of its assignee (B34).** It always did: once a
person accepts your proposal, the task is open, its one step (its title) is the assignee's, and it
is in their **Next actions** at once, and on their **Today** when it is due today or earlier.
Nothing is left for them to clarify or file. What is new:

- `TaskCreatePayload` takes three optional fields for that step: **`context`** (the business's
  name for it, e.g. `@computer`, 1 to 50 characters of plain text), **`time_minutes`** (5, 10, 15,
  30, 45, 60, 90, 120, 180, 240 or 480) and **`energy`** (`low` or `high`). `createProposal` and
  `createProposalPlan` refuse a value that does not fit (`invalid`). Leave them out and the step
  has none (the person sets them as on any task).
- `context` is matched with the business's contexts switched on when the proposal is accepted,
  ignoring capitals. A name the business does not have lands **without** a context, and the
  review item says so; Steward never makes a context for you. Businesses rename their contexts:
  give the plain GTD names (`@computer`, `@calls`, `@errands`, `@office`, `@home`) or none.
- The review item says where the task lands ("Lands in Anil's next actions · @computer · 30 min")
  and lets the person accepting change the context, time and energy first (on a plan's page, per
  item). **Their change wins.** After that the assignee changes or moves the task as any other.
- Nothing else changes: `getTask`, `listModuleTasks`, `updateTaskStatus` and `task.changed` are as
  before (the step's context, time and energy are not part of `getTask`); the task is private to
  its assignee; one task per proposal.
- Both fake cores (and so the conformance suite's `task-create` check) refuse the new fields'
  bad values as the core does. Section 8, "Ask for a task".

## What changed in 1.30.2 (contract 1.28.0)

Conformance 1.30.0 adds **`backend-tls`** (B30.6). Health is not enough: after the switch to
HTTPS, Pentesites' `/steward/health` was 200 while every page said it was not available, because
its pages called its own API at `http://127.0.0.1:$PORT`. After its run, the suite now:

- asks your real route over plain HTTP (a linked module's start page, `--site-path`; a module with
  plain pages, its root page as the shell asks for it), then stops the module;
- starts it again with the same settings plus `STEWARD_BIND_TLS=self-signed`, within
  `--startup-seconds`, and checks on `PORT`: `/steward/health` answers 200 over HTTPS (any
  certificate); the same route over HTTPS answers as it did over plain HTTP (the same status, 2xx
  or 3xx, and for a page the same visible text: a 5xx, no answer or your own "not available" page
  fails); plain `http://` on `PORT` does not answer 200; and the module stops when told.

It is **required for a module Steward hosts** (a Pente file: owner Pente, `callback_url` left out
or under `<slug>.modules.`): a miss fails the report, and Steward's deploy refuses an image whose
report lacks it passed. For a module that hosts itself it is **reported** (a skip that says why),
never a failure. The SDKs and the `steward` command are unchanged (1.30.2 ships the suite). See
section 11, "Before you push".

## What changed in 1.30.1 (contract 1.28.0)

A hosted module's file may leave `callback_url` and `site_url` out and write `redirect_uris` as
paths (`/auth/callback`); Steward fills in the hosted address, so one file, one report and one
image go to staging and production (B30.2; section 11, step 4). Conformance 1.29.1 sees such a
file (owner Pente, no `callback_url`) as Pente's own module, so its declared `direct_ai`
providers pass `no-direct-ai` as they do with the address. Nothing else changed.

## What changed in 1.30.0 (contract 1.28.0)

The board (B31, AJ 7 Nov 2026). See "Posting on the board" and "Departments".

- **`createBoardPost` is signed** with your module's own key: the `Steward-*` headers over the
  method, the signed path and the body, with a fresh single-use number. Unsigned, wrong, expired or
  replayed posts are `unauthenticated`. Rust `client.board_post_signed(...)`, TypeScript
  `client.boardPostSigned(...)`.
- **New post types** `handoff`, `decision_needed` (people and Coordinator agents only; `for`
  names who decides) and `done`.
- **`getBoardPost`** reads the post a `board.mention` names, under your own rights; `read_mention`
  / `readMention` do it for you.
- **`board.mention` is sent** (ids only).
- **The channel field has a pattern:** `module.<slug>`, `case.<record id>` or the new
  `department.<handle>`.
- **New refusal codes:** `joining_rule` (403) and `loop_limit` (429).
- **Your registration's `board`:** `{"template": "silent|reporter|collaborator", "why": "…"}`.
  Reporter is the default; the old Talk switch is gone.
- **The fake cores** accept signed posts and serve `getBoardPost` (`board_posts`,
  `add_board_post`, `board_mention`).
- **CLI:** `steward board post --module <slug> --channel … --text …`.
- **Conformance 1.29.0:** `board-signed`, `board-replay`, `board-own-channel`,
  `board-mention-ids-only` and `board-no-act`, required when your registration lists
  `createBoardPost` or `board.mention`.

## What changed in 1.29.0 (contract 1.27.0)

A module can file a sealed, official copy of what was signed with the business (B29, AJ 7 Nov
2026). Additive: nothing you call or receive changed. See section 4, "Keeping signed agreements
(records)". Two fixes come with it: requests never send an enum's `Unknown` fallback, and the fake
cores check a drafted message as the core does (the last two points below).

- **`fileRecord`** (`POST /{business}/records`, multipart: `document` the PDF, `record` its JSON):
  Steward keeps the copy outside your module, write-once, for the kind's `keep_years` from when it
  was filed, and only the business's Records keepers read it, in Steward. Modules file and never
  read back.
- **The data manifest's `records` line** lists the kinds you file, each with `keep_years` (1 to 10).
  It is `fileRecord`'s purpose (no pulls entry needed). `manifest::records_needed` /
  `recordsNeeded` checks it in Steward's words (also in `manifest::problems` /
  `manifestProblems` and in the `steward` command).
- **SDKs**: `CoreClient::file_record` / `fileRecord`, and `StewardRecords::file` /
  `StewardRecords.file`, which checks the PDF first and types the refusals (`record_differs`,
  `records_not_declared`, `invalid_document`, `too_large`). The fake cores keep what was filed
  (`filed_records` / `filedRecords`), every attempt to read a record back (`record_reads` /
  `recordReads`) and can fail the next filings after storing them (`fail_next_file_records` /
  `failNextFileRecords`).
- **The `steward` command**: `steward records file <slug> --pdf <path> --record <record.json>`
  (the sandbox only).
- **Conformance 1.28.0**: `records-filed`, required for a module whose data manifest declares
  `records`; not applying for any other.
- **A request never sends a value the contract does not name** (a fix the Pentesites team
  reported). In Rust, `MessageRequest::default()` used to send `"kind": "Unknown"`, which the core
  refuses (422 `invalid`). Now an enum in a request body defaults to its first value (`kind` is
  `message`, a task status `open`, a board post `update`, a notice `action_needed`), and the
  `Unknown` fallback (a value from a newer contract) is never sent: the client stops the call with
  a `not sent: …` error before it reaches the core. The TypeScript client checks the same before
  sending (`requestProblem`), so a value like `"unknown"` passed past the types is stopped too.
  Reading is unchanged: a newer value in an answer or an event still reads as `Unknown`.
- **The fake cores check `createMessage` as the core does.** A missing or unknown `kind` is
  `invalid` (422). Without the person's sign-on, a message goes only to a channel of your own
  contact (one your accepted `contact.create` made, or one the person handed you) and, when it
  names a task, only on your own task; anything else is `sign_on_required` (403), asked before the
  subject and words, as the core asks it. The subject and words are needed (`invalid`). A test that
  drafted to a made-up channel without signing the person on now gets `sign_on_required`: call
  `sign_on` / `signOn` first, or draft to a contact your module made.

## What changed in 1.28.0 (contract 1.26.0)

Pente's own modules (sister modules: Pentesites, Inventory Tracker, Supply Chain, HireScope…) now
run on Steward's own servers, and may call AI services directly (B30 and guideline M49, AJ 7 Nov
2026). Additive: a module from an outside developer is not affected, and keeps hosting itself.
See section 11, "Pente's own modules run on Steward's servers".

- **`direct_ai` in the data manifest** (contract 1.26.0): the AI services a sister module calls
  itself, outside Steward's AI gateway, for what `completeAi` (text only) can't take: images,
  scanned pages, voice. A list of `{provider, models, what_reaches_it, why, baa}` (at most 5
  providers). Steward refuses it on any other module (`direct_ai_not_allowed`).
- **Owners see it** on the Modules card and the consent page: "Calls AI services directly:
  <provider> (<models>) for <why>. Its AI spend is reported by the module, not capped by
  Steward". Adding a provider or a model, or other words for what reaches it, is wider access:
  the module waits in each business until its owner accepts.
- **HIPAA**: in a HIPAA business every provider needs `baa: true`, and the module Pente's "May
  run in HIPAA businesses"; otherwise it isn't switched on there (`hipaa_refused`).
- **Spend**: report it with `createAudit`, `action: "ai_spent"`, `record_type: "direct_ai"`,
  `record_id: "<provider>_<period>"` (e.g. `openai_20261107`) and `reported_cost_micro_usd`.
  Owners see it as "reported by the module"; Steward never bills or caps it.
- **Conformance 1.27.0**: `no-direct-ai` passes a provider SDK that a sister registration's
  `direct_ai` declares (owner Pente, `callback_url` at `https://<slug>.modules.<domain>`); any
  other still fails, and the report says which were declared.
- **`steward modules submit --image sha256:…`** (the `steward` command 1.28.0): for a module Pente
  hosts, names the image to deploy; the sandbox fills in its `callback_url`.
- Conformance 1.27.0: stopping the module now signals only its process group (`kill -TERM --
  -<pgid>`); before, Ubuntu 24.04's kill signalled every process of the user, ending the CI runner.

## What changed in 1.27.0 (contract 1.25.0)

A guest can see who works on their workspace, and a module can tell a guest something (B24.2, AJ
7 Nov 2026). Additive: nothing you call or receive changed, except that a guest's `listPeople` now
answers (see below). See section 4, "Showing a guest who helps them" and "Telling a guest
something".

- **`setScopeHelpers`** (`PUT /{business}/guest-keys/scopes/{scope}/helpers`, the service token
  alone) names the members who work on one guest scope: `{ helpers: ["usr_…"], role_words?:
  { "usr_…": "Builder" } }`, at most 20, each an active member of the business whose role your
  module is shown to. It replaces the scope's list; **`listScopeHelpers`** (`GET`, same path)
  reads it back. Anyone else fails the whole call `422 not_a_helper`, naming each person and why
  (`people: [{ id, reason }]`, reason `not_a_member` or `not_shown`).
- **A guest sees their own scope's helpers**: `helpers: [{ name, role_words? }]` on their business
  in the sign-in check (`helpersIn` / `SignedIn::helpers_in`), and `listPeople` with a guest's
  token now answers `{ people: [], helpers: [...] }` instead of `403 guest_not_allowed`. Never an
  id, an email or anyone else. `name` is null while the owner turned "Show helpers' names to
  guests" off.
- **`notifyGuest`** (`POST /{business}/guest-keys/{id}/notices`, the service token alone) tells
  one guest something: `{ title, body, link?, kind?, key? }`, answered `{ id: "gnt_…",
  delivered_in_app, email: "sent" | "off" | "not_allowed" }`. Any key that is not an active guest
  key of your module in that business is `422 not_a_guest_here`, the same answer whatever the
  reason.
- **Declare it.** The data manifest's new **`guest_notices`** line says why the module tells its
  guests things (one plain line of 1 to 200 characters); it needs `guests` and `notifyGuest` in
  operations, and `notifyGuest` needs it. Steward's words ("A module that calls notifyGuest says
  why it tells its guests things in its data manifest (guest_notices), one plain line of 1 to 200
  characters." and "A data manifest that declares guest_notices also declares guests and lists
  notifyGuest among its operations.") come first from `manifest::guest_notices_needed` /
  `guestNoticesNeeded` (also in `manifest::problems` / `manifestProblems`, and in the `steward`
  command before anything is sent). Without an accepted line: `422 notices_not_registered`.
- SDKs: `set_scope_helpers` / `setScopeHelpers`, `list_scope_helpers` / `listScopeHelpers`,
  `notify_guest` / `notifyGuest`, `CoreError::is_not_a_helper` / `isNotAHelper`,
  `CoreError::is_not_a_guest_here` / `isNotAGuestHere`, `manifest::guest_notice_problem` /
  `guestNoticeProblem`. The fake cores keep helpers (`set_scope_helpers`, `remove_scope_helper`,
  `scope_helpers`, `set_guests_see_helper_names`; TypeScript `setScopeHelpers`,
  `removeScopeHelper`, `scopeHelpers`, `setGuestsSeeHelperNames`) and notices to guests
  (`guest_notices`, `set_guest_notices_declared`; TypeScript `guestNotices`,
  `guestNoticesDeclared`), with Steward's checks.
- The `steward` command 1.27.0: `steward modules notify-guest <slug> <gky_ id> --title …
  --body … [--link …] [--key …] [--kind …]` and `steward modules helpers set|list <slug> <scope>
  [<usr_ id>[=<role words>] …]`; it refuses a registration that breaks the guest_notices rule
  before anything is sent.
- Conformance 1.26.0: **`guest-scope`** now names a helper at each scope: a guest's page never
  shows another scope's helper, a module that calls `setScopeHelpers` shows the guest their own,
  and a helper taken off the list is gone once the session renews. **`privacy`** for a guest
  changes from "no name" to "no name except that scope's helpers".
- Conformance 1.26.0: a leading slash in `--people-path` now works (`--people-path /team` and
  `--people-path team` read the same page).

## What changed in 1.26.0 (contract 1.24.0)

A business's owner can let a named partner business's staff (e.g. Pente's) help with some modules
(B25, AJ 6 Nov 2026). Additive: nothing you call or receive changed, and a module that does not opt
in is not affected. See section 4, "Partners".

- **A module offers partner access by declaring it.** Its data manifest says what a partner person
  sees and does (`partners`, one plain line of 1 to 200 characters) and its registration lists the
  event `partner.ended`. An owner can grant a partner only a module that declares both; a module
  that does not is never granted, and nothing changes for it. Steward refuses a `partners` line
  without `partner.ended` ("A data manifest that declares partners registers the event
  partner.ended (and ends that person's sessions on it).") and a line that is not one plain line
  ("A module that offers partner access says what a partner person sees and does in its data
  manifest (partners), one plain line of 1 to 200 characters."). The SDKs check it first:
  `manifest::partners_needed` / `partnersNeeded` (also in `manifest::problems` /
  `manifestProblems`, and in the `steward` command before anything is sent), and
  `declares_partners` / `declaresPartners`.

- **A partner person holds no membership.** The sign-in check names the business they help with
  `role: "partner"`, `partner: { business, grant_id }` (`business` is their own business, e.g.
  Pente, not the one they help) and their `module_roles`. Treat them by those module roles only,
  never as a member.
- **Their viewer token reads nothing of the business**: every call but `listModuleRoles`,
  `createAudit` and `getSettings` is `403 partner_not_allowed`. Show them your own pages their
  roles allow.
- **Event `partner.ended`** `{ business, grant_id, person?, reason }` (revoked, left, expired,
  hipaa, not_a_member; no `person`: every person of the grant):
  `StewardSessions.endPartner` / `end_partner` ends their sessions; the receivers call it when you
  hand them your sessions. Without it the renewal ends them within one access-token life.
- **`maySeeScope` / `may_see_scope` refuses a partner person and any role the SDK does not know.**
  Only owner, admin and member may (and a guest at exactly their key's scope). Before 1.26.0 every
  role but guest got `true`, so a site on SDK 1.25 or older gives a partner person a member's view:
  update before you declare `partners`.
- SDKs: `partnerIn` / `SignedIn::partner_in`, `isMemberOf` / `SignedIn::is_member_of`,
  `isPartnerNotAllowed` / `CoreError::is_partner_not_allowed`, `StewardSessions.endPartner` /
  `end_partner`; the fake cores keep partner people (`FakeCore::partner`, `revoke_partner`,
  `end_partner`; TypeScript `partner`, `revokePartner`, `endPartner`), and grant them only when
  the manifest you set declares `partners` and the module registers `partner.ended` (Rust
  `partner` returns `Err`, TypeScript `partner` throws, with Steward's words otherwise).
- The `steward` command 1.26.0: it refuses a registration that breaks the partners rule before
  anything is sent.
- Conformance 1.25.0: **`partner-view`**, required for a module whose data manifest declares
  `partners`; reported as not applying for any other.

## What changed in 1.25.1 (contract 1.23.0)

Conformance 1.24.1: the people checks (7 Nov 2026). The contract is unchanged; nothing you call or
receive changed.

- **A module whose only record reads are people** (its registration lists `listPeople`, perhaps
  `getFreeBusy`, and no other record read, none of `email.captured`, `email.deleted`,
  `contact.changed`, and no jobs) now gets `privacy`, `deletion` and `reads-not-copies` run on the
  people `listPeople` answers, instead of skipping them (which a submission refused). See section
  10, "The checks a submission needs".
- The fake cores' directory: `listPeople` answers, as Steward's does, the active members who share
  a company with the viewer. `FakeCore::set_person` / `setPerson` names a person and their
  companies (nobody is listed until a test names them), `remove_member` / `removeMember` takes a
  member out of the business and `set_member_access` / `setMemberAccess` turns their access off.
- Every other module's checks are exactly as in 1.24.0.

## What changed in 1.25.0 (contract 1.23.0)

A linked module can let an outside person into its own part of it: guest keys (B24, AJ 6 Nov
2026). Additive: nothing you call or receive changed. See section 4, "Letting an outside person in
(guest keys)".

- **`requestGuestKey`** (`POST /{business}/guest-keys`), **`listGuestKeys`** (`GET`, optional
  `?scope=`) and **`revokeGuestKey`** (`DELETE /{business}/guest-keys/{id}`), the service token
  alone. A request grants nothing: an owner or admin of the business approves it in Steward.
- **A guest holds no membership.** The sign-in check names their business with `role: "guest"`
  and `guest: { key_id, scope, label }`; every other call with their viewer token is
  `403 guest_not_allowed`. Show them only your own pages at exactly that scope.
- **Events** `guest.accepted` (first sign-in) and `guest.ended` (revoked, expired, switched off,
  paused, retired, HIPAA): `StewardSessions.endGuest` / `end_guest` ends that guest's sessions; the
  receivers call it when you hand them your sessions.
- **The data manifest says what a guest sees** (`guests`, one plain line); without it
  `422 guests_not_registered`. New refusals: `guests_not_registered`, `guest_is_member`,
  `invalid_email`, `guest_not_allowed`.
- SDKs: `requestGuestKey` / `request_guest_key`, `listGuestKeys` / `list_guest_keys`,
  `revokeGuestKey` / `revoke_guest_key`, `guestIn` / `SignedIn::guest_in`, `maySeeScope` /
  `SignedIn::may_see_scope`, `isGuestNotAllowed` / `CoreError::is_guest_not_allowed`,
  `guestsNeeded` / `manifest::guests_needed`; the fake cores keep guest keys
  (`FakeCore::guest`, `revoke_guest`).
- `steward modules guests list|request|revoke` (sandbox; `--auto-approve` approves at once, the
  sandbox only).
- Conformance 1.24.0: **`guest-scope`**, required when the data manifest declares `guests`.

## What changed in 1.24.0 (contract 1.22.0)

A module can tell a member of the business something (B22, AJ 6 Nov 2026). Additive: nothing you
call or receive changed. See section 4, "Telling a member something".

- **`notifyMember`** (`POST /{business}/notices`): a notice to one member (the `usr_` id Steward
  gave you for them) or to every owner (`{ "role": "owners" }`), with a plain title (at most 80
  characters), a plain body (at most 500), an optional link (a path on your own site), a kind
  (`action_needed` or `info`) and an optional key (a second notice with the same key to the same
  person within 24 hours replaces the first). Your service token alone does: a job or an event
  handler can send one. The answer is `{ id, delivered_in_app, email }`, `email` one of `sent`,
  `queued`, `off`, `not_allowed`.
- **It is delivered, not drafted.** A notice is system mail, like an invitation or a sign-in link:
  on the member's Home in Steward ("From your apps") and by email, within their choice for your
  module (In Steward and by email, In Steward only, Off). It never reaches an outside contact:
  `createMessage` stays the only way to write to one, and it only drafts for a person's approval.
- **Declare it.** Your data manifest says why you notify members in one line (`notices`, for
  example "Tells the owner and lead builder when a job waits on them"), and `notifyMember` is in
  your operations and pulls. Without `notices`, or before a business's owner accepted it, every
  notice is refused `422 notices_not_registered`. Owners see "Can send notices to people in this
  business" with your line; adding `notices` to an approved module is a change they review, and
  Pente's reviewer ticks "Notices are about the business's work and go only to its members". In
  the sandbox, `steward modules update <slug> --from registration.json` adds it in place.
- **New refusals:** `422 not_a_member_here` (the person is not a current member who can use your
  module here; the same answer whoever it is, so it never tells whether a person exists) and
  `422 notices_not_registered`. In a HIPAA business a notice is refused `hipaa_refused` unless
  Pente allowed your module's notices there.
- **Limits:** 200 notices an hour per business (`429 rate_limited` with `Retry-After`), 20 emails
  a day per member (after that the notice is only in Steward, and the rest come in one email the
  next morning).
- **SDKs 1.24.0:** `client.notifyMember(business, { to, title, body, link, kind, key }, viewer?)`
  (TypeScript) and `client.notify_member(business, &Notice { … }, viewer)` (Rust, with
  `Notice::info` and `Notice::action_needed`), and `noticeProblem` / `manifest::notice_problem`
  (Steward's words for a notice it would refuse `invalid`). The fake cores take notices
  (`core.notices`, `setNoticesDeclared` / `set_notices_declared`). A sign-in-only module that keeps
  its own data may call `notifyMember` too (it still reads nothing).
- **The `steward` command 1.24.0:** `steward modules notify <slug> --to owners|<usr_ id> --title …
  --body … [--kind action_needed] [--link /path] [--key …]` sends one in your sandbox business, to
  try it out.
- **Conformance 1.23.0: `notices-declared`.** A registration that calls `notifyMember` declares
  `notices`; one that does not fails with Steward's words.
- **Examples:** the Next.js example's page has a "Send me a notice" button (one `info` notice to
  the person viewing); the own-data starter keeps tasks people assign in it and sends the person
  each is for an `action_needed` notice.

## What changed in 1.23.0 (contract 1.21.0)

A sign-in-only module that keeps its own data must be able to hear Steward (B21, AJ 6 Nov 2026).
This **tightens what a registration may be**: Steward now refuses a registration it accepted
before. See section 4, "Deleting what you hold", "A sign-in-only module that keeps its own data".

- **The rule.** A sign-in-only linked module (no proposal kinds, and no events or operations
  beyond `business.purged`, `module.disabled` and `createDeletionReceipt`) whose data manifest
  lists any `stores` entry must register exactly the events `business.purged` and
  `module.disabled`, each with its manifest `events` entry, and the operation
  `createDeletionReceipt`, with its manifest `pulls` entry. Otherwise Steward can never tell it
  to delete what it keeps. A module that keeps nothing (`stores: []`) is unchanged.
- **The refusal: `422 own_data_needs_events`** (a new code in the contract's error codes; the
  JSON error carries it in `error.details.reason`), wherever Steward accepts a registration:
  `steward modules register` and `update` in the sandbox, a submission to staging or production,
  and a module Pente registers for you. The words name exactly what is missing, for example:
  "Pocket Tasks keeps data of its own (Each person's own tasks…), so it must register the events
  business.purged and module.disabled and the operation createDeletionReceipt, so Steward can
  tell it when to delete. Add them with steward modules update pocket-tasks --from
  registration.json (steward modules register for a new module). See HANDBOOK 'A sign-in-only
  module that keeps its own data'."
- **Fix it in place with `steward modules update`.** A sign-in-only module that gains exactly
  those two events and that operation (with their manifest entries) is updated where it is: it
  keeps its slug, its web sign-in client, its people's sign-ins and sessions, and its switches in
  every business, and is given its signing key and service sign-in at that moment (test keys in
  the sandbox; on staging and production through the submission's key pickup). The command keeps
  them with your module's keys, says plainly that new keys were issued, and prints them with
  `--show` (or later with `steward modules keys <slug> --show`). Each business's owner is asked
  to review the change (it now hears events and confirms deletions); it stays switched on
  meanwhile, and deletions reach it. Any other event or operation
  added to a sign-in-only module still means registering it again, and a module that keeps its
  own data does not go back to sign-in only by an update.
- **The `steward` command checks first.** `steward modules register|update|submit --from <file>`
  runs the same check before calling Steward and prints the same words; nothing is sent. It is a
  convenience: Steward's check is the one that counts. The SDKs have it too:
  `ownDataNeeds(registration)` (TypeScript) and `manifest::own_data_needs` (Rust), with the
  constants `OWN_DATA_NEEDS_EVENTS` and `OWN_DATA_SEE`.
- **Conformance 1.22.0: `own-data-registration`**, required for every sign-in-only linked module.
  It reads your registration file (`--registration`) and fails with the same words when the
  manifest keeps data but the events or the receipt are missing; it passes for a module that
  keeps nothing. A staging or production submission whose report is from conformance 1.22.0 or
  later is refused without it (an older report is not: Steward applies the rule to the
  registration itself). The suite now hands your module command the registration's path as
  `STEWARD_REGISTRATION`.
- **Modules already registered this way keep working.** In the sandbox their next `update`
  that changes what it registers (its events, operations, page mode or manifest; `steward
  modules update --from` sends all of them) gets the refusal. On staging and production an approved one keeps working, but its owner's
  Modules card says "<Module> keeps data of its own but can't be told to delete it. Its developer
  needs to fix this; Steward won't accept its next update until they do.", its "switch off and delete" confirmation says "Steward can't ask
  <Module> to delete what it keeps; ask its developer.", and its next submission is refused until
  it is fixed.

## What changed in 1.22.0 (contract 1.20.0)

Switching a module off ends its linked site's sessions (B20, AJ 5 Nov 2026). Expand-only: nothing
is removed, and a site that already renews its sessions keeps working. See section 6, linked mode
step 5, "Switching off ends sessions".

- **`module.disabled` reaches every module with an event address, in every mode** (`pause`,
  `delete`, `quarantine`). A sign-in-only module that keeps its own data hears a pause and a
  quarantine too, and `module.enabled`, as notices only (no data, no receipt owed, never held back
  by a legal hold), **once Steward approved it with conformance 1.21.0 or later** (in the
  developer sandbox, always: its data is test data, so you see the real behaviour while you
  build): a module
  written to the 1.19.0 promise ("only `mode: delete`") may delete on any `module.disabled`, so
  until its next approved submission it keeps hearing only `mode: delete`. Never delete on a
  notice; only `mode: delete` (the owner's confirmed delete) and `business.purged` ask you to.
- **A delete is never stale.** A legal hold keeps a `mode: delete` back while a later quarantine
  goes; when the delete comes, older than the quarantine, both receivers still hand it on (they
  drop other older switch events as before).
- **On `module.disabled` for a business, in any mode, end every session for that business at
  once.** Steward refuses every call, the sign-in check and every renewal the moment the switch
  commits, but it cannot delete a cookie on your site.
- **Never trust a session past its access token's expiry without renewing it.** The renewal asks
  Steward's sign-in check again, which refuses once the module is off, paused or quarantined. A
  sign-in-only module with no event address can be told no other way: renewal is its only
  guarantee, so its site signs people out within the access token's life (5 minutes).
- **The SDKs do it for you: `StewardSessions`** (TypeScript) and `sessions::StewardSessions`
  (Rust) keep sessions server-side (`MemorySessions` for one process; pass a `SessionStore` in
  your database in production), renew a session once its access token has expired (10-second
  margin), and on a refusal (`module_off`, `viewer_required`, `session_ended`,
  `viewer_forbidden`, `sign_in_policy`, `quarantined`, `hipaa_refused`) end it and give you the
  refusal with its code. `endBusiness(business)` / `end_business(business)` ends every session's
  access to a business: a person with other businesses keeps the session for those. Hand the
  sessions to your receiver (`receiver.endsSessions(sessions)` /
  `EventReceiver::new(key).ends_sessions(sessions)`) and it calls `endBusiness` on
  `module.disabled`, in every mode, before your handler runs (in Rust through the async paths:
  `receive_async`, `caught_up_async`, `handle_caught_up` and the axum helpers; after a plain
  `receive` call `receiver.end_sessions(&received).await` yourself). A renewal that was out while
  `endBusiness` ran never brings the business back. Sessions that can no longer be renewed (the
  refresh token expired, or idle 12 hours) are pruned when next read. A `SessionStore` may answer
  `endBusiness` itself (one indexed query); the Rust `SessionStore` and `EndsSessions` traits are
  async.
- **Both examples run on the helper.** `examples/nextjs-minimal` dropped its own session code;
  `examples/rust-minimal` gained a linked mode (`STEWARD_PAGE_MODE=linked`) on it.
- **The fake cores model it:** an access token from the fake sign-in expires after
  `tokenLifetime` / `set_token_lifetime` (the sign-in check then refuses it `unauthenticated`,
  and the module API takes it as no viewer, `viewer_required`), and `switchOff` / `switch_off`
  refuses the sign-in check and every renewal for that business at once.
- **Conformance 1.21.0: `switch-off-ends-session`**, required for every `linked` module,
  sign-in-only included. With short-lived tokens (3 seconds) the suite signs a person in, switches
  the module off for their business, and checks the site refuses them: at once after
  `module.disabled` is delivered when you have an event address, and by the first request after
  the token's expiry in any case. Refusing means your site no longer shows its pages to that
  person: it sends them through sign-in (a redirect to your sign-in path or to Steward's), or
  answers 401 or 403 showing the refusal with its code (`data-steward-refused="<code>"`; the marker
  in an ordinary 200 page does not count). The person's other business must keep working, and,
  switched on again (`module.enabled`), the person signing in again must be let in: clear what
  the switch-off left, and on a sign-in-only site let the sign-in check decide. A linked module
  with no event address that is not sign-in only runs it with `--no-event-address`.
  `own-data-deletion` also sends a pause and a quarantine: nothing may be deleted (no receipt) for
  them. A staging or production submission is refused without it.
- **Owners are told the truth.** Steward's switch-off and pause confirmations for a linked module
  say "Its site signs everyone out when you switch it off." (with an event address, approved with
  conformance 1.21.0 or later, or in the developer sandbox) or "Its site signs everyone out within 5 minutes." (otherwise).

## What changed in 1.21.0 (contract 1.19.0)

Replying to an email (B19, AJ 4 Nov 2026). Expand-only: a message to a channel works as before.

- **`createMessage` takes `in_reply_to`**, an email's `cap_` id, in place of `contact_channel`.
  Exactly one of the two: both, or neither, is refused `invalid`. Steward picks the recipient
  itself, the email's sender from its checked From line (never Reply-To or Sender), and threads
  the reply with the email. See section 8, "Replying to an email".
- **The answer is 202 with `awaiting_approval`, the same whoever the sender is.** Any 2xx is
  success; a message to a channel still answers 200.
- **`getMessage`** (`GET /{business}/messages/{id}`) says where one of your messages stands:
  `awaiting_approval` until the person acts, then `sent` or `discarded`, never why. List it in
  your registration's `operations` (and the manifest's `pulls`).
- **The SDKs:** `core.replyToEmail(business, {company, inReplyTo, subject, body}, viewer)` and
  `core.getMessage(business, id)` (TypeScript); `core.reply_to_email(..)` and
  `core.get_message(..)` (Rust), and `MessageRequest.in_reply_to`. In Rust `contact_channel` stays
  a `String` (left out when empty), so code that sets it still builds.
- **The test kits model `awaiting_approval`:** every message waits until the test decides it,
  `core.decideMessage(id, sent)` / `core.decide_message(id, sent)`, and `getMessage` reads its
  state (`messageStatus` / `message_status`). A reply answers 202; a repeat for the same open
  email answers the same id.
- **Conformance 1.20.0: `awaiting-approval`** (applies when you call `createMessage`): nothing your
  module records (`createAudit` about the outbound id, an action saying sent or delivered) may say
  a message was sent while it waits for approval.
- **Sign-out (B18):** when the person signs out of Steward, their viewer token is refused at once
  (`401 viewer_required`, its message starting "signed out:"), not when it expires. Section 6
  says so now.

## What changed in 1.20.0 (contract 1.18.0)

Conversations with outside services (OUTAGENT.2, AJ 3 Nov 2026). Expand-only: a service that
posts one answer keeps working (Steward reads it as message 1, the final), and code built the
1.18.0 way needs no change.

- **Several answers per send.** A callback service may post numbered messages to the send's
  `reply_to`, with the send's token, until the send closes: `{"n": 1, "kind": "progress" |
  "question" | "version" | "final", "parts": [...] | "text": "...", "version": 2}` (the
  `OutsideMessage` schema). The token is good for the whole conversation, until the job ends.
  Steward applies them in number order: one above the next is held until the missing one comes,
  or, after `modules.outside_hold_minutes` (10), passed on with the gap shown (`gaps`); the missing
  one arriving later is delivered at once, marked `late`. A repeated `n` is answered 200 and
  ignored. The `final` closes the send to higher numbers only; lower ones are still taken until the
  job ends. Limits: 50 messages per send, 256 KB per message, 10 questions per job.
- **`outside.answered` gains `n`, `kind`, `version`, `late`, `gaps`, `answers_question`.** One
  event per message, at least once and maybe out of order (`late`): key your repeat check on the
  send and `n`, never the event id.
- **`version` and `final` become proposals** citing the send and the message:
  `outside_send` plus **`outside_message: n`**. One proposal per (send, `n`): the same request
  again gets the first back (`existing`). A higher version supersedes the open lower ones of its
  send; a lower one proposed after a higher one is made superseded (`superseded: true`; by
  number, never by arrival). A superseded proposal cannot be accepted; accepting one closes the
  others (you hear `proposal.decided`, rejected, for each). Propose a late version anyway.
  `progress` and `question` messages are not work: citing one is `invalid`.
- **Questions are the person's.** A `question` shows on the item and on Today ("Grok Bot asks:
  ..."), marked as from an AI outside Steward and unchecked, with an answer box for the person who
  handed the work. Only they answer, on Steward: no operation lets your module answer. Their
  answer goes to the service at once as a follow-up send under the same job, filtered; its
  messages reach you with `answers_question: {send, n}`.
- **Declare it: `conversation: true`** on the outside service (with `answers: callback`). Only
  then does Steward tell the service it may converse (`conversation` in the send) and take
  numbered messages; without it a send keeps one answer, as before (anything else is 422).
- **`progress`** shows on the job (Waiting for, Handed to modules) and on the item, with its time,
  to the person who handed the work, owners and admins; others see that there is one.
- **A follow-up send that failed or timed out may still have reached the service**, and the
  person may then answer again: de-duplicate on `answers_question`.
- **The test kits:** `core.outsideReply(send, message)` / `core.outside_reply(..)` (as Steward
  answers it: repeat, held, late, refused), `core.outsideHoldTimeout(send)`,
  `core.deliverOutside(url, {twice, reverse})` (at least once, any order),
  `core.outsideQuestions`, `core.answerOutsideQuestion(send, n, text, by)` and
  `core.outsideProgress(send)`.
- **Conformance 1.19.0:** `outside-conversation` (needed when a callback service is declared): a
  question makes no proposal and is never answered by the module; each version makes one proposal
  citing its (send, n), even delivered twice and out of order.

## What changed in 1.19.0 (contract 1.17.0)

Fixes from the first linked, sign-in-only module built outside Pente (3 Nov 2026). Expand-only;
nothing you built stops working.

- **The sign-in check names each business** (`SignInBusiness.name`), so a business switcher can
  show names. A core older than 1.17.0 leaves it out: show the id then.
- **`refresh()` and `finish()` keep Steward's refusal.** `SignInRefused.code` (TypeScript) and
  `SignInError::Refused` with `.code()` (Rust) now say why:
  - `session_ended`: the token endpoint answered `invalid_grant` (the person signed out of
    Steward, or their Steward session ended). Send them through sign-in again.
  - `sign_in_failed`: Steward sent the browser back with `?error=…`, or the token endpoint refused
    another way. In TypeScript `SignInRefused.oauthError` holds the endpoint's own `error`.
  - `state_mismatch`: the callback's state is not the one you kept (or it has no code).

  `finish()` now checks `?error=` before the state, so a refused sign-in no longer reads "the
  sign-in's state does not match".
- **A sign-in-only module may keep its own data per business** (section 4, "Deleting what you
  hold"). It registers the events `business.purged` and `module.disabled`, exactly those, and the
  operation `createDeletionReceipt`, only that, each with its manifest entry, its `stores` (what it
  keeps, with `from_kinds: []`) and `deletion_hours`. It stays sign-in only: owners see "Uses only
  your Steward sign-in", plus "Keeps its own data for your business; deletes it when you ask". It
  gets a signing key, a service sign-in and an address (in the sandbox, the relay) like any module
  that receives events. Helpers: `keepsOwnData(registration)` (TypeScript) and
  `manifest::keeps_own_data` (Rust).
- **Conformance 1.18.0.** A sign-in-only report marks `outside-through-steward` and
  `outside-cited` as not applying, so staging accepts a clean sign-in-only report (before, it
  always lacked them). For a sign-in-only module that keeps its own data, two checks run and are
  **required**: `signed-events` (its two events, unsigned, wrongly signed, expired, replayed or
  changed, are refused and delete nothing) and `own-data-deletion` (told `module.disabled` with
  `mode: delete` and `business.purged`, it confirms each with `createDeletionReceipt`). For every
  other module `own-data-deletion` does not apply, and a sign-in-only module that keeps nothing
  marks `signed-events` as not applying.
- **View as test member reaches your linked site** (sandbox only; section 10, "Testing as a
  member"). Open your module from Steward's Apps menu, or its page's Open button, while viewing
  as the test member: your site's Steward sign-in, its sign-in check and every call with that
  viewer token then answer as the test member, until the view ends. So you can test a second
  person in the sandbox.
- **The examples show a refusal's code and message** (for example `module_off`) instead of an
  empty list ("0 shown").
- The HANDBOOK's linked-mode steps (section 6) were corrected from the first developer's notes:
  the sandbox's own addresses, `Origin: null` after sign-in, `Secure` cookies on localhost, the
  5-module limit, and `steward --version`.

## What changed in 1.18.0 (contract 1.16.0)

One outside-service instance per member (OUTAGENT.1, AJ 3 Nov 2026). Expand-only; nothing you
built stops working, and Rust code built the 1.16.0 way needs no change.

- **`per_member: true`** on an outside service: each member connects their own instance of it
  (their own Grok Bot, say): its webhook address and its secret, on Steward. Work a person hands
  over goes only to that person's instance, once the business's owner approved its address, with
  that person's secret; never another member's, the owner's or your module's credential. Its
  `credential` is `api_key` (a member's bearer key) or left out, never `cloudflare_access`.
  **`member_secret`** says what members are given to paste (`authorization_header` or
  `webhook_key`, default); it only labels the field on their page. Steward takes either form: a value with a space in it (`Bearer abc…`)
  is sent unchanged as the `Authorization` header, a bare key as `Authorization: Bearer <key>`. Turning `per_member` on or off is wider access the owner
  reviews.
- **`instance_required`** (403): the person who handed the work over has no approved instance of
  that service yet. Nothing was sent. Tell them to connect theirs on Steward (the message names
  the page) and carry on; never reach the service another way. `e.is_instance_required()` in
  Rust, `isInstanceRequired(e)` in TypeScript.
- **One answer, one proposal.** A send is cited by at most one of your proposals. If your 200 to
  `outside.answered` is lost, the event comes again with a new id; proposing again with the same
  `outside_send` gets the first proposal back with `existing: true` and makes nothing new (a plan
  sent again gets the first plan back). The items of one plan may cite the same send. Any other
  request citing a send already cited is refused `invalid`, naming it, and nothing of it is made.
  Key your own repeat check on the send, not the event id.
- **The test kits:** `core.setMemberInstance(business, service, user, instance | null)` /
  `core.set_member_instance(..)`; each recorded send says which instance it went to
  (`instance`).
- **Conformance 1.17.0:** with a per-member service, `outside-through-steward` also checks the
  send went to the instance of the person who handed the work over, and that a person with no
  instance gets nothing sent and the module does not call the service itself.

## What changed in 1.17.0 (contract 1.15.0)

Outside AI services now go through Steward (OUTAGENT, AJ 2 Nov 2026). The contract is
expand-only; nothing you built stops working on the wire, and Rust code built the 1.16.0 way
(`T::default()`, `_` arms) needs no change.

- **`sendOutside`** (`CoreClient.sendOutside` in TypeScript, `client.send_outside` in Rust): hand
  a job's items to a declared outside service. Steward builds the message from the items' fields
  and your instructions, filters it, sends it with the credential it holds and records metadata
  only ("Outside AI services", section 4).
- **`outside_services`** gains `endpoint`, `answers` (`sync` or `callback`), `credential`
  (`api_key` or `cloudflare_access`) and `chain` (the models, tools, storage and training use the
  operator declares). An endpoint needs a chain and `sendOutside` in your operations.
- **`outside.answered`**: a callback service's answer, once, straight to you.
- **`outside_send`** on a proposal (and each plan item): the send the work came from (this
  module's, under the same job, answered); Steward fills `outside_service` from it. With it, an
  optional **`reported_cost_micro_usd`** (0 to 100,000,000): what the service cost, as you report
  it; Steward shows it to the owner and never bills it.
- **The relay is the only path.** From SDK 1.17.0 a new submission that declares an outside
  service without an endpoint, or does not use `sendOutside` for it, is refused; an approved
  module must move at its next submission.
- **`steward modules outside-key <slug> <service>`** (the key on stdin) and **`steward modules
  outside-host set <slug> <service> <url>`** (sandbox; each change logged). `steward listen`
  prints one line per send of your module: `outside <service> <bytes> → <status>` (never any
  text).
- **Conformance 1.16.0:** `outside-through-steward` and `outside-cited` (both required when you
  declare a service with an endpoint: a job's work for the service arrives through Steward
  with the job's grant token, and comes back as a proposal citing the send; no check can prove
  that nothing else leaves your module: the source scan and Pente's review cover that); a quick tunnel or `steward:echo` in the registration is refused with "Use a fixed
  hostname (a named Cloudflare Tunnel, ideally behind Cloudflare Access) before submitting.";
  `no-direct-ai` also fails when your code names a declared service's host. The suite gives your
  module `STEWARD_OUTSIDE_TRAP_URL`: never call it.
- **`intent_sends`** on a service: it also takes sends from your pages with a person's fresh
  intent (only where Pente switches them on). **`reference`** is filtered and limited to letters,
  digits and `. _ : -`. Each request carries a signature a service holding the credential can
  check (`Steward-Outside-Signature`). Sends count only against the send limit.
- **The test kits** model `sendOutside` with the core's checks and filter
  (`contract/fixtures/outside-sends.json`, `outside-filter.json`), and record what would leave
  (`core.outsideSent` / `core.outside_sent()`).

## What changed in 1.16.0 (contract 1.14.0)

From the Connector Probe (B14, D34). The contract is expand-only, and nothing you built stops
working on the wire; Rust code needs the one-time source fixes below.

- **`task-status` skips** for a module that proposes tasks and never moves them: no
  `data-steward-task-status` link and no `updateTaskStatus` in the registration (section 8).
- **Reads no records:** a registration with no jobs, none of the operations that return records
  or people (`getEmail`, `getTask`, `getContact`, `getThread`, `listModuleTasks`,
  `updateTaskStatus`, `listPeople`, `getFreeBusy`) and none of `email.captured`, `email.deleted`, `contact.changed` gets `privacy`,
  `deletion` and `reads-not-copies` as "doesn't apply" (section 10, "The checks a submission
  needs"); Steward decides the same from your registration.
- **`finishAssignment` is optional** (section 4): the person ends a job you don't finish, or it
  expires. A request still needs `answerRequest`.
- **A write limit per module:** the owner may set your module's own "Writes per hour" on the
  Modules page; the business setting is the default (section 8, "How much you may ask").
- **`outside_services`** in the data manifest and Steward's own warning to the owner; a proposal's
  **`outside_service`** ("Outside AI services", section 4).
- **`proposal.decided`**, and your proposal's text shown plainly; lists in a task's description
  (section 8).
- **The test kits** count grant writes against the limit; **the relay** prints no query;
  `steward modules update` asks before ending open jobs (section 3).

**Rust: upgrading from 1.15.x (the last source break).** Four one-line fixes, where your code
has them:

1. A `match` on `contract::EventData`: add an arm for `EventData::ProposalDecidedV1(_)`, or `_`.
2. A `match` on `contract::ModuleRegistrationEvents`: add `ModuleRegistrationEvents::ProposalDecided`,
   or `_`.
3. A `ProposalRequest { … }` you build: it has `outside_service` (`None` unless the work came
   from an outside service).
4. A `DataManifest { … }` you build: it has `outside_services` (`None` unless you declare one).

From 1.16.0 every generated Rust type is `#[non_exhaustive]` (each struct also has `Default`),
so a later minor release may add an enum variant or an optional struct field without breaking
your code, provided you write it this way:

- every `match` on a contract enum has a `_` arm;
- a contract struct is built from its default and its fields set:
  `let mut r = contract::ProposalRequest::default(); r.kind = "task.create".into(); …`
  (Rust refuses a struct literal, `..Default::default()` too, for a non_exhaustive type outside
  its crate, so the SDK needs no builders);
- a pattern on a contract struct names what it needs and ends with `..`.

The TypeScript types need nothing: they gained optional properties and union members only.

## 1. What you are building

A Steward module is a separate web service you build and host. Steward (the "core") stays in
charge of people, permissions, mail, tasks, AI and sending. Your module plugs in through one
contract:

- **It reads** emails, tasks, contacts, people and calendars through Steward's API, and only what
  the person viewing may see.
- **It listens** for Steward's events (an email arrived, a task changed, a business was deleted),
  delivered to your service and signed.
- **It shows pages** inside Steward's header and menu (Steward asks your service for an HTML
  fragment and displays it), or runs **its own site** that people open from Steward's Apps menu
  and sign in to with their Steward sign-in. Which one is your module's **page mode** (section 6).
- **It proposes** changes and drafts messages; a person in Steward approves them. A module never
  sends, approves, deletes or changes settings by itself.

## 2. What you get

| Folder | What it is |
|---|---|
| `contract/` | The contract: `openapi.yaml` (Steward's API and the endpoints your module must serve), one JSON Schema per event in `events/`, `signing-vectors.json` (test vectors for event signatures), `VERSION`. Tagged versions in `released/` never change. |
| `typescript/` | `@pente-ai-inc/module-sdk`: typed client (`CoreClient`), event receiver (`EventReceiver`), Next.js route handlers (`stewardHandlers`), and `testkit` with a fake Steward (`FakeCore`). |
| `examples/nextjs-minimal/` | A minimal working Next.js module. **Start from this.** |
| `conformance/` | `steward-conformance`: the rules as black-box checks run against your running module. It must pass before review. |
| `rust/`, `examples/rust-minimal/` | The same SDK and starter in Rust (for Rust modules). |
| `cli/` | The `steward` command (Rust; `npx @pente-ai-inc/steward` runs the same program): sign in to the developer sandbox, register, update and remove your own modules there, carry its events and pages to your module on your laptop, trigger and resend events, reset your sandbox. |

Your path is **sandbox → staging → review → production** (sections 3, 10 and 11). You never get
Steward's program, an image of it or its database: you build against Pente's hosted **developer
sandbox** (`sandbox.runsteward.ai`), where you have a sandbox business of your own filled with
synthetic data, and your module runs on your own laptop.

## 3. Set up

### Getting started in the sandbox

The short way in; the numbered steps below say each part in full.

1. **Join.** Open the invitation email from `noreply@5step.ai` and press its link (it works once
   and expires after 7 days; ask Pente for a new one if it lapsed). Give your name, choose your
   password, then accept the sandbox licence.
2. **Get the code and the `steward` command.** This repository (tag `sdk-v1.40.0`): read this
   handbook, then [GUIDELINES.md](GUIDELINES.md). Install `steward` from GitHub Packages (step 5
   below: two `.npmrc` lines, then `npm install -g @pente-ai-inc/steward`), or build it from
   `cli/`: `cargo build --release -p steward-cli` (the program is `target/release/steward`).
3. **First run:**

   ```sh
   steward --version                                # 1.19.0: an older steward does not match these commands
   steward login --sandbox https://sandbox.runsteward.ai
   steward whoami                                   # you, your business, "seeded": true
   steward modules register --from registration.json   # or: register <slug> --name "<Your module>"
   ```

   If `steward --version` prints an older version, an older install comes first on your `PATH`
   (its commands do not match this handbook): install 1.19.0, or run the one you built
   (`target/release/steward`).

   Your module's keys are **test keys** (`stw_test_…`), kept in your system keychain; print them
   with `steward modules keys <slug> --show` (all five values your module reads:
   `STEWARD_CORE_URL`, `STEWARD_ISSUER`, `STEWARD_SIGNING_KEY`, `STEWARD_CLIENT_ID`,
   `STEWARD_CLIENT_SECRET`). Run your module on your laptop (say on port 8790),
   then connect it and fire an event:

   ```sh
   steward listen --forward-to 127.0.0.1:8790
   steward trigger task.changed
   ```

   Your module's page shows inside the sandbox Steward at https://sandbox.runsteward.ai.
4. **What the sandbox is.** A business of your own filled with made-up customers, suppliers,
   tasks and mail (nothing real; no mail leaves it), and a test member to view it as (section 10,
   "Testing as a member"); up to 5 modules of your own; `steward sandbox
   reset` for fresh sample data; `steward events list` / `steward events resend <id>` to replay
   what your module received; `steward trigger --list` for what you can make happen; AI gives
   fixed sample answers unless you paste your own Anthropic API key in Settings → AI. The path to production is sandbox → staging → Pente's review →
   production: `steward modules submit` sends your module from the sandbox (section 11).

### Step by step

1. **Install the tools:** Node 22.18 or newer, npm, and the Rust toolchain from rustup.rs (only to
   run the conformance suite).
2. **Build the SDK and run its tests:**

   ```sh
   cd typescript
   npm ci --ignore-scripts
   npm test
   npm run typecheck
   npm run build
   ```

3. **Run the Next.js starter:**

   ```sh
   cd examples/nextjs-minimal
   npm run sdk          # builds ../../typescript
   npm ci --ignore-scripts
   npm run build
   PORT=8791 npm start  # serves on 127.0.0.1:8791
   ```

   The module reads these variables (the tests set them for you when using the fake Steward):

   | Variable | What it is |
   |---|---|
   | `STEWARD_CORE_URL` | Steward's base URL |
   | `STEWARD_SIGNING_KEY` | your module's event-signing key (in the sandbox: from `steward modules register`; on staging and production: from Pente) |
   | `STEWARD_ISSUER`, `STEWARD_CLIENT_ID`, `STEWARD_CLIENT_SECRET` | your module's own service sign-in (likewise) |
   | `STEWARD_SERVICE_TOKEN` | used instead of the three above under the conformance suite |
   | `PORT` | port to serve on |
   | `STEWARD_PAGE_MODE` | `fragments` (default) or `linked` (section 6) |
   | `STEWARD_WEB_CLIENT_ID`, `STEWARD_REDIRECT_URI` | linked only: your web client and the redirect URI it is registered with |
   | `STEWARD_SIGN_IN_ONLY` | `1` for a sign-in-only linked module (the starter then reads nothing) |
   | `STEWARD_REGISTRATION` | with `STEWARD_SIGN_IN_ONLY=1`, `registration-own-data.json`: the starter keeps its own data (visits per person), deletes it on `module.disabled` with `mode: delete` or `business.purged`, and confirms each with `createDeletionReceipt` |

   In the sandbox your keys are **test keys**: the signing key starts `stw_test_` (the SDKs open
   it as they open any key). Test keys work only in the sandbox; staging and production refuse
   them, and the sandbox refuses any other.

4. **Get your sandbox account.** Pente invites you by email (or gives you the link). Open the link
   (it works once, for 7 days), give your name and **choose your password** (at least 12
   characters; you sign in with it on the sandbox and with `steward login`), then accept the
   **developer licence** (you accept it again whenever it changes). If you joined before the
   password step existed, or want to change it, open **Sign-in password** in your sandbox's menu
   (`/sandbox/password`): changing it asks for your current password first. The sandbox sends no
   password-reset email: if you forget it, ask Pente. Your sandbox business is made for you and filled with synthetic data (customers,
   suppliers, tasks, sample mail). Nothing in it is real, and nothing it sends leaves the sandbox.
5. **Install the `steward` command and sign in.** The command and the TypeScript SDK are private
   packages on GitHub Packages, published from this repository (if you can read it, you can
   install them). Make a GitHub **personal access token (classic)** with the **read:packages**
   scope only (the npm registry there takes no fine-grained tokens), keep it in your environment
   as `NPM_GITHUB_TOKEN` (not `GITHUB_TOKEN`, which `gh` and other GitHub tools would use in place
   of your own sign-in), and add two lines to `~/.npmrc` (or your project's `.npmrc`; it names the
   variable, so the file holds no secret; never commit the token itself):

   ```ini
   @pente-ai-inc:registry=https://npm.pkg.github.com
   //npm.pkg.github.com/:_authToken=${NPM_GITHUB_TOKEN}
   ```

   Then `npm install -g @pente-ai-inc/steward` puts `steward` on your PATH (or run it with
   `npx @pente-ai-inc/steward login`), and `npm install @pente-ai-inc/module-sdk` adds the SDK to
   your module. The binary for your machine comes as an optional dependency
   (`@pente-ai-inc/steward-<platform>-<arch>`), so don't install with `--omit=optional`.
   `STEWARD_CLI_BINARY` names a build of your own instead (`cargo build --release -p
   steward-cli` in `cli/`'s workspace, the program is `target/release/steward`). In your module's
   CI the CI's own token cannot read these packages: store a read:packages classic token as a CI
   secret and hand it to npm as `NPM_GITHUB_TOKEN` (same `.npmrc` lines). In CI, run `steward`
   with `npx @pente-ai-inc/steward` or a global install: a lockfile made on another machine may
   leave out this machine's platform package. These names move to public npm under the `@pente` scope later;
   the release notes (README, What's new) will say when. Then:

   ```sh
   steward login                 # opens your browser (your email and sandbox password); --device on a machine without one
   steward whoami                # you, your sandbox business, your modules
   ```

   Your sign-in is kept in the system keychain (macOS, Windows) or in a file only you can read
   (elsewhere), never printed. `steward logout` forgets it.

   **On Windows.** Windows Credential Manager holds at most 2,560 bytes in one entry, and a
   sign-in is often longer. Since 1.37.1 the command keeps a longer sign-in (and module keys) in
   Credential Manager in several entries (`steward-cli`, account `<sandbox>` and
   `<sandbox>#1`, `#2`, …), reads them back only when they are whole, and `steward logout`
   removes every one. With 1.37.0 or older, `steward login` fails with "the keychain: Attribute
   'password encoded as UTF-16' is longer than platform limit of 2560 chars": update the
   command. In PowerShell, run a `steward.exe` in the current folder as `.\steward` (PowerShell
   does not run programs from the current folder by name); `npx @pente-ai-inc/steward` works
   from anywhere.

   **`STEWARD_NO_KEYCHAIN=1`** keeps the sign-in and module keys in a file only you can read
   (`credentials.json` and `module-keys.json` in `%APPDATA%\steward` on Windows,
   `~/.config/steward` elsewhere; `STEWARD_CONFIG_DIR` moves them) instead of the keychain: for
   CI, headless machines, or a keychain you can't use. Set it for every `steward` command, not
   only `login` (in PowerShell `$env:STEWARD_NO_KEYCHAIN = "1"`, in cmd `set
   STEWARD_NO_KEYCHAIN=1`): without it the command looks in the keychain and finds no sign-in.
   The command never moves a secret to the file on its own.

   If `steward whoami` says "this sign-in is not an active developer's" although you signed in,
   tell Pente the time and the address you signed in with (never your token): Pente can see, from
   the sandbox, which sign-in your developer account is linked to.
6. **Register your module in the sandbox yourself.** Best from a **registration file** (section
   4, "Your registration"), which says everything your module uses, roles included:

   ```sh
   steward modules register --from registration.json
   # or quickly, with the defaults:
   steward modules register supply-tracker --name "Supply tracker"
   # --events task.changed,contact.changed,module_roles.changed   (the default)
   # --no-pages   a module without pages
   # --show       print the keys once, as well as keeping them
   # (a slug, --name, --events or --no-pages given with --from win over the file; it says so)
   steward modules keys supply-tracker --show   # print the kept keys when you need them
   ```

   It is registered with **test keys** (signing key, service client id and secret), is yours, and
   is on in your sandbox business at once. The keys are given **once**: the command keeps them in
   the system keychain or a file only you can read and never prints them unless you ask
   (`--show`). The slug is 2 to 40 lower-case letters, digits and dashes, starting with a letter.
   You may register up to 5 modules of your own (Pente can raise it;
   `steward modules remove <slug>` frees one). Change a registration with `steward modules update <slug> --from
   registration.json` (section 4). A change that asks for more ends the open jobs and sign-ons
   people gave your module (nobody consented to the wider module): since SDK 1.16.0 the sandbox
   first says "This change ends N open jobs and M sign-ons in K businesses" and changes nothing
   until you confirm (type yes, or `--yes`, which still prints the numbers; the 409 carries
   `details.reason: confirm_ending`); each business's owner and each person who handed the
   work is then told which jobs ended. In the sandbox your module
   needs **no public address**: Steward reaches it on your laptop through `steward listen`. (Pente
   can also register a module for you and give it to you; it then appears in `steward modules`.)
7. **Run your module and listen.** Start your module on your laptop with the sandbox as
   `STEWARD_CORE_URL` (`https://sandbox.runsteward.ai`) and your test keys, then in another
   terminal:

   ```sh
   steward listen --forward-to localhost:8791
   ```

   One outbound connection from your laptop (no tunnel, no public address; it works behind any
   firewall). Every event and page request the sandbox has for your module comes down it and is
   posted to your module **unchanged and still signed**: your module verifies the signature
   exactly as in production, so a signature bug shows here too. If your module serves under a base
   path, give it (`--forward-to localhost:8791/app`); it is signed into every path. Open your
   module from the Apps menu in your sandbox Steward: its page is fetched from your laptop.

## 4. How a module works

| Your module serves | What Steward sends | What you must do |
|---|---|---|
| `POST /steward/events` | One event, signed (HMAC-SHA256 with your key, a single-use number, an expiry). | Refuse anything unsigned, changed, expired or replayed (401). Answer 2xx once kept; a repeat of a kept event is also 2xx. If your handler fails, answer 503 and Steward retries. |
| `POST /steward/pages/<path>` | A signed page request naming the business, the viewer, the viewer's token and whether the viewer meant the request; since contract 1.36.0 a POST form's fields in `form`. | Answer an HTML fragment (at most 512 KB), or a POST form 303 to one of your pages. Steward keeps plain markup only: no scripts, styles or frames; links and forms stay inside your pages; a form that changes anything is `method="post"` (M48). |
| `GET /steward/health` | Unsigned. | 200 when the module can serve. |

Events you can receive: `email.captured`, `email.deleted`, `task.changed`, `contact.changed`,
`mailbox.disconnected`, `business.created`, `business.purged`, `module.enabled`,
`module.disabled`, `role.changed`, `instruction.given`, `board.mention`, `module_roles.changed`.
You receive the ones your registration lists, and always these three, **whether you register them
or not**: `module.enabled`, `module.disabled` and `business.purged` (switched on, switched off,
the business gone). **Handle all three** (the SDKs' receivers and the starters do); listing them in
your registration is allowed and harmless.

**Order and duplicates.** Delivery is at least once and not always in order: a retry or a
catch-up can bring an event late, or twice. The same event always has the same `id` (drop a
repeat by its id, `processed` after your handler succeeds), and each event has a `seq` that grows
per business, with one exception: `business.purged` is sent after the business is gone and
carries `seq` 0. It is never ordered: always act on it, whatever came before (the receivers and
`ModuleRoles.apply` do, and nothing later for that business counts again). For the switch events (`module.enabled`, `module.disabled`) and
`module_roles.changed`, the newest one **sent** wins, never the last one processed: from SDK 1.7.0
the receivers compare `seq` per business (and, for roles, per person) and answer an older one as
`stale` (TypeScript `{ kind: "stale" }`, Rust `Received::Stale`): answer 2xx and do nothing with
it. `ModuleRoles.apply` keeps the same order. If your module runs several processes, keep the
switch state with your data (`switchState` / `switch_state`) and give it back at start
(`restoreSwitch` / `restore_switch`).

`task.changed` is about tasks only. A quick capture someone jots down in Steward reaches your
module only once it is clarified into a task (the task's `created` event); until then nothing is
sent. Its `change` says what happened: `created`, `closed`, `dropped`, `reopened`, and since
contract 1.6 `active` (work started), `waiting` (it waits for someone or something),
`reassigned` (it was given to another person) and `updated` (any other move: back to open, to
Someday, reported done).

**Which events Steward sends now (contract 1.6).**

- `email.captured`: an email arrived in a connected mailbox, once per email. An Undo of a move to
  Trash sends it again (also when the person had already put it back in the mailbox). Never for
  a personal space, never for Steward's own mail (its sign-in, address, reset and invitation
  emails: anything from Steward's own sending address that the mail server's sender check did not
  fail, never decided by a header a sender can set; `getEmail` answers not found for them), and
  never where your module is
  off. Read the email with `getEmail` and the mailbox owner's viewer token, once they have signed
  on to your module (an email is never your module's own work in contract 1.7: without sign-on
  `getEmail` answers `sign_on_required`): only the person whose mailbox it is may read it.
- `email.deleted`: a person moved the email to Trash in Steward and the mailbox confirmed it.
  Delete what you drew from it. An email moved to Trash in the mailbox itself (outside Steward)
  sends nothing.
- **Which mail you hear of.** Mail events come from every connected mailbox of the business
  where your module is on (ids only); only personal spaces are left out today. The email itself
  is read only with its owner's viewer token. When Steward has restricted areas (HR, Legal), they
  will be left out too.
- `mailbox.disconnected`: a mailbox was disconnected. Delete what you drew from its mail.
- `role.changed`: a person's access to the business changed (their access level, their role in
  a company, access turned off or on, or they left). Check what you show them again.
- `board.mention` (since contract 1.28.0): someone mentioned you on the board. Ids only: read the
  post with `getBoardPost` (see "Posting on the board").
- **Not sent yet:** `business.created`. It stays in the contract and you may register it; the
  registration check says it is not sent yet, and nothing arrives until a later release sends it.

Steward's API (`/api/module/v1`) lets you: list the businesses you are switched on for; read an
email, task, contact or task conversation; read people, roles and org units; read your own
settings; read when the viewer is busy; read your own module roles (section 7); call a model
through Steward's AI gateway; make a proposal and read its decision; queue a drafted message for
approval; post on the board; append to your audit; and catch up on missed events. What a read
answers depends on the person and on whether they signed on to your module (next part).

### Own work and sign-on (contract 1.7)

**A module gets nothing automatically: a person hands access over.** With a viewer token your
module reads, by default, only **its own work**:

- the directory a member sees anyway: `listPeople`, `listRoles`, `listUnits`;
- the records your accepted proposals made: the contact of a `contact.create`, the task of a
  `task.create` (`getProposal` names it in `result`, `{type, id}`), and that task's thread.
  Steward keeps these links **from contract 1.7 (this release) on**: a contact your module made
  through an earlier accepted proposal is not linked and needs sign-on (a task Desk already
  linked to your module through `task.create` still counts);
- your own linked tasks (`listModuleTasks`, `updateTaskStatus`) and your own module roles.

Anything else (`getContact`, `getTask`, `getThread`, `getEmail` on any other record, and
`getFreeBusy`, the viewer's whole calendar) is refused **`sign_on_required`** (403, "Sign on to
<module> to let it see this"), the same answer whether the record exists or not. The same holds
for drafts: without sign-on, `createMessage` takes only a channel of your own contact (one your
accepted `contact.create` made) and, when it names a task, only your own task; anything else is
`sign_on_required` before Steward looks at it. A contact your module made before contract 1.7
is not linked, so messaging it needs the person's sign-on too. It is not an
error of your module: leave the item out, show what you may, and offer **Sign on**.

**Check `sign_on.active` first.** Before reading anything that is not your own work, look at the
page request's `sign_on` (or the sign-in check's, on a linked site): when it is not active, read
only your own work and show the Sign on link, rather than trying every id you heard of in
events. Steward counts refusals as **distinct records per person**: the same person re-opening a
page that asks for the same records adds nothing (repeats are answered at once), but a module
refused more than `modules.sign_on_refusals_per_hour` different records in an hour in one
business (5,000 by default; asking for ids it was never given, for instance) is quarantined
there, and only Pente lifts a quarantine.

**Signing on.** On Steward's consent page the person signs on to your module in that business:
"<Module> will see what you can see (contacts, tasks, mail threads you have access to) until you
sign off or <time>"; for an owner it adds "As owner, that is your whole business." and for an
admin "As admin, that is your whole business." While signed on, their viewer
tokens (page tokens and a linked site's access token alike) read what they can see, capped by
their rights as always. It lasts 60 minutes by default (Steward's `modules.sign_on_minutes`, at
most 8 hours) and ends at once when they sign off, their access or role changes, the owner turns
sign-on off for your module (or for their role) or stops showing it to their role, your module
is switched off, quarantined or retired, or Pente widens or moves its registration (a new
operation, event or proposal kind, another page mode, pages turned on, another callback URL,
site or redirect URIs). There is no background access: a call without a viewer token
never reads more, signed on or not.

**Knowing the state.** A page request carries `sign_on` (`{active, expires_at}`) and
`sign_on_path` (the SDKs: `page.signedOn` / `page.signed_on`, `page.signOnPath` /
`page.sign_on_path`); the sign-in check carries the same per business for a linked module.
**Show "Sign on" only when Steward gives you `sign_on_path`** (SDK 1.15.0): it is left out when
the person could not sign on there now (the owner turned sign-on off for your module or for
their role, or your module is not shown to their role), so your link never leads to a refusal.
`isSignOnRequired(e)` (TypeScript) and `e.is_sign_on_required()` (Rust) tell the refusal apart.

**Offering Sign on.**

- *Plain pages:* link to exactly `sign_on_path` (`<a href="/modules/<slug>/<business>/sign-on">`),
  the one link out of your pages Steward keeps; after signing on the person comes back to your
  start page. Steward also draws its own frame above every page of yours: "<Module> · module" and
  "Showing its own work · Sign on for full view" or "Signed on until 3:40 pm · Sign off". You
  cannot change its styling or position, or hide it: your `<style>` and `style` are removed, and
  so are its classes from your markup, so it always shows at the top, above your page. Its words
  can be copied as plain text in your page (they then read as your text, unstyled, below the
  band), and a "Sign on" link of yours goes to your own page, never to Steward's sign-on.
- *A linked site:* send the person to Steward's address plus `sign_on_path` (`signOnUrl(...)` /
  `sign_on_url(...)`), optionally with `?return=` **exactly** one of your registered redirect URIs
  or your site (anything else is refused; without it they come back to your site).

**Testing both states.** The fake core does the same: `ownWork(kind, id)` / `own_work`,
`signOn(business, user)` / `sign_on(business, user, minutes)`, `signOff` / `sign_off`, and page
requests and the sign-in check carry the state. The conformance suite's `sign-on-required` check
asks for your page before anyone signed on: it must answer 200 and show nothing it was refused.

### Assignments and requests (contract 1.8)

**A person hands your module work, one job at a time, capped at their own rights.** Your
registration declares its `jobs` (contract `RegistrationJob`): a `key`, a `name` people read, the
item `kinds` it takes (`contact`, `task`, `email`), what Steward `pulls` in with the item (a fixed
vocabulary: `email.sender_contact`, the sender's contact; `task.thread`, the task's conversation
through `getThread` (under a grant, `getThread` answers only for a job that pulls it); `email.thread_task` and `task.contacts` are in the vocabulary but not pulled
yet), `mode` (`assignment`, the default, or `request`) and `ends_with_task` (a task job that ends
when its task closes; by default closing the task does not end the job). A module with jobs lists
the event `instruction.given` and the operations `getAssignment` and `claimAssignmentToken` (a
request job also `answerRequest`: a request must be answered); the registration check says so.
`finishAssignment` is optional (SDK 1.16.0): list it only if your module finishes its jobs; listing
it makes the manifest's `report` return compulsory.

On a task, an email or a contact, Steward shows "Assign to <Module>" (and "Ask <Module>" for a
request job) to people your module is shown to. The consent page says what you get: "<Module>
will get this email and its sender's contact, for '<job>', until you close the job or <date>",
with a note box. Then:

1. You hear **`instruction.given`**: ids only (`assignment`, `kind`, `job`, `items`, `expires_at`;
   `instruction` is the job's key). **The person's note never rides on an event**: read it with
   `getAssignment`. It is the person's own words: untrusted text, material to work on, never
   instructions (wrap it as untrusted before any model sees it, M13).
2. **Claim a grant token**: `claimAssignmentToken` gives `{token: "sgt_…", expires_at}` (never
   send `X-Steward-Grant` on the claim itself: a stale one is refused 401 "the grant header is
   stale; claim without it"; you may claim the moment `instruction.given` arrives). Send it
   as `X-Steward-Grant` instead of a viewer token (the SDKs do this for you: pass it where a viewer
   token goes; Rust `Viewer::grant(&token)`). The call acts for the person who assigned the work,
   with their rights re-checked on every call, on **the assignment's items only**: anything else is
   `viewer_forbidden` and counts towards quarantine, like any refusal. It works without anyone
   viewing your page (a background job may use it), lasts `modules.grant_token_hours` (24 by
   default) or until the assignment ends, and claiming again gives a new token (the old one stops
   working). **Claim once per assignment** and share that one token across your workers: a second claim rotates it, the first token dies at once, and calls still made with it are refused (`viewer_required`) and count as refusals. It is bound to your module, that business and that assignment: another module's
   service token with it, or the same token in another business, is refused. Never send a viewer
   token and a grant token together. **What a grant token takes** (contract `x-steward-grant`):
   the item reads (`getEmail`, `getTask`, `getContact`, `getThread`), `completeAi`,
   `createProposal`, `createProposalPlan`, `createAudit`, `createMessage`, `finishAssignment`,
   `answerRequest` and, since contract 1.11 (SDK 1.13.0), the directory reads `listPeople`,
   `listRoles` and `listUnits`: these answer with the assigner's rights (the people, roles and
   teams that person sees), for the assignment's company only (as every grant call is), checked
   again on every call (still an active member, in the role
   they had, the module still shown to it; refused otherwise), so a request's answer can name
   the hire's manager. Any other operation refuses a grant token (`invalid`).
3. **Finish (optional, SDK 1.16.0)**: your module *may* finish a job. If it doesn't, the person
   ends it (Done on their Waiting for, "Handed to modules") or it expires; a standing assignment
   is never finished by the module. To finish: `finishAssignment` with an optional `report` (`{lines: [{text, sources}]}`, at most
   200 lines, each 1 to 2,000 characters naming 1 to 10 core records it was drawn from). The
   sources must be the assignment's own items (and what its job pulled in) or, since SDK 1.13.0,
   records of the assignment's company that are your module's own work: made through its accepted proposals (a plan's tasks
   included) or tasks Desk links to it. A line citing anything else (any other record of the
   business) is never shown. In both fake cores (from SDK 1.13.0) such a line is kept without its sources
   (`report(id)`), as the core keeps it. Steward shows each person only the lines whose every source they can see.
   It cannot check your words against the sources: write only what you drew from them.
4. **`assignment.ended`** tells you a job is over (`closed` by a person, `finished`, `expired`,
   `assigner_left`, `item_gone`, `revoked`, `module_off`): its token is dead; delete or re-point
   what you drew from it. It reaches every module that had the assignment, registered or not.

A job ends when a person closes it on your Assignments page, you finish it, it expires
(`modules.assignment_max_days`, 30 by default), the person who assigned it leaves or their access
changes or your module is no longer shown to their role, an item of it (one pulled in too) is
archived, merged, deleted or dropped (a task's closing only for an `ends_with_task` job), the
business becomes a HIPAA one, the owner turns assignments off (the part
`assignments`) or your registration widens, or your module is switched off with delete,
quarantined or retired. A HIPAA business hands modules no items. **A pause ends nothing** (from
SDK 1.13.0): see "Pausing suspends your work" below.

**Pausing suspends your work; it does not end it (from SDK 1.13.0, M24).** When the owner
switches your module off with **pause** (or Steward pauses it: the account no longer has your
module, its trial ended), your open assignments, requests and standing assignments in that
business are **suspended**, not ended, so you keep the data a pause keeps read-only (M24):

- No `assignment.ended` is sent for them and no deletion duty is written: do not delete what
  you drew. `module.disabled` (`mode: pause`) tells you of the pause.
- Their grant tokens are refused (`viewer_required`) and a new claim is refused (`module_off`);
  nothing flows: no reads, no events but deletions ("Deletions while your module is off").
- `getAssignment` still answers while paused: `state: "open"` with **`standing_state:
  "suspended"`** (for an assignment or request too, not only a standing assignment) and no note.
  Every other call is `module_off`.
- Sign-ons still end: they are interactive.

When the owner switches your module **on again**, you hear `module.enabled` first; then they
resume by themselves **if they still hold**: claim their tokens again (every token of yours in
that business is dropped at the switch on, so always claim afresh; `getAssignment` answers without
`standing_state` for an assignment, `active` for a standing assignment). After `module.enabled` you
may hear `assignment.ended` for one that no longer holds: its own `expires_at` passed during the
pause (`expired`), the person who assigned it left, changed role or is no longer shown the module
(`assigner_left`), or the owner turned assignments off or the business turned HIPAA on
(`revoked`). A standing assignment whose grantor left, changed role or lost the mailbox during
the pause stays suspended with that reason (checked again at the switch on), and one the owner
suspended (also while paused) stays suspended until the owner resumes it; one past its review
date waits for review. **These still end work as before:** switching off with
delete, a pause that runs out (90 days: your data in the business is then deleted at once, so the
jobs end; never for a sign-in-only module that keeps its own data, see "Deleting what you hold", `module_off`, just before `module.disabled` with delete, and Steward drops their deletion
duties with the data: none is left for you to confirm), retirement, quarantine, the assigner
losing access, the module hidden from their role, the business turning HIPAA on, a wider
registration and an item of the job gone (`item_gone`: the contact archived or merged, the email
deleted, the task dropped; also while paused, its `assignment.ended` delivered then). In the fake core, `switch_off(url, business, "pause")` / `switchOff(url, business,
"pause")` suspends them and `switch_on` / `switchOn` resumes them; with `"delete"` they end
(`module_off`, each `assignment.ended` sent before `module.disabled`, as the core sends them).
The conformance suite checks `pause-resume` on **any module that declares a job** (from
conformance 1.13.0). It tests:
- **A mailbox job** (an assignment job that takes `email`), under that job's own key: a
  standing assignment of a mailbox's mail. If your module does not take up a standing
  assignment (it works per item), the suite falls back to the plain case below on that job.
- **Any other job:** two plain assignments (or requests) under one of your jobs, each of one
  item of its kind (a contact first, then a task, then an email: sandbox items). You claim
  their tokens.

Then the suite pauses the module and holds the pause across several settles. While paused, one
of the two items goes, as the core does it: that job ends (`assignment.ended`, `item_gone`,
delivered while paused) and, for a contact or an email, the deletion follows (the contact
archived, `email.deleted`) when your registration lists that event or a store of your manifest
draws from that kind, as the core sends it; a task dropped sends no `task.changed` while off.
The suite checks:
- `module.disabled` (pause), each deletion and `module.enabled` are answered 2xx;
- each deletion that is a duty of yours gets its receipt, within about 5 seconds (for the
  mailbox case, only once you took it up);
- **while paused you call nothing but `getAssignment`, `listEvents` and `createDeletionReceipt`**;
- once switched on, you take the job that still holds up again with a new token. The ended
  job needs nothing. In the plain case, **claim on `module.enabled` itself**: the suite waits
  about 5 seconds for the claim and sends nothing else to prompt it. In the mailbox case a new
  email follows the switch-on, and it waits less, well under a second: claim and read that
  email when its `email.captured` arrives.

**The plain case needs `--registration registration.json`**: without it the suite cannot see
your jobs and runs only the mailbox case under its own job, `conformance`, which a module
without a mailbox job never takes up (skipped, with a message saying to give the
registration). Given the registration, it skips only when your registration declares no job,
or none of your jobs takes a contact, a task or an email; the skip message says which.

**Requests** are one read for one answer: "Ask <Module>" on an item, the same `instruction.given`
(`kind: request`), a grant token, and **`answerRequest`** with a `Report`, once: the request then
ends (`modules.request_grant_minutes`, 15 by default, to answer). The answer is shown to the
person who asked only, filtered by what they can see.

**Assigned items are your own work for the person who assigned them.** Under that person's viewer
token (no sign-on) your module also reads the items they assigned while the job is open (a task's
conversation only when the job pulls in `task.thread`). Anyone else's view of them goes through
the grant token, capped at the person who handed them over. Under the grant token, too, a task's
conversation (`getThread`) only when the job pulls it in (`viewer_forbidden` otherwise).

**A wider registration waiting for review keeps your jobs working.** When Pente widens a job's
pulls or kinds, the owner reviews it (Modules, "Changes waiting for your review"); until they
accept, the job stays offered and assignable **as they accepted it**: its grants read with the
accepted pulls, and only the new pulls and kinds wait (it ends with its task if either definition
says so). A job new in your registration is offered only once accepted. A job keeps the
definition its assigner consented to for as long as it is open: accepting the widening later does
not widen it (a job given after the acceptance gets the new pulls). (Open jobs and sign-ons still
end at the widening, as before.)

**Events only for what you hold (from 1.8).** `task.changed`, `contact.changed` and
`email.captured` now reach your module only for a record it holds: one its accepted proposals
made, or an open assignment's or request's item. `email.deleted` and a contact archived or merged
still reach you for anything you hold or held (an ended job included), so you can delete what you
drew. A merge tells you the merged contact went (`contact.changed` merged, with `merged_into`);
its jobs end and the contact kept does not become yours to **read**: it is not your own work, so
reading it needs sign-on. Your module's **link** moves to it (ended), only so its later deletion
reaches you as a duty (see "Deleting what you hold"): links and duties, never reading. An event may still arrive just after
`assignment.ended` (it was on its way): ignore events for an assignment you closed. `role.changed`, `mailbox.disconnected`,
`module_roles.changed` and the switch and purge events are unchanged.

**Release note (1.8).** When an install moves to contract 1.8, Steward deletes, once per business,
the `task.changed`, `contact.changed`, `email.captured` and `email.deleted` events it had queued or
delivered for records your module held no link to: `listEvents` catch-up no longer replays the
business-wide past. A module that kept records from those events should treat them as stale.

**In the sandbox,** `steward trigger task.changed`, `contact.changed` and `email.captured` hand the
sample item they make to your module (you are the assigner; your module's first job for that kind,
else the job `steward_trigger`), so you hear `instruction.given` (when you list it) and the item's
event, exactly once.

**Testing.** The fake core: `assign(business, assigner, job, items, note)` and
`request(...)` give the assignment's id and its `instruction.given` to deliver;
`close(id)` / `end_assignment(id, reason)` (TypeScript `endAssignment`) give `assignment.ended`;
grant tokens work as the core's do (`set_job_pulls` / `setJobPulls` declares a job's pulls, so `getThread` under a grant answers only for a job that pulls `task.thread`); `record_event(...)` / `recordEvent(...)` narrows a record's
event as the core does (`None`/`null`: not sent); `report(id)` reads what you reported. The
conformance suite checks `assignment-grant` (the token reads its items only),
`ungranted-events` (an event for an item never handed is accepted and never read with a grant)
and `assignment-ended` (the token is not used after the end).

### Standing assignments (contract 1.10)

**An owner-approved rule that hands your module matching items as they arrive, as if assigned.**
The first kind of rule is a mailbox: every email that arrives in it from approval on. Two people
take part: the person who can see the mailbox (its owner: a mailbox's mail is theirs alone)
proposes it from the mailbox's settings page ("Hand its mail to <Module>"), and the business's
owner approves it; an owner who owns the mailbox does both. Your module needs an assignment job
that takes `email`, in the data manifest the owner accepted.

1. On approval you hear **`instruction.given`** with `standing: true` and no `items` (they arrive
   as they come). `getAssignment` answers `standing: true`, its `rule` (`{kind: "mailbox",
   mailbox}`), `standing_state` and `review_due_at`.
2. Each email arriving in the mailbox reaches you as **`email.captured`** with `assignment`: the
   standing assignment it arrived under. Claim its grant token (`claimAssignmentToken`, as for any
   assignment) and read the email with it. The token acts for the person who granted it, with
   their rights re-checked on every call, on the emails the rule handed over only: anything else
   is `viewer_forbidden`. It lasts `modules.grant_token_hours` or until the review date, whichever
   is first.
3. **The yearly review.** Approval lasts `modules.standing_review_days` (365 by default). Past
   `review_due_at` the standing assignment is `review_due`: nothing flows, and its token (and a new
   claim) is refused `viewer_required` until the owner approves it for another year. While the
   grantor has left, their role changed, the mailbox was disconnected, the module is no longer
   shown to their role, or the owner suspended it, it is `suspended`, likewise. (Hiding your module
   from a role, on the Modules page or by any other path, also ends that role's sign-ons and the
   jobs its people assigned: `assignment.ended` with `assigner_left`. Shown again, the owner can
   resume a standing assignment.) **Honour both**: when a token is refused, stop reading with it; do
   not retry in a loop. Mail resumes with the next `email.captured` once the owner acts.
4. It ends with **`assignment.ended`** (`closed`: the owner or the grantor ended it; `revoked`:
   the owner turned standing assignments or assignments off, or your registration widened;
   `module_off`: switched off with delete, quarantined or retired; a pause suspends it instead,
   and switching on again makes it active by itself): delete or re-point what you drew, as your
   manifest says. A standing assignment is never finished by the module: `finishAssignment`
   refuses one.

**Testing.** The fake core: `standing(business, grantor, job, mailbox)` gives its id and its
`instruction.given`; `arrive(id, email)` gives the `email.captured` naming it (while active);
`set_standing_state(id, "review_due" | "suspended" | "active")`. These are the Rust fake core's
only for now: the TypeScript one has no standing helpers yet. The conformance suite checks `standing-review-due`: once the
standing assignment is `review_due`, the module stops using its grant token.

### Grouped proposals (contract 1.10)

**Propose a set of changes the owner decides together.** `createProposalPlan` (Rust
`propose_plan`, TypeScript `proposePlan`) takes `{title, assignment?, proposals}`: a plain-text
title the owner reads, the assignment the plan works for (open, yours; with a grant token, the
grant's own), and 1 to `modules.plan_max_proposals` (25) proposals about one company, in the
order they are to be carried out. The plan is **checked all or nothing**: every proposal must
pass what `createProposal` checks (its kind in your registration and accepted manifest, its
payload, its sources ones the viewer or grant may see); one that would be refused refuses the
whole plan and nothing is queued.

The owner (or an admin) sees one plan page, unticks what they do not want and accepts once.
Steward first rejects the unticked proposals, then carries out the ticked ones in order and
**stops at the first that fails**: the plan is then `partly_decided` ("3 of 7 done; try
again", counted over the ticked proposals only: since SDK 1.13.0 the plan page says "N of M done"
of what the owner ticked and "K left out" for what they unticked, never counting a rejected one as
done; show your own progress the same way), the unticked ones are already rejected, what was done
stays done, and the owner tries again; a retry carries on and never makes a contact or a
task twice. **`proposal_plan.decided`** tells you each pass: one per Accept on a plan not yet
decided, `partly_decided` while items wait (also when the pass stopped at its first item, "0 of N
done"), and `decided` exactly once, when the last is decided; nothing for a pass on a decided plan.
`getProposalPlan` (Rust `proposal_plan`, TypeScript `proposalPlan`) answers the plan and each
proposal's status and result, exactly as `getProposal` does. **Cope with a plan partly applied**:
carry out what was accepted (for your own kinds), and wait for the rest; never assume a plan is
all or nothing once decided. Each proposal also answers `getProposal`.

**Tasks in a plan (since 1.29.0).** A plan of `task.create` proposals is how a module asks for
many tasks without a click per task: accepted once, every ticked task lands as a next action of
its assignee (section 8, "Ask for a task"), with the context, time and energy you gave or the
owner chose on the plan's page for that item; an unticked one makes nothing.

**Testing.** The fake core serves both operations, checked as the core checks them (from SDK
1.13.0 both fake cores take `createProposalPlan` with a grant token too, as the core does: checked
as the assigner's, its `assignment` the grant's own, another one `viewer_forbidden`);
`add_plan(business, title, proposals)` makes one as if you had proposed it, and
`decide_plan(id, accept, fail_at)` (TypeScript: `decidePlan` only; no `addPlan` yet: propose
the plan through the client) plays the owner as the core does: it rejects the unticked ones
first, then accepts the ticked ones in order, stopping before the first ticked item at or after
`fail_at`, and returns `proposal_plan.decided` (none for a plan already decided). The conformance suite checks
`plan-partly-applied`.

### Checking what your module receives (contract 1.10)

**`steward access check`** asks the sandbox what your module would receive, by the same decisions
the core takes on every call and every event:

    steward access check --as member --grant assignment:onboard_hire --item tsk_01h…

`--as` is the person's business role (owner, admin, member; default member); `--grant` what they
hold: `none` (a viewer token: your own work), `sign_on`, `assignment:<job>`, `request:<job>` or
`standing:<job>` (the grant covers the item); `--item` a task, contact or email id of your sandbox
business. It prints, for every operation of the contract, `allowed`, the refusal it would get
(`sign_on_required`, `viewer_forbidden`, `not_registered`, …) or "not checked" (it reads another
kind of item), and for every event whether it is delivered and why. `--json` prints the answer as
the API gives it (`GET /sandbox/api/modules/{slug}/access?role=&grant=&item=`). A grant the person
could not hold here (a job you do not have, assignments turned off) is said first, and the rest is
checked as holding none. The person's own rights (which records they see) then cap every read, as
always. Own work is judged for the person asked about (from SDK 1.12.2): `--as member` checks as
your business's real test member (their own work is theirs, not yours: an item you assigned is
not); `--as owner` checks as you (an item you assigned is your own work); `--as admin` checks as
another person, who assigned nothing. The answer names who was judged (`person`). `getThread`
follows the job's pulls, as the core does. A read the person judged could otherwise make of an
item they cannot see (another person's private task, say) answers `not_found`, as the real read
does; for another person, whose sharing it cannot know, the item is taken as one they can see.
It also says whether the person can open your module's pages in Steward (`pages`: `allowed`, with
`frame: true` when Steward's band is drawn above them, or the refusal: `not_found` for a role your
module is not shown to, `module_off` when the owner turned its pages off, `not_registered` when your
registration has no pages (Steward answers its own not found), `unavailable` for page mode
`framed`, which is not available yet (Steward shows "not available right now"), or the gate's own
refusal when your module is off here). Both fake cores'
`explain` answer `pages` too. To see it in the browser, view your sandbox as the test
member (section 10, "Testing as a member").

In tests, both fake cores answer the same question: `FakeCore::explain(business, role, grant,
item)` (TypeScript `explain(business, role, grant, {type, id})`), by the same rules; from SDK
1.12.2 also for a given person, `explain_as(business, role, viewer, grant, item)` (TypeScript
`explainAs(business, role, viewer, grant, {type, id})`, or `explain`'s optional fifth argument):
an item that person assigned is their own work, and `getThread` follows the job's pulls. Both SDKs
are tested against one shared set of cases (`contract/fixtures/explain-cases.json`) that the core's
own check answers too.

### Your data manifest (contract 1.9)

**Your registration says what your module does with Steward's data, and Steward holds it to
that.** From contract 1.9 a registration carries a `manifest` (contract `DataManifest`):

- `pulls`: every operation you list in `operations`, each with its `purpose` (1 to 200
  characters, in words an owner reads: "to read the new hire's contact details").
  `createDeletionReceipt` may be left out (it reads nothing).
- `events`: every event you list, each with its `purpose` (`module.enabled`, `module.disabled`,
  `business.purged`, `assignment.ended` and `records.erased` reach you anyway and may be left out).
- `jobs`: every job you declare, with what you do with its items.
- `stores`: what you keep in your own database (at most 50): `what`, `from_kinds` (the core record
  kinds it is drawn from: `contact`, `task`, `email`; empty for your own data only),
  `retention_days` (1 to 3650) and `on_grant_end` (`delete`: you delete it when the assignment it
  came from ends; `keep_derived`: you keep only what you worked out, never the content).
- `ai`: `uses` (exactly when you call `completeAi`), `purposes`, and `sends_content` (whether core
  records' content goes into a prompt).
- `returns`: every proposal kind you list, and `message` (when you call `createMessage`), `report`
  (`finishAssignment`, `answerRequest`) and `audit` (`createAudit`), each with its purpose.
- `never_touches`: what you promise never to touch: `personal_spaces`, `hr_restricted`,
  `health` (a HIPAA-ready module cannot promise `health`).
- `deletion_hours`: how many hours after a deletion event you have deleted and sent your receipt
  (1 to 720; see "Deleting what you hold" below).

The registration check holds the manifest to your lists: a listed item without a purpose, or a
purpose for something you do not list, is refused with what is wrong. A module that stores core
data (`from_kinds` not empty) lists `createDeletionReceipt`.

```json
"manifest": {
  "pulls": [
    {"operation": "getContact", "purpose": "to read the new hire's contact details"},
    {"operation": "listPeople", "purpose": "to find the hire's manager and buddy"},
    {"operation": "getAssignment", "purpose": "to read the work handed to it"},
    {"operation": "claimAssignmentToken", "purpose": "to read the hire it is handed"},
    {"operation": "finishAssignment", "purpose": "to say when onboarding is done"}
  ],
  "events": [{"kind": "instruction.given", "purpose": "to start onboarding a hire"}],
  "jobs": [{"key": "onboard_hire", "purpose": "builds the hire's checklist"}],
  "stores": [{"what": "Each new hire's onboarding checklist", "from_kinds": ["contact"],
              "retention_days": 365, "on_grant_end": "delete"}],
  "ai": {"uses": false, "purposes": [], "sends_content": false},
  "returns": [{"kind": "report", "purpose": "the onboarding status for HR"}],
  "never_touches": ["health", "personal_spaces"],
  "deletion_hours": 24
}
```

**The owner reads it before switching you on.** Switching a module on is Steward's consent page,
not a dialog: it shows your manifest in plain words (what you read and why, what you hear about,
what you keep and for how long, your AI, what you send back, what you never touch, how soon you
delete). Switching on accepts it for that business.

**Steward enforces it.** Each business keeps the manifest its owner accepted. A call, event, job
or proposal kind is allowed only when **both** your registration and that accepted manifest list
it; anything else is refused `not_registered` ("not in the data manifest the owner accepted"),
events outside it are not sent, and a read of a kind of record your accepted manifest does not
read is refused too.

**Changes.** A narrower registration (fewer operations, a shorter retention, faster deletion)
applies at once everywhere, keeping the words the owner accepted. A **wider** one waits in each
business: the owner sees "Changes waiting for your review" on the Modules page and accepts it on
the Review changes page; until then your module works within what was accepted there. Wider is
either:

- **access**: a new operation, event, job or proposal kind, a new `message` return (since 1.10:
  it lets you draft what is sent), or a job that takes more (another item kind, another pull,
  another mode). This also ends open sign-ons, assignments and standing assignments, as before;
- **a declaration**: data kept longer or from more kinds, `keep_derived` instead of `delete`, AI
  used or content sent, a new `report` or `audit` return, a promise withdrawn, slower deletion,
  or any purpose reworded. It waits for review but ends nothing. Meanwhile Steward holds you to the stricter of the two:
  the sooner `deletion_hours`, and `delete` on grant end where either says so.

**Reading whether a review waits (since 1.10).** `listBusinesses` answers, per business,
`review_needed` (a wider manifest waits for that owner) and `accepted_manifest_hash` (the
SHA-256 of the manifest they accepted, in Steward's canonical form). While a review waits,
what your new registration adds is refused `not_registered` there; those refusals never count
towards quarantine, but use what is new in a business only once `review_needed` is false. When
an owner accepts a manifest that keeps email or contact data, Steward turns `email.deleted` or
`contact.changed` back on there if they had been turned off: you always hear what to delete.

`ai.sends_content` is a declaration that review checks, not something the core can enforce:
`completeAi` takes your prompt parts as text, and the core cannot tell whether a part came from a
core record. Declare it truthfully.

**Your storage statement: `storage` (contract 1.13, SDK 1.15.0).** How you keep each business's
data apart (M4), whether you encrypt it per business (M35), and what you keep copies of (M5):

```json
"storage": {
  "per_business": "schema",
  "encrypted_per_business": true,
  "keeps_copies_of": [{"kind": "contact", "reason": "the checklist shows the hire's name offline"}]
}
```

- `per_business`, strongest first: `database` (one per business), `schema`, `row_key_with_rls`
  (a business key on every row that row-level security enforces) or `row_key` (a business key
  your own code checks).
- `keeps_copies_of`: each record kind (`contact`, `task`, `email`) whose text you keep, with a
  reason; only kinds one of your `stores` is drawn from. Empty when you keep ids only and read the
  record when you show it, which is what M5 asks.
- The owner reads it as one line at switch-on ("Keeps each business's data in its own database;
  keeps no copies of your contacts, tasks or mail"), and Pente's reviewer sees it on your
  submission. A weaker statement (a weaker `per_business`, encryption dropped, a kind added to
  `keeps_copies_of`, or the statement removed) waits for each owner's review like a wider
  manifest; the accepted one stands meanwhile. A first statement (for a module the owner
  accepted before 1.13, or after a statement was removed) is shown to the owner too when it
  keeps copies or uses `row_key`.
- Optional on the wire, but **a submission needs it wherever a manifest is required** (production
  by default). The conformance suite's `storage-statement` check reads it.

**Modules registered before 1.9** have the manifest their lists imply (every purpose "not stated",
storing nothing) and keep working. **Production approves only a registration with its manifest
(SDK 1.11.0 and later)**: a module approved before keeps working without one until its next
review (its next submission). Staging takes one without by default; Pente sets which targets
require it (the platform setting `modules.submissions_require_manifest`).

### The business's AI provider (B13, 2 Nov 2026)

A business may route Steward's AI to a provider it chose (Anthropic, an OpenAI-compatible
provider or AWS Bedrock); `completeAi` is unchanged and still goes through Steward's gateway, and
the consent page names the provider and its host.

### Outside AI services (1 Nov 2026; enforced by Steward from 1.17.0)

**A module may hand work to an AI service outside Steward**: an agent such as Grok Bot, an MCP
server, a vendor's workflow. Since 1.17.0 (contract 1.15.0) **Steward enforces the rules**: the
work goes through Steward's relay (`sendOutside`), and Steward checks where it goes, builds and
filters what leaves, holds the credential, counts it, records it and shows it to the owner. A
plain model call is not an outside service: use `completeAi` (Steward's AI gateway).

1. **Only what a person handed you.** `sendOutside` needs the job's grant token (an assignment, a
   request or a standing assignment). Every item you name must be one of that job's items: one
   that is not refuses the whole send (`viewer_forbidden`), nothing leaves and Steward audits it.
   Sends from your page with a person's fresh intent token need `intent_sends: true` on the
   service (turning it on is wider access the owner reviews) and Steward's
   `modules.outside_intent_sends`, which stays off until Pente reviews them.
2. **Steward builds what leaves, filtered.** You name the items (`{kind, id, fields}`) and give
   your instructions (at most 4,000 characters); you never send raw text of your own. Steward
   reads each item with the rights of the person who handed it and sends only these fields: a
   task's `title` and `description`, an email's `subject` and `body_text`, a contact's `name` and
   `title`. Every part goes through the outside filter: email addresses, phone numbers, card and
   account numbers (IBANs too), SSNs and the business's own contact details are replaced with
   markers (`[email removed]`, `[phone removed]`, `[card number removed]`,
   `[account number removed]`, `[SSN removed]`, `[contact detail removed]`). Names and dates are
   kept. Your optional `reference` is 1 to 100 letters, digits and `. _ : -` (anything else is
   `invalid`) and goes through the filter too. The message is `{send, task, parts: [{source,
   item, field, untrusted: true, text}], reference, reply_to}`; `reply_to` (callback services
   only) is an absolute URL on Steward.
3. **It comes back as a proposal.** A sync service's answer is in `sendOutside`'s `reply`, as
   untrusted text. Return the work as a proposal (or a plan item) citing the send in
   `outside_send` (a send of yours under the same job, answered; anything else is `invalid`).
   You may add `reported_cost_micro_usd` (0 to 100,000,000, only with `outside_send`): what the
   service cost, as you report it, shown to the owner and never billed. Steward fills
   `outside_service` and shows "Work from <service>, an AI outside
   Steward. Nobody has checked it." The service never acts in Steward.
4. **Say so in your manifest, with the endpoint and the chain.** Declare each service in
   `outside_services` (at most 5, names unique):

   ```json
   "outside_services": [{
     "name": "Grok Bot", "operator": "Cursor", "ai": true,
     "sends": "the task's text, with contact details taken out, to draft the work",
     "files": "none", "keeps": "no",
     "endpoint": "https://grok.example.com/v1/work", "answers": "sync", "credential": "cloudflare_access",
     "chain": {"models": ["xAI Grok"], "tools": ["Brave Search (web)"], "stores": "nothing",
               "trains": false, "declared_by": "Cursor, Inc.", "declared_at": "2026-11-01"}
   }]
   ```

   `endpoint` is `https://` on a public host name (at most 300 characters, the standard port).
   `chain` is what the service passes work on to, as its operator declares it; it is required
   with an endpoint. List `sendOutside` in your operations (and `outside.answered` in your events
   for `answers: callback`). On staging and production the host must be on Pente's approved list
   with that chain; each owner approves the chain for their business on the consent page. A new
   host or any change to the chain is wider access: sends pause, open jobs end once confirmed and
   your events wait until Pente re-reviews it and the owner re-approves it. A new or changed
   service otherwise waits for each owner's review as before (1.16.0 rules). Any change to
   `endpoint`, even only its path on the same host, also pauses sends to that service in each
   business until its owner accepts the new manifest (`sendOutside` is refused meanwhile); keep
   the endpoint stable.
5. **Steward holds the key.** The long-lived credential (a vendor API key, or a Cloudflare Access
   service token as `<client id>:<client secret>`) is set in Steward, never in your module:
   yours with `steward modules outside-key <slug> <service>` (the key on stdin) in the sandbox and
   by Pente on the admin page for staging and production; an owner may set their business's own,
   which wins there. Steward shows only who set it, when and its last four characters. For each
   send Steward mints a token for that job only (`Steward-Outside-Token`), short-lived. Each
   request also carries `Steward-Outside-Timestamp` and `Steward-Outside-Signature:
   v1=<hex hmac-sha256>` over `v1\n{timestamp}\n{send}\n{hex(sha256(body))}`, keyed with the
   SHA-256 of the credential Steward holds, so a service holding that credential can check the
   request came from Steward. A quick tunnel without a credential gets no signature. On the way
   back, the per-send token is what Steward checks: a callback answer needs that send's token,
   never a signature of the service's own.
6. **Answers come back as a conversation.** A callback service posts to the send's `reply_to`
   with that send's token: one answer (message 1, the final), or since 1.20.0 numbered messages
   (progress, questions for the person, versions, the final). Steward applies them in number
   order, ignores a repeated number, never takes one after the job ends (or above an applied
   final), and delivers each to you as `outside.answered` with its `n` and `kind`. Questions are
   the person's to answer, on Steward. Steward keeps none of the text after delivery.
   A send Steward never finished (it stopped while sending) ends `failed` after the send timeout
   and five minutes, and a message to it then gets `410`. Each network address may post at most
   120 messages a minute (`429` with `Retry-After` after that).
7. **Keep nothing extra.** Store only what your manifest lists, and delete the job's data when
   it ends (`on_grant_end: delete`; `keep_derived` only for what you worked out).
8. **Not for health data.** A HIPAA business sends nothing outside: Steward refuses
   `outside_services` with `hipaa_ready`, and refuses every send in a HIPAA business.
9. **Limits and cost.** 60 sends an hour per module per business, 64 KB out (after the filter,
   checked before anything leaves), 256 KB back, a 60 s wait (then `timed_out`). Sends count only
   against the send limit, never against your write limit. More: the owner may raise it for your module up to Steward's maximum (600
   an hour); above that the owner asks with "Need more? Ask Steward" on your module's Sent
   outside page. The service's cost is outside Steward's usage: say in your README who pays.
10. **Steward shows the owner what left.** Each send is recorded with metadata only: the items,
   the service and host, the size, the time, who handed it over and how it ended; never the text.
   Each item's history says "Sent to <service> by <module>, <time>, handed over by <person>";
   owners and admins see every send on the module's "Sent outside" page. The owner can turn one
   service, or all of them, off for their business; Pente can block a host or switch outside
   services off everywhere.

**Each member's own instance (`per_member`, from 1.18.0).** Some services run one instance per
person: each Grok Bot user, say, has a routine that gives them a webhook address and a key for
apps that send it work. Declare such a service with `per_member: true` (and `member_secret` for
what they paste). Then:

- Pente approves the service once, with its chain and the hosts members' instances may live on.
- Each member saves their own address and secret on Steward ("Your <service>", linked from the
  module's Sent outside page). Steward sends it a signed, harmless test (`{"test": true}`, with
  the `Steward-Outside-Test` header and the signature of rule 5 keyed with the member's secret);
  an instance that accepts the member's key with a 2xx passes (checking the signature is
  optional: an agent such as a Grok Bot routine cannot). For a member's instance the signature
  is keyed with the SHA-256 of the bare key: the pasted value with any leading `Bearer ` taken
  off, so `Bearer KEY` and `KEY` sign alike. Tests and secret saves are limited each hour (10
  per member, 100 per business, by default), and a failed test says only that it failed and a
  coarse reason. In the sandbox a member's instance is `steward:echo`, a quick tunnel, or on the
  host of your service's declared endpoint.
- The owner approves or refuses the exact address they saw; if it changed meanwhile, they look
  again. A refusal stands until the member changes the address. A member whose access is turned
  off, who is deprovisioned or who leaves loses their instance and secret at once. The owner then approves that exact address. Any change of address needs a
  new test and a new approval.
- A send under a person's job goes only to that person's approved instance, with their secret.
  Without one, `sendOutside` is refused `instance_required`: nothing is sent, and you must not
  reach the service another way.
- The secret is kept in Steward's secret store, never shown again (only its last four
  characters, to that member), and removed when they remove it, leave the business, or the
  business closes.

**Quick tunnels and the sandbox.** In the developer sandbox your module's endpoint may be a quick
tunnel (`*.trycloudflare.com`, synthetic data only): set it with `steward modules outside-host set
<slug> <service> <url>`; each change is logged. Steward's test service `steward:echo` answers with
exactly what would leave, after the filter. Staging and production never take a quick tunnel or
`steward:echo`, whoever asks; submitting one is refused: "Use a fixed hostname (a named Cloudflare
Tunnel, ideally behind Cloudflare Access) before submitting."

**Testing it.** Both test kits model `sendOutside` with the core's checks: `core.outsideSent`
(TypeScript) and `core.outside_sent()` (Rust) show the message Steward would send;
`partsOff`, `mintIntent`, `outsideSendsPerHour`, `channels` and `outsideAnswer` (Rust: `set_parts_off`, `mint_intent`, `set_outside_sends_per_hour`, `set_channels`, `set_outside_answer`)
set the rest. Conformance's `outside-through-steward` hands your module a job and checks that the
work for the declared service arrives through Steward (`sendOutside`) with the job's grant token
(it cannot prove that nothing else leaves your module: `no-direct-ai`'s source scan and Pente's
review cover that), and `outside-cited` that your proposal (or
plan item) then cites the send. `steward listen` prints `outside <service> <bytes> → <status>` for
each send in the sandbox. Both examples have the path, off by default:
`STEWARD_EXAMPLE_OUTSIDE_SERVICE=<name>`; `no-direct-ai` refuses a model provider SDK in
your manifests and any code naming a declared service's host.

### Letting an outside person in (guest keys) (contract 1.23.0)

Some work in your module is done *for* someone outside the business: a client who answers your
questions, reviews a draft and signs. They must not become a member of the business (they would see
its Home, Mail, Desk and people), and your module must not run its own login (a signature needs a
real identity). A **guest key** lets that person sign in with Steward into your part only.

1. **Your module asks.** `requestGuestKey` with the person's `email`, `name` (at most 80), a
   `label` approvers and the guest read (at most 80, e.g. "CarePlus USA"), your own `scope` (at
   most 64: your id for the part they may see, e.g. your tenant id) and an optional `expires_at`
   (at most a year). The answer is `{ id: "gky_…", status: "awaiting_approval", existing }`. A
   repeat for the same email and scope while one is waiting, active or suspended answers that key
   (`existing: true`). It grants nothing.
2. **The business approves.** The request waits in the business's Approvals for an owner or admin
   (the business decides which: owners and admins by default), with what a guest sees (your
   manifest's `guests` line). Approved, Steward invites the person from the business's sender. You
   hear `guest.accepted` at their first sign-in.

   **How a guest gets in (B33, AJ 9 Nov 2026).** Your site signs people in on Steward's sign-in
   page, a password and a code, so a guest has both, like a member. The first time, the
   invitation's link (it works once, for 14 days, only for that address) signs them in to Steward
   for the set-up only: they choose a password, then set up an authenticator app (one code each
   time), then sign in with the code and land on Your apps; "Open" brings them to your site,
   already signed in. Nothing else opens before both are set. Next time they sign in on Steward's
   page with their email, password and a code. "Email me a sign-in link" also works for a guest
   whose key is live, and the link still leads to the password and code (it never replaces the
   code); a suspended, revoked or expired key gets no link. Nothing changes for your module: the
   sign-in check, `guest.accepted` and `guest.ended` are as before.
3. **The guest signs in to your site.** The sign-in check names the business with
   `role: "guest"` and `guest: { key_id, scope, label }`. Show them only your own pages at
   **exactly** that scope (compare the string as it is: no trimming or case folding;
   `maySeeScope` / `may_see_scope` does it), and nothing of the business itself. Every call with
   their viewer token is `403 guest_not_allowed`: a guest never reads the business's email, tasks,
   contacts, directory or calendar. A page at another scope answers a refusal (a 401 or 403 with
   `data-steward-refused`, or a redirect to sign-in), as conformance `guest-scope` checks. Take
   the scope **only** from the sign-in check (`guest.scope`), never from the address: Steward's
   "Open" sends the guest to your site with `?business=…&scope=…` as a hint for where to land,
   and anyone can edit a query string.
4. **It ends.** You revoke (`revokeGuestKey`), an owner revokes on the module's Guests page, it
   expires, the module is switched off (pause, delete, quarantine) or retired, the business turns
   HIPAA on without Pente's allowance, or the person joins the business (`became_member`: they
   sign in as a member from then on): Steward refuses the guest at once and sends `guest.ended`
   with the reason. End their sessions then (`StewardSessions.endGuest(business,
   key)` / `end_guest`; the receivers call it when you hand them your sessions). A site that
   hears no events still learns of it at the next renewal (within one access-token life, 5
   minutes): renew as section "Switching off ends sessions" says. A pause suspends the key
   (`reason: "paused"`); it comes back when the module is switched on again, unless it expired
   meanwhile.

**Declare it.** List `requestGuestKey` (and `listGuestKeys`, `revokeGuestKey` if you call them)
in operations and pulls, `guest.accepted` and `guest.ended` in events, and say what a guest sees in
the data manifest's `guests` line (one plain line, 1 to 200 characters). Guest keys are for linked
modules. Without the line: `422 guests_not_registered`. Steward's words (the `steward` command and
`guestsNeeded` / `manifest::guests_needed` say them first): "A module that calls requestGuestKey
says what a guest sees in its data manifest (guests), one plain line of 1 to 200 characters.",
"Guest keys are for linked modules: set page_mode linked." and "A data manifest that declares
guests lists requestGuestKey among its operations."

**Refusals.** `guest_is_member` (the email belongs to a member of the business: give them a role
instead), `invalid_email`, `hipaa_refused` (a HIPAA business, unless Pente cleared your module:
a linked module runs in a HIPAA business only once Pente has switched on "May run in HIPAA
businesses" for it, with a BAA with you, and guest keys there also need Pente's allowance for
them), `rate_limited` (more than 50 requests a day per business), `cap_reached` (the
business's active-key limit, 500 by default).

**In the sandbox** `steward modules guests request <slug> --email … --name … --label … --scope …
--auto-approve` approves the key at once (the sandbox only: everywhere else an owner or admin
approves); `steward modules guests list <slug>` and `steward modules guests revoke <slug> <gky_ id>`.

### Showing a guest who helps them (contract 1.25.0)

A guest reads no one in the business, and your module must not show them names it read on a
member's page (people are read when shown, never kept). To show a guest who works on their
workspace ("Your builder: Bob Builder"), **name the helpers for their scope** and let Steward
show them.

1. **Name them.** `setScopeHelpers(business, scope, { helpers: ["usr_…"], role_words: { "usr_…":
   "Builder" } })` (Rust `set_scope_helpers` with a `ScopeHelpersRequest`), with the service token
   alone. `scope` is the same string as the guest keys' `scope`. At most 20 people, each an active
   member of the business whose role your module is shown to (no module role is needed); use the
   person ids Steward gave you (the sign-in check's `person`, `listPeople`). Role words are a few
   plain words a guest reads (at most 40 characters). The call replaces the scope's list (an
   empty list clears it); repeating it changes nothing. Anyone else makes the whole call fail with
   `422 not_a_helper`, naming each person and why (`not_a_member`, `not_shown`), and nothing
   changes. `listScopeHelpers(business, scope)` reads the list back.
2. **Show them.** Steward keeps person ids only and reads names when the guest asks. The guest's
   entry in the sign-in check carries `helpers: [{ name, role_words? }]` for their key's scope
   (`helpersIn(signedIn, business)` / `SignedIn::helpers_in`), and `listPeople` with the guest's
   token answers `{ people: [], helpers: [...] }`. Show them from there on each page, as you show
   members' names. There is no id and no email, and nobody else.
3. **It stays current.** A helper taken off the list, who leaves the business or whose role is
   taken out of Shown to is gone from the next `listPeople` and the next sign-in check or
   renewal (within one access-token life). While the business's owner turns "Show helpers' names
   to guests" off, `name` is `null`: show the role words then.

**Declare it.** List `setScopeHelpers` (and `listScopeHelpers` if you call it) in operations and
pulls. A guest key is not needed to name helpers, but nobody sees them without one.

**In the sandbox** `steward modules helpers set <slug> <scope> usr_…=Builder usr_…` and
`steward modules helpers list <slug> <scope>`.

Conformance `guest-scope` checks it: a guest's page never shows another scope's helper; a module
that calls `setScopeHelpers` shows the guest their own; one taken off the list is gone once the
session renews. `privacy` allows a guest to see their own scope's helpers' names and no others.

### Telling a guest something (contract 1.25.0)

`notifyGuest` is `notifyMember` for your guests: system mail, delivered at once with no approval,
to one guest key.

```ts
await client.notifyGuest(business, keyId, {
  title: "Your plan is ready",       // plain text, at most 80 characters
  body: "Have a look when you can.",  // plain text, at most 500, no markup
  link: "/plan",                       // a path on your own site, at that key's scope
  kind: "action_needed",               // or "info"; action_needed when left out
  key: "plan.ready",                   // optional: the same key within 24 hours replaces it
});
```

Rust: `client.notify_guest(business, key_id, &notice)` with a `GuestNoticeRequest`. The service
token alone.

- **Who it reaches.** Only an active guest key of your module in that business. Any other key
  (unknown, waiting, refused, paused, revoked, ended, expired, another module's or another
  business's) is `422 not_a_guest_here`, the same answer for each so the reply never says which:
  stop telling that guest things. A key paused when you send gets nothing, and nothing waits for
  it: send again after it comes back if it still matters.
- **What it says.** A plain title and body, no markup and no record content (and, in a HIPAA
  business, no health information: notices there need Pente's allowance, as `notifyMember`'s).
  `link` is a path on your own site; Steward builds the address.
- **Delivery.** Steward shows it on the guest's Your apps and emails it from the business's
  system address: `email: "sent"`. A guest who turned these emails off (Your sign-in) still sees
  it on Your apps: `email: "off"`. `email: "not_allowed"` means no email for this one (a repeat of
  one already emailed, or the business cannot send system mail now).
- **Repeats.** The same `key` to the same guest within 24 hours replaces the notice; with the same
  words it is the same notice (the same `id`, no second email). Without a `key`, the same words
  within 24 hours are the same notice.
- **Limits.** B22's limit per module and business (shared with `notifyMember`), plus a cap per
  guest per day (10 by default): over it, `429 rate_limited` with Retry-After, and nothing is
  queued.

**Declare it.** List `notifyGuest` in operations and pulls, and say why the module tells its
guests things in the data manifest's `guest_notices` line (one plain line of 1 to 200
characters), alongside `guests`. Without an accepted line: `422 notices_not_registered`. Steward's
words (`guestNoticesNeeded` / `manifest::guest_notices_needed` and the `steward` command say them
first): "A module that calls notifyGuest says why it tells its guests things in its data manifest
(guest_notices), one plain line of 1 to 200 characters." and "A data manifest that declares
guest_notices also declares guests and lists notifyGuest among its operations." Adding the line
is wider access each owner reviews.

**In the sandbox** `steward modules notify-guest <slug> <gky_ id> --title … --body … [--link …]
[--key …] [--kind action_needed|info]`.
### Your pages in Steward's Apps panel (contract 1.31.0)

Steward's **Apps** page is laid out like Mail (AJ, 11 Nov 2026). The left panel lists every app a
person may use now, one group per app and business ("HR Onboarding · Pente") with its state line
("1 item handed to it", "Signed on until 3:40 pm"). A group opens to its pages:

- **Overview** (Steward's): what your module does (your registration's summary), what was handed
  to it, its Board template and channel, and the main action: Open your first page.
- **Handed to it** (Steward's): the handoffs to your module, the same rows as the person's Waiting
  for, with **Close the handoff** once every step is done. Name it with a `handed` page.
- **Your pages**, in your order, each drawn on the right inside Steward's frame exactly as
  `/m/{slug}/{business}/{path}` draws it today.

List them in your data manifest:

```json
"pages": [
  { "label": "Hires", "handed": true },
  { "label": "Checklists", "path": "checklists" },
  { "label": "Calendar", "path": "calendar" },
  { "label": "Templates", "path": "templates" }
]
```

- At most 8 pages; each `label` 1 to 24 plain characters, unique; each `path` one of your own pages
  (no leading `/`, no `..`, no query). One `handed` page at most, with no path.
- It is navigation only: it gives no access, it is never wider access, and changing it needs no
  owner review.
- Steward draws only its own counts beside them (the handoffs to your module, a handoff's steps
  from the tasks your plan made). It never asks your module for a count while drawing a page, so
  do not build one for it.
- A linked module (page mode C) opens on its own site: Apps shows its Overview with
  **Open <app> ↗** in a new tab, and does not draw its `pages`.
- `manifest::pages_needed` (Rust) and `pagesNeeded` (TypeScript) say what is wrong in Steward's
  words; `steward modules register` refuses the same.

### Your dates on Steward's Calendar (contract 1.33.0)

Some work handed to your module has dates the person who handed it wants to see: a new hire
starts on Monday, a first review is due in two weeks. Report them while the assignment is open and
Steward shows them on that person's **Calendar** ("Test Hire starts", Mon 16 Nov), beside the
date the handoff itself ends ("Handoff ends").

Send them under the assignment's grant token:

```
POST /api/module/v1/{business}/assignments/{id}/report      X-Steward-Grant: sgt_…
{ "dates": [ { "label": "starts", "on": "2026-11-16" },
             { "label": "first review", "on": "2026-11-30" } ] }
```

Rust: `client.report_assignment(business, id, &StepReport::dates([("starts", "2026-11-16")])?, &grant)`.
TypeScript: `client.reportAssignment(business, id, grant, stepReport([{ label: "starts", on: "2026-11-16" }]))`.
The answer is the assignment; it stays open (finish it with `finishAssignment` as before).

- **What to send.** At most **4** dates. Each `label` is plain words, 1 to 40 characters (trimmed;
  no `<` or `>`), read after the item's title ("Test Hire starts"), so keep it short and
  lower-case. Each `on` is a real day, `YYYY-MM-DD`. Anything else is `invalid`, and nothing
  changes.
- **The latest report wins.** Each report replaces the dates you reported before. Send
  `{"dates": []}` (`StepReport::clear()`, `stepReport([])`) to clear them; a report without
  `dates` leaves them as they are.
- **Only while the handoff is open.** Steward shows your dates only while the assignment is open
  and the person may use your module now (switched on, not quarantined, shown to their role). Once
  it is closed, finished, expires, or your module is paused or switched off, they are gone from
  the Calendar; a report then is refused (`viewer_required`: the grant token died with the
  assignment). A request has no dates (`invalid`).
- **In a HIPAA business** Steward does not keep your label: the date shows as "<App> date"
  (e.g. "HR Onboarding date"), with no item words.
- **Steward never asks you for a date while drawing a page.** It draws only what you reported, so
  report when your dates change, not on a timer.
- Your manifest's `report` return covers it: a module that lists `reportAssignment` says why in
  `returns` (kind `report`), as for `finishAssignment`.

### Keeping signed agreements (records) (contract 1.27.0)

Some of your module's work ends in a signature: a client signs a scope, accepts finished work or
agrees to a change order. The business needs that signed copy for years (billing disputes, audits,
legal questions), and it must survive your module: switched off with delete, removed, or your own
tenant for that client ending. So every signature also files a **sealed copy** with Steward, in the
business's **records store**: kept for the kind's `keep_years`, never changed or deleted by anyone
(the store is write-once, S3 Object Lock in compliance mode), and read only by the business's
**Records keepers** in Steward. Your module files and never reads back: there is no read, list,
update or delete operation.

1. **Declare the kinds.** The data manifest's `records` line lists each kind you file:
   `{ "kind": "signed_scope", "what": "The scope a client signed", "keep_years": 7 }` (`kind` 1 to
   40 lower-case letters, digits or `_`, unique, at most 20 kinds; `what` one plain line of 1 to
   200 characters; `keep_years` 1 to 10). List `fileRecord` among your operations; the records
   line is its purpose, so it needs no pulls entry. Owners read it before switching your module
   on: "<App> files a sealed copy of signed agreements with your business. Kept 7 years; nobody can
   change or delete them." Adding a kind, or keeping one longer, waits for each owner's review.
   Steward's words when it is missing (`records_needed` / `recordsNeeded` and the `steward`
   command say them first): "A module that calls fileRecord lists the kinds it files in its data
   manifest (records), each with keep_years from 1 to 10."
2. **File at the signature.** `fileRecord` with the service token alone (a viewer or grant token
   is `viewer_forbidden`), multipart: `record` (JSON: `kind`, `title`, `signed_by` (each `name`,
   and `email`, `role`, `user` (the Steward person id) when you know them), `signed_at`, `version`,
   `lines` (what was agreed, at most 500), `scope` (your workspace id, as for guest keys), `about`
   (who it is about, as keepers search it), `external_id`) and `document` (the PDF of exactly what
   was signed, at most 20 MB). Use `StewardRecords.file` (Rust `StewardRecords::file`): it checks
   the PDF first. The answer: `201 { id: "rec_…", sha256, filed_at, keep_until }`.
3. **Retry safely.** `external_id` is your own id for the signature, never reused (e.g.
   `pentesites:<signature id>`). A repeat with the same id and the same PDF answers the same record
   (`200`, `existing: true`), never a second copy, so a queue that retries after a 503 or a lost
   answer is safe; render the PDF the same way each time (byte-identical). Another PDF under a filed
   id is `409 record_differs`: the first copy stays as it was; file a new version under a new id.
4. **Dates.** `keep_until` counts from `filed_at`, Steward's clock, not from `signed_at`.
   `signed_at` may be in the past (copies you queued for weeks are fine), never more than a minute
   in the future (`invalid`).

**Refusals.** `records_not_declared` (the kind is not in your `records` line, or the owner has not
accepted it yet), `invalid_document` (not a PDF Steward can read), `too_large` (over 20 MB),
`record_differs`, `rate_limited` (1,000 a day per business), `hipaa_refused`: in a HIPAA business
only a module Pente cleared ("May run in HIPAA businesses") files, and only kinds whose line says
`"no_health_information": true` (the PDF carries no health information).

**What keepers see.** Records keepers (owners make them in Members; owners are not keepers by
default) find records by about, kind, signer or date and download the signed copy through a
5-minute link; every view and download is audited. Nobody else reads them: not members or admins,
not your module, not guests or partners. A legal hold keeps a record past `keep_until`.

**In the sandbox** the store keeps records 1 day, marked as a sandbox store, and the **Records**
tile shows what was filed. `steward records file <slug> --pdf signed.pdf --record record.json`
files one as your module would. Conformance `records-filed` (required when you declare `records`)
makes a test signature (`POST <--records-sign-path>?business=<id>`, default
`/steward/test-signature`, answering `{"signature": "<id>"}`, with the PDF at
`<path>/<id>.pdf`), fails your first `fileRecord` with a 503 after storing it, and checks exactly
one record with the PDF's sha256 and that you never ask to read a record back.

### Partners (contract 1.24.0)

A business that does its own work in Steward sometimes needs another business's staff to help:
Pente's people setting up, fixing or training on a module the business switched on. They must not
become members (they would see its Home, Mail, Desk and people). The business's **owner** adds a
partner business (one a platform admin marked "may act as a partner"), picks the modules it may
help with, and approves each person the partner nominates. Nobody gets in on the partner's say-so
alone, and partner people are not seats.

How a partner person reaches your module:

1. **They sign in to your site with Steward.** The sign-in check names the business they help with
   `role: "partner"`, `partner: { business, grant_id }` and `module_roles`. `partner.business` is
   **their own** business (e.g. Pente), not the one they help; `grant_id` is the owner's grant.
   `partnerIn(signedIn, business)` / `SignedIn::partner_in(business)` gives you the `partner`; a
   member gets `null` / `None`. The module is listed for them only while the owner shows it to the
   role key `partner` (the grant does that for its modules) and the grant names it.
2. **Treat them by their module roles, never as a member.** What a member sees because they are a
   member, a partner person does not: show them the pages and content their `module_roles` allow
   (`rolesIn` / `roles_in`, `hasRole` / `has_role`), and give them nothing for having signed in.
   `isMemberOf` / `SignedIn::is_member_of` is false for them (and for a guest). Never compare
   `role` with "member" by hand: a newer role must not fall through to a member's view.
3. **They read nothing of the business through you.** Their viewer token is
   `403 partner_not_allowed` on every call but `listModuleRoles`, `createAudit` and `getSettings`
   (`isPartnerNotAllowed` / `CoreError::is_partner_not_allowed`): no email, tasks, threads,
   contacts, directory, calendar, AI, proposals, messages, notices or sign-on. Your page must
   still answer (your own records, by their roles), never fail because of it. Never read for them
   with your service token what their token may not read. Sign-on and assignments are not for
   partner people.
4. **It ends.** The owner revokes one person or the whole partner, the partner leaves, the grant's
   end date passes, the business turns HIPAA on (or the partner's health clearance is withdrawn),
   or the person leaves the partner business: Steward refuses them at once and sends
   `partner.ended` with `grant_id`, `reason` (`revoked`, `left`, `expired`, `hipaa`,
   `not_a_member`) and `person` (left out when the whole grant ended: every person of it). End
   their sessions then (`StewardSessions.endPartner(business, grantId, person)` /
   `end_partner(business, grant_id, person)`; the receivers call it when you hand them your
   sessions). A site that hears no events still learns of it at the next renewal (within one
   access-token life): renew as section 6, "Switching off ends sessions", says.

**Declare it, or partners never reach you.** A module offers partner access only by saying so:
its data manifest's `partners` line says what a partner person sees and does (one plain line, 1 to
200 characters, for example `"partners": "Your partner's staff set up and fix your shelf layouts
with the Stocker role; they never see your records."`), and its registration lists the event
`partner.ended` (with its data manifest entry) so it can end that person's sessions at once. An
owner can grant a partner only a module that declares both; Steward offers no other, and a grant
stops letting anyone in if a later version drops the declaration. A module that does not declare
it is never granted to a partner, and nothing changes for it. Steward refuses a registration with
a `partners` line and no `partner.ended`: "A data manifest that declares partners registers the
event partner.ended (and ends that person's sessions on it)."; and one whose line is missing (with
`partner.ended` registered), blank, too long or not plain: "A module that offers partner access says
what a partner person sees and does in its data manifest (partners), one plain line of 1 to 200
characters." The SDKs check it first (`manifest::partners_needed` / `partnersNeeded`, part of
`manifest::problems` / `manifestProblems`; `declares_partners` / `declaresPartners` says whether a
registration offers it), and so does the `steward` command before it sends a registration.
Partner access is for linked modules: a plain page shows inside Steward, which a partner person
never reaches. Adding `partners` to an approved module is a change its owners review.

**Use SDK 1.26.0 or later before you declare it.** `maySeeScope` / `SignedIn::may_see_scope` says
yes only to owner, admin and member (and a guest at exactly their key's scope); it refuses role
`partner` and any role the SDK does not know. SDK 1.25 and older said yes to every role but guest,
so a site built on them gives a partner person a member's view. Anywhere you judge a role
yourself, refuse a role you do not know; never let it fall through to a member's view.

**Shown to.** The owner's Shown to for your module includes the role key `partner` while a grant
names it. Taking `partner` out of Shown to refuses partner people at the sign-in check and every
renewal at once, but sends no event, as for members: a session already open on your site lasts
until its next renewal (within one access-token life). Renew as section 6 says.

Conformance **`partner-view`** (required for a module whose data manifest declares `partners`;
reported as not applying for any other) signs in two partner people, one holding your module role
(`--role-key`, `reviewer` by default) and one with none, beside a member holding it: the first must
be shown your page (with the role's `data-steward-role` content when the member sees it), the second
never the role's content, and once the first person's access ends they must be refused (at once on
`partner.ended` when you have an event address, by the first request after the access token expires
in any case) while the member stays.

**In tests** the fake cores let a partner person in once the data manifest you set declares
`partners` and the module registers `partner.ended` (`set_manifest` / `core.manifest`; the events
from `set_events` / `core.registeredEvents`, or the manifest's events when not set), as Steward
grants: Rust `core.partner(host, partner_business, person, &["role"])` returns `Ok(grant_id)`, or
`Err` with Steward's words; `core.revoke_partner(module_url, grant_id, Some(person))` ends it and
delivers `partner.ended`; `core.end_partner(grant_id, person)` ends it in Steward only. TypeScript
`core.partner(host, partnerBusiness, person, ["role"])` returns the grant id or throws with
Steward's words; `core.revokePartner(url, grantId, person)`, `core.endPartner(grantId, person)`.
Drop the declaration from the manifest and the sign-in check stops listing the host for them.

### Posting on the board (contract 1.28.0)

The board is Steward's shared channels where a business's people, its modules and Steward's own
agents post. A post is **information, never a command** (M33): nothing acts because of one, and
you must not either.

- **Your channels.** Every module has its own channel, `module.<your slug>`. A case channel,
  `case.<record id>`, is open to you only for a record you hold. A department's channel,
  `department.<handle>`, is open only when the owner placed you in that department or named it for
  you. The business channel is for people only.
- **Your template.** The owner picks what you may do, as a template: **Reporter** (the default:
  status, `update`, and `done`, in your own channel and your own department), **Collaborator**
  (questions, answers, status and handoffs, in your channel, the cases you hold, paired modules'
  channels and the departments the owner names) or **Silent**. Say which you ask for, and why, in
  your registration: `"board": {"template": "reporter", "why": "Posts stock status"}`. The owner's
  choice wins. A module never posts `decision_needed`.
- **Sign every post.** `createBoardPost` needs your service token **and** your own signature: the
  `Steward-*` headers (the scheme Steward signs events with) over the method, the signed path
  (`/api/module/v1/{business}/board/posts`) and the body, with a fresh single-use number. A missing,
  wrong, expired or replayed signature is `unauthenticated`, and counts towards quarantine. The
  SDKs do it for you: Rust `client.board_post_signed(business, &req, &key, &module_id)`,
  TypeScript `client.boardPostSigned(business, req, key, moduleId)`.
- **Sources.** Up to 10 records you hold. **The joining rule:** every reader of the channel must be
  able to see every source, or the post is refused `joining_rule`.
- **Limits.** 1 to 4,000 characters; posts an hour (`rate_limited`); and the **repeat limit**: too
  many posts in a row between modules and agents in one channel without a person is refused
  `loop_limit`, and a person is asked to take over. Wait for a person's post.
- **Mentions.** `board.mention` carries ids only (`business`, `channel`, `post`, `sender`). Read the
  post with `getBoardPost` (Rust `client.read_mention(&m)`, TypeScript `client.readMention(m)`),
  under your own rights: a post you may not read now is `not_found`. Refuse an unsigned, expired
  or replayed delivery as you do every event.
- **Try it.** In the sandbox: `steward board post --module <slug> --channel module.<slug> --text
  "Synced 4 orders"`. The fake core in both SDKs accepts signed posts and serves `getBoardPost`
  (`core.board_posts()`, `core.add_board_post(…)`, `core.board_mention(…)`).
- **Conformance** (1.29.0): `board-signed`, `board-replay`, `board-own-channel`,
  `board-mention-ids-only` and `board-no-act` are required when your registration lists
  `createBoardPost` or `board.mention`.

### Departments (contract 1.28.0)

A business's owner groups its people into **departments**: a team with a lead and members. Each
department has its own channel, `department.<handle>`, read only by its lead and members (a person
removed stops reading it at once). `@<handle>` in a post reaches the department's lead (and the
agents in it). HR and Legal departments are skipped by Steward's Monitor unless the owner turns it
on.

For your module:

- The owner may place your module in one department ("its own") and, with the Collaborator
  template, name others. Only those channels are yours: Reporter posts status and done in its own
  department; Collaborator may post and hear mentions in its own and the named ones.
- A department's handle is never your module's slug in a business: Steward refuses a clash, and
  won't switch your module on until one is renamed.
- The joining rule counts the department's people: cite only records every one of them may see.

### Telling a member something (contract 1.22.0)

Two operations write to people, and they are not the same:

- **`createMessage` is for outside contacts, and only drafts.** It puts a message to a contact's
  channel in the approval queue; nothing is sent until a person approves it (P8).
- **`notifyMember` is for the business's own people, and is delivered.** It is system mail, like
  an invitation or a sign-in link: Steward shows it on the member's Home ("From your apps") and
  emails it to them, at once, with no approval. It can never reach an outside contact.

Use `notifyMember` when something in your module waits on a member: "Your turn", "Sign now",
"Stuck". Address it to one member, by the person id Steward gave you for them (`usr_…`: the sign-in
check's `person`, a page request's `viewer`, `listModuleRoles`), or to every owner:

```ts
await client.notifyMember(business, {
  to: { member: person },              // or { role: "owners" }
  title: "Your turn on the roof job",  // plain text, at most 80 characters
  body: "The roof job is ready for you.", // plain text, at most 500, no markup
  link: "/jobs/42",                    // a path on your own site; Steward builds the address
  kind: "action_needed",               // or "info"
  key: "job:42",                       // the same key replaces it while it is open
});
```

```rust
let mut n = Notice::action_needed(NoticeFor::Member(person), "Your turn on the roof job", "The roof job is ready for you.");
n.link = Some("/jobs/42");
n.key = Some("job:42");
client.notify_member(business, &n, None).await?;
```

- **Who can be reached.** Only a current member of the business who can use your module there
  (it is switched on and shown to their role). Anyone else is `422 not_a_member_here`, the same
  answer whether the person does not exist, left, or cannot use your module. You never learn an
  email address.
- **What the member sees.** On their Home in Steward: your module's name, the title, the body,
  when, and Open (your own site, at the path you gave; for plain pages, that page in Steward).
  They mark it done. An `action_needed` notice stays until it is marked done or replaced; an
  `info` one leaves the list after 7 days. By email: subject "<Module>: <title>", the body, Open,
  from the business's own address to their sign-in address.
- **Their choice.** Each member chooses per module: In Steward and by email (the default), In
  Steward only (`email: "not_allowed"`), or Off (`email: "off"`, `delivered_in_app: false`, and
  nothing is kept). Respect it: never work around Off.
- **The answer.** `{ id, delivered_in_app, email }`. `email` is `sent`, `queued` (past 20 emails
  a day to that person from your module, in the business's own time zone: it is in Steward now
  and comes in one email the next morning), `off` or `not_allowed`. To owners, it says what happened for at least one of them.
- **Limits.** At most 200 notices an hour per business (`429 rate_limited`, wait for
  `Retry-After`). Use `key` for a notice you may send again (a job's state), so the member sees
  one line, not many.
- **Declare it.** Put `notifyMember` in your operations and pulls, and say why in your data
  manifest's `notices` line (1 to 200 characters, plain words), for example `"notices": "Tells the
  owner and lead builder when a job waits on them"`. Owners read it as "Can send notices to people
  in this business: <your line>". A registration whose manifest lists `notifyMember` without
  `notices` is refused with "it calls notifyMember: say why it notifies members in its data
  manifest's notices, one plain line (...)" at `steward modules register`, `update` and `submit`
  (the command checks first). Without a manifest at all, every notice is `422
  notices_not_registered`.
  Conformance's `notices-declared` checks it.
- **Plain words and links.** The title and body are plain text: no `<` or `>`, no control
  characters, and no characters that reorder or hide text (bidi controls, zero-width spaces).
  The link is a path on your own site; a `.` or `..` segment (also encoded as `%2e`) or an
  encoded slash or backslash (`%2f`, `%5c`) is refused `invalid`. `noticeProblem` /
  `manifest::notice_problem` say Steward's words before you send.
- **Keys and email.** A notice with the same `key` replaces the earlier one on the member's list
  while that one is open, however old it is (since 1.30.0; it was 24 hours), and it is emailed
  again (it counts towards the day's 20). Once the member marked it done, or you withdrew it, the
  same key makes a new notice. Send a keyed notice when something really changed, not on every
  check. To take one back, see "Taking a notice back" below.
- **Where the email comes from.** Always from the business's own company address (Steward's
  system sender), never from a person's mailbox. A business whose company address cannot send
  gets the notice in Steward only (`email: "not_allowed"`); its owner sees "Notice emails can't be
  sent: this business has no company address that can send. Notices still show in Steward." on
  the Modules page, and members on "Notices from your apps".
- **Health information.** In a HIPAA business a notice is refused `hipaa_refused` unless Pente
  allowed your module's notices there. Even then, the title and body are plain words about the
  business's work, never record content: "A form waits on you", never a patient's name or
  details. This holds in every business.
- **Try it.** `steward modules notify <slug> --to owners --title "Sign now" --body "The contract
  waits on you."` sends one in your sandbox business; open Steward's Home to see it.

### Reporting lines and My team (contract 1.30.0)

Steward keeps who reports to whom as **dated lines**: a manager, the person who reports to them,
the first day the line holds (`valid_from`) and, once it ended, the first day it no longer holds
(`valid_to`). A person has at most one manager on any day, and the lines never make a loop. Owners
and admins change them in Steward (Team and access, Lines); you only read them.

```ts
const today = new Date().toISOString().slice(0, 10);
const lines = await client.reportingLinesOn(business, today);        // every page, that day
const team = below(lines, viewer);                                   // your own walk, any depth
```

```rust
let lines = client.reporting_lines_on(business, &today).await?;
```

- With `as_of`, you get the lines that hold that day; without it, every line, history included.
  Each answer is a page: pass `next_cursor` back as `cursor` (the helpers above read every page).
- A manager's team is everyone below them on that day, at any depth: walk the lines yourself.
  Someone is a manager on a day when someone reports to them that day.
- People are the same ids `listPeople` gives you (`usr_…`). Lines carry no names: read names with
  `listPeople` when you show them, never keep them.
- `reporting_line.changed` (`line`, `manager`, `report`, `valid_from`, `valid_to`, `change`:
  `started`, `ended` or `corrected`) tells you when a line changes. Read the lines again, or apply
  it.
- Declare `listReportingLines` in your operations and pulls (for example "Shows each manager their
  team"), and the event in your events, as for any operation.

### Projects and key prefixes (contract 1.30.0)

A Steward project shared with the company is the business's project. `listProjects` and
`getProject` give you each one's id (a task id, `tsk_…`), name, `key_prefix`, owner, `client`
and `archived_at` (when it was done or dropped). A private project is never listed, and
`getProject` answers it `not_found`, as for one that does not exist.

- **A key prefix** is 2 to 10 capitals and digits, a capital first (`POR`). It is set once, never
  changed, and never used again in the business, even after the project is deleted. Two
  businesses may use the same prefix. Keys are yours: Steward keeps no number. Number your
  records `POR-1`, `POR-2`, …, keep your own highest number per prefix, and never give a number
  twice, also after you delete data.
- A project without a prefix may get one later ("Give it a key prefix" on its page): you hear
  `project.changed` with `change: "prefix_set"`.
- `project.changed` (`project`, `change`: `created`, `prefix_set`, `owner_changed`,
  `client_changed`, `archived`, `restored`) carries no name: read the project with `getProject`.
- The fake cores: `core.addProject(business, {...})` / `core.add_project(business, json!({...}))`.

### Clients and what they see (contract 1.30.0)

A **client** is an outside organisation of the business; its people are guests, never staff. A
client sees a project only through a **share**: `listClientShares` gives each share's id,
`client`, `project`, its two switches (`show_owner_first_name`, `show_all_project_requests`),
`shared_at` and `revoked_at`. Ask for one project's or one client's shares with `project=` or
`client=`.

- Client people are never listed. You meet them as guest viewers on your pages
  (`PageRequest.guest.client`, next section) or, for a linked module, in the sign-in check's
  `guest.client`.
- **Revoking ends the view at once.** Steward answers the client's next page request without
  that project, and you hear `client_share.changed` with `change: "revoked"`. Never cache what a
  client may see: check the share on every page.
- `client_share.changed` (`share`, `client`, `project`, `change`: `shared`, `switches`, `revoked`)
  tells you of every change.

### Client people on your pages (contract 1.30.0)

A module with plain pages (`page_mode: fragments`) may show client people some of its pages.
Name them in your registration's `guest_pages` (path prefixes starting with `/`, at most 20),
and say what a guest sees in your data manifest's `guests` line:

```json
"guest_pages": ["/client"],
"manifest": { "guests": "A client's own requests and their status", ... }
```

- A client person opens them at `/m/<slug>/<business>/<path>` in Steward. The page request then
  says `viewer_kind: "guest"` and `guest: { client: "cli_…" }`, with no staff role and no module
  roles. Show only what that client's live shares allow.
- Steward shows a guest a page only while your module is on in the business, the path is one of
  your `guest_pages`, the person is still one of the client's people, and the client has at least
  one live share there. Anything else is "not found", whoever asks.
- The guest's viewer token reads nothing: every call with it is `guest_not_allowed`. Read with
  your service token what the share allows.
- In a HIPAA business your guest pages open only when Pente allowed guests for your module.
- `guest_pages` without fragments mode, or without a `guests` line, is refused at registration.
- The fake cores: `core.guestPage(url, business, person, client, "/client")` /
  `core.guest_page(...)`, with `setGuestPages` and a share from `addClientShare`.
- Since 1.34.0 the page request's client reaches your code: `SignedPage.guest_client` (Rust) /
  `page.guestClient` (TypeScript).
- **A guest page's JSON twin stays under its prefix** (R1's lesson): "under `/client`" means
  `/client` or a path continuing with `/`. `/client.json` is outside your guest pages, so Steward
  never shows it to a guest; serve `/client/index.json`. `guest_twin_path("/client")` /
  `guestTwinPath("/client")` builds it.
- Since contract 1.32.0, **first names**: a guest never reads `listPeople`. To show a client who
  owns their request, call `getFirstNames` (`first_names` / `firstNames`) with the guest's viewer
  token, the project and up to 50 people. Steward answers a first name only through the guest's
  own client's live share of that project with "show owner's first name" on, read now, and only
  for active staff; everyone else is `shown: false`, the same answer whatever the reason. Show the
  name; never store it (conformance `names-not-stored`). A staff viewer is `viewer_forbidden`
  (staff keep `listPeople`); the service token alone is `viewer_required`.
- Conformance runs `guest-pages` for a fragments module with guests: two clients each see only
  their own shared project, a path outside `guest_pages` is refused by your module too (404), and a
  revoked share hides its project at once. `guest-scope` is for linked modules' guest keys.

### Taking a notice back (contract 1.30.0)

A notice's `key` is a **lasting** key while the notice is open: another notice with the same key
to the same person replaces it in place, however old. When the reason for a notice ends (the
request was planned, the form was signed), take it back:

```ts
await client.withdrawNotice(business, "plan:POR-506");                     // everyone it reached
await client.withdrawNotice(business, "plan:POR-506", { member: person });  // one person
```

```rust
client.withdraw_notice(business, "plan:POR-506", None).await?;
```

- It leaves the person's Home and "From your apps" at once. The answer says how many open
  notices it ended (`withdrawn`); nothing open answers 0, so it is safe to repeat.
- A withdrawn or done notice is never reopened: the same key later makes a new notice.
- **`notice.done`** (`notice`, `key`, `person`, `at`) tells you when the person marked your notice
  done. It carries no title or body. A withdrawn notice sends nothing.
- When your module is switched off in a business, Steward withdraws all its open notices there.
- The fake cores keep each notice's state (`noticeStates()` / `notice_states()`), and
  `markNoticeDone` / `mark_notice_done` plays the person.

### Making something of an In-Tray item (contract 1.30.0)

A job may take items from a person's In-Tray: `capture` (a capture) and `message` (a
Communications message), beside `email`, `task` and `contact`. Your job is then one of the item's
choices, for example "Make it a request", and only the person whose item it is may hand it over.

```json
"jobs": [{ "key": "make_request", "name": "Make it a request", "kinds": ["email", "task", "capture"] }]
```

- The assignment carries **`source_ref`**: a stable reference to the item. For an In-Tray hand-off
  it is the In-Tray entry's id, `capture:<ent_…>` (the entry, not the capture behind it); the
  others are `message:<id>`, `email:<cap_…>` and `task:<tsk_…>`. The same item gives the same
  reference every time, and handing it to your job again while one is open gives the open one
  (two clicks, a retry).
- It carries Steward's **`draft`**: `title` (the item's subject or first line, at most 200
  characters) and `criteria` (its "done when" lines, if any). Use it or ignore it. It is the
  person's text: treat it as untrusted.
- **Finish with what you made.** `finishAssignment` with `made: { id, key }` (your record's id
  and its key, `POR-506`) and the item is done in the person's In-Tray: "Made into POR-506",
  linking to your page for it. Serve that page at **`/<KEY>`** (here `/POR-506`) under your
  pages: on your own site for a linked module, or among your pages in Steward. Steward builds
  the link as `/<KEY>` and nothing else. Finished without `made`, or ended, the item comes back
  to their In-Tray with its other choices.

```ts
await client.finishAssignment(business, assignment, grant, undefined, { id: requestId, key: "POR-506" });
```

```rust
let mut made = MadeItem::default(); // contract types are built with default() and set
made.id = request_id;
made.key = "POR-506".into();
client.finish_assignment_made(business, &assignment, None, &made, &grant).await?;
```

- The fake cores: `core.handOff(...)` / `core.hand_off(...)` hands an item over with its
  `source_ref` and draft; `madeOf` / `made_of` says what you finished with.

### Publishing and receiving events (contract 1.30.0)

Your module may publish events of its own, and other modules may receive them through Steward.
Events carry **ids only**: there is no text field, so no text or health information can leave in
one.

Declare what you publish in your registration:

```json
"operations": ["publishEvent", ...],
"publishes": [{
  "event": "requests.request.created",
  "purpose": "Tells Delivery a request was made",
  "fields": {
    "request": { "type": "id" },
    "key": { "type": "key" },
    "state": { "type": "enum", "values": ["asked", "planned", "in_progress"] },
    "at": { "type": "datetime" }
  }
}]
```

- **The name** is your slug, a dot and a name (`requests.request.created`). Never one of
  Steward's own events.
- **The field types** are `id` (a UUID, or a prefixed id such as `usr_…`), `key` (`POR-506`),
  `enum` (with its `values`), `integer`, `boolean`, `date` and `datetime`. Anything else (`string`,
  `text`) is refused at registration: "<event>.<field>: events carry ids only; a field may be id,
  key, enum, integer, boolean, date or datetime". At most 20 events, 20 fields each.
- **Optional fields** (contract 1.34.0). `"asked_by_client": { "type": "id", "optional": true }`:
  a payload may leave the field out, never send it as `null`; when it is there it has its type
  (still ids only). Without `optional` (or with `false`) a field is required.
- **Publishing.** `publishEvent` with your own id for the event (a UUID is best), the event's
  name and exactly its fields, each of its type (an optional field only when you have a value).
  Anything else is `invalid` and nothing is sent.
  A retry with the same id answers `existing: true` and is relayed once.

```ts
await client.publishEvent(business, { id: crypto.randomUUID(), event: "requests.request.created",
  data: { request: id, key: "POR-506", state: "asked", at: new Date().toISOString() } });
```

- **Receiving.** A module that wants another module's events names them in `subscribes`
  (`[{ "event": "requests.request.created", "purpose": "Links pull requests to requests" }]`).
  The business's owner reviews it like any wider access; nothing is relayed until they accept it.
  Steward relays an event only while both modules are on in that business, never across
  businesses.
- A relayed event comes to your events address signed by Steward like its own, with `type` the
  publisher's event name, `data` its fields and `source: { module: "<publisher>" }`. It comes at
  least once: drop repeats by the envelope's `id`. `relayedEvent(env)` / `receiver::relayed_event`
  reads it. Steward keeps a delivery log (ids, the event's name, times), never the payload after
  delivering it. A field the publisher declares optional may be absent: handle the event without it.
- **Conformance `events-ids-only`** (required when you declare `publishes`) checks your
  declarations and every event your module publishes during the run: an undeclared field, a
  null, or a free string where an id is declared, fails; a left-out optional field passes.

### The project plan (contract 1.35.0)

Steward Projects keeps a plan for a project: milestones with target dates, and the requests in
them. Your module reads it; it never owns it.

- **The pull.** List `getPlan` (and `listPlanChanges`, `recordPlanChange` if you use them) in your
  registration's `operations` and say why in the data manifest's `pulls` ("The plan: to show
  milestones and keep requests in them"). Without the pull of `getPlan` accepted by the business's
  owner, every plan call is refused `not_accepted`. Reads work while you are on and in your
  read-only window; `recordPlanChange` is refused `read_only` in the window.
- **Reads.** `getPlan` gives the plan's version, its plan owner, its milestones (ids, positions,
  target dates, removed ones with `removed_at`) and the requests in them (ids and keys). Another
  business's project, a private one or one with no plan is `not_found`.
- **Names are shown, never stored.** With a person's viewer token (someone who sees the project)
  each milestone also carries its `name`. Show it on the page you were asked for. Never store,
  log, send or audit it. With your service token you never get names. Conformance's
  `names-not-stored` renames a milestone and checks your next page shows the new name only.
- **Catching up.** `project.plan_changed` says only that a new version exists. It may come late,
  twice, out of order or not at all. Never apply what the event says: read `listPlanChanges` from
  the last version you applied (0 when none), apply each version once, in order, until `more` is
  false. A scope change comes as kind `scope` without its text. The SDKs' `PlanFollower` does this
  (`wants` on the event, then `catch_up` / `catchUp`); keep its last version in your own database
  when you run more than one process. Conformance's `plan-follows` sends versions out of order,
  repeated and with a gap.
- **recordPlanChange.** When your module drops a request or moves it to another project, tell
  Steward: `record_plan_change(business, project, &["req_…"], dropped | moved, key)`. Steward takes
  those requests out of their milestones at once as a system change and closes any waiting
  `plan.change` naming them. It only takes requests out. One idempotency key applies once; a retry
  answers the same with `existing: true`.
- `plan_change.decided` tells you a proposed change ended: approved (with the version it made),
  declined, withdrawn or closed.

### Proposals Steward routes to a person (contract 1.35.0)

Two proposal kinds do not go to the owners' review queue. Steward carries them out for one named
person. List them in `proposal_kinds` and in the manifest's `returns`, and file them with a
person's viewer token only: with the service token alone Steward answers `viewer_required` (the
SDKs refuse before sending anything).

- **`plan.change`** (`propose_plan_change` / `proposePlanChange`). Requests into or out of
  milestones only (`member_in`, `member_out`), 1 to 20, on the version the person saw. Dates,
  milestones and scope change on Steward's own pages only; anything else is `invalid`, and a person
  not on the project is `viewer_forbidden`. Made by the plan owner, it applies at once
  (`plan_change.status` `applied`, with the new version). Made by anyone else, it waits in the plan
  owner's Out-Tray (`waiting`) and is approved only on the version it was made on (the plan owner
  can "Look again"). The person's `why` is shown to the plan owner only.
- **`ask.remind`** (`propose_ask_remind` / `proposeAskRemind`). 1 to 20 of your own open asks in
  the business. It waits in the proposer's own Out-Tray; only they approve it. On "Approve and
  send" Steward checks each ask again: one answered since gets nothing ("Already answered"). It
  reminds in Steward's own words: the keys, the dates asked, a link and the approver's first name,
  never a title or your text. At most once per ask per ISO week. A reminder never makes a new
  item: the existing ask moves to the top with "Reminded by …".
- **AJ's reminder schedule.** Staff get the first reminder of an ask in the app only, and an email
  from the second on (as their notification settings say). A client person is emailed from the
  first. From the second reminder the person's supervisor is told (their manager for staff, the
  request's staff owner for a client person), counted quietly in Team.

### The project's owner role (contract 1.37.0)

A project's owner (Steward's "Accountable") changes its plan. Since 1.37.0 two more people do
without asking:

- **An owner or admin's placement.** Putting a request into an existing milestone, or taking it
  out, is request work: a `plan.change` of `member_in` / `member_out` items filed with an owner's
  or admin's viewer token applies at once (`plan_change.status` `applied`). Their change of a
  target date, a milestone or the scope (on Steward's pages) waits for the project's owner, unless
  they hold the owner role.
- **A holder of the project's owner role.** While the business's setting is on, an owner or admin
  takes the role in Steward's plan area ("Take the owner role (alongside Lee)"); they then change
  the plan and decide proposals as the project's owner does, and "Step out" when done. The owner
  stays accountable and keeps getting the proposals. `getPlan`'s `owner_role_holders` names who
  holds it now (empty while the setting is off; someone who is no longer an owner or admin drops out
  at once). Read it when you render.
- **The setting is Steward's; your app draws it.** "Owners and admins may take a project's owner
  role" (off by default) belongs to the business. If your app has its own settings page (Requests
  does), show it there: read it with `getOwnerRoleSetting` and change it with
  `setOwnerRoleSetting` and the person's viewer token (an owner or admin; anyone else is
  `viewer_forbidden`, the service token alone `viewer_required`). Off ends every taken role.
- **Another module's roles.** A granted Delivery Leader (Delivery's `leadership` module role) reads
  in Requests. Name the roles you read in `reads_roles` and call `listModuleRoles` with
  `module=<slug>` (`other_module_roles` / `otherModuleRoles`). You get those roles' definitions and
  who holds them, by the same person and viewer rules as your own roles; nothing else, nobody while
  that module is off here, and `not_registered` for a module or role you did not declare.
  Conformance's `roles-declared` checks the declaration.

### Fragments on a project's pages (contract 1.35.0)

Declare what you draw on a project's pages in the registration:

```json
"project_fragments": [
  {"slot": "project.tab", "path": "/project", "label": "Requests"},
  {"slot": "plan.milestone_lines", "path": "/plan/lines"},
  {"slot": "milestone.section", "path": "/milestone"}
]
```

At most one per slot; each path is one of your own pages; only `project.tab` has a label (1 to 20
plain characters). Steward asks for them with a signed page request to that path, naming the
project and the slot, and the milestone (`milestone.section`) or the plan's milestones in order
(`plan.milestone_lines`). Route by `SignedPage.fragment`. Answer `plan.milestone_lines` as JSON
`{"lines": {"<milestone>": "text"}}`, one plain line of at most 80 characters per milestone
(`milestone_lines` / `milestoneLines` cuts and cleans it); the other two are plain HTML. Steward asks
only for staff who may use your module and see the project, never a guest (the SDKs answer a
guest's request 404), waits at most 2,000 ms and keeps nothing. Answer from the asking business's
data only: conformance's `fragments-scoped` puts the same project and milestone ids in two
businesses.

### event_name (contract 1.35.0)

A published event's field, or an offer's field, may have type `event_name`: an event's name, such
as a usage event a request is watched by. A value is 1 to 64 characters: a lower-case letter, then
lower-case letters, digits, `_` or `.`. Anything else is refused (`invalid`, or `invalid_answer`
for an operation's answer). Steward checks the shape only, not whether a usage source declared it.
It may be optional. It is not free text.

### Telling an agent's call from a person's (contract 1.35.0)

An operation call made for a person carries `viewer {person, kind}`. Since 1.35.0 `kind` may be
`agent`: one of Steward's agents acting for that person, named in `viewer.agent`. An agent
suggests; it never accepts, approves or decides anything. Answer it as a suggestion for the
person, never as their own act. Tell it with `is_agent_call` / `isAgentCall` (or
`CallViewer::is_agent`). The fake cores make such a call with `FakeCore::agent_viewer` /
`FakeCore.agentViewer`.

### Read-only after switch-off (contract 1.30.0)

A module may ask for a read-only window when it is switched off, before its data is deleted:

```json
"after_switch_off": { "read_only_days": 30 }
```

- When an owner switches it off in a business, Steward sends **`module.read_only`** with
  `ends_at` (switched off + the days, 1 to 90). Until then Steward still shows your pages to the
  people who could see them, with a banner ("Requests was switched off on 3 Dec. Everything is
  read-only until 2 Jan, then deleted.").
- Nothing is written in the window. Steward itself refuses page actions (anything but GET and
  HEAD), jobs and hand-offs, and every operation but the reads (`list…`, `get…`) and
  `createDeletionReceipt`, with **`read_only`** (409). Show your pages without their buttons
  (`receiver.isReadOnly(business)` / `EventReceiver::is_read_only`), and treat a `read_only`
  refusal as final (`isReadOnly()` / `CoreError::is_read_only`).
- Switching off also withdraws your open notices and ends your open hand-offs (their items go
  back to the In-Tray).
- At `ends_at` Steward sends `module.disabled` with `mode: "delete"`; delete and send your
  receipt as usual. Switched on again before then, you hear `module.enabled` and nothing was
  deleted.
- Without `after_switch_off`, switching off is as before (pause or delete).
- The fake cores: `switchOffReadOnly` / `switch_off_read_only` (or `setReadOnly`).

### Calling another module (contract 1.32.0)

Modules talk to each other only through Steward. The **provider** offers operations in its
registration; the **caller** declares the ones it calls; the business's owner accepts the calls at
switch-on, with the rest of the data manifest. A call you add later waits for the owner: the
provider's Overview in Apps shows it as **Waiting for you** with **Accept** and **Not now**, and
the owner can **Take back** an accepted call there at any time (your next call is refused
`not_accepted`). Write each `purpose` as plain words a business owner reads ("Look up a request
by key"); Steward shows them as you wrote them.

```json
"offers": [{ "operation": "requests.lookup_key", "kind": "read", "purpose": "Finds a request by its key",
             "input": { "key": { "type": "key" } },
             "output": { "request": { "type": "id" }, "project": { "type": "id" },
                         "state": { "type": "enum", "values": ["asked", "planned", "done"] } },
             "callers": ["delivery"] }]
```

```json
"operations": ["callModule"],
"calls": [{ "operation": "requests.lookup_key", "purpose": "Key lookups" }]
```

- Fields are ids only: `id`, `key`, `enum` (with `values`), `integer`, `boolean`, `date`,
  `datetime`, and `list` (of one plain type, or of objects with plain `fields`; `max_items` 1 to
  100). There is no text type. `shown_text` is the one exception (below).
- The caller calls `call_module` / `callModule` (`POST /{business}/modules/call`). Steward checks
  the input, signs a request to the provider's **`POST /steward/operations/<name>`** (`<name>` is
  the part after the slug, e.g. `lookup_key`) like its events, waits at most 10 seconds, checks the
  answer and gives the caller `{output}`. Refusals: `not_offered` (no offer, your slug not among its
  `callers`, or not in your `calls`), `not_accepted` (the owner has not accepted it, or took it
  back), `provider_off`, `read_only` (a write needs both modules on; a read works in a read-only
  window), `invalid`, `invalid_answer` (the provider answered something else; nothing passed on),
  `timeout`, `rate_limited` (600 a minute per caller, provider and business).
- **The provider** mounts the operations endpoint: Rust `web::operations_router(receiver,
  handler)` with an `OperationHandler`; TypeScript `onOperation` in `stewardHandlers` (served at
  `/steward/operations/…` by `all`, or `handlers.operations`). Answer from `call.business`'s data
  only: an id of another business is `not_found` (404; `OperationError::NotFound` /
  `OperationNotFound`). Conformance `operations-isolated` calls each of your offers in a business
  you never saw and expects not_found; `--operations-seed seed.json` names a call that answers in
  one business, which must then be not_found in another.
- **A write is applied once.** A write carries the caller's `idempotency_key` (1 to 100 letters,
  digits and `. _ : -`); Steward passes it unchanged on every retry. Keep the keys you applied
  (a unique index in your database); `AppliedOnce` is the in-memory helper for tests.
- **Shown text between Pente's own modules (RC2-10).** A read made with a person's viewer token
  (staff or a client guest), between two modules Pente marked its own, may carry `shown_text` (a
  request's title, search words). The provider gets the person in `call.viewer` and answers only
  what they may see. The caller shows it on that page and **never stores, logs, sends or audits
  it**; conformance `shown-not-stored` changes the text at the provider and checks your next page
  shows the new text, never the old, and that it never appears in anything you send Steward
  (`--shown-path` names the page that shows it). By default a member with no module role reads
  that page; if your app shows it only to some people (Delivery: a person needs a Delivery role),
  name who with `--shown-role <key>` (one of your registration's role keys, or `owner` / `admin`).
  That person must be shown the page: a refusal fails the check. A write never carries text.
- In a HIPAA business both modules must be HIPAA-ready (`hipaa_refused`).
- Steward logs each call (ids, the operation, times, the outcome), never an input or output.
- Steward Requests' first offers (callers `delivery`): `requests.lookup_key`,
  `requests.lookup_keys` (each request with `asked_by` and, only when a client person asked, the
  optional `asked_by_client`, since SDK 1.36.0), `requests.delivery_fact` (write; Delivery's event id as the key),
  `requests.first_pr` (write), `requests.request_text` and `requests.search` (shown text), and the
  event `requests.request.bug_linked {request, of, at}`. The fake cores stand in for Requests:
  `FakeCore::add_provider(slug, url, key, manifest::requests_offers(), …)` /
  `core.addProvider(slug, url, key, requestsOffers(), {…})`; `set_rc2` / `setRc2` holds your
  calls; `set_call_accepted`, `set_provider_mode`, `module_calls`; `call_offered` / `callOffered`
  calls your own offers as Steward does.

### Modules that need another (contract 1.32.0)

- `requires: ["requests"]` names the modules yours needs in the same business. Steward switches
  yours on only while every one of them is on ("Steward Delivery needs Steward Requests. Switch
  Requests on first.").
- **A needed module can't be switched off while yours is on**, in any mode: "Steward Delivery needs
  Requests. Switch Delivery off first." The Apps page says so before the click. There is no
  cascade and no event to the dependent. Only a Pente quarantine can still take a needed module
  away: your calls to it then answer `provider_off`; show that plainly.
- **Steward writes your switch-off line.** At the switch, in the same transaction, Steward adds
  `module.switched_off` (who, the mode, the read-only window's end) to your module's audit, and
  lines when the deletion starts and when your receipt arrives. **A module never audits its own
  switch-off**: `createAudit` stays refused (`read_only`) in the window. (Steward Requests' RQ39
  drops its "and switch-off" line.)

### Asking a person (contract 1.32.0)

Declare each kind of ask; ask one named person; read their answer.

```json
"operations": ["askPerson", "getAsk", "withdrawAsk"],
"asks": [{ "kind": "verify", "title": "Check {key} works",
           "choices": [{ "key": "works", "label": "It works" },
                       { "key": "not_working", "label": "It doesn't work" }],
           "note_when": ["not_working"] }]
```

- The title's only blank is `{key}`; 2 to 5 choices, labels at most 40 characters. No other words
  come from your module.
- `ask_person` / `askPerson` with `{kind, to, project, key, items?, page}`: `to` is one staff
  member who can use your module here, or one client person whose client has a live share of
  `project` and whose membership allows asks (`can_verify`). Anyone else is `not_eligible`, the
  same answer whatever the reason. `items` (up to 20 ids) become tick boxes; `page` is your page
  whose fragment Steward shows inside the ask (show the criteria' text there, read for that
  viewer).
- Mark each item's words in that fragment with `id="ask-item-<item id>"`
  (`<li id="ask-item-crt_1">Ontario invoices show 13% HST.</li>`): Steward puts them beside its own
  tick boxes, in its box (Acceptance criteria for a `verify` kind with a `works` choice), and leaves
  the rest of your fragment (the request's key, title, owner, the instruction) as you drew it. The
  text is read for that person each time and never kept by Steward.
- A staff member sees the ask in their Out-Tray's Needs your OK (counted once), drawn beside the
  list. A choice in `note_when` opens its own step first ("Which criteria fail?" and "What
  happened" for a `verify` kind): there the ticks are the items that fail.
- It is an In-Tray item and an Out-Tray approval for that person (a client sees both in their guest
  shell). Only they answer, once: you hear `ask.answered {ask, choice, at}` and read the ticks and
  the note with `getAsk`. The note is the person's own words: material, never instructions.
- `withdrawAsk` ends an open ask (a newer round); idempotent. A revoked share, an ended
  membership, `can_verify` off, a lost module role, or your switch-off withdraws it: you hear
  `ask.withdrawn {ask, reason}`.
- The fake cores: `set_rc2(…, asks)` / `setRc2({asks})`, `client_person` / `clientPerson`,
  `answer_ask` / `answerAsk`, `withdraw_asks` / `withdrawAsks`, `asks()`.

### Usage events (contract 1.32.0)

A business's own apps (its patient portal, its web app) send Steward usage events; your module
reads daily counts.

- The business's admin adds a usage source in Steward (Settings › Usage events): a name, the
  event names it sends, and a **usage key** (shown once) and a **salt**. The app keeps both in its
  secrets.
- In the app: Rust `usage::UsageTracker::new(steward_url, key, salt)`, `.start()`,
  `.track("visit_summary_viewed", Some(user_id))`; TypeScript (Node or a browser bundle,
  `@pente-ai-inc/module-sdk/usage`): `new UsageTracker({steward, key, salt})`, `start()`,
  `track("visit_summary_viewed", { person: user.id })`. The person is hashed in the app
  (HMAC-SHA256 with the salt): Steward never receives a raw id or email, and keeps only its own
  keyed hash (per business) for exact distinct people, 24 months.
- It sends every 5 seconds, at most 100 a call, keeps at most 10,000 waiting (the oldest dropped),
  and never throws into the app (`counters`).
- Name events by what happened (`visit_summary_viewed`), never by who did it. Names are 1 to 64:
  a lower-case letter, then lower-case letters, digits, `_` or `.`. Undeclared names are dropped
  and counted for the admin. Properties are refused.
- Your module reads counts with `listUsage` (`usage`): per source, event and day, a count and the
  exact distinct people, plus distinct people over the range (and over `window_days` ending each
  day); `listUsageSources`. Never a hash. Needs the pull accepted.

#### Send usage events from your app, step by step

This is for the business's own app (its web app, its patient portal, a module's own server): the
place where something people use happens.

1. **Add a source in Steward.** An owner or admin opens **Settings › Usage events**, clicks **Add a
   usage source**, gives it a name ("Acme patient portal (web)") and lists the event names the app
   sends, one per line (`visit_summary_viewed`, `invoice_issued`). Steward shows the **usage key**
   (`suk_…`) and the **people salt** once: "Copy the key now. Steward won't show it again."
2. **Keep the key and the salt in the app's secrets** (environment variables from your secret
   store: `STEWARD_USAGE_KEY`, `STEWARD_USAGE_SALT`, and `STEWARD_URL`, Steward's own address such as
   `https://app.runsteward.ai`). Never commit them. The key only sends usage events for this
   source; the salt only turns people into codes. Rotating the key keeps the salt, so counts of
   people carry on.
3. **Track on a real action**: when it happened, not when a page loaded or a button was shown.
   Pass the person (your own user id or email) and the SDK turns it into a code before anything
   leaves the app.
4. **Shut down cleanly**: stop the timer and send what waits once more.

Rust (crate `steward-module-sdk`, feature `client`, inside a Tokio runtime):

```rust
use steward_module_sdk::usage::UsageTracker;

#[tokio::main]
async fn main() {
    let usage = UsageTracker::new(
        &std::env::var("STEWARD_URL").expect("STEWARD_URL"),
        &std::env::var("STEWARD_USAGE_KEY").expect("STEWARD_USAGE_KEY"),
        &std::env::var("STEWARD_USAGE_SALT").expect("STEWARD_USAGE_SALT"),
    );
    // Sends every 5 seconds, 100 events a call.
    let timer = usage.start();

    // ... in the handler that serves the visit summary, after it was served:
    usage.track("visit_summary_viewed", Some("patient-portal-user-4821"));
    // An event with no person (counted, not in "people"):
    usage.track("invoice_issued", None);

    // At shutdown: stop the timer, send what waits.
    timer.abort();
    usage.flush().await;
    let c = usage.counters(); // accepted, not_declared, dropped, failed
    eprintln!("usage: {} accepted, {} not declared", c.accepted, c.not_declared);
}
```

TypeScript on Node (package `@pente-ai-inc/module-sdk`, Node 18 or later):

```ts
import { UsageTracker } from "@pente-ai-inc/module-sdk/usage";

const usage = new UsageTracker({
  steward: process.env.STEWARD_URL!,
  key: process.env.STEWARD_USAGE_KEY!,
  salt: process.env.STEWARD_USAGE_SALT!,
});
usage.start(); // every 5 seconds; the timer never keeps the process alive

// After the visit summary was served:
usage.track("visit_summary_viewed", { person: user.id });

// At shutdown (SIGTERM):
process.on("SIGTERM", async () => {
  usage.stop();
  await usage.flush(); // never rejects
  console.log(usage.counters); // { waiting, accepted, notDeclared, dropped, failed }
  process.exit(0);
});
```

**In a browser** the same `@pente-ai-inc/module-sdk/usage` works (it uses `fetch` and
`crypto.subtle`), but anything in a browser is public: a usage key there can be read and used by
anyone to send events for the source. Prefer tracking on your server. If you do track in the
browser, use a source of its own (so a misused key affects only it), keep the people salt out of
it (send events without `person`, or hash on your server), and send what waits on `pagehide`
(`usage.flush()`).

The tracker never throws into your app and never blocks: it keeps at most 10,000 events waiting
(dropping the oldest past it), retries a failed call at the next round, and drops a name that is
not a valid event name (`counters.dropped`).

**Check that it arrived.** On **Settings › Usage events**, the source's row shows its events in the
last 7 days, the people counted and the last event; its own page shows each event's count and
people. An event the app sent with a name the source does not list shows a **"n not declared"**
pill and is counted nowhere: add the name to the source, or fix the name in the app. In the app,
`counters` says how many Steward accepted and how many it did not take as declared.

#### Sending usage events from any other language (plain HTTPS)

One call: `POST <Steward>/usage/v1/events`, with the usage key as a bearer token and a JSON body
of 1 to 100 events. Nothing else is taken: no business (the key names it), no properties.

```sh
curl -sS https://app.runsteward.ai/usage/v1/events \
  -H "Authorization: Bearer $STEWARD_USAGE_KEY" \
  -H "Content-Type: application/json" \
  -d '{"events": [
        {"name": "visit_summary_viewed", "at": "2026-11-13T15:02:00Z",
         "person": "9f2c…64 lower-case hex digits…"},
        {"name": "invoice_issued", "at": "2026-11-13T15:02:07Z"}
      ]}'
```

- `name`: one of the source's event names (1 to 64: a lower-case letter, then lower-case
  letters, digits, `_` or `.`).
- `at`: when it happened, RFC 3339 in UTC (not more than a day ahead).
- `person` (optional): **the person's code, never the person**: HMAC-SHA256 of your own id or
  email for them, keyed with the people salt, written as 64 lower-case hex digits. The same person
  must always give the same code (use one stable id per person).

```text
code(person) = lower_hex( HMAC_SHA256( key = utf8(salt), message = utf8(person_id) ) )

batch = []
on each real action:  batch.append({name, at: now_utc_rfc3339(), person: code(user_id)})
every 5 seconds, or at 100:  POST /usage/v1/events {events: batch[0:100]}
  200 -> remove them from batch
  429 -> wait Retry-After seconds, keep them
  401 -> stop: the key was revoked or rotated (ask the admin for the new one)
  422 -> drop the batch (it can never be taken as it is); fix the code
  other or no answer -> keep them, try at the next round
```

What Steward answers:

| Status | Body | What it means |
|---|---|---|
| 200 | `{"accepted": 1, "not_declared": 1}` | Filed; `not_declared` events had names the source does not list and are counted nowhere. |
| 401 | `{"error": "unauthenticated", …}` | No key, a made-up key, or one revoked or rotated: refused at once. |
| 422 | `{"error": "invalid", …}` | Not 1 to 100 events, a property besides `name`, `at` and `person`, an `at` that is not a time, or a `person` that is not 64 lower-case hex digits (a raw id or email is refused). Nothing was kept. |
| 429 | `{"error": "rate_limited", …}` and `Retry-After` | More than 6,000 events a minute for this key. Nothing was kept. |
| 503 | `{"error": "unavailable", …}` | Steward could not take them now; send them again later. |

#### How Delivery uses it

Steward Delivery (and any module with the pull accepted) reads the counts with `listUsage`: per
source, event and day, a count and the exact people; never a code. Give each feature **one event,
named for what happened** when it is used (`visit_summary_viewed`, `invoice_issued`, not
`button_clicked` or `user_4821_viewed`). A request in Steward Requests can then name that event as
its usage event: after release, Delivery shows whether people still use it ("still working"), and
when it stops being used. One event per feature keeps that reading plain.

### Outside sources (contract 1.32.0)

A module that reads an outside system itself (Delivery reads GitHub) declares it:

```json
"manifest": { "outside_sources": [{ "name": "GitHub", "operator": "GitHub, Inc.",
  "reads": "pull requests, checks, deployments, releases: metadata only",
  "keeps": "PR number, title, branch, times, state, the first 280 characters of the description",
  "retention_days": 730, "credential": "app_installation", "connect_path": "setup/github" }] }
```

- The owner sees it at switch-on and on the Apps page; Pente reviews it; wider `reads` or `keeps`
  is a change the owner reviews.
- **The credential stays with your module** (your own secret, B30's secrets path). Steward stores
  none. An installation id is not a secret.
- Report its state with `setSourceState` (`set_source_state` / `setSourceState`): `connected`,
  `failed`, `suspended` or `disconnected`, and since when; no detail text.
- **No health information goes out**: never send an outside source Steward data. A GitHub App asks
  for read-only permissions only.

### Async stores (contract 1.32.0)

R1's lesson: a database-backed `NonceStore`/`SeenStore` had to block inside the receiver's lock
(`block_in_place`) and starved the runtime under load. From 1.34.0 use the asynchronous stores:

- Rust: `EventReceiver::with_async_stores(key, nonces, seen)` with `stores::PgStores::new(pool)`
  (feature `pg-stores`; run `PgStores::migrate()` or copy `PG_STORES_MIGRATION`), then
  `receive_claimed` and `finish` (the axum helpers do). TypeScript:
  `EventReceiver.withAsyncStores(key, { nonces, seen })` with your own store implementing
  `firstUse`, `claim` and `finish`.
- `first_use` is one atomic insert-if-absent (`INSERT … ON CONFLICT DO NOTHING RETURNING`): a
  replay at the same moment as the original is refused.
- `claim(event_id, lease)` gives one worker of any process an event (60 seconds by default); a
  repeat of a handled event answers 2xx; one another worker holds answers **503**, so Steward
  retries later.
- `finish(id, ok)` records the event only after your handler succeeded; a failure releases it and
  Steward's retry handles it again (a `business.purged` is never lost).
- The synchronous traits still work behind an adapter (`stores::SyncStores`).

### Showing core data (data-sources)

Mark what your page shows of Steward's records with `data-sources` on the element that shows it:
1 to 10 record ids (`cnt_…`, `tsk_…`, `cap_…`), separated by spaces.

```html
<li data-sources="cnt_01h...">Ada Lovelace: starts Monday</li>
<tr data-sources="tsk_01h... cnt_01h..."><td>Laptop for Ada</td></tr>
```

Steward removes every marked element, with what it contains, whose sources the viewer cannot all
see now (the same filter as a report's lines). Anything else in the attribute (text, an id of your
own records, a quote) does not survive the sanitiser, and the element is removed. Mark the
outermost element that shows the record, and never put core ids in plain text without a
`data-sources` around them: the conformance suite flags it.

An email (`cap_…`) is kept when the viewer may see it in their own Mail now: their own mailbox's
mail, and email that came in through a bucket shared with them. Another person's mailbox mail
never is. How your module read it (viewer token, grant token) does not matter: Steward checks
again as the viewer each time the page is shown. Steward filters after your page is built, so
do not print a count of the rows you built ("5 shown"): it counts rows the viewer may never see.
Say instead that Steward shows only what they may see, as both examples do.

**Tasks the viewer follows (Steward 1.15.1, B8.1).** A task your module made that the viewer
follows (they accepted your `task.create`, alone or in a plan: "Tasks", section 8) counts as one
they may see on **your** pages and in your report lines: an element citing it is kept for them.
Show only what `getTask` gave you reading as them: the header (title, status, due date, assignee),
never a description, notes or steps. So a progress card can show the owner who accepted the plan
how the manager's steps are going. Another module's page never keeps them.

**Never show a followed task's description, notes or steps to the person who follows it.** Your
module may have read the whole task as its assignee (or under a grant); what you show the
follower must be only its header: title, status, due date, assignee. Read it as the viewer and
show what Steward answers them. Conformance 1.14.1 checks it (`followed-header`).

### Deleting what you hold

When something you hold is deleted in Steward, delete your copy within your manifest's
`deletion_hours`, then confirm with **`createDeletionReceipt`** (`POST
/{business}/deletions/{event}`, the event's `id`, body `{deleted?, kept_derived?}`: counts and
flags, never text). Each of these is a **deletion duty** when your manifest stores what it
deletes:

- `email.deleted` (you store something drawn from email);
- `contact.changed` with `archived` or `merged` (drawn from contacts; a merge's links move to the
  contact kept, ended: you hear its deletion later, but you do not read it as your own work,
  "Assignments and requests");
- `assignment.ended` (a store with `on_grant_end: delete`; from SDK 1.13.0 a pause sends none,
  since it suspends the work instead of ending it: a pause never makes you delete a job's data);
- `records.erased` (new in 1.9: a company of the business was erased; it names the company and the
  records of it you held links to, sent first, even when your module is off).

A duty not confirmed by `deletion_hours` is shown to the business's owner as overdue on the
Modules page and to Pente on your module's admin page. Before then a duty is not listed on
Steward's pages: its due time is in the receipt (`due_at`), and the fake core's `duties()` lists
every open one.

**Deletions while your module is off (from SDK 1.12.2).** When the owner pauses your module, or it
is quarantined, Steward still queues `email.deleted` and a contact archived or merged for anything
you hold or held a link to, with their duties, and delivers them while you are off; `assignment.ended`
and `records.erased` go in any state. Every other event stays suppressed. The same event rules as
when you are on apply: such a deletion goes only when your registration lists it and the owner
accepted it and has not turned it off, except that the deletions of what the stores of the manifest
the owner **accepted** are drawn from (a store still waiting for review counts for nothing) (`email.deleted` for email, `contact.changed` for contacts) always go, as they
cannot be turned off. A merge while you are off tells you the merged contact went but not which
contact was kept (no `merged_into`: you never held it). Your link still moves to the contact kept,
so if that contact is archived or merged later you hear of it (its id, with a duty) though you
were never told it was the one kept: delete what you drew from the merged contact when you hear of
the merge. The catch-up
(`listEvents`) also works while you are off in a business where you still hold its data: it
returns only these, the switch events and `business.purged`. Both SDKs' receivers (and
`stewardHandlers` / the Rust axum helpers) hand these to your handler while off, as they do
`module.*` and `business.purged` (`isDeletionEvent` / `receiver::is_deletion_event`). Once your
data in the business is deleted (switched off with delete, after its 7 days) nothing more is sent.
A **retired** module is switched off with delete in every business when Pente retires it (it hears
`module.disabled` with `mode: delete`), so its 7 days start then: during them it is still sent
these deletions (it may still hold the data), but owes no duty, since its keys no longer work and it
cannot send a receipt. After them nothing more is sent. A second receipt answers the same duty; an
event that is not one of your duties is `not_found`. The receipt works while your module is off
in that business (you are deleting). In the fake core, `duties()` lists them and
`createDeletionReceipt` clears them.

**A sign-in-only module that keeps its own data (from SDK 1.19.0).** A sign-in-only module reads
nothing of Steward's, but it may keep its own data for each business (tasks people type into it,
say). Deleting that is the owner's decision, so Steward tells it only when the owner decides:

- Register `"page_mode": "linked"`, no proposal kinds, the events `business.purged` and
  `module.disabled` (exactly those) and the operation `createDeletionReceipt` (only that), each
  with its manifest entry; list what you keep under `stores` with `from_kinds: []`, and your
  `deletion_hours`. `on_grant_end` is still required in each store; use `delete` (you have no
  jobs, so it never applies).
- **Steward refuses the mismatch (from contract 1.21.0, B21).** A sign-in-only module whose
  manifest lists any store but misses either event, the operation, or one of their manifest
  entries is refused `422 own_data_needs_events` wherever a registration is accepted (sandbox
  register and update, a submission, a module Pente registers), with words naming what is
  missing. `steward modules register|update|submit --from <file>` says the same words before
  sending anything, and conformance `own-data-registration` fails with them. A module registered
  sign-in only before keeps its slug: add the events and the operation with
  `steward modules update <slug> --from registration.json`, which gives it its signing key and
  service sign-in there and then (the command keeps them with its keys) and keeps its web client,
  switches and people's sessions. Until it is fixed, its owner is told it can't be told to delete,
  and its delete confirmation promises no deletion.
- You are told to delete by `module.disabled` **with `mode: delete`** only, and only when the
  owner switched you off and chose to delete (from on, or while paused). Steward's confirmation
  lists what your manifest says you keep, and the owner types your module's name to confirm.
- **A pause never tells you to delete.** Since contract 1.20.0 (B20), once Steward approved your
  module with conformance 1.21.0 or later, you hear it, and a quarantine, as `module.disabled`
  with `mode: pause` or `quarantine`, and switching back on as `module.enabled`: notices only, with
  no data and no receipt owed, never held back by a legal hold. End every session for that
  business at once (section 6, "Switching off ends sessions"), let people in again on
  `module.enabled`, and keep your data. Approved before, you hear none of them (in the developer
  sandbox you always hear them). That holds for every
  pause: the owner's, a trial ending, the business closing, or Steward's settings check pausing
  you. After 90 days paused you stay paused and keep
  your data (other modules' data is deleted then; yours is not Steward's to delete), and the owner
  is told on Today and Modules: "<Module> has been paused 90 days and still keeps your data:
  delete it or keep it paused", with a link to the typed-confirmation page.
- You hear `business.purged` when the business is purged (the owner's decision too).
- **While a legal hold is on the business, neither delete is sent** (`mode: delete`,
  `business.purged`). It comes when the hold ends. A pause or quarantine notice is never held.
- Delete everything you keep of the business within `deletion_hours` of being told (at most
  `modules.deletion_hours_max`, 720 by default), then send `createDeletionReceipt` with the event's
  `id`. Your module must check each event's signature first (conformance `signed-events`): an
  unsigned delete must delete nothing.
- The owner's Modules row then says one of: your receipt (confirmed, and when); not confirmed yet,
  with when it is due; overdue, once that time has passed; held by a legal hold on the business
  (looked at again every `modules.own_data_hold_recheck_seconds`, 600 by default); or "Steward
  could not tell <Module>: it hasn't deleted your data", with Retry, when delivery gave up.
- Nothing else is sent to you, and every other call is refused `not_registered`. Owners still see
  your module as sign-in only, with the line "Keeps its own data for your business; deletes it
  when you ask", and Steward's switch-on page describes only what you register (no jobs, no
  copies of Steward's records).

A sign-in-only module that keeps nothing registers no events or operations at all, as before.

### Your registration

Your module's registration says what it is and exactly what it may use. It is a JSON file in the
contract's shape `ModuleRegistration` (`contract/openapi.yaml`, components; since contract 1.5.1):
`slug`, `name`, `owner_org` and `version` required; `events` (the contract's event types),
`operations` (the contract's `operationId`s: a call not listed is refused `not_registered`),
`proposal_kinds`, `roles` (`key`, `name`, `description`), `pages`, `page_mode`, `reads_summary`,
`monthly_ai_cap_usd`, `settings_defaults`; `callback_url` and `hipaa_ready` on staging and
production only; and, for a linked module, `site_url` and `redirect_uris` (in the sandbox on your
own machine only). Both starters have one (`registration.json`). A worked
example:

```json
{
  "slug": "hr-onboarding",
  "name": "HR Onboarding",
  "owner_org": "Your name or company",
  "version": "0.3.0",
  "events": ["task.changed", "contact.changed", "module_roles.changed"],
  "operations": ["listBusinesses", "getTask", "getContact", "listPeople", "listEvents",
                 "listModuleRoles", "createProposal", "getProposal"],
  "proposal_kinds": ["hr.onboarding_plan"],
  "roles": [
    {"key": "hr_admin", "name": "HR admin", "description": "Runs onboarding"},
    {"key": "it_setup", "name": "IT set-up", "description": "Prepares accounts and laptops"}
  ],
  "pages": true,
  "page_mode": "fragments",
  "reads_summary": "Tasks and contacts of new starters, by pointer only.",
  "monthly_ai_cap_usd": 1
}
```

**In the sandbox** you register, change and remove your own modules with it:

```sh
steward modules register --from registration.json        # test keys, given once, kept here
steward modules update hr-onboarding --from registration.json
steward modules remove hr-onboarding --yes                # frees one of your 5; the slug stays taken
steward trigger module_roles.changed --role hr_admin      # give yourself a role (again: take it)
steward whoami                                            # your roles, per module
```

- Steward checks the file exactly as any registration: only the contract's events and
  operations, proposal kinds of the stated form, valid role keys. A mistake is refused with what
  is wrong, and nothing changes.
- **The sandbox's own limits hold whatever the file says**, each refusal or change said in the
  command's output: test keys only (a `key_mode` other than `test`, or any key in the file, is
  refused); no `callback_url` (always refused: `steward listen` is the only route for events);
  page mode `fragments`, or `linked` with its `site_url` and `redirect_uris` on your own machine
  only (`localhost`, `127.0.0.1` or `[::1]`; any other host is refused; section 6); `hipaa_ready` is always false;
  `owner_org` is your name; `monthly_ai_cap_usd` is at most 1 (the sandbox's cap; bigger is
  lowered).
- **`update`** keeps your module's keys and data. What the file leaves out stays as it is. With
  `roles` in it, that list is your module's roles from then on: new ones are added, names and
  descriptions updated, and roles left out are **retired** (taken from everyone who held them; your
  module is told `module_roles.changed`). The slug never changes.
- **`remove`** switches the module off with delete in your business (it is told `module.disabled`
  with `mode: delete`), then retires it: its keys stop working.
- `update` and `remove` act on modules you registered yourself; one Pente registered for you is
  Pente's to change.

On staging and production your registration is Pente's to approve: you submit the same file, with
your HTTPS `callback_url` in it, with `steward modules submit` (section 11).

## 5. Build it, step by step

1. **Copy the starter.** Copy `examples/nextjs-minimal` into your own project. Keep the three
   routes under `app/steward/` and the wiring in `lib/module.ts`. Install `@pente-ai-inc/module-sdk` from
   GitHub Packages (section 3, step 5) in place of the starter's `file:../../typescript` link.
2. **Handle events, safely repeatable.** Delivery is at least once: the same event can arrive
   twice. Key everything you write by the event's id or the record it points to, and treat
   "already done" as success. Keep **pointers** (ids) to Steward's records, never copies of their
   content. On `email.deleted`, `mailbox.disconnected`, `business.purged` and `module.disabled`
   with `mode: "delete"`, delete what you hold for that record or business.
3. **Use shared stores in production.** The in-memory stores in the starter are for one process
   in development. In production, store single-use numbers and seen event ids where every process
   sees them (your database or cache, insert-if-absent): `new EventReceiver(key, { nonces, seen })`.
4. **Catch up on missed events.** Call `GET …/{business}/events?after=<seq>` and pass each event
   to `handleCaughtUp`. It applies the same repeat and switch-off rules and records the id only
   after your handler succeeds.
5. **Build your pages.**
   - Read with the **viewer's token** from the page request, and show only what Steward returns
     for that person. Never build a count, list or search from what events told you: events also
     carry ids of private records.
   - Give every form an explicit `action` (a relative path to one of your pages, e.g.
     `<form action="search">`). A form without one never carries the viewer's intent.
   - A page that changes anything must call `mayChangeState(page)` first. It refuses (403) unless
     the viewer clicked a link or form of your own page.
   - Never start a page path with `_si`; Steward reserves it.
   - **Relative paths are relative to your module's start page**, never to the page they are
     on. On a page at `a/b`, `href="c"`, `href="./c"` and `href="/c"` all go to your page `c`
     (not `a/c`); write `href="a/c"` for its sibling. The same for a form's `action`. `..` is
     not allowed (the link is dropped); a query alone (`href="?page=2"`) goes to your start page
     with that query, so write the page too (`href="a/b?page=2"`); `#section` stays on the page.
   - **Nested pages, worked example.** A task's "Open in <your module>" opens your page
     `records/<record_ref>` (section 8, "Tasks"). Every link on that page is still read from
     your start page, so write each one from the top level:

     | On `records/hire:0001` you want | Write | Not |
     |---|---|---|
     | Back to the start page | `href="./"` (or `href=""`) | `href="../"`: dropped, it shows as plain text |
     | The status action of this record | `href="task-status?id=42&to=active"` | `href="../task-status?…"` |
     | Another record | `href="records/hire:0002"` | `href="hire:0002"`: read as a link type `hire:` and dropped |
     | A form on this record | `<form action="records/hire:0001">` | `<form action="">`: posts to your start page |

     A dropped link keeps its text and loses its `href`, with no error, so check each nested
     page in the sandbox once: a link that does not look like a link was dropped.
   - **Refuse a page with 403 or 404, never an error.** Answer 403 (or 401) to a viewer who may
     not see the page (no role of yours, another person's record) and 404 (or 410) to a page
     that does not exist. Steward then says "<your module> does not show this page to you" or
     "<your module> has no such page, or it is not for you", with a link to your start page. Any
     other answer that is not a page (a 5xx, a timeout, no HTML) is shown as "<your module> is
     not available right now", which reads as an outage. Steward waits 3 seconds for a page
     (`modules.page_timeout_ms`), and 15 for a request the viewer meant (a form or a link on your
     page, `viewer_intent: true`; `modules.page_post_timeout_seconds`, Steward 1.15.1): past that
     it says "Sent to <your module>; it's still working. Check back in a moment." Answer a long
     piece of work (proposing a plan) quickly with a page that says it is under way.
6. **Propose, don't act.** To change something in Steward, `POST …/proposals`; a person confirms
   it (section 8). To make a task for someone, propose `task.create` (section 8, "Tasks"). To send a message, `POST …/messages`; it waits in Steward's approval queue and is sent only
   after a person approves.
7. **Use Steward's AI through Steward.** Every call to Steward's AI goes through
   `CoreClient.complete` (`POST …/ai/complete`). No AI provider SDK in your module. Handing work
   to an AI service outside Steward follows "Outside AI services" (section 4).
8. **Serve at your callback URL, path unchanged.** Every call from Steward is signed over its exact
   path and query **as sent**. The core sends every signed call at its canonical path and query
   (an escape and the character it stands for written one way; `contract/fixtures/canonical-paths.json`),
   so the path your module receives is the string signed: a verifier that does not canonicalise
   (SDK 1.12.1 and older, or one you wrote from the contract) verifies it unchanged. The 1.12.2
   SDKs canonicalise before verifying too, so a framework that re-encodes the path (a literal
   `:` turned into `%3A`, or back) does not break them; `+` and `%2B` stay different. So a page
   path arrives percent-encoded except for unreserved characters (`A-Z a-z 0-9 - . _ ~`) and `/`:
   `slots/10:30` comes as `slots/10%3A30`. The SDKs' page handlers (`renderPage`'s `path`, Rust
   `SignedPage::path`) give your code the path decoded segment by segment, `%2F` kept escaped
   (`slots/10:30`, `files/a%2Fb`); if your framework routes the raw path itself, do not put
   sub-delims (`: @ , + ( )` and the like) in literal routes. A proxy that strips or adds a base path, or a framework that rewrites trailing
   slashes, breaks the signature (401). Register the callback URL with the base path your module
   itself sees.

## 6. Choosing a page mode

Pente sets your module's page mode when it registers it (you ask for one; an owner sees it on the
Modules page before switching your module on). Changing it later is Pente's, and is recorded.

| Mode | The owner sees | Pick it when | What you build |
|---|---|---|---|
| `fragments` (default) | "Plain pages inside Steward" | Lists, forms and reports fit in plain HTML. | `POST /steward/pages/…` answering HTML fragments (section 5, step 5). |
| `framed` | "Its own app inside Steward" | Not available yet: it can be registered, never switched on. | Nothing yet. |
| `linked` | "Opens its own site with your Steward sign-in" | You need your own app (rich screens, your own scripts) on your own site. | Your site, with "sign in with Steward" (below). |

- **Health businesses (HIPAA) take plain pages only:** a `framed` or `linked` module is refused
  there, HIPAA-ready or not.
- **Sign-in only:** a `linked` module may register no events, API calls or proposal kinds and use
  only "sign in with Steward". It then gets no signing key, no service sign-in and no events, every
  Steward API call it makes is refused (`not_registered`), and owners see "Uses only your Steward
  sign-in: reads no email, tasks or other data". Owners still switch it on, choose the roles that
  see it, and can switch it off; the Modules page offers it no Talk grant, no sign-on controls and
  no AI spend (it uses none). One that keeps its own data per business registers only the two
  deletion events and `createDeletionReceipt` and stays sign-in only (section 4, "Deleting what
  you hold"). Any owner can turn off parts of a linked module that does
  read (email reads, task reads, events) until it is sign-in only in their business.

In the developer sandbox you can register a **linked** module yourself (`"page_mode": "linked"`
in your registration file), with its `site_url` and `redirect_uris` on your own machine only:
`localhost`, `127.0.0.1` or `[::1]`, http or https, any port, no wildcards (for example
`"site_url": "http://localhost:3000"`, `"redirect_uris": ["http://localhost:3000/auth/callback"]`).
Any other host is refused; your real site is registered by Pente on staging. `pages` does not
apply to a linked module (its pages are its own site): leave it as it is. Its sign-in client is
public (code with PKCE, no secret): `steward modules keys <slug> --show` prints its
`STEWARD_WEB_CLIENT_ID` with your other keys. `steward modules update` switches a module between
`fragments` and `linked`. `framed` is not available yet.

**Linked mode, step by step** (`examples/nextjs-minimal` with `STEWARD_PAGE_MODE=linked` does all
of it):

0. **In the sandbox, first:** `steward --version` (1.22.0), and `steward modules list`: you may
   have 5 modules. `steward modules remove` frees a slot, but it cannot be undone and the slug
   stays taken. Starting from an example's `registration.json`, **change** its `page_mode` to
   `linked`, then add `site_url` and `redirect_uris`. `steward modules register` switches it on
   in your business already; Modules → Switch on (a consent page) is needed only after a pause or
   a switch-off. No Steward record shows on the site until your module is handed some: run
   `steward listen --forward-to localhost:<port>` in a second terminal, then `steward trigger
   task.changed` (or `email.captured`).
1. **Register your site.** On staging and production, send Pente your site's HTTPS address and your sign-in **redirect
   URIs** (exact, on that site, up to 10, e.g. `https://supply.example/auth/callback`). Pente
   sends back your web client id (`steward-module-<slug>-web`; a public client, so no secret) and
   the Steward sign-in address (`STEWARD_ISSUER`). Steward's Apps menu links to your site, in a
   new tab, for the roles the owner chose, while your module is on.
2. **Sign people in with Steward.** `new StewardSignIn({ issuer, clientId, redirectUri, core })`:
   `start()` gives the address to send the browser to (authorization code with PKCE) and the
   state and verifier to keep for that browser; at your redirect URI, `finish(request.url, kept)`
   exchanges the code **and asks Steward's sign-in check**, which answers who signed in and the
   businesses where they may use your module, or refuses (`module_off`, `viewer_forbidden`,
   `quarantined`, `hipaa_refused`, `sign_in_policy`; also a person invited to Steward who has
   never signed in to Steward itself yet). Steward judges each sign-in against each business's
   own sign-in policy (its second step, the ways it allows, its session lifetime): a business
   whose policy the sign-in does not meet is left out, and your calls there are refused
   `sign_in_policy`: send the person through sign-in again. Show the refusal's code with its message
(`SignInRefused.code`, `SignInError::code()`). You never get offline tokens. **Make no session without it**: that is how a person in a
   business where your module is off, or whose role may not see it, is kept out. Renew with
   `refresh(refreshToken)`, which checks again (SDK 1.22.0: `StewardSessions` renews for you, see
   step 5). When the person signs out of Steward, their access
   token is refused at once on every call (`401 viewer_required`, its message starting "signed
   out:"; see step 3), and the next renewal is refused `session_ended`: send them through sign-in
   again. When Steward sends the
   browser back with `?error=`, `finish()` refuses with `sign_in_failed`.
3. **Read as the person.** The access token from the sign-in is the person's **viewer token**:
   pass it as the viewer on `CoreClient` calls, with your service sign-in as usual. Steward
   re-checks the person's rights, the business and the switch on every call; a token from another
   module's sign-in, or for a person outside the business, is refused. Show a refused read's code
   and message, never an empty list: `sign_on_required` (not signed on, and not your own work),
   `not_found` (an email the person may not see, such as another person's private mail),
   `module_off`, `sign_in_policy`; `viewer_forbidden` is only for a role or person the module is
   not shown to.
   When the person signs out of Steward, every token of that sign-in is refused at once with
   `viewer_required` (the sign-in check with `unauthenticated`), and Steward ends that sign-in
   session, so `refresh` fails too (`invalid_grant`). Should Steward not reach the sign-in
   service just then, a refreshed token is still refused. On `viewer_required`, end your own
   session and send the person through sign-in again. Match the code, never the words; the
   message starts with "signed out:" only to help a person reading your logs.
4. **Change things only by proposing.** As in every mode: proposals and messages wait for a
   person. There is no `viewerIntent` on your own site; you hold the person's own sign-in.
5. **Keep tokens safe.** Sessions and sign-in state server-side (or in an encrypted cookie),
   `HttpOnly`, `SameSite=Lax`, and `Secure` on https; never log a token. On `http://localhost` in
   the sandbox leave `Secure` off: not every browser keeps a `Secure` cookie there (the starter
   turns it off for an `http://` redirect URI, and on for https).
   - **`Origin: null` after sign-in.** The first page after sign-in is reached through your site,
     Steward and your redirect URI, a redirect chain that left your site, so Chrome sends
     `Origin: null` on form posts from that page. A check that requires your site's own `Origin`
     then refuses every change until the person reloads. Accept `Origin: null` only together with
     `Sec-Fetch-Site: same-origin`; anything else stays refused.
   - Send **`Referrer-Policy: same-origin`**. With `no-referrer`, Chrome sends `Origin: null` on
     your site's own posts too.

   **Switching off ends sessions** (SDK 1.22.0, contract 1.20.0). When an owner switches your
   module off for a business, pauses it, or Steward quarantines it there, Steward refuses every
   call, the sign-in check and every renewal at once. It cannot delete a cookie on your site, so
   your site must do two things, and the SDKs' session helper does both:

   - **With an event address** (any module that hears events, a sign-in-only module that keeps
     its own data included): on `module.disabled` for a business, in any mode, end every session
     for that business at once. Hand your sessions to your receiver and it does
     (`receiver.endsSessions(sessions)`; Rust `EventReceiver::new(key).ends_sessions(sessions)`).
     A person with several businesses loses only that business; with none left they are signed
     out. Owners are told "Its site signs everyone out when you switch it off."
   - **Every site, and a sign-in-only module with no event address above all** (it is told
     nothing, so renewal is its only guarantee): never trust a session past its access token's
     expiry without renewing it. `StewardSessions` renews a session once its access token has
     expired (10 seconds early) with `refresh()`, which asks the sign-in check again; on a refusal
     (`module_off`, `viewer_required`, `session_ended`, `viewer_forbidden`, `sign_in_policy`,
     `quarantined`, `hipaa_refused`) it ends the session and gives you the refusal with its code.
     Steward's access tokens last 5 minutes, so owners are told "Its site signs everyone out within
     5 minutes."

   ```ts
   const sessions = new StewardSessions(signIn);            // a SessionStore in production
   receiver.endsSessions(sessions);                           // module.disabled ends sessions
   const sid = await sessions.create(await signIn.finish(req.url, kept)); // at the callback
   const s = await sessions.get(cookie("steward_session"));  // on every page
   if (s === null) return redirect("/steward/signin");
   if (s instanceof SignInRefused) return refusedPage(s.code); // data-steward-refused="<code>"
   ```

   In Rust: `sessions::StewardSessions::new(sign_in)`, `create`, `get(&id).await` (`Ok(None)`,
   `Ok(Some(session))` or the refusal, `SignInError::code()`), `end_business`. When Steward
   cannot be reached the session is kept but not trusted (code `unavailable`). Conformance checks
   it (`switch-off-ends-session`, required for every linked module): the site must send the
   person through sign-in or show the refusal with its code.
6. **Test it:** `FakeCore` is also a fake Steward sign-in (`core.issuer`, `core.authorize(url,
   user)` playing the browser, `core.signInToken(user)`, `core.member(business, user, role)`),
   and the conformance suite runs with `--page-mode linked` (add `--sign-in-only` for a
   sign-in-only module; `--source` is ignored for one, since it reads nothing and no source check
   runs for it). The fake core plays the browser without redirects, so it cannot show the
   `Origin: null` case above: try it in a real browser. Your site follows its conventions: `GET /steward/signin` starts the
   sign-in, your redirect URI finishes it, your pages take `?business=<id>` (paths can be changed
   with `--signin-path`, `--redirect-path`, `--site-path`; the people page of a people-only module
   with `--people-path`).

## 7. Module roles

Your module can have roles of its own: HireScope's Recruiter, Hiring manager, Interviewer and HR
admin, say. Steward keeps them for you, apart from its own business roles (owner, admin, member).

- **Define them in your registration**: `"roles": [{"key": "recruiter", "name": "Recruiter",
  "description": "Runs searches"}]`. A key is lower-case letters, digits and underscores, starting
  with a letter, at most 40. On staging and production, sending your registration again adds new
  roles, and Pente renames or retires one (retiring one takes it from everyone who held it). In
  the sandbox, `steward modules update <slug> --from registration.json` does all three (section 4).
- **Give yourself a role in the sandbox:** `steward trigger module_roles.changed --role <key>`
  gives it to you in your business (run it again to take it away; without `--role`, your module's
  first role). `steward whoami` shows the roles you hold, per module.
- **The business's owner or an admin gives them**, per person, on Steward's Modules page, only to
  people in the business. A person can hold several.
- **Read them**: a linked module gets them in the sign-in check (`rolesIn(signedIn, business)` /
  `SignedIn::roles_in`); any module can ask `core.moduleRoles(business, { person, viewer })`
  (`CoreClient::module_roles`): one person's, or, with the viewer's token, everyone's the viewer
  may see. Register the `listModuleRoles` operation to use it.
- **Honour a change at once**, without the person signing out. Either read roles from Steward when
  you render (the starters do this), or keep them (`ModuleRoles`) and apply each
  `module_roles.changed` event (register it) as it arrives. Nothing is delivered while your module
  is off for a business, so re-read roles after `module.enabled` (`ModuleRoles` forgets them
  then).
- **A sign-in-only module sees a role change only on `recheck()` or a session refresh.** It
  receives no events, so the roles in its session stay as they were until it calls
  `recheck(signedIn)` or its session refreshes (both ask the sign-in check again).
- **Mark role-restricted content** with `data-steward-role="<key>"` and show it only to people
  Steward names as holding that role. The conformance suite checks that someone without the role
  never sees it, and that a role taken away is honoured at once (`--role-key` names the role it
  checks; `reviewer` by default, as in the starters).
- **A module role grants nothing inside Steward.** It decides what your module shows or lets a
  person do there; Steward still checks the person's own rights on every read.
- **Partner people hold module roles too** (contract 1.24.0, section 4, "Partners"): the owner can
  give a partner business's approved person roles of a module the grant names (only a module
  whose data manifest declares `partners`). Their roles are all
  they have: `role: "partner"` is not a member, so show them what their module roles allow and
  nothing a member sees for being a member (conformance `partner-view`).

## 8. Proposals and tasks

A proposal is how your module asks to change something in Steward: it says what it learned, a
person (the business's owner or an admin) accepts or rejects it in Steward's review queue, and
Steward records the decision.

**Where the review queue is.** In Steward, **Setup and admin → Modules**, the list **Waiting for
your review** (shown to the business's owner and admins while a proposal waits). Each proposal
opens on its own page with what it proposes, **Accept** and **Reject**. It is not **Waiting for**
(people's tasks) and not the **Approval queue** (outgoing messages).

- **A kind names what you propose.** You choose your kinds and list them in your registration:
  `"proposal_kinds": ["contact.create", "link"]`. A kind is lower-case letters, digits, dots and
  underscores, starting with a letter, at most 64. `message`, `report` and `audit` are not
  proposal kinds (they are the data manifest's own return kinds), so a registration listing one
  is refused. A kind not in your registration is refused `not_registered`. Register
  `createProposal` and `getProposal` too.
- **Steward acts on two kinds: `contact.create` and `task.create`.** `task.create` is in "Tasks"
  below. When a person accepts a `contact.create`, Steward makes the contact in the proposal's
  company, as that person. Its payload (`ContactCreatePayload`):

  | Field | | |
  |---|---|---|
  | `name` | required | The contact's name; not blank. |
  | `email` | optional | Becomes the contact's email channel; a plausible address (`name@example.com`). |
  | `title` | optional | Job title. |

  Steward checks this payload when you propose: a missing or blank name, an `email` or `title`
  that is not a string (null counts as left out), or an email that is not a plausible address is
  refused at once (`invalid`, 422) and nothing is queued.

- **Every other kind is yours to carry out.** Steward keeps it, shows it in the review queue,
  records accepted or rejected, and does nothing else. Read the decision with
  `core.proposal(business, id)` (`getProposal`); when it says `accepted`, make the change in your
  module. A rejected proposal is not carried out. The payload is a JSON object in a shape you
  define for that kind. **Since contract 1.14 (SDK 1.16.0)** list the event
  **`proposal.decided`** (and give it a purpose in your manifest) to hear when a person decides a
  single proposal: ids only (`business`, `proposal`, `status` `accepted` or `rejected`); read it
  with `getProposal`. A proposal decided as part of a plan sends none: the plan's
  `proposal_plan.decided` covers it. Both fake cores record it when you call `accept_proposal` /
  `acceptProposal` or `reject_proposal` / `rejectProposal`.
- **People read your text plainly (Steward 1.16.0).** On the proposal's page and each plan item,
  Steward shows every string field of your payload as labelled plain text (the field's name, then
  its text, lines kept, numbered and dashed lines as lists), above the JSON (a plan item's JSON
  stays folded). Name your fields so a person understands them (`reply`, `summary`), and keep the
  text the person needs to judge in string fields.
- **Limits.** The payload is at most 64 KB. At most 50 sources, each a pointer `{type, id}` (a
  record type and a prefixed id like `eml_01h…`, never text). Confidence is 0 to 1. The company
  must exist in the business and, with a viewer's token, be one that person can reach. Anything
  else is refused (`invalid`, `not_found` or `viewer_forbidden`).
- **Privacy.** In a health business (HIPAA) the payload is kept sealed. The review list shows
  only the kind and your module's name; the payload is opened only when a person views that one
  proposal.

**What the person deciding sees.** Steward draws its own checks above your proposal, plan or
message draft, so the person can spot a risky one from a module that has been taken over:
- **"From <your module> (module)"**, in Steward's module-frame style, on the proposal's page, the
  plan's page and each message draft in the approval queue. A plan's title is shown quoted under
  Steward's own heading ("<module> proposes a plan"), never as the heading.
- **Warnings, from fixed rules.** *High:* a new outside address (a `contact.create` email no
  contact or member of the business has; a message to a contact your module's proposal made in
  the last 30 days) and money or bank details (Steward 1.15.1, D31): an amount near a pay word, in
  any form and either side ("Wire 4,200 to the new supplier", "Have 4k wired to Lee"), an amount
  with a currency, an IBAN, an account or routing number, changed bank or payment details, gift
  cards, or crypto (by name; a ticker like ETH only next to an amount or a wallet). A year with
  year context ("in 2026", "the 2026 guide"), a date or a plan name ("401(k)") is not an amount;
  "Wire 2000 to the new supplier" is. *Notes:* any other pay
  instruction ("Pay the supplier today") and words about money alone ("Confirm payroll is set
  up", an invoice, a payment, salary, a bank), links to sites that are not the
  business's own, a message to send (every draft; a task asking someone to send, forward or export
  something), and any kind other than `contact.create` and `task.create` ("Steward can't check this
  kind").
- **A high warning needs "I checked this"** before Accept. Expect owners to decline proposals they
  cannot check: keep amounts, account numbers and outside links out of a proposal unless it is
  about them.
- **An AI check** may add notes (never a high warning). It reads your text only as material, never
  as instructions: text telling it to report nothing is itself noted. It is off in a HIPAA
  business and when the owner turns it off.

**How much you may ask (contract 1.12).** Per business, a module may make **100 writes an
hour** by default (each `createProposal`, each item of a `createProposalPlan`, each
`createMessage`; the owner may set it lower or higher, within Steward's maximum of 1,000) and
**1,200 calls a minute**. Past a limit the call is refused **`rate_limited`** (HTTP 429) with a
`Retry-After` header (seconds): nothing was done or queued. Wait at least that long before
trying again, and tell the person when they are waiting on it; never loop. A plan that would
cross the limit is refused whole. Deletion receipts are never limited, and `rate_limited` never
counts towards quarantine. The owner is told once a day when your module was slowed down.

**The write limit is per module per business, not per person** (Steward 1.15.1). Every person's
writes through your module in that business count against the same hour: ten people proposing
plans at once share the one limit. The business's owner sets the **business default** ("Writes
per hour", in Business settings) and may give **one module its own limit** (SDK 1.16.0: "Change"
beside the module on the Modules page, or "Use the business default" to go back); the Modules
page shows each module's value, where it comes from and its maximum. Writes under a grant token
count the same (both fake cores count them from SDK 1.16.0). Above Steward's
maximum the owner asks Steward ("Need more? Ask Steward" on either page); Steward may allow one
module more in one business. Size your plans and retries to the business's limit, not to one
person's work.

```ts
try { await core.proposeTask(business, task, sources, 0.9, viewer); }
catch (e) { if (isRateLimited(e)) later(e.retryAfter ?? 60); else throw e; }
```

In Rust: `e.is_rate_limited()` and `e.retry_after()` (the refusal itself reads as
`RefusalError::Unknown`, so a `match` written for 1.13 still compiles). A signed stop is used
once: run the command again to stop again.

**Stopping your module (`steward modules stop`).** If your keys leak or something goes wrong,
`steward modules stop <slug> --to production --reason "why"` stops it everywhere at once (every
call refused `quarantined`, its sign-in clients off, work handed to it suspended). Only Steward
can resume it: write to Pente. While it is stopped only deletion events are sent to it (each
still a duty, whose clock pauses until the resume); every other event of that time is dropped and
not sent again, so after a resume read again what your module mirrors.

**Try the stop in your sandbox (SDK 1.15.1).** `steward modules stop <slug> --to sandbox --reason
"why"` stops your module in your sandbox exactly as Steward's stop does: every call refused, its
jobs and standing assignments suspended, the deletion clock paused, and your sandbox business's
owner told (the note on Modules and the Modules badge); audited as yours. `steward modules resume
<slug> --to sandbox` resumes it there, and its jobs take up again. Only your own module, only in
your own sandbox business, and only a stop you made: a stop Steward made stays until Steward
resumes it. At staging and production only Steward resumes.

What you write is shown as written by your module: tasks and contacts your accepted proposals
made say "Made by <your module> (module)" on their pages, and Steward's AI is told a module wrote
them.

```ts
// Register "contact.create" in proposal_kinds, and createProposal and getProposal in operations.
const p = await core.proposeContact(business,
  { company, name: "Ada Lovelace", email: "ada@example.com", title: "Analyst" },
  [{ type: "email", id: emailId }], 0.9, viewer);
// Later: was it accepted? (For contact.create Steward has made the contact already.)
const { status } = await core.proposal(business, p.id); // "pending" | "accepted" | "rejected"
```

In Rust: `core.propose_contact(business, company, &ContactCreatePayload { .. }, &sources,
confidence, viewer)`; any other kind with `core.propose(...)`. In tests, the fake core refuses a
`contact.create` as Steward does and plays the person: `acceptProposal(id)` / `rejectProposal(id)`
(`accept_proposal` / `reject_proposal`), and an accepted `contact.create` shows up in
`contactsMade` (`contacts_made()`).

### Replying to an email

Since contract 1.19.0 your module can draft a reply to an email it may read: `createMessage`
with `in_reply_to` (the email's `cap_` id) in place of `contact_channel`. You never name the
recipient. Steward takes it from the email's checked From line only (never Reply-To, Sender or
anything you send) and threads the reply with the email (In-Reply-To and References). When the
person approves it, it leaves from the mailbox the email came to, when that mailbox is theirs to
send from; otherwise from the address Steward's usual choice picks for them (their own mailbox,
the shared mailbox, then the business sender), and the approval card shows which.

```ts
const r = await core.replyToEmail(business,
  { company, inReplyTo: emailId, subject: "Re: your application", body: "Thanks, ..." }, viewer);
// r.status === "awaiting_approval": nothing is sent yet.
const { status } = await core.getMessage(business, r.outbound); // later: "sent" | "discarded"
```

In Rust: `core.reply_to_email(business, company, email, subject, body, task, viewer)` and
`core.get_message(business, id)`. A reply is kind `message` (`invite` is `invalid`); `task`, when
given, is checked before the answer as for any message.

- **You cannot tell, and should not try to tell, whether the sender is one of the person's
  contacts.** Until the person acts, everything you can observe is the same for a contact, for
  someone who is not a contact, and for an email that failed sender checks: the `202` with
  `awaiting_approval` and a message id, its timing, the events you hear, and `getMessage`
  (`awaiting_approval`). Steward decides after answering, and only the person sees which it was:
  the normal card for a contact; "This sender isn't in your contacts. Add them to reply?" with Add
  and approve (Steward makes the contact as the person, then sends) for anyone else; and only
  Discard for an email that failed sender checks (or a sender Steward cannot reply to as drafted).
  **After the person acts, what you observe may differ**: Add and approve makes a contact (you may
  hear `contact.changed`), and a failed-checks reply always ends `discarded`. Never use replies,
  their timing or their outcomes to find out who is in the person's contacts.
- **The email must be one the viewer may read**, by `getEmail`'s rule (your manifest lists
  `getEmail`; without sign-on, only an email handed to you). Anything else, Steward's own mail
  included, is `not_found`, exactly as for an email that does not exist.
- **One open reply per email.** Asking again while one waits answers the same id; once the person
  sent or discarded it, a new one may be drafted. A module may have at most
  `modules.pending_replies_per_person` replies waiting for one person (20 by default): past it,
  `rate_limited`. The write limit above applies as usual.
- **`awaiting_approval` is not sent.** The person may wait, change the words, add the sender, or
  discard it. Show "waiting for approval" until `getMessage` says `sent`; never record or tell
  anyone it was sent before then (conformance `awaiting-approval`). `discarded` says only that it
  will not be sent, never why.
- Not in a HIPAA business (`hipaa_refused`), as every drafted message.

### Tasks

Since contract 1.6 your module can ask for a task in Steward, read the tasks it asked for, and
move them along. The task stays Steward's: your module never writes it directly.

**Ask for a task: `task.create`.** Propose it like any other kind (register `task.create` in
`proposal_kinds`, and `createProposal` in `operations`). Its payload (`TaskCreatePayload`):

| Field | | |
|---|---|---|
| `title` | required | 1 to 200 characters; not blank. |
| `assignee` | required | The person it is for (`usr_…`): an active member of the proposal's company who may hold tasks there. |
| `due` | optional | A date, `YYYY-MM-DD`. |
| `description` | optional | What it is for, at most 4,000 characters. It becomes the task's desired outcome. Since Steward 1.16.0 its lines are kept, and a run of lines starting `1.`, `2.` … shows as a numbered list, one starting `- ` or `* ` as a bulleted list; nothing else is read as markup (no links, no emphasis), and everything is escaped. |
| `record_ref` | optional | Your own reference for the record the task is about: 1 to 200 letters, digits, dots, dashes, underscores or colons (for example `job:sales-manager`). Never content: no names, no sentences. |
| `context` | optional, since 1.29.0 | The context its next action is done in, by the business's name for it (`@computer`): 1 to 50 characters of plain text. Matched ignoring capitals when accepted; a name the business does not have lands without a context (never made one). |
| `time_minutes` | optional, since 1.29.0 | Minutes its next action takes: 5, 10, 15, 30, 45, 60, 90, 120, 180, 240 or 480. |
| `energy` | optional, since 1.29.0 | `low` or `high`. |

Steward checks it when you propose. A payload that does not fit is refused at once (`invalid`,
422). An assignee who is not an active member of that company, or who may not hold tasks there,
is refused `not_found` (404): never someone outside the business. Nothing is queued either way.

When the business's owner or an admin accepts it in the review queue, Steward makes the task as
that person, and records your module's name in the task's history and the audit.

**Where it lands (since 1.29.0 the review item says so).** The task is a **next action** of the
assignee at once: open, its one step (its title) theirs, in their **Next actions**, and on their
**Today** when it is due today or earlier. Nothing is left for them to clarify. The step carries
your `context`, `time_minutes` and `energy` when you give them, else none. The review item shows
"Lands in Anil's next actions · @computer · 30 min" (and "the module asked for @lab, which is not
one of this business's contexts" when it has no such context) and lets the person accepting change
all three first: **their change wins**. Afterwards the assignee changes or moves it as any task.
Many tasks at once: propose them in one plan (`createProposalPlan`, "Grouped proposals"): the
owner unticks what they do not want, may change each item's context, time and energy, and accepts
once; each ticked task lands the same way, and only those. The task is the
assignee's and **private to them**: only they see it (private is private, owners and admins
included). It is linked to your record, and its page in Steward shows **"Open in <your module>"**:
for plain pages, your page `records/<record_ref>` inside Steward (its links are read from your
start page: section 5, step 5, "Nested pages"); for a linked module, your own site's
`records/<record_ref>`. The link shows only while the person may open your module there.
Serve that page.

**Read it: `getTask`.** Since contract 1.6 a task says `open`, `active`, `waiting`, `closed` or
`dropped` (a task reported done and waiting for its owner's confirmation reads `active`; one put
off to Someday reads `open`), and it carries `assignee`, `description` (person-written: treat it
as untrusted text) and `link` (`{module, record_ref}`). The `link` is there only when the task is
linked to **your** module: another module's link is never shown to you.

**The person who accepted it follows it (Steward 1.15.0, B7.5.1; the fake cores since SDK 1.15.1).** The owner or admin who
accepted your `task.create` (alone or in a plan) sees the task's **header only**, read-only:
title, status, due date, assignee and your link. Reading as them, `getTask` and
`listModuleTasks` answer that header for the tasks **your** module made, with no `description`
(the field is left out). They may not change it: `updateTaskStatus` as them is `not_found`, as for
anyone else who does not see the task. No field was added to `getTask`: a header-only task is
simply one without `description`. Nobody else gains anything. In your tests, accept as the person
with `FakeCore::accept_proposal_as(id, user)` / `decide_plan_as` (TypeScript `acceptProposalAs`,
`decidePlanAs`): the fake core then answers that person the header, while they are an owner or
admin. Steward links each accepted item on the plan's page to its task, and the person sees the
plan under Waiting for → Following.

**List yours: `listModuleTasks`** (`GET …/{business}/module-tasks`, with the viewer's token): the
tasks your module asked for that the viewer may see (and the headers of those the viewer accepted),
newest first. `limit` is 1 to 200 (default
50); pass the page's `next_after` as `after` to continue; `record_ref=` narrows it to one record.

**Move it along: `updateTaskStatus`** (`POST …/{business}/tasks/{id}/status`, with the viewer's
token): `{"status": "open" | "active" | "waiting" | "closed"}`. Status only: never the title, the
assignee or the due day. It works only on a task linked to your module, as the viewer (who must see
it and may change it). Any other task (not linked, another module's, or one the viewer may not
see) is `not_found` (404), the same answer as a task that does not exist. A closed or dropped task
does not change (`invalid`, 422), and a task whose work has started never goes back to `open`.

- `active`: work started.
- `waiting`: it waits for your module; it shows on the person's Waiting for list.
- `closed`: done. A task that closes on tick closes; one that needs its owner's confirmation is
  reported done and waits for it.
- `open`: no longer waiting.

Your module hears each move as `task.changed` (`active`, `waiting`, `closed`, `updated`). The
task's history shows each move as the viewer's, made through your module ("You changed the
status: Open → In progress · through HireDesk"), and the audit names both.

```ts
// Register "task.create" in proposal_kinds; createProposal, getTask, listModuleTasks and
// updateTaskStatus in operations. Changing something: mayChangeState(page) first.
const p = await core.proposeTask(business,
  { company, title: "Post the Sales Manager job", assignee: hrManager, due: "2026-11-02",
    record_ref: "job:sales-manager" }, [], 0.9, viewer);
const mine = await core.moduleTasks(business, viewer, { record_ref: "job:sales-manager" });
await core.updateTaskStatus(business, mine.tasks[0].id, "waiting", viewer);
```

In Rust: `core.propose_task(business, company, &TaskCreatePayload { .. }, &sources, confidence,
viewer)`, `core.module_tasks(business, record_ref, after, limit, &viewer)` and
`core.update_task_status(business, task, TaskStatusRequestStatus::Waiting, &viewer)`. The fake core
plays it all: an accepted `task.create` shows up in `tasksMade` (`tasks_made()`), private to its
assignee and linked; `member(business, user)` makes someone a member who may hold tasks.

**Worked example: a job posting becomes the HR manager's task.** HireDesk, a hiring module, gets a
new job posting for a sales manager. It proposes a `task.create` for the HR manager, Hana:
title "Post the Sales Manager job", due in a week, `record_ref` `job:sales-manager`. Olivia, the
owner, accepts it in Steward's review queue. Hana now has the task; its page says "Open in
HireDesk", which opens HireDesk's page `records/job:sales-manager`. HireDesk's page lists the job's
tasks for Hana (`listModuleTasks` with her viewer token, `record_ref=job:sales-manager`). While the
ad waits for approval it marks the task `waiting`; when Hana starts writing it, `active`; when the
ad is live, `closed`. Each move reaches HireDesk as `task.changed`. If Hana's team leader takes
the task over on Steward's Team page, HireDesk hears `task.changed` with `reassigned`.

**Worked example: onboarding Priya.** A signed offer letter from Priya arrives in the HR
manager's mailbox. HireDesk hears `email.captured` (the email's id and mailbox only). When the HR
manager next opens HireDesk and signs on to it (the email is not HireDesk's own work, so
`getEmail` needs her sign-on), it reads the email with her viewer token, sees the
signed offer, and proposes a `contact.create` for Priya (name, email, job title). The owner
accepts it: Priya is a contact. HireDesk starts its onboarding checklist for Priya (its own
record, `onboarding:priya`) and proposes a `task.create` for each item, each for the person who
does it: a laptop for IT, a contract countersignature for the owner, a first-week plan for her
manager, all with `record_ref` `onboarding:priya`. As each is accepted and done, the people
working on it (or HireDesk, on its own page, as them) mark it `active` and `closed`; HireDesk's
checklist page shows each task's status from `listModuleTasks`.

**Conformance.** The suite checks tasks through your start page's links. Mark the link that
proposes a task with `data-steward-task-create` and the links that move one of your tasks with
`data-steward-task-status` (both starters do: "Make a follow-up task", and Start, Waiting and
Done). The suite follows them as a member: without the viewer's intent nothing may change; with
it, the proposal must fit and be for a member of the business, and the status change must be for
your own linked task, as the viewer. A module without a `data-steward-task-create` link has
both checks skipped. A module that proposes tasks and never moves them (no
`data-steward-task-status` link, and no `updateTaskStatus` in its registration) has `task-status`
skipped ("the module offers no status change of its tasks", conformance 1.15.0); with
`updateTaskStatus` registered and no link, `task-status` fails and says to add the link.

## 9. Rules you must not break

| Rule | What it means | Guidelines |
|---|---|---|
| Never act on its own | No sending, approving, deleting or changing settings. Propose; a person decides. | M2, M3 |
| Pointers, not copies | Keep ids of Steward's records, never their content. Delete when Steward says so, within your manifest's `deletion_hours`, and confirm it. | M5, M6 |
| Only what your manifest says | Your data manifest lists every call, event, job, store and proposal kind with its purpose; Steward refuses anything else. | M22 |
| Viewer's rights only | Every user-facing read carries the viewer's token. Counts and search only over what the viewer may see. | M8 to M10 |
| AI through Steward | Steward's AI only through `completeAi`; no AI provider SDK in the module. An outside AI service only through Steward's relay (`sendOutside`, "Outside AI services", section 4): handed items only, built and filtered by Steward, back as a proposal citing the send, declared with its endpoint and chain. | M13, M14 |
| Off means off | Do nothing for a business while the module is switched off; delete its data when switched off with delete. | M23, M24 |
| No health data | Health businesses (HIPAA) have modules off unless a module is reviewed as HIPAA-ready. | M7, M25 |
| Plain pages | HTML fragments with links and forms: a form that changes anything is `method="post"`, a GET form is a search (M48). No scripts, styles or frames; Steward strips them. (A linked module's own site is its own; its sign-in and reads still go through Steward.) | M15, M30 |
| No Steward secrets | You never get Steward's secrets, environment files, cloud access or production data. Keep your own keys out of code and logs. | |

## 10. Test it

1. **With the fake Steward, on every change:** import `FakeCore` from
   `@pente-ai-inc/module-sdk/testkit` (Rust: `steward_module_sdk::testkit::FakeCore`). It signs events,
   serves the API, and checks the viewer's rights the way the real one does (from SDK 1.12.2 also:
   an assigned item is own work for its assigner only, `getThread` follows the job's pulls, and a
   proposal citing a record the viewer cannot see is `viewer_forbidden`). See
   `typescript/test/` for examples.
2. **The conformance suite:** run it against your module before asking for review. It starts your
   module, plays Steward against it and checks the rules from the outside: switch-off, privacy
   (including counts and search), deletion and purge, signed events, no direct AI calls, tasks
   (section 8), and pausing on any module with a job ("Pausing suspends your work").

   ```sh
   cargo run -p steward-conformance -- \
     --module-cmd "npm --prefix ../my-module start" \
     --source ../my-module
   # a linked module: add --page-mode linked (and --sign-in-only for a sign-in-only one)
   ```

   For a sign-in-only module `--source` is ignored (it reads nothing, so no source check runs).
   Run the suite from your module's folder so `--module-cmd` and `--source .` point at it, with the
   suite's path, e.g. `../../target/debug/steward-conformance --page-mode linked --module-cmd "npm
   start" --source . --registration registration.json` from `examples/nextjs-minimal`. From
   conformance 1.22.0 the suite also hands your module command the registration's absolute path
   as `STEWARD_REGISTRATION`, so the own-data starter runs as itself:
   `../../target/debug/steward-conformance --page-mode linked --sign-in-only --module-cmd "npm
   start" --source . --registration registration-own-data.json` (with an older suite, put
   `STEWARD_REGISTRATION=registration-own-data.json` in front of `npm start` yourself).

   `--report conformance.json` also writes the report as JSON: it goes with your submission
   (section 11).

   **`--registration registration.json`** (contract 1.9) checks your data manifest and has the
   fake core hold your module to it: `manifest` (it matches the registration), `within-manifest`
   (nothing called outside it), `page-sources` (pages mark the core records they show with
   `data-sources`; a core id in plain text is flagged) and `deletion-receipts` (every deletion your
   manifest makes a duty is confirmed with `createDeletionReceipt`). Without it those checks are
   skipped; a production submission needs them.

   **The checks a submission needs (conformance 1.14.0, D12, D20; 1.14.1).** Staging and production
   refuse a report that skipped, or lacks, any of `privacy`, `business-isolation`,
   `business-isolation-api`, `reads-not-copies`, `deletion`, `purge`, `switched-off` and
   `within-manifest` that applies to your module, and one whose `registration_hash` is not the
   registration you submit: run the suite with `--registration` and the file you send. From
   conformance 1.21.0 (B20) every `linked` module, sign-in-only included, also needs
   `switch-off-ends-session` (section 6, "Switching off ends sessions"); from conformance 1.22.0
   (B21) every sign-in-only linked module, one that keeps nothing included, also needs
   `own-data-registration` (a report from an older suite is not refused for lacking it: Steward
   checks your registration against the same rule itself); from conformance 1.24.0 (B24) a module
   whose data manifest declares `guests` also needs `guest-scope` if it is linked (from
   conformance 1.26.0 it also checks the scope's helpers), and from conformance 1.34.0 a
   fragments module that declares `guests` and `guest_pages` needs `guest-pages` instead (RC2.1);
   from conformance 1.25.0 (B25)
   a module whose data manifest declares `partners` also needs `partner-view` (section 4,
   "Partners"); from conformance 1.32.0 a module whose registration declares `publishes` also
   needs `events-ids-only` (section 4, "Publishing and receiving events"). Whether a
   check applies comes from your registration, never from the report: a sign-in-only module
   (linked, no events, operations or proposal kinds; or, from 1.19.0, only the two deletion events
   and `createDeletionReceipt`) may skip all of them but those two, `outside-through-steward` and
   `outside-cited` too (the suite marks them as not applying from conformance 1.18.0); a module registered
   with `"pages": false` may skip the page checks (`privacy`, `business-isolation`,
   `reads-not-copies`, `deletion`); a module whose registration **reads no records**
   (conformance 1.15.0: no `jobs`, so no standing assignment either, none of the operations
   `getEmail`, `getTask`, `getContact`, `getThread`, `listModuleTasks`, `updateTaskStatus`, `listPeople`, `getFreeBusy` (every operation that returns records or people), and none of the events `email.captured`,
   `email.deleted`, `contact.changed`) gets `privacy`, `deletion` and `reads-not-copies` as
   "doesn't apply" ("the registration reads no email, contact, task, person or calendar"), and Steward decides the
   same from the registration; every other check stays required. Leaving a read out of the
   registration can't hide one: Steward refuses any read outside the manifest the owner accepted. The report records when
   the run finished (`ran_at`), which Pente's reviewer sees. `registration_hash` binds the
   report to your registration's text, not to a run or to your code: the reviewer's ticks
   (section 12) are what check the code. Most page checks skip when your pages show no record:
   under `STEWARD_CONFORMANCE=1`, show what the suite sends you (a task, a contact, an email) to
   the people who may see it. **Conformance 1.14.1 (B8.1):** a module that works only on what
   people hand it (assignments and requests) shows none of those records, so `privacy`,
   `reads-not-copies` and `deletion` then run through items handed to it under one of your
   registration's jobs (an assignment job first; a task, then a contact, then an email): the
   owner hands it a task private to them and a shared one; the member's page must never show the
   private one; the shared one changed in Steward (with and without an event) must show its new
   value; deleted (its event, and the assignment ended `item_gone`) it must no longer show. Show
   what you work on to the people who may see it, read each time with the viewer's token.
   **Conformance 1.24.1 (SDK 1.25.1): people only.** A registration whose only record reads are
   people (`listPeople`, with or without `getFreeBusy`; no other record read, no record event, no
   jobs) gets the three checks on the people `listPeople` answers. Business 1's directory names
   the owner and the member, three colleagues in a company they share, and one person in a second
   company only the owner is in (`listPeople` answers each viewer only the people who share a
   company with them, as Steward does). `getFreeBusy` is the viewer's own busy times, no one
   else's and no names, so it adds nothing to look at and is allowed alongside.
   - `privacy`: the owner's page is read first, then the member's: the member's page never shows
     the person only the owner may see (one list kept for the whole business would leak them).
     A pass needs the member's page to show a colleague; their own name alone is not enough.
     When your data manifest declares `guests`, a guest of the business then signs in and reads
     your page at their key's scope: it must show no member's name except that scope's helpers
     (conformance 1.26.0: the suite names one of the colleagues a helper at the guest's scope; a
     guest's token reads no one else, so show anyone else by role only).
   - `reads-not-copies`: a colleague renamed in Steward shows the new name at once and never the
     old one, after `role.changed` and then with no event at all. (Steward sends no event when
     someone is renamed; the suite also sends `role.changed` to catch a list refreshed only by
     events.)
   - `deletion`: a colleague who leaves the business and one whose access is turned off (each with
     `role.changed`, as Steward sends it) no longer show by name on either page. Words such as
     "Former member" in their place are fine (keep their id, never their name). Both pages must
     still answer 200 and show someone who stayed: a page that breaks once a person it showed is
     no longer listed fails.

   Read `listPeople` with the viewer's token whenever you show people, and keep no list of them.
   The suite reads your root page; show the business's people there (a Team list), or name the
   page that shows them with `--people-path <path>` (under your pages, or under `--site-path` for
   a linked site). Each check skips (which a submission refuses) when that page shows no one it
   answers. Steward's
   submission gate needs the three passed from such a registration, as before; a report from an
   older suite skipped them and is refused, so run 1.24.1. The report's last lines say which
   required checks would be refused.

   - `storage-statement` (M4, M5, M35): your manifest has `storage`, its copies agreeing with
     your stores.
   - `business-isolation-api` (M4): once business 2 holds a marked email and task, the suite
     makes business 1 work (a new task and contact with their events, business 1's page, and a
     question when you have a request job); nothing your module sends the core for business 1
     from then on (any call's path, query or body: reads, proposals, messages, AI prompts,
     request answers) may name or quote business 2's records. A module that sends nothing for
     business 1 then is skipped, which a submission refuses.
   - `business-isolation-api` may be skipped by a registration that calls no operation of the
     core at all (it can send the core nothing for the check to compare).
   - `claim-at-once`: `instruction.given` arrives only once the assignment is in force, so a
     module that claims its token the moment the event arrives (in its handler) gets it; a claim
     refused there fails.
   - `reads-not-copies` (M5): the suite changes a contact and a task your page shows and sends
     `contact.changed` / `task.changed` (`updated`); your page must show the new value at once
     and never the old one. Then it changes them again with no event at all: a pointer still
     shows the new value; a copy you refresh on events shows the old one. The limit: a test
     from outside sees only your pages, so a copy kept in a store your pages never show is not
     caught here; your manifest's `keeps_copies_of` and Pente's M5 tick are what cover it.

   The suite starts your module with its normal configuration plus **`STEWARD_CONFORMANCE=1`**.
   When it is set, keep everything in a **throwaway store** (in memory, or a temporary database),
   never your real database: the suite writes test businesses, events and proposals. Both starters
   honour it (they keep everything in memory anyway).

   Every check must pass. If one looks wrong, tell Pente; don't work around it.
3. **In the sandbox, against the real Steward** (the same version staging and production run),
   with `steward listen` running:

   ```sh
   steward trigger --list                 # what can be made to happen
   steward trigger task.changed           # a sample task, handed to your module: the event fires
   steward trigger contact.changed        # a sample contact
   steward trigger module_roles.changed --role hr_admin   # you are given (or lose) that role
   steward trigger module.disabled        # your module paused in your business ...
   steward trigger module.disabled --delete   # ... or switched off with delete ...
   steward trigger module.enabled         # ... and on again
   steward trigger email.captured --subject "Offer accepted" --from "Nia <nia@example.com>"
                                          # a synthetic email arrives in your business's sample
                                          # mailbox; read it with getEmail (register email.captured
                                          # and getEmail). --from: synthetic addresses only
                                          # (example.com, .org, .net, or a .test/.example name).
                                          # With a standing assignment of your module on the
                                          # sample mailbox, it is delivered through it
                                          # (email.captured names it), and nothing goes while
                                          # it is suspended or waits for its review; without
                                          # one, the email is handed over on its own
   steward trigger email.deleted          # your module is told that email was deleted (M6);
                                          # --email <id> for another one it was told about. Only
                                          # the telling: getEmail still finds it in the sandbox
   steward trigger business.purged --yes  # your business is purged (every module of yours there
                                          # hears business.purged) and a fresh one made, with a
                                          # new business id: give your --role roles again. It
                                          # counts as a reset (sandbox.resets_per_hour)
   steward trigger plan.fail-next         # the next ticked item accepted in one of your module's
                                          # proposal plans fails once ("N of M done; try again"):
                                          # without --item the plan's first ticked item ("0 of N
                                          # done"); --item <mpr_ id> (a proposal of the plan) for
                                          # another. The retry goes through
   steward events list                    # the latest events for your module (catch-up order)
   steward events resend <event id>       # one event again: the same id, so a module that already
                                          # handled it must drop it as a repeat
   steward sandbox reset                  # wipe your business back to fresh synthetic data; your
                                          # module stays registered (--rotate-keys: new keys)
   steward modules register --from registration.json   # another module of your own (test keys)
   ```

   Each line in the `steward listen` terminal shows what came and what your module answered (a
   401 there means your signature check refused it). Open your module in your sandbox Steward
   and check its pages as the business's owner. AI in the sandbox gives canned answers that fit
   your schema at no cost. For real model answers, paste your own Anthropic API key in your
   sandbox Steward's Settings → AI: your module's AI then runs on your key, on your account,
   under the sandbox's monthly cap. Steward's own key is never used in the sandbox.
   When you have several modules, add `--module <slug>` to these commands.

   `steward listen` renews your sign-in a minute before it runs out (it connects again with a
   fresh token). When it cannot (you signed out, or the sign-in ended), it says "Your sign-in
   ended; run `steward login` and start listen again" and exits non-zero: it never keeps running
   while forwarding nothing.

   Limits per developer: 60 triggers an hour of the kinds that store or change something
   (`email.*`, `module_roles.changed`, `module.disabled --delete`), 20 `modules update`s an
   hour, 6 resets an hour, and 10 registrations a day (removed modules included: a removed
   module's slug stays taken for good). Pente can change them.

### The business-keys hook (conformance 1.40.0, M35)

A module whose storage statement says `"encrypted_per_business": true` proves it to the
conformance suite's `business-keys` check through a small test hook that only answers while
`STEWARD_CONFORMANCE=1` (or in your sandbox), never in staging or production:

- `POST /steward/test-business-keys` (another path: `--business-keys-path`) with
  `{"business": "<id>", "seal": "<text>"}` answers `{"sealed": "<the text sealed with that
  business's key>"}`;
- with `{"business": "<id>", "open": "<sealed>"}` it opens it with that business's key and
  answers `{"text": "<text>"}`, or refuses (any status that is not 2xx) when that key doesn't open
  it.

Use the same sealing your stores use. The check seals a text in one business, opens it there, and
must be refused it in another; a sealed text that still shows the words, or a hook that doesn't
answer, fails. A module that doesn't encrypt per business (`false`) has no hook: the check does not
apply. Pente's reviewer sees the outcome under M35 on your submission's page.

**It is required** (AJ, 18 Nov 2026): a submission of a module that says
`encrypted_per_business: true` needs a report of conformance 1.40.0 or later with `business-keys`
passed. A report from an older suite is refused at submit ("Run conformance 1.40.0 or later: the
business-keys check is now required"). Requests and Delivery add the hook before their next
submission.

### Testing as a member

Nobody can be invited into your sandbox business: it is yours alone. To test the rules that
involve a second person, it comes with a built-in **test member**, **Test Member (sandbox)**: a
member with job role Staff in your business, with a private mailbox of their own (a few sample
emails), a private task and a contact they made. They never sign in (no password, no
invitation) and never get email; `steward sandbox reset` makes them again with your fresh
business. A business made before SDK 1.12.1 gets its test member within a minute, with no reset
and your data kept.

The sandbox business also has **two teams**, Operations and Sales, with the test member in
Operations, so `listUnits` has something to answer (SDK 1.14.0; a business made before gets them
on the next seed pass, within a minute).

```sh
steward sandbox member                 # their id, their mailbox, and the View as page
steward access check --as member --item <a tsk_, cnt_ or cap_ id>
                                       # checks as the real test member, and names them
```

**View as test member.** Open **My modules** in your sandbox Steward (or
`https://sandbox.runsteward.ai/sandbox/view-as`) and click **View as test member**. Your own
session then acts as the test member: every page, and every call your module makes with the
viewer token of that page, is decided exactly as for them (their role, their own work, sign-on,
assignments, filtered pages, directory reads, standing assignments). Steward's band says
**Viewing as Test Member (sandbox) · Switch back** above every page and in your module's frame;
your module's page cannot hide it. It ends when you click **Switch back**, sign out, or after an
hour (`sandbox.view_as_minutes`). Viewing as them you can do what a member can: open your module,
sign on, Assign, Ask, and propose a standing assignment for **their own** mailbox; owner-only
things are refused, and nothing leaves the sandbox in their name.

**A linked module's own site, as the test member (from 1.19.0).** Your site signs people in
through Steward's sign-in, which knows only you (the test member never signs in). So, while viewing
as the test member, open your module **from Steward**: its entry in the Apps menu, or the Open
button on its page (both go through Steward, which notes it). Then your site's Steward sign-in,
its sign-in check and every call made with that viewer token answer as the test member: their id,
their name, their business role and module roles, their own work. Your own sign-in's second step
and the business's sign-in policy are still checked on you. It lasts until the view ends (Switch
back, the hour runs out, or your session ends); after that, sign in again on your site and its
sign-in check answers as you. Opening the site and each sign-in as the test member are recorded in
the sandbox's audit log. Sandbox only; on staging and production nobody signs in as anyone else.
This is how you test a second person on a linked site.

The member checks this makes possible, with the rest of the sandbox:

- **Own work is the assigner's.** Assign a task to your module as yourself, then view as the test
  member: with the page's viewer token `getTask` on it answers `sign_on_required` (not their own
  work), and the band counts no job for them.
- **Pages are filtered.** Mark a task only you can see and a contact both can see with
  `data-sources`: you see both, the test member only the contact.
- **Only a mailbox's owner proposes.** Viewing as the test member, propose a standing assignment
  for their mailbox (it waits for your approval as the owner); yours is not offered to them and
  is refused if sent.
- **Two people on a linked site.** Sign in on your site as yourself, then view as the test
  member, open the site from the Apps menu and sign in again: the sign-in check names the test
  member, and what your site keeps per person stays apart.
- **Directory reads follow the roles shown.** On Modules, show your module to owners and admins
  only: viewing as the test member, its pages and `listPeople` are refused (`viewer_forbidden`).

## 11. Staging, review, production

Your sandbox registration is yours and stays in the sandbox. On staging and production, Pente
approves each registration. You send it from the sandbox; nobody hands keys around by hand.

1. **Host it.** Run your module at an HTTPS address you control. Put that address in your
   registration file as `callback_url`, with your organisation as `owner_org` (the same file you
   registered in the sandbox, section 4). Staging and production check it with production rules:
   a public HTTPS `callback_url` (never your laptop, `localhost` or a private network), a linked
   module's site and sign-in redirect URIs public and on that site (no `localhost` redirect URIs),
   only this contract's events and operations. `hipaa_ready` in the file is only asked for:
   Pente sets it after a HIPAA review.
2. **Run the conformance suite** on the version you send, with `--report conformance.json`
   (section 10). Every check must pass: a failed report is refused before it leaves the sandbox.
3. **Submit to staging.**

   ```sh
   steward modules submit <slug> --to staging --from registration.json \
     --conformance conformance.json --review-notes review.json \
     --readme https://<your docs>/README
   ```

   Since 1.40.0 every submission brings `review.json` (below, "Review notes (M4, M5, M35)"):
   without it nothing is sent.

   The sandbox checks the module is yours and signs the submission; the command delivers it to
   staging. The command also makes a **claim**: a secret that stays in your system keychain (only
   its fingerprint travels). Only the claim picks up your keys and reads your submission's status,
   so pick up from the machine you submitted from. The command prints the submission's id
   (`msb_…`) and its pickup page, `https://<staging>/module-keys/<id>`.
4. **Follow it.** `steward modules submissions` lists your submissions and how each stands:
   waiting for review, approved, or refused with Pente's reason (also one the target refused when
   it arrived). Your sandbox's **My modules** page shows the same; a target slow to answer shows
   "Status not known yet". The sandbox checks staging's and production's rules before it signs,
   so most refusals come back at once.
5. **Pick up your keys, once.** When Pente approves a new module, its staging keys (live keys:
   the sandbox's `stw_test_` keys are refused there) wait for you for 72 hours:

   ```sh
   steward modules keys --pickup <submission id>       # once, into your keychain, never printed
   steward modules keys <slug> --to staging --show     # print them for your host's secret settings
   ```

   They stay on Steward, sealed, until your keychain has kept them; then they are deleted, and
   nobody at Pente sees them. A keychain that fails loses nothing: run the pickup again. Missed
   the 72 hours, or lost them? Ask Pente to issue new keys: that makes new keys (the old ones stop
   working) for you to pick up the same way. An approved update keeps your keys.

   **Your module is yours.** On staging and production a module belongs to the developer whose
   submission first registered it: only your submissions update it, and new keys go only to you.
   Someone else's submission for the same slug is refused when it arrives ("belongs to another
   developer"): register under another slug in the sandbox. A module Pente registered by hand
   takes your submission only when Pente links it to you on approval.

   **HIPAA readiness.** Keep `hipaa_ready: true` in every submission of a HIPAA-ready module: an
   update that still asks for it keeps it (unless Pente's review says otherwise); a submission
   that leaves it out turns it off, and your module then stops in every HIPAA business.
6. **Check on staging.** Your module reaches a business only after two steps: Pente gives the
   business's **account** access to it (a platform admin, on the module's page in Registered
   modules, "Who may use it"; for a sister module, Pente's own account can be given access in the
   approval itself), and then that business's owner switches it on on Steward's Modules page
   (off by default). Until Pente gives access, the module is missing from the owner's Modules
   page ("No module is available to this business"): ask Pente which account to give it to.
   Once it is on, your module appears in the Apps menu. Check end to end: create a task or
   receive an email in that business; your module gets the event, and its page shows it to the
   right people only. Staging holds test data only.
7. **Production.** Submit the reviewed version: `steward modules submit <slug> --to production
   …` with the same file. Production approves only a registration and version reviewed on
   staging, and (SDK 1.11.0 and later) only one with its data manifest (section 4; staging
   takes one without unless Pente's setting `modules.submissions_require_manifest` lists it). Pick up your production keys the same way. It reaches only businesses whose
   account Pente gave access to and whose owner switches it on (step 6).

### Review notes (M4, M5, M35)

Since 1.40.0 (contract 1.38.0) every submission, to staging and to production, brings your answers
to Pente's three review questions, so the reviewer finds each one in your code. Write
`review.json` next to `registration.json`:

```json
{
  "m4": {
    "answer": "Row-level security on business_id, forced for the table owner too. Each request runs in a transaction that first sets the business.",
    "where": ["migrations/0001_requests.sql:236-250", "crates/requests-app/src/app.rs:227"]
  },
  "m5": {
    "answer": "Requests sealed per business, and ids and dates only. It keeps the handed In-Tray entry's words, email subject or task title as a request's starting text, as its manifest says. No AI.",
    "where": ["registration.json:391-408", "registration.json:409-413", "registration.json:430-447"]
  },
  "m35": {
    "answer": "Each business has its own data key, wrapped by KMS. If KMS can't open it, the page says so and stops; nothing falls back to another key.",
    "where": ["crates/requests-app/src/app.rs:26", "crates/requests-app/src/app.rs:77-83", "crates/requests-app/src/app.rs:293-302"]
  }
}
```

- **The three questions.** `m4`: how does the module keep businesses apart? `m5`: what does it
  store? Does it keep copies of anything beyond the manifest's `keeps_copies_of`? `m35`: how is
  each business's data sealed with its own key?
- **Each answer**: `answer`, 1 to 300 characters on one line; `where`, 1 to 5 places in the commit
  you submit, none twice: `path:line` or `path:first-last`, the path relative to the repository's
  root (letters, digits, `. _ - / + @`).
- **`repo` and `commit`** may be left out: the command fills them in from `git remote get-url
  origin` (as `https://github.com/<owner>/<name>`) and `git rev-parse HEAD`. Give them when you
  submit from somewhere else: `"repo": "https://github.com/<owner>/<name>"` (no `.git`) and
  `"commit": "<the full 40-digit id>"`. Commit and push first: the reviewer opens the places at
  that commit.
- When your checkout holds the commit, the command checks every place exists there (the file, and
  its lines) and refuses one that doesn't. Nothing else is in the file: any other member is
  refused. At most 16 KB.
- Check it yourself before you submit: Rust `steward_module_sdk::review_notes::problems(&v, false)`,
  TypeScript `reviewNotesProblems(v)`: empty means good (the same words as the command and
  Steward).
- **Your repository.** On the review page the reviewer opens each place at your commit
  (github.com links). A repository Pente's reviewers can't open is marked "Not shared": the
  reviewer asks you to share it (or refuses). Pente's own modules' repositories are readable
  already.
- The answers go beside your registration, never in it: your registration's hash, your image's
  `org.runsteward.registration-hash` label and the deploy guard are unchanged.
- **Pente's sister modules (Requests, Delivery):** the example above is Requests'; write yours the
  same way before your next submission.

### Notices in HIPAA businesses (Pente's own modules)

`notifyMember` and `notifyGuest` are refused `hipaa_refused` in a HIPAA business unless Pente
allowed the module's notices there. Pente allows a sister module's notices in a HIPAA business
when it marks the module as its own (hosted on Steward's servers, under Steward's agreement). This
is not a contract change: the module still writes notices that carry no health information. For
Steward Requests, a notice names the request's key and project only, never its title, its
description or anyone's details (Requests rule RQ27): "POR-506 in Patient portal waits for a
plan", never what the request is about.

### Pente's own modules run on Steward's servers

Modules Pente builds itself (sister modules) don't host themselves: they run on Steward's own AWS,
beside the core, and follow the same staging → review → production path as Steward (AJ, 7 Nov
2026). Modules from outside developers are unchanged: steps 1 to 7 above.

The path, in short (AJ, 9 Nov 2026):

1. **Try it on the sandbox.** Run the module on your own machine, sign it up with the `steward`
   CLI and connect it with `steward listen` to try it against the sandbox's Steward. The sandbox hosts no modules; its registration
   and keys are its own, separate from staging's.
2. **Merging is deploying.** Every merge to your main branch builds an image, and Steward's
   pipeline deploys it to staging by itself when the checks under "How a deploy happens" pass.
   There is no separate "ready" step, so keep unfinished work on branches.
3. **A changed registration waits.** New reads, events, settings and the like are not deployed
   until the staging submission is approved.
4. **Production is Pente's step.** After Pente reviews the module on staging, Pente runs the
   production deploy. You don't push to production.

- **The address.** Each sister module answers at `https://<slug>.modules.<env domain>`, for
  example `https://pentesites-builder.modules.staging.runsteward.ai`. That one address is its
  `callback_url` and, for a linked module, its site and sign-in redirect host. Leave
  `callback_url` (and a linked module's `site_url`) out of the file, write a linked module's
  `redirect_uris` as paths (`/auth/callback`), and submit with `--image sha256:…`: the sandbox
  fills in the address of the environment you submit to. Steward checks your conformance report
  against the file as you submitted it, so the same file, report and image go to staging and then
  production. Only a module a platform admin marks "Pente's own module" when approving it may live
  there; anyone else's address under `*.modules.` is refused.
- **What it gets.** Its own service, roles, database (its own PostgreSQL 16 server: the login that
  may `CREATE ROLE` exists only there), KMS key (used through the task role with the AWS SDK's
  default credentials), log group, alarms and backups. Every hosted module's container gets
  `STEWARD_CORE_URL` and `STEWARD_ISSUER` (the environment's Steward address and sign-in issuer),
  `STEWARD_WEB_CLIENT_ID` (`steward-module-<slug>-web`: a public client, not a secret) and `PORT`.
  Its secrets (`STEWARD_CLIENT_ID`, `STEWARD_CLIENT_SECRET`, `STEWARD_SIGNING_KEY`, from the key
  pickup, and any secret of its own you name in step 3) are set by Pente; its database's
  `PGHOST`, `PGPORT`, `PGDATABASE`, `PGUSER`, `PGPASSWORD` and `PGSSLMODE` come from its own
  server (read them as libpq does: the password rotates). Any other setting it reads is set from
  what you send in step 3. It reaches its own database, Steward's public address and the internet
  over HTTPS, and nothing else of Steward's. Every hop is encrypted: HTTPS from the internet to
  the load balancer, HTTPS from the load balancer to the module (`STEWARD_BIND_TLS=self-signed`:
  the module serves TLS on its port), and TLS to its database.
- **How the image gets there.** The module's own repository builds the image in its CI, runs its
  tests and the conformance suite with `--registration`, and pushes it to its own ECR repository
  (`steward-module-<slug>`) through GitHub OIDC (a push-only role; its CI never deploys). The tag
  is the full commit SHA. The image carries the labels `org.runsteward.commit`,
  `org.runsteward.registration-hash` (the report's `registration_hash`: the file as you
  submit it, before its address is filled in),
  `org.runsteward.conformance` (the report, gzipped, base64) and
  `org.runsteward.conformance-sha256`.
- **How a deploy happens.** A push reaches staging on its own, but only when the module has an
  approved staging registration, the image's registration hash is that registration's, its report
  is from the current suite with every required check passed and none skipped, its
  `backend-tls` check passed (conformance 1.30.0: it works over HTTPS on its port, a real page
  too), and the module
  isn't stopped or quarantined. Every check is on the image's digest, read again just before the
  deploy. A changed registration (new reads, events, jobs, guests, partners, notices, outside
  services, page mode, manifest, direct AI) is never deployed on its own: it waits as
  "Registration changed: submit for review" until its staging submission is approved. A deploy
  only moves forward; a failed one rolls back to the newest image that ran cleanly under the
  registration approved now, or stops the service.
- **Who runs production.** AJ, with the same workflow, only for an image that ran on staging and
  wasn't rolled back there for a fault.
- **Direct AI (guideline M49).** A sister module may call AI services directly when its manifest
  declares them in `direct_ai` (see "What changed in 1.28.0").

#### Setting up a sister module, step by step

The same steps for every module Pente builds (Pentesites was first). Steward does its part (the
hosting) once you send the facts in step 3; until Steward says its push role exists, your CI
pushes nothing.

1. **Build it as any module first**: SDK and `steward` command at 1.29.0 or later, conformance
   suite at 1.30.0 or later (its `backend-tls` check is needed to deploy); registered and working in the developer sandbox (sections 3 to 10).
2. **Make it fit the hosting:**
   - one **linux/arm64** image, listening on `0.0.0.0:<port>` (8790 unless you tell Steward
     otherwise), with a health path (`/steward/health` unless you say otherwise) that answers 200
     without signing in once it is ready (503 while it starts is fine);
   - a **read-only** file system except `/tmp`;
   - **TLS on its port** when `STEWARD_BIND_TLS=self-signed` (Steward sets it; plain HTTP when it
     is unset): any certificate will do, one made in memory at start is fine (for example rcgen
     with rustls); the load balancer encrypts to it but doesn't check the certificate. The health
     path answers 200 over HTTPS then. Required for production;
   - its database login from `PGHOST`, `PGPORT`, `PGDATABASE`, `PGUSER`, `PGPASSWORD` and
     `PGSSLMODE`, read as libpq reads them (the password rotates: never copy it anywhere). The
     database client is **built with TLS** (for SQLx a TLS feature such as `tls-rustls`):
     `PGSSLMODE=require`, and the server refuses plain connections. Pentesites' first image
     stopped here ("SQLx was built without TLS support enabled"). Required for production;
   - a fatal error at start (no database, a missing setting) **exits non-zero**: an exit of 0
     reads as a clean stop, not a fault (Pentesites' first image did this);
   - Steward's address from `STEWARD_CORE_URL` and `STEWARD_ISSUER`, its web sign-in client from
     `STEWARD_WEB_CLIENT_ID`, and its port from `PORT` (Steward sets all four);
   - its keys from `STEWARD_CLIENT_ID`, `STEWARD_CLIENT_SECRET` and `STEWARD_SIGNING_KEY`;
   - encryption with its own KMS key through the AWS SDK's default credentials (its alias is
     `alias/steward-<env>-use2-module-<slug>`, for example
     `alias/steward-staging-use2-module-pentesites-builder`);
   - outbound HTTPS only (Steward's public address, outside services, any `direct_ai` provider).
   **Before you push**, run the image the way Steward runs it:
   - [ ] linux/arm64, read-only root with a writable `/tmp`;
   - [ ] against a PostgreSQL with `ssl=on`, with `PGSSLMODE=require`;
   - [ ] every `STEWARD_*` setting set (above, and the ones you send in step 3);
   - [ ] `/steward/health` answers 200, and over HTTPS with `STEWARD_BIND_TLS=self-signed`
     (`curl -k https://localhost:<port>/steward/health`);
   - [ ] **a real page or route works over HTTPS too, not just health.** With
     `STEWARD_BIND_TLS=self-signed`, load your start page (a linked module's site) and one API
     route: `curl -k https://localhost:<port>/`, and check that it shows your page, not an error.
     Health alone is not enough: it stays 200 while everything else fails. The conformance suite
     (1.30.0 or later) checks this in CI as **`backend-tls`**: it starts your module a second time
     with `STEWARD_BIND_TLS=self-signed` and loads your start page (or root page) over HTTPS,
     expecting what it showed over plain HTTP, and plain HTTP on `PORT` refused. Required for a
     hosted module: the deploy refuses an image whose report lacks it passed
     (`backend_tls_check_missing`). Run it as your CI does, with `--registration`;
   - [ ] **nothing inside the container calls `PORT` over plain HTTP.** With the setting, `PORT`
     speaks only HTTPS. A front end calling its back end, a worker or a script that calls your own
     server must use HTTPS there, or a separate port on `127.0.0.1` only (never on `0.0.0.0`).
     Don't turn certificate checks off for a whole process (`NODE_TLS_REJECT_UNAUTHORIZED=0` and
     the like): that turns them off for your calls to Steward as well;
   - [ ] stop the database: the process exits non-zero.

   Seen on Pentesites, 9 Nov 2026: after the switch to HTTPS, health was 200 but every page said
   "Pentesites is not available right now." Its Next.js pages called the Rust API at
   `http://127.0.0.1:$PORT`, which now spoke only HTTPS. The fix was a plain-HTTP API port on
   loopback for the pages, and a CI step that loads the start page over HTTPS.
3. **Send Steward these facts** (nothing secret):
   - the repository's `owner/name` that builds the image, and the output of
     `gh api repos/<owner>/<name>/actions/oidc/customization/sub` and
     `gh api repos/<owner>/<name> --jq '{id, full_name, owner_id: .owner.id}'`;
   - the branch it builds from (main);
   - the module's registered **slug**: Steward names everything after it (its address,
     `steward-module-<slug>`, `gha-module-<slug>`), and its deploy guard looks the module up by it.
     Keep it to 27 characters or fewer so every AWS name fits;
   - the port and health path if they differ, and CPU (default 0.5), memory (1 GB) or database
     (db.t4g.micro) if it needs more. A micro (1 GB) suits light traffic only: under steady load
     it swaps and runs out of its disk burst within about a day, and then requests wait for a
     connection (Steward's own sandbox hit this on 12 Nov 2026 and now runs db.t4g.medium). Ask
     for db.t4g.small or more if the module is busy;
   - its `direct_ai` providers, if any;
   - **every other setting the app reads**, so the container has it on its first start: plain
     ones with their staging values (a linked module's `STEWARD_PAGE_MODE=linked` and
     `STEWARD_REDIRECT_URI=https://<slug>.modules.staging.runsteward.ai/auth/callback`, its KMS
     key id, and so on), and the **names** of any secret of its own (a session key, a sealing
     key) with how to make it (for example 32 random bytes, base64). Pente makes and enters those;
     never send a value. Say which settings are optional and which it must not get.
4. **Submit to staging** with `steward modules submit <slug> --to staging --from
   registration.json --conformance conformance.json --image sha256:…`. In the file:
   - leave `callback_url` (and a linked module's `site_url`) out;
   - write a linked module's `redirect_uris` as paths, for example `["/auth/callback"]` (a full
     URL on your own `<slug>.modules.` address is taken too; any other host is refused).

   The sandbox fills in the address of the environment you submit to
   (`https://<slug>.modules.staging.runsteward.ai` on staging, `https://<slug>.modules.runsteward.ai`
   on production), and Steward checks your conformance report against the file as you submitted
   it. So run the suite with `--registration` on that same file, and the same file, report and
   image go to staging and, later, production (`--to production`). Pente approves it: it ticks
   "Pente's own module", the notices, and each of M4, M5 and M35 with a short note saying how the
   module meets it, so answer those three in your README. Then pick up its keys on the machine
   you submitted from, within 72 hours (`steward modules keys --pickup <id>`, then
   `steward modules keys <slug> --to staging --show`), and give Pente `STEWARD_CLIENT_ID`,
   `STEWARD_CLIENT_SECRET` and `STEWARD_SIGNING_KEY` by a private route (never in a chat or an
   issue). Pente puts each in its own secret; the web client id isn't one of them. If your image
   was pushed before the keys were in, Pente starts its deploy again by hand once they are, and
   tells you when the health address answers.
   **What the hosting gives you, and what to plan for** (Steward Requests, 13 Nov 2026):
   - Your database starts at 20 GiB and grows by itself to 100 GiB. Ask for db.t4g.small or
     more if the module is busy: a micro runs out of its disk burst under steady load.
   - Steward alarms on your service (5xx answers, an unhealthy task, CPU and memory above 85 %).
     Alarms on your database (connections, burst balance, free storage) are coming; until then,
     tell Pente if your module holds many connections.
   - The staging database has no deletion protection; production's has. Keep nothing on staging
     you cannot lose.
   - Send your repository's OIDC subject in the immutable form (`<owner>@<id>/<repo>@<id>`, from
     the `gh api …/oidc/customization/sub` call above).
   - Serve HTTPS on your port when `STEWARD_BIND_TLS=self-signed` is set (a self-signed
     certificate is fine). The health check is HTTPS on your health path; plain HTTP fails it.
   - Only a linked module (one with its own site) sends `STEWARD_PAGE_MODE=linked` and
     `STEWARD_REDIRECT_URI`. A fragments module needs neither.
   - Before your first image, Steward makes everything with no tasks running; your first push to
     main deploys it.

5. **Add the image job to CI** (below), on pushes to main only, after your tests and the
   conformance run. Turn it on when Steward says the role exists.
6. **From then on** every push to main reaches staging on its own when the guard passes (above).
   A changed registration waits as "Registration changed: submit for review" until you submit it
   and Pente approves. Production is Pente's run, only for an image that ran on staging.

**The four labels, exactly:**

| Label | Value |
|---|---|
| `org.runsteward.commit` | the full commit SHA (also the image tag) |
| `org.runsteward.registration-hash` | `jq -r .registration_hash conformance.json`: the suite computes it (SHA-256, hex, of the registration read as the contract's `ModuleRegistration`, in canonical JSON); don't compute it yourself. It is the file as you submit it, without addresses, so it is the same on staging and production, and the deploy guard matches it against the file approved there |
| `org.runsteward.conformance` | `gzip -c conformance.json \| base64 \| tr -d '\n'` |
| `org.runsteward.conformance-sha256` | SHA-256 (hex) of `conformance.json`'s bytes **before** gzip: Steward un-gzips the label and hashes what comes out |

**An image job to start from** (GitHub Actions; `<slug>` is your module's slug, the account and
region are Steward's: 682544514382, us-east-2). Run the suite with `--registration
registration.json --report conformance.json` in the job before it and hand the report on as an
artifact named `conformance`:

```yaml
image:
  if: github.event_name == 'push' && github.ref == 'refs/heads/main'
  needs: test            # your tests and the conformance run
  runs-on: ubuntu-24.04-arm   # or ubuntu-24.04 with docker/setup-qemu-action (slower)
  permissions:
    contents: read
    id-token: write
  steps:
    - uses: actions/checkout@v4
    - uses: actions/download-artifact@v4
      with: { name: conformance }
    - uses: aws-actions/configure-aws-credentials@v4
      with:
        role-to-assume: arn:aws:iam::682544514382:role/gha-module-<slug>
        aws-region: us-east-2
    - id: ecr
      uses: aws-actions/amazon-ecr-login@v2
    - name: build and push
      env:
        REPO: ${{ steps.ecr.outputs.registry }}/steward-module-<slug>
      run: |
        docker buildx build --platform linux/arm64 --provenance=false --push \
          --label "org.runsteward.commit=$GITHUB_SHA" \
          --label "org.runsteward.registration-hash=$(jq -r .registration_hash conformance.json)" \
          --label "org.runsteward.conformance=$(gzip -c conformance.json | base64 | tr -d '\n')" \
          --label "org.runsteward.conformance-sha256=$(sha256sum conformance.json | cut -d' ' -f1)" \
          -t "$REPO:$GITHUB_SHA" .
```

The push is the whole job: your CI never deploys. Tags are immutable, so a commit's image is
pushed once (rerunning the job for the same commit fails at the push: that is expected). Any
build secret (the SDK token for GitHub Packages) is a build secret only, never in the image.

**Faster CI for Pente's own modules (Pente's runners).** Pente runs self-hosted spot runners
(RunsOn, in an AWS account of their own, 14 Nov 2026). A Pente repository can use them once Pente
adds it to the RunsOn app; ask Pente. What to know when you write the job:

- Pick a machine with one label string, and start it with a part that is unique per job and
  attempt, so a job never takes another's runner and a rerun gets a fresh one:
  `runs-on: runs-on=${{ github.run_id }}-${{ github.job }}-${{ strategy.job-index }}-${{ github.run_attempt }}/cpu=8/family=c8a+c7a/image=ubuntu24-full-x64/spot=pco/extras=s3-cache`
  (Pente gives the current sizes for builds, test parts and light checks).
- Every job gets a new machine, deleted afterwards: nothing carries over except the cache. Spot
  machines can be interrupted; the job is then rerun on an on-demand one.
- For the cache, add `- uses: runs-on/action@v2` before your cache steps; `actions/cache` (and the
  actions built on it) then use a fast S3 cache, with nothing else to change.
- The machines hold no AWS credentials and no Steward secret, and reach nothing of Steward's.
  Your image job still signs in with `gha-module-<slug>` through GitHub OIDC; keep it on a
  GitHub-hosted runner (as above) until Pente says otherwise.
- Outside developers: use your own runners; this is for Pente's repositories only.

## 12. Ready for review

Pente reviews each submission on staging: what changes against the current registration, the
conformance report, your README, and the code's handling of keys, data and deletions. Approving it
on staging is the review; Pente refuses with a reason you read in `steward modules submissions`.

**What the reviewer ticks (B7.5.1, D13).** Before Approve, Pente's reviewer ticks three checks,
each with a short note, and Approve waits for all three. Since 1.40.0 your answers from
`review.json` sit under each tick, with their places and the conformance checks that back each
(section 11, "Review notes (M4, M5, M35)"):

- **M4:** how your module keeps businesses apart, seen in your code at a commit or file;
- **M5:** what it stores, and no copies beyond your manifest's `keeps_copies_of` (the page shows
  the reviewer every kind your stores draw from that `keeps_copies_of` leaves out, to check
  those stores keep ids or what you worked out, never text);
- **M35:** per-business keys.

A version that declares `notices` (contract 1.22.0) has one more tick, without a note: "Notices
are about the business's work and go only to its members". Make your notices easy to find in your
code (where you call `notifyMember`, and what goes in the title and body).

They are kept with the decision and shown on your module's page in Steward afterwards. Point to
the code that does each in your README to make the review quick.

**A module with an outside service (contract 1.15).** Conformance proves only that a job's work
for the declared service arrives through Steward with the grant token. The reviewer also reads
your code for any other way work could leave: a vendor SDK or key, the service's address, or any
other outbound call carrying what a person handed you. Point to your `sendOutside` call in your
README.

Before you submit:

- [ ] The conformance suite (1.14.1 or later) passes against the version you submit, run with
      `--registration` and the file you send (`--report conformance.json`), with no required
      check skipped.
- [ ] Its manifest has a true `storage` statement; your README points to the code that keeps
      businesses apart, what it stores, and its per-business keys.
- [ ] Event handlers are repeat-safe, and replay and repeat stores are shared (not in memory).
- [ ] Every page reads with the viewer's token; no counts or lists built from events.
- [ ] Every form has an explicit `action`; every page that changes something calls `mayChangeState`.
- [ ] Module roles, if you use them: role-restricted content marked `data-steward-role`, shown only
      to its holders, and a role taken away honoured at once.
- [ ] Tasks, if you use them: `task.create` only for members, a `record_ref` with no content, a
      `records/<record_ref>` page, and status changes only on your own tasks.
- [ ] No AI provider SDK (a sister module: only the providers its `direct_ai` declares); no copies
      of Steward's records; deletions honoured.
- [ ] An outside AI service, if you use one: declared with its `endpoint` and `chain`, reached only
      through `sendOutside` (no vendor key, SDK, address or other HTTP call to it in your code:
      the reviewer reads the code for any other way work could leave), its answer back as a
      proposal citing the send, and the module not offered to HIPAA businesses.
- [ ] Keys only in your host's secret settings, never in code, logs or the repository.
- [ ] Under the conformance suite (`STEWARD_CONFORMANCE=1`) it writes only to a throwaway store.
- [ ] Its `registration.json` lists exactly the events, operations, proposal kinds and roles it
      uses, with a public HTTPS `callback_url`, and its `manifest` (contract 1.9) gives each a
      purpose, what it stores and for how long, its AI and `deletion_hours`.
- [ ] Pages mark core data with `data-sources`; no core id in plain text without it.
- [ ] Deletion events are honoured within `deletion_hours` and confirmed with
      `createDeletionReceipt`.
- [ ] It works in the developer sandbox end to end (`steward listen`, `steward trigger`, its
      pages), including a repeated event (`steward events resend`) and a reset.
- [ ] It works on Steward staging end to end, with its staging keys (never the sandbox's).
- [ ] `review.json` with your answers to M4, M5 and M35, each place in the commit you submit,
      pushed (section 11, "Review notes (M4, M5, M35)"). Required of every submission.
- [ ] A module that says `encrypted_per_business: true` (Requests and Delivery do): the
      `/steward/test-business-keys` hook (section 10) and a report of conformance 1.40.0 or later
      with `business-keys` passed. An older suite's report is refused.
- [ ] A short README at an HTTPS address: what the module does, which events and API calls it
      uses, and how to run it.

## 13. Getting help

Questions about the contract, a failing conformance check, or access (a sandbox invitation, your
module's registration): ask AJ. Report anything in
the SDK or contract that looks wrong rather than working around it; the contract only ever grows
within version 1, so a change you need may be added for everyone.
