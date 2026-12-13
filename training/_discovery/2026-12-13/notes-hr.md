
## H1

Pages written (verified at tritel-addons origin/16.0 `ce84633e2abd9fcc5cd5c3e14931937960f148c0`):
`hr/index`, `hr/concepts/positions-and-reporting-lines`, `hr/workflows/structure-change`,
`hr/how-to/hr/structure-editor`, `hr/how-to/hr/structure-departments`, `hr/how-to/hr/dotted-lines`,
`hr/how-to/hr/organisation-clean-up`, `hr/how-to/hr/structure-checks`, `hr/calculations/proposed-manager`.
Pictures: `src/illustrations/hr/{structure-editor,structure-attach-dialog,structure-departments,structure-dotted-line,organisation-clean-up,structure-checks,proposed-manager}.yaml` + 5 Mermaid diagrams (all draw in Mermaid, checked in headless Chrome).

### For the lead (shared files)
- **states/hr.yaml (H3 owns):** the structure draft statuses are internal (never shown on screen). Suggest no entries; if the
  states page should list them: `{module: hr, workflow: Structure change, link: /hr/workflows/structure-change/, state: Open,
  meaning: "The Structure Editor's draft; nothing live yet", next: "Applied, Discarded", who: "HR administrator"}`, then
  Applied (draft live; next open starts a new draft) and Discarded (thrown away).
- **glossary/hr.yaml (H4 owns), H1 terms + suggested definitions:**
  - Structure Editor: the editable organisation chart in Employees where HR administrators change positions, people, departments and dotted lines in a draft. see: [hr/how-to/hr/structure-editor]
  - Organisation Clean-up: the screen where HR administrators decide each reporting line the structure proposes and make the Structure Editor's draft live. see: [hr/how-to/hr/organisation-clean-up]
  - Structure draft: the Structure Editor's working copy of the structure, one per company and shared by HR administrators; nothing in it is live until applied. see: [hr/workflows/structure-change]
  - Position (alias Job position): a job in the structure (Odoo's Job Position). It reports to another position and is held by one or more people. see: [hr/concepts/positions-and-reporting-lines]
  - Reports to (position): the position a position reports to; its holder is the line manager of the people in it.
  - Head position (alias Heads its department): the one position that heads a department; its holder becomes the department's Manager when the structure is applied.
  - Acting manager: the proposed manager found further up because the position directly above is vacant. see: [hr/calculations/proposed-manager]
  - Personal line: a reporting line set for one person in the Structure Editor that the position rule wouldn't give; applied as a kept exception.
  - Kept exception (alias Reporting line kept as an exception): a person whose current manager HR kept although the structure proposes another; the Clean-up never changes it.
  - Dotted line (alias Coach): one other person someone also works for, kept in Odoo's Coach field; never changes who their manager is. see: [hr/how-to/hr/dotted-lines]
  - Parked position: a card dropped on empty canvas in the Structure Editor to keep it aside; layout only.
  - Structure checks: the Clean-up's list of things in the structure and employee records to tidy up. see: [hr/how-to/hr/structure-checks]
- **fields/hr.yaml (H4 owns), H1 screens:**
  - Position form (Employees › Configuration › Recruitment › Job Positions): **Reports to** (the position this one reports to; its holder is the line manager of the people in it), **Heads its department** (the holder is the department's manager; one per department), **Held by** (who holds it; read-only). Smart button **Structure Editor** (HR administrators).
  - Employee form, after **Coach** (HR administrators): **Reporting line kept as an exception** (HR kept this manager although the structure proposes another), **Why the exception** (shown when ticked). Smart button **Structure Editor**.
  - Department form: smart button **Structure Editor** (opens the Departments view on it).
  - Structure Editor panel, position: **Title**, **Department**, **Heads its department (the holder becomes the department's manager)**, **Reports to**, **Held by**, **Place someone here**. Person: **Reports to**, **Department**, **Dotted line to**. Department: **Name**, **Part of**, **Head position**, **Add a department in it**.
- **Cross-links wanted:** `accountability` pages about reporting lines → `hr/concepts/positions-and-reporting-lines`;
  `leave/concepts/approval-steps` (the approver follows the manager the Clean-up writes) → `hr/how-to/hr/organisation-clean-up`;
  `tenders/concepts/account-plans` (management chain) → `hr/concepts/positions-and-reporting-lines`.
- **roles/hr learning path:** add the five H1 how-tos under HR administrators, in this order: structure-editor,
  structure-departments, dotted-lines, organisation-clean-up, structure-checks; `roles/line-managers` may link
  `hr/calculations/proposed-manager` ("why did my manager change?").
- **H4 (menus page):** Job Positions lives at **Employees › Configuration › Recruitment › Job Positions** in Odoo 16 (section
  heading Recruitment). The Structure Editor / Clean-up entries under Configuration sit directly under Configuration (sequence
  3 and 4, before the Employee section). The Clean-up's header buttons are **Structure Editor** and **Refresh**.
- **H4 (FAQ) answer:** "What happens to leave approvals when a manager changes?" → leave requests and allocations waiting
  for approval move to the new manager when the Clean-up applies the change; the Clean-up lists them per person
  (`structure.py` `_impact`). Link `hr/how-to/hr/organisation-clean-up`.

### Discovery notes (hr.md) vs code
- §4.2 Clean-up buttons: the apply button is **Apply decisions** → **Confirm: apply …** (not "Apply"/"Apply all" at the top).
  **Apply all** is a link inside the Department changes and Dotted line changes tabs only; per-change buttons are **Apply** /
  **Keep as exception**, per dotted line **Apply** / **Keep**. "Open the Structure Editor" is only a link inside the
  **Structure changes** tab; the header button is **Structure Editor**. A **Structure changes** tab (16.0.1.7.1) is missing
  from hr.md; it appears only when the draft has changes.
- §4.2 Editor: dropping a person who already holds a position onto a card does **not** place them there: it always opens the
  "attach" window (report to that position's holder). Placing is the panel's **Place someone here**, or, for someone with no
  position, the window's **Hold …** option. The target position is excluded from **Take an existing position**.
- §4.2 Editor: the person panel also has **Reports to** and **Department** lists, and the department panel a **Part of** list;
  dropping a person on **No position yet** takes them out of their position ("Take … out of …?").
- §3.1 Coach: the Clean-up's tick box is **Coach follows the new manager** (no "Keeps their dotted line" label). It is shown
  only when Coach = current manager (i.e. no dotted line); unticking leaves the old manager as Coach, which then reads as a
  dotted line.
- §3.1 proposed-manager: a position reporting to nothing is "top" only when it heads a top-level department; otherwise the
  person goes to **Needs a decision** with "<position> doesn't report to any position yet: set Reports to in the Structure
  Editor" (`cleanup_load` structure.py:784).
- §7: client-side variant *X can't go inside one of its own departments.* is what users see (server text rarely reached).
- "No head" check tests the department's **Manager**, not a head position.

### Behaviours for the developers (described calmly on the pages)
1. **Department changes with no open draft are never written.** `cleanup_apply` only passes `dept_accept` to `_apply_live`,
   which runs only when a draft is open; with no draft the tab still lists rows (pre-set to apply) and the confirm text counts
   them. Workaround documented: open the Structure Editor once (starts an empty draft), Refresh, apply.
2. **"Needs a decision" hint mismatch:** rows without options always show "Give this person a position in the Structure
   Editor." even when the reason is "doesn't report to any position yet" (someone who has a position).
3. **All-vacant chain to the top** is reported as "doesn't report to any position yet" although the position does report to
   one (`propose_managers` returns flag `top` for both cases).
4. **Kept exceptions can't be ended in the Clean-up** (Exceptions tab is read-only); only by unticking the field on the
   employee form.
5. **Kept-exception people still land in Needs a decision** when their position above has several holders (unresolved is
   checked before `structure_exception`), and choosing a manager there changes it.
6. **Refresh** discards undecided/unapplied decisions without warning.
7. Concurrency: one shared draft per company; a second HR administrator gets "This draft is no longer open. Reload the
   Structure Editor." after the first applies/discards.

## H2 → H3

Job description states for `src/data/states/hr.yaml` (H2's block; from `tritel_hr/models/jd.py` PERSON_STATES +
`models/jd_sign.py`; labels as on the status bar). Paste as one block headed `# ── Personal job description`:

```yaml
# ── Personal job description ────────────────────────────────────────────
- module: hr
  workflow: "Personal job description"
  link: "/hr/workflows/job-description/"
  state: "Draft"
  meaning: "Just made from the approved position version (Create for everyone in this position, or Re-issue), or put back to draft. HR can edit it; the person's managers can amend it."
  next: "With manager (Send to manager); To approve (Send to HR for approval); Approved (Approve)"
  who: "HR officers; Send to HR for approval also the person's manager or anyone above them"
- module: hr
  workflow: "Personal job description"
  link: "/hr/workflows/job-description/"
  state: "With manager"
  meaning: "Waiting for the manager to check it and amend it for this person; they have a To-Do, Review the job description of …"
  next: "To approve (Send to HR for approval); Approved (Approve)"
  who: "The manager, anyone above the person, or HR"
- module: hr
  workflow: "Personal job description"
  link: "/hr/workflows/job-description/"
  state: "To approve"
  meaning: "Waiting for HR approval; the copy's HR responsible has a To-Do, Approve the job description of …"
  next: "Approved (Approve); With manager (Return to manager, with a reason)"
  who: "HR officers"
- module: hr
  workflow: "Personal job description"
  link: "/hr/workflows/job-description/"
  state: "Approved"
  meaning: "Approved by HR and ready to send for signature, unless it is out of date. Also where it comes back to when a signer refuses, HR cancels the request or the request expires."
  next: "Awaiting signature (Send for signature); Draft (Back to draft); Superseded (Re-issue); Cancelled (Cancel, or when a newer copy for the same person is approved)"
  who: "HR officers"
- module: hr
  workflow: "Personal job description"
  link: "/hr/workflows/job-description/"
  state: "Awaiting signature"
  meaning: "Sent through Sign: the person signs first, then their manager (or the board signer, for the Board), then the HR signer. Reminded every few days; expires after Sign's Valid for days."
  next: "Signed (everyone signed); Approved (refused, cancelled or expired); Superseded (Re-issue)"
  who: "Sign; HR officers"
- module: hr
  workflow: "Personal job description"
  link: "/hr/workflows/job-description/"
  state: "Signed"
  meaning: "Signed by everyone. The signed PDF is in the employee's Job Descriptions folder, on the employee and on the copy."
  next: "Superseded (Re-issue, when it is out of date)"
  who: "HR officers"
- module: hr
  workflow: "Personal job description"
  link: "/hr/workflows/job-description/"
  state: "Cancelled"
  meaning: "No longer used: cancelled by HR, or replaced when HR approved a newer copy for the same person."
  next: "Draft (Back to draft)"
  who: "HR officers"
- module: hr
  workflow: "Personal job description"
  link: "/hr/workflows/job-description/"
  state: "Superseded"
  meaning: "Replaced by a re-issued copy; kept for the record."
  next: "—"
  who: "—"
# ── Position job description ────────────────────────────────────────────
- module: hr
  workflow: "Position job description"
  link: "/hr/how-to/hr/position-job-description/"
  state: "Draft"
  meaning: "A version HR is writing; the only state in which its sections can be edited. One draft per position."
  next: "Approved (Approve)"
  who: "HR officers"
- module: hr
  workflow: "Position job description"
  link: "/hr/how-to/hr/position-job-description/"
  state: "Approved"
  meaning: "The version personal copies are made from (Create for everyone in this position). New version starts the next draft."
  next: "Superseded (when a newer version is approved)"
  who: "HR officers"
- module: hr
  workflow: "Position job description"
  link: "/hr/how-to/hr/position-job-description/"
  state: "Superseded"
  meaning: "An older version, replaced by a newer approved one. Copies made from it are flagged out of date."
  next: "—"
  who: "—"
```

## H2

Pages written (verified at tritel-addons origin/16.0 `ce84633e2abd9fcc5cd5c3e14931937960f148c0`):
`hr/concepts/job-descriptions`, `hr/workflows/job-description`, `hr/how-to/hr/position-job-description`,
`hr/how-to/hr/preview-a-position`, `hr/how-to/line-managers/amend-a-job-description`,
`hr/how-to/hr/approve-a-job-description`, `hr/how-to/hr/send-job-description-for-signature`,
`hr/how-to/hr/job-description-coverage`, `hr/how-to/hr/reissue-a-job-description`,
`hr/how-to/everyone/sign-my-job-description`, `hr/calculations/job-description-status`.
Pictures: `src/illustrations/hr/{position-jd-form,position-preview,person-jd-manager,person-jd-hr,jd-send-dialog,jd-coverage,jd-reissue,sign-email-jd,jd-status}.yaml` + 3 Mermaid diagrams (concept flowchart, workflow stateDiagram + swimlane).

### For the lead (shared files)
- **glossary/hr.yaml (H4 owns), H2 terms + suggested definitions:**
  - Position job description: the job description HR writes once for a position, under the standard headings, in numbered versions (Draft, Approved, Superseded). see: [hr/how-to/hr/position-job-description, hr/concepts/job-descriptions]
  - Personal job description: one person's copy of an approved position job description, with their own reporting lines; their manager may amend it, HR approves it and it is signed. see: [hr/concepts/job-descriptions, hr/workflows/job-description]
  - Job description heading: one of the fixed headings every job description has (Purpose of the role, Key responsibilities, How success is measured, Requirements, Working relationships), set under Employees › Configuration › Headings. see: [hr/how-to/hr/position-job-description]
  - Amended (job description): a heading on a personal copy whose text differs from the position's; the manager must say why. see: [hr/how-to/line-managers/amend-a-job-description]
  - Out of date (job description): an approved, sent or signed copy that no longer matches its position's current version or the person's position, manager, department or dotted line. see: [hr/calculations/job-description-status]
  - Re-issue: replacing an out-of-date job description with a new draft from the current approved version, carrying the manager's amendments when the position is the same. see: [hr/how-to/hr/reissue-a-job-description]
  - Job description coverage: the Coverage screen listing every employee with the status of their job description and why. see: [hr/how-to/hr/job-description-coverage]
  - (HR signer and Board signer are H3's terms; H2 pages use them as "HR signer" / "board signer" / "For the Board".)
- **fields/hr.yaml (H4 owns), H2 screens (exact labels):**
  - Position job description form (Employees › Job Descriptions › Position Job Descriptions): **Position**, **Department**, **Version**, **Approved By**, **Approved On**, **People in the position**; button **Personal copies**; header **Approve**, **Create for everyone in this position**, **New version**, **Preview PDF**. List: **Position**, **Department**, **Version**, **State**, **Approved On**, **People in it**, **Copies**.
  - Position form addition: smart button **Job description** ("v1 approved · v2 draft" / "None yet"), HR officers.
  - Employee form addition: smart button **Job description** (status + version, e.g. "Signed 2.0"), HR officers.
  - Personal job description form: **Department**, **Reports to**, **Dotted line to**, **Position job description**, **Effective Date**, **HR responsible**, **Approved By**, **Approved On**; Signature group: **Signature request**, **Signed** (progress), **Waiting For**, **Sent On**, **Signed On**, **Signed document**, **Re-issued from**. Two unlabelled boxes with placeholders *Why HR returns it (HR only)* (field "Returned by HR because") and *Why it is amended for this person (needed when anything differs from the position)* (field "Why it was amended"). Tabs **Job description**, **Changes against the position**; badges **amended**, **as the position**, **from the structure**. List adds **Version**, **Amended**, **Out of date because**.
  - Job Description Headings list: **Name**, **Guidance**, **From the structure**, **Active**.
  - Send for signature dialog: **Signers, in order**, **Signature boxes**, **Subject**, **Remind every (days)** (3; 0 = none), **Message (optional)**, box editor status **No changes / Unsaved changes / Saved**, **Save positions**, **Reset**, **I have checked the document, the boxes and the signers**, **Send**; several: **Person**, **Position**, **Signers**, **Problem**, **View PDF**.
  - Position Preview window: **Show for**, **Any employee**, **Show for this person**, **Back to the template**, **Position**, **Version state**, **Shown for**, **Their job description**, **Signed, in order**, **Signature boxes**, **People in the position**, **Download**, **Would be signed, in order** (#, Role, Signer, Email, Problem, **Fix**), **Save positions**, **Reset to measured**.
  - Coverage: search *Find a person, position or manager*, **All departments**, **Any manager**, **Remind everyone awaiting signature**, **Export**; tiles staff / no job description / draft or with the manager / waiting for HR approval / approved, not yet sent / awaiting signature / signed and current / out of date; columns Person, Position, Department, Manager, Job description, Why.
- **Manifest items** (H2's illustrations show them; Mermaid ids in the pages' `%% docs-sync` lines): menus `menu_jd_root`,
  `menu_jd_coverage`, `menu_jd_people`, `menu_jd_positions`, `menu_jd_headings` (Headings is named on
  `hr/how-to/hr/position-job-description` but drawn in no picture: the docs-sync header of `position-jd-form.yaml` does
  not list it; add the page only, or ask H4's menus matrix to show it); client action `action_jd_coverage`; route
  `/tritel_hr/jd/coverage/xlsx`; models `tritel.jd.position`, `tritel.jd.section`, `tritel.jd.person`, `tritel.jd.heading`;
  selections `tritel.jd.position.state`, `tritel.jd.person.state`, `hr.employee.jd_status`, `hr.employee.doc_jd_status`
  (shared with H4's register); wizards `tritel.jd.sign.wizard`, `.line`, `tritel.jd.position.preview`, `.signer`;
  reports `action_report_person_jd`, `action_report_position_jd`; view_ext `hr.view_hr_job_form:button:action-open-position-jd`,
  `hr.view_employee_form:button:action-open-jd`. Fields `res.company.jd_hr_signer_id` / `jd_board_signer_id` (+ settings
  twins) are H3's signers page.
- **roles/everyone learning path:** `hr/how-to/everyone/sign-my-job-description`. **roles/line-managers:**
  `hr/how-to/line-managers/amend-a-job-description` (and `hr/calculations/job-description-status`, "why is it out of
  date?"). **roles/hr:** position-job-description, preview-a-position, approve-a-job-description,
  send-job-description-for-signature, job-description-coverage, reissue-a-job-description, in that order.
- **getting-started/my-actions:** job description signature requests appear there through tritel_sign: **Documents to
  sign** (for signers, "as Employee/Manager/For the Board/HR · expires in N days") and **Signatures waiting on others**
  (for the HR officer who sent it). My Actions exists in Accountability and the tender tracker only.
- **H4 (FAQ) answers:** "Why can't I send this job description?" → not Approved, out of date (Send hidden, Re-issue), or a
  signer has no email / no board signer (link send page Common mistakes). "Why is it out of date?" → link
  `hr/calculations/job-description-status`. "Can I cancel a signed job description?" → yes, Cancel is offered in every
  status but Cancelled; the signed PDF stays in Documents; prefer Re-issue (link `hr/how-to/hr/approve-a-job-description`).

### Discovery notes (hr.md) vs code
1. §3.2 "No manager → straight to To approve with a To-Do (16.0.1.17.0)" via **Send to manager**: the form hides **Send to
   manager** (and **Return to manager**) when the copy has no **Reports to** (`views/jd_person_views.xml:73-80`), so
   `_skip_manager_step` is not reachable from the form; HR uses **Approve** or **Send to HR for approval** instead.
   Pages describe what the form offers.
2. §3.2/§4.3 "**Why it was amended**" and "**Returned by HR because**" are field strings (used in the error message and
   in tracking) but the form shows the two boxes without a label, only their placeholders.
3. §4.3 lists **Preview PDF** on the position job description form; it comes from `views/jd_position_preview_views.xml`
   (inherit), not `jd_position_views.xml`. Shown in every state.
4. §4.3 Send dialog: in the single case the left pane shows the plain PDF (`edit_pdf`), not the outlined one; the
   dashed outlines appear only in the multi-row **View PDF** and in the position preview for non-HR users. The box editor
   below shows the boxes.
5. §1/§3.2/§8: **expiry also applies to job descriptions**, not only contracts. tritel_hr sets only `reminder_days` on a
   JD request, but tritel_sign's `sign.request.create` fills `valid_until` from the template's `default_validity_days`,
   which a new template takes from the company's Sign setting **Valid for** (default 30 days). The daily job then
   cancels it and the copy goes back to **Approved**. Pages say "Valid for days set in Sign's settings (30 unless changed)".
6. §3.2 table: **Send to manager** is also accepted by the code from **To approve** (`jd.py:349`), but the button shows only
   in Draft. **Approve** cancels an older *Approved* copy only (a Signed older copy stays Signed until re-issued).
7. Coverage: an **Approved** copy that is out of date stays in the "approved, not yet sent" tile (group `approved`), not
   "out of date" (only sent/signed copies go to group `old`); the register shows it as **Being prepared**.

### Behaviours for the developers (described calmly on the pages)
1. **Cancel in every status but Cancelled**, including Signed (product decision: documented as is). Cancelling an
   **Awaiting signature** copy first triggers `_sign_state_changed` (request cancelled → copy written to Approved, chatter
   "…the job description is back to Approved.") and then `super().action_cancel` writes Cancelled: two contradictory
   chatter lines.
2. **Re-issue from the list works on any selected copy**, out of date or not (no `out_of_date` check in `action_reissue`);
   the form button is limited to out-of-date copies.
3. **Create for everyone in this position after a new version** makes a fresh copy for every holder (it only checks copies
   of *this* version), leaving the old Signed copies as Signed and out of date; re-issuing those afterwards makes a second
   new copy. Consider skipping holders whose current copy is from an older version, or superseding it.
4. **Remind everyone awaiting signature** (Coverage) reminds every copy in state sent, ignoring the department/manager/
   search filters on screen.
5. **Coverage Export** ignores the search text (only status tile, department, manager are passed); tile counts also
   ignore the search text.
6. **Draft / With manager / To approve copies never go out of date** (`_out_of_date` checks only approved/sent/signed), so
   a copy in preparation keeps a stale manager in Working relationships and on the PDF until it is approved, and only
   then is flagged.
7. **`PROBLEMS['no_manager']`** in `jd_position_preview.py` is never produced (`_signer_rows` returns a board row instead);
   dead text.
8. **Approving a personal copy** cancels the person's older Approved copy, but not an older Awaiting signature one: two live
   Sign requests for one person are possible if HR approves and sends a second copy while the first is pending.

## H4

Pages written (all `verified_commit: ce84633e2abd9fcc5cd5c3e14931937960f148c0`): `hr/concepts/employee-documents`,
`hr/how-to/hr/employee-documents-register`, `hr/how-to/hr/document-timeline`, `hr/how-to/hr/an-employees-documents`,
`hr/how-to/hr/service-accounts`, `hr/how-to/everyone/my-documents`, `hr/who-can-do-what`, `hr/menus`, `hr/faq`.
Also `src/data/glossary/hr.yaml` (35 terms, no duplicates across glossary files), `src/data/fields/hr.yaml` (13 screens),
and an "Employee Documents register (H4)" block appended to `src/data/states/hr.yaml` (11 entries; H2/H3 append theirs).

### For the lead (shared files I did not edit)
- `roles/everyone`: add `hr/how-to/everyone/my-documents`. `roles/hr`: add `hr/how-to/hr/employee-documents-register`,
  `hr/how-to/hr/document-timeline`, `hr/how-to/hr/an-employees-documents`, `hr/how-to/hr/service-accounts`.
- `getting-started/logging-in`: the **My Documents** row of the tile table could link to `/hr/how-to/everyone/my-documents/`
  (my page links back to `/getting-started/logging-in/#the-portal-home`).
- `leave/how-to/hr/hide-service-accounts`: cross-link to `/hr/how-to/hr/service-accounts/` (mine already links to it).
- `projects/finance/gap-closure/gap-closure`: `hr/menus` links there for the People gap; a back-link to
  `/hr/how-to/hr/follow-a-contract-signature/` is in the plan.
- Manifest items → my illustrations / pages:
  - `hr/documents-register.yaml`: `tritel_hr:menu:menu_employee_document_register`, `tritel_hr:selection:hr.employee.doc_contract_status`,
    `tritel_hr:selection:hr.employee.doc_jd_status`, `tritel_hr:field:hr.employee.doc_payslip_months`, `tritel_hr:field:hr.employee.doc_share_count`,
    `tritel_hr:field:hr.employee.doc_last_activity`, `tritel_hr:field:hr.employee.doc_last_activity_text`
  - `hr/document-timeline.yaml`: `tritel_hr:menu:menu_employee_document_events`, `tritel_hr:model:tritel.employee.document.event`,
    `tritel_hr:selection:tritel.employee.document.event.event`
  - `hr/employee-documents-scope.yaml`: `tritel_hr:field:documents.document.employee_id`
  - `hr/no-employee-folder.yaml`: `tritel_hr:field:hr.employee.documents_no_folder`
  - `hr/my-documents-portal.yaml`: `tritel_hr:route:/my/documents`, `tritel_hr:route:/my/documents/<int:document_id>/view`,
    `tritel_hr:route:/my/documents/<int:document_id>/download`
  - `hr/menus.yaml`: all 12 `tritel_hr:menu:*` items
  - `hr/who-can-do-what.yaml`: `menu_jd_people`, `menu_jd_positions`, `menu_jd_coverage`, `menu_contract_texts`,
    `menu_employee_document_register`, `menu_employee_document_events`
  - `hr/concepts/employee-documents#mermaid-1`: `tritel_hr:selection:documents.folder.tritel_folder_kind`,
    `tritel_hr:field:documents.document.employee_id` (so the folder-kind selection can be COVERED rather than excluded).
- Glossary: three plan terms renamed to stop them auto-linking across other modules (matching is global and
  case-insensitive): **Position** → **Job position** (alias job positions; "position" occurs on 36 non-HR pages,
  e.g. Financial Position); **Initials** → **Initials on every page** (the on-screen label); **Board signer** keeps no
  "For the Board" alias (board pages use "for the Board" in another sense) and uses "signs for the Board" /
  "signing for the Board" instead. `Reports to (position)`, `Amended (job description)`, `Out of date (job description)`,
  `Approved version (contract text)` only link through their aliases. H1–H3: glossary `see:` lists point at your plan
  slugs; send me (or the lead) any term or field corrections.

### Discovery notes vs code
- Personal job description auto labels are title case on screen: **Effective Date**, **Sent On**, **Signed On**,
  **Approved By**, **Approved On**, **Waiting For** (hr.md §4.3 has sentence case). **Signed** is the progress field;
  **Signed document** is the PDF.
- Version labels are `<position version>.<n>`, e.g. *1.1* (hr.md: "v.n"); the employee's Job description smart button
  reads e.g. *Signed 1.1*.
- "Back to the list" on My Documents is only the aria-label of the phone back-arrow, not visible text.
- The contract Send for Signature message box has no label (only the JD dialog has **Message (optional)**).
- Uploads from the employee's Documents button go to **Personal** only when the employee's top folder is selected; a
  file uploaded with a sub-folder selected stays in that sub-folder.
- The **Documents** smart button is for Documents users (`documents.group_documents_user`), not tied to HR officer.
- **Contract Texts** is under Employees › Configuration (HR officers only), so a contract manager also needs HR officer
  to see it.
- Job Positions are under **Employees › Configuration › Recruitment › Job Positions**; contract types under
  **… › Recruitment › Employment Types** (list only).

### For the developers
1. **Contracts without a signed copy** (`action_contracts_unsigned`) has no menu: reachable only from Gap Closure's
   People gap (product decision: documented as such).
2. The contract's "signed" banner and the Upload Signed Copy dialog say the copy is in **Documents › HR › Contracts**;
   since 16.0.1.25.0 it goes to **HR › Employees › <employee> › Contracts**. Pages describe the real place.
3. `_contracts_folder` / `_jd_folder` still create the flat **HR › Contracts** / **HR › Job Descriptions** workspaces
   for the Sign templates, which the 1.25.0 move emptied.
4. A file uploaded straight into an employee's folder from the full Documents app gets no **Employee** unless its
   Contact is theirs, so it is missing from their **My Documents** and the register counts. Consider taking the
   employee from the folder's `tritel_employee_id`.
5. Contract managers (Contracts › Administrator) don't see **Contract Texts** without Employees › Officer (parent menu
   group); HR administrators don't get Contracts › Administrator.
6. Moving a file between an employee's folders is not logged on the timeline; **Sent for signature** events carry no
   document, so they have no **Open**.
7. **Cancel** is available on a **Signed** job description (hr.md §9 Q6, documented calmly as is).
8. The Employment Types menu is list-only, so the contract type form with **Signature box positions** / **Clear** is
   reached only from a contract's type link.
9. Auto (title-case) labels on the personal job description (**Effective Date**, **Sent On** …) sit next to
   sentence-case custom labels; cosmetic.

## H3

Pages written (verified at tritel-addons origin/16.0 `ce84633e2abd9fcc5cd5c3e14931937960f148c0`):
`hr/concepts/contracts-through-sign`, `hr/workflows/contract-signature`, `hr/how-to/hr/contract-texts`,
`hr/how-to/hr/generate-a-contract`, `hr/how-to/hr/send-contract-for-signature`, `hr/how-to/hr/follow-a-contract-signature`,
`hr/how-to/hr/upload-a-paper-contract`, `hr/how-to/hr/signers`, `hr/how-to/everyone/sign-my-contract`,
`hr/how-to/board/sign-for-the-board`, `hr/calculations/contract-fields`, `hr/calculations/signature-boxes`.
Pictures: `src/illustrations/hr/{contract-text-form,contract-generate,contract-send-dialog,contract-unsigned-list,contract-awaiting,contract-paper,signer-settings,sign-email-contract,sign-for-the-board,contract-fields,signature-boxes}.yaml`
(`contract-unsigned-list` is an extra picture on the follow page) + 4 Mermaid diagrams (concept 1, workflow 3).
Sidebar orders: how-to/hr 30–35, everyone 21, board 1, concept 4, workflow 3, calculations 4–5.

### states/hr.yaml
Now holds H4's register block (11), H2's job-description block pasted verbatim from "H2 → H3" (11) and H3's
Contract signature (4) + Contract text (3) blocks: 29 entries, parses, no duplicate (workflow, state). H1's optional
"Structure change" states left out, as H1 suggested.

### For the lead (shared files)
- **roles/everyone:** `hr/how-to/everyone/sign-my-contract`. **roles/md-and-board:** `hr/how-to/board/sign-for-the-board`.
  **roles/hr:** all six `hr/how-to/hr/` contract pages + `hr/how-to/hr/signers`.
- **getting-started/my-actions:** tritel_sign adds two groups: **Documents to sign** (the signer; "Open the document and
  complete your fields.") and **Signatures waiting on others** (the sender; "N of M signed · expires in N days · N
  reminders sent"). `tritel_sign/models/my_actions.py`.
- **projects/finance/gap-closure/gap-closure** (People table) and **own-a-gap**: link the People gap to
  `/hr/how-to/hr/follow-a-contract-signature/` (step 1 there describes Open Where It Is Fixed → Contracts without a
  signed copy).
- **Manifest coverage**: suggest `excluded` for `tritel_hr:field:hr.contract.contract_can_generate` and
  `hr.contract.contract_document_html` (technical). `hr.employee.doc_contract_status` is H4's register picture.

### For H4 (glossary / fields)
- Glossary (see: lists): Contract text → `hr/how-to/hr/contract-texts`; Approved version (contract text) →
  `hr/how-to/hr/contract-texts`; Generate Contract → `hr/how-to/hr/generate-a-contract`; Signature page / Initials on
  every page / Witness → `hr/concepts/contracts-through-sign`; Signed on paper → `hr/how-to/hr/upload-a-paper-contract`;
  Company signatory, HR signer, Board signer → `hr/how-to/hr/signers` (+ `hr/how-to/board/sign-for-the-board`).
- Fields, exact labels: **Contract Signature tab**: Signature, Signs for the company, Witness, Sent for signature on,
  Signed on, Signature request, Generated from, Generated on, Generated document, Signed copy (File, Filed on, Download).
  **Send for Signature dialog**: Contract, Document (Generate from the contract type text / Attach a PDF), Text used,
  Contract (PDF), Initials on every page, 1. Employee, Employee signs at, 2. For the company / 2. For the Board,
  3. Witness (optional), Remind every (days) (3), Expires after (days) (14), Copy to the line manager, message box
  (no label; placeholder "A note for the signers (optional)"), Preview, Save as default for this contract type, Reset,
  Clear the contract type's positions, I have checked the document, the boxes and the signers, Send.
  **Upload Signed Copy**: Contract, Signed contract (scan), Signed on, Upload. **Contract Texts** list: Name, Text status,
  Generating from, Signs for the company, Note for HR; form: Approve Text, Preview with Sample Values, Load Starting
  Text, tabs Contract Text / Approved Versions (Version, Approved by, Approved On, Contracts). **Employees settings ›
  Job Descriptions**: HR signer, Board signer.

### Discovery notes vs code
- hr.md §4.3/§3.4 and the code's banners say the signed/paper copy is filed in *Documents › HR › Contracts*. Since
  16.0.1.25.0 it lands in the employee's own folder **HR › Employees › <employee> › Contracts** (Sign template folder is
  still HR › Contracts, but `_get_document_vals` re-files it; paper copies go via `_documents_subfolder('contracts')`).
  Pages describe the employee folder with a calm Good-to-know about the banner wording.
- §3.4 "Upload Signed Copy → Signed on paper" from Not sent only: the button also shows on **Signed on paper** (re-upload),
  never on Signed. **Send for Signature** shows only on Not sent (not after paper).
- §4.3 Contract type form "Signature box positions … Clear": the core contract type action (**Employees › Configuration ›
  Recruitment › Employment Types**) is list-only (editable, shows **Signs for the company**); the form with Clear is
  reachable only by opening a contract's Contract Type link. The send dialog's **Clear the contract type's positions** is
  the practical route.
- Contract type list column is **Name** (no string on the field), not "Contract Type".
- "Expires after (days)" = 0 does not mean never: `valid_until` is then not passed and tritel_sign's create() applies the
  template default (company **Valid for**, 30 days). Job descriptions never pass a validity, so they always expire after
  Sign's **Valid for** (30 days by default), which H2 also notes.
- Sign's progress shows as "1 / 2" (with spaces) in the Awaiting signature banner.
- Payroll is installed (documents_hr_payroll dependency): **Payroll › Contracts › Contracts** opens the full contract list
  with the three filters (payroll employee-manager right). Mentioned as an alternative route.

### Behaviours for the developers
1. **Contracts without a signed copy** has no menu: HR reach it only via the Gap Closure board (if they own the People
   gap) or Payroll. A menu under Employees › Employees (contract managers) would help; **Employees › Employees ›
   Contracts** opens Odoo's contract history, without the filters.
2. Banners and the Upload Signed Copy window still say "Documents › HR › Contracts" (out of date since 16.0.1.25.0).
3. The Employees settings help text for **Board signer** shows a version number to users: "…in the company's place
   (16.0.1.22.0). A board portal user." (`views/jd_settings_views.xml`).
4. "Expires after (days)" 0 silently becomes the Sign default (30 days); either treat 0 as no expiry or block 0.
5. **Preview with Sample Values** prints the real company name and address next to realistic sample names
   (`CONTRACT_FIELDS` samples look like real Kenyan names/address); consider "Employee A"-style samples.
6. Expired contract requests briefly get the note "The signature request was cancelled." then "…expired." (two chatter
   notes); harmless but noisy.
7. The Signature tab hint ("attach the contract PDF…") predates generated contracts.
