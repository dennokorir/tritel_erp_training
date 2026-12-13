# Tritel HR (`tritel_hr` 16.0.1.29.0): discovery notes

Read at tritel-addons `origin/16.0` = `ce84633` with `git -C <tritel-addons> -c gc.auto=0 show origin/16.0:tritel_hr/<path>`
(the local checkout may be on another branch). Paths below are module-relative. Never documented before.
Depends on `hr`, `hr_org_chart`, `web`, `mail`, `sign`, `documents_sign`, `hr_contract_sign`, `documents_hr`,
`documents_hr_contract`, `documents_hr_payroll`, `documents_hr_holidays`, `portal`, `tritel_portal_home`
(`__manifest__.py`). Page plan: `hr-page-plan.md`.

Group names below are Odoo 16's (checked in core `hr/security/hr_security.xml`, `hr_contract/security/security.xml`):
`hr.group_hr_user` = **Employees › Officer : Manage all employees** ("HR officers"), `hr.group_hr_manager` =
**Employees › Administrator** ("HR administrators"), `hr_contract.group_hr_contract_manager` = **Contracts ›
Administrator** ("contract managers"), `base.group_user` = every internal user.

## 1. Purpose

Tritel's extensions to Odoo's Employees app (Leave lives in `tritel_hr_leave`, recruitment in
`tritel_recruitment_cockpit`). Five areas:

1. **Functional hierarchy and the Structure Editor** (16.0.1.0.0 – 1.7.4): positions report to positions, one
   position heads each department, and an employee's manager follows the structure. HR administrators change a
   *draft* of the structure on an organogram (positions, people, departments, dotted lines) and make it live from the
   **Organisation Clean-up**, deciding each reporting-line change (accept, or keep as an exception).
2. **Job descriptions** (16.0.1.6.0, formerly `tritel_hr_jd`; 1.10 – 1.17): HR writes a versioned job description
   per position under fixed headings; each holder gets a personal copy their manager may amend; HR approves it; it is
   signed through Odoo Sign by the person, their manager (or a board member "for the Board" at the top of the
   organisation) and HR; out-of-date copies are re-issued. A **Coverage** screen tracks everyone.
3. **Employee contracts through Sign** (16.0.1.8.0 – 1.23.0): **Send for Signature** on a contract (attached PDF or
   generated from an approved **Contract Text**), a signature page and initials added, signed in order by the
   employee, the company signatory (or the board signer for the top of the organisation) and an optional witness;
   preview with box outlines and a tick before sending; draggable signature boxes; paper copies uploaded.
4. **Employee documents** (16.0.1.24.0 – 1.29.0): every document in Documents gets an **Employee**; a folder per
   employee (HR › Employees › <employee> › Contracts / Job Descriptions / Payslips / Leave & Medical / Personal,
   Leavers for archived staff); the **Employee Documents** register and **Document Timeline**; the employee's
   Documents button keeps to their folders; an expanded preview.
5. **My Documents** on the portal (`/my/documents`, a tile on the portal launcher): the employee's own Contracts, Job
   Descriptions, Payslips and Personal files, viewed in the browser and downloaded, every view and download logged.

No scheduled jobs, no mail templates and no new security groups of its own. Reminders and expiry of signature requests
come from Sign (`reminder_days`, `valid_until`, added by `tritel_sign`; tritel_hr only sets them when the field
exists: `models/jd_sign.py:235`, `models/contract_sign.py:407-411`). Notifications are Odoo **To-Do** activities and
Sign's own emails.

## 2. Models

### 2.1 New models

| Model | Kind | File | Purpose |
|---|---|---|---|
| `hr.structure.draft` "Draft organisation structure" | stored | `models/structure.py:85` | One open draft per company (`state` Open / Applied / Discarded); undo history (30), change log. All methods check HR administrator (`_check_hr` `:103`) |
| `hr.structure.draft.position` "Draft position" | stored | `models/structure.py:1000` | Draft copy of a position: title, department, **Reports to**, **Heads its department**, removed, parked (spot on the canvas) |
| `hr.structure.draft.person` "Draft placement" | stored | `models/structure.py:1040` | Who holds which draft position; `manager_kind` **Pick among the holders above** / **Personal line**; dotted line |
| `hr.structure.draft.department` "Draft department" | stored | `models/structure_departments.py:16` | Draft departments (16.0.1.7.0): rename, parent, head position, archive, park |
| `tritel.jd.heading` "Job description heading" | stored | `models/jd_heading.py:5` | **Name**, sequence, **From the structure** (filled from the Structure Editor), **Guidance**, active. Five shipped (`data/jd_headings.xml`): Purpose of the role, Key responsibilities, How success is measured, Requirements, Working relationships (from the structure) |
| `tritel.jd.position` "Position job description" | stored, chatter | `models/jd.py:58` | Per position and version; state **Draft** / **Approved** / **Superseded**; sections; approved by/on; **Personal copies** |
| `tritel.jd.section` "Job description section" | stored | `models/jd.py:191` | One per heading, on a position text or a personal copy; `origin_body` (the position text it started from), **Changes against the position**, `amended` |
| `tritel.jd.person` "Personal job description" | stored, chatter, activities | `models/jd.py:228`, `models/jd_sign.py:29` | One person's copy; reporting lines frozen when made (**Reports to**, **Dotted line to**, department); **Why it was amended**, **Returned by HR because**, **HR responsible**, signature fields, **Out of date because**, **Re-issued from**, saved box positions |
| `tritel.jd.sign.wizard` / `.line` | transient | `models/jd_sign_preview.py:74`, `:235` | **Send for signature** dialog (one or several job descriptions) |
| `tritel.jd.position.preview` / `.signer` | transient | `models/jd_position_preview.py:128`, `:327` | **Preview PDF** of a position's job description, optionally for a chosen person, with signers and **Fix** links; save the position's default box positions |
| `tritel.contract.sign.wizard` "Send a contract for signature" | transient | `models/contract_sign.py:479`, extended `models/contract_text.py:312`, `models/contract_sign_preview.py:85` | **Send for Signature** dialog |
| `tritel.contract.paper.wizard` "Upload a contract signed on paper" | transient | `models/contract_sign.py:542` | **Upload Signed Copy** |
| `tritel.contract.text.version` "Approved contract text" | stored | `models/contract_text.py:71` | Frozen approved text per contract type: **version**, **Approved by**, approved on, **Contracts** (count) |
| `tritel.employee.document.event` "Employee document event" | stored | `models/employee_document_events.py:25` | Timeline row: **Event** (Filed / Sent for signature / Signed / Shared / Downloaded by the employee / Viewed by the employee), **When**, **By**, **With**, document, **Note**. Written by hooks only; HR officers read (`security/ir.model.access.csv`) |

### 2.2 Inherited models (fields users see)

- `hr.job` (`models/hr_job.py:8`, `models/jd_hr.py:87`, `models/jd_position_preview.py:44`): **Reports to**
  (position), **Heads its department**, **Held by**, `vacant`, **Positions reporting here**; **Job description**
  smart button label ("v2 approved · v3 draft" / "None yet"); position default signature box positions.
  Constraints: *X cannot report to a position in its own team.* (`:34`), *X can only report to a position in the
  same company.* (`:38`), *<Department> already has a head position.* (`:46`).
- `hr.employee`: **Reporting line kept as an exception** + **Why the exception** (`models/hr_employee.py:9-12`, HR
  officers); **Job description** status (`models/jd_hr.py:13`); register figures (`models/employee_document_register.py:19`);
  **No employee folder** + **Documents folder** (`models/employee_folders.py:76`); personal email/mobile helpers
  (`models/contract_text.py:341`).
- `hr.department` (`models/hr_department.py:11`): **Structure Editor** button only.
- `hr.contract` (`models/contract_sign.py:139`, `models/contract_text.py:193`): **Signature** (Not sent / Awaiting
  signature / Signed / Signed on paper), **Signature request**, **Signs for the company**, **Witness**, **Sent for
  signature on**, **Signed on**, **Signed copy**, **Last signature note**, **Waiting for**, **Signed so far**;
  **Generated from**, **Generated on**, **Generated document**.
- `hr.contract.type` (`models/contract_sign.py:104`, `models/contract_text.py:94`): **Signs for the company**; saved
  signature box positions (**Positions saved by/on**, **Clear**); **Contract text**, **Text status** (No text / Draft
  (not approved) / Approved), **Note for HR**, **Approved versions**, **In use** ("Generating from"), **Fields you can
  insert**.
- `res.company` / `res.config.settings` (`models/jd_sign.py:383-424`): **HR signer for job descriptions**, **Board
  signer**; `documents_employees_folder_id`.
- `documents.document` (`models/employee_documents.py:21`): **Employee** (stored, set from the record the file
  belongs to, or by hand); scope rules (`models/employee_document_scope.py`).
- `documents.folder`: **Employee folder of**, folder kind (Employees / Leavers / Employee / Contracts / Job
  Descriptions / Payslips / Leave & Medical / Personal) (`models/employee_folders.py:34`).
- `sign.request` (`models/jd_sign.py:360`, `models/contract_sign.py:449`): state changes, completion and refusal
  update the job description / contract.
- `res.users._portal_tiles` (`models/employee_document_register.py:121`): the **My Documents** tile.

## 3. Workflows

### 3.1 Structure: draft → Clean-up → live (`models/structure.py`, `structure_departments.py`)

Draft states: **Open**, **Applied**, **Discarded**. Everything done in the Structure Editor goes into the open draft
("Draft: N change(s). Nothing is live until you apply it in the Organisation Clean-up."). **Undo** steps back (30 deep);
**Discard Draft** → *Confirm: discard the draft* throws it away. **Review Changes** opens the Clean-up. In the
Clean-up, **Apply** makes the draft live (`_apply_live` `:945`: positions renamed/moved/created/archived, heads,
holders, departments), then writes the accepted managers (`cleanup_apply` `:892`). Not accepted = nothing changes;
**Keep as exception** marks the employee **Reporting line kept as an exception** with an optional reason.

Proposed-manager rule (`propose_managers` `:47`): the holder of the position your position reports to; if vacant, the
next filled position up (flag **Acting**); if several hold it, HR chooses (**Needs a decision**); a position that
reports to nothing → top (no manager). Personal lines (set in the editor) override the rule and are applied as
exceptions. Coach (dotted line) follows the new manager when it equalled the old manager, unless "Keeps their dotted
line" is chosen; Coach equal to the manager means "no dotted line" (`_dotted` `:73`).

What moves with a manager change (`_impact` `:716`), shown per change: leave requests and allocations waiting for
approval, open performance reviews (Accountability), account plans (tender tracker: "the management chain that sees
them changes"), direct reports.

### 3.2 Personal job description (`models/jd.py`, `models/jd_sign.py`)

States (`PERSON_STATES` `jd.py:23` + `jd_sign.py:31`): **Draft** → **With manager** → **To approve** → **Approved** →
**Awaiting signature** → **Signed**; side states **Cancelled**, **Superseded**. Status bar shows
draft, manager, to_approve, approved, sent, signed.

| Step | Button (who) | Effect |
|---|---|---|
| Position text written and approved | **Approve** (HR officer) on the position job description | Older approved version → Superseded |
| Copies made | **Create for everyone in this position** (HR officer) | A copy per holder without one from this version; version label `v.n` |
| Draft → With manager | **Send to manager** (HR officer) | To-Do for the manager: "Review the job description of X". No manager → straight to **To approve** with a To-Do for the HR responsible (16.0.1.17.0) |
| With manager → To approve | **Send to HR for approval** (the manager, anyone above the person, or HR) | Needs **Why it was amended** when any section differs; To-Do for the HR responsible |
| To approve → Approved | **Approve** (HR officer; also from Draft / With manager) | Older approved copy of that person → Cancelled |
| To approve → Draft → With manager | **Return to manager** (HR officer) | Needs **Returned by HR because**; with no manager HR amends it itself |
| Approved → Awaiting signature | **Send for signature** (HR officer) opens the dialog | One Sign request, in order: the person, manager (or **For the Board**), HR |
| Awaiting signature → Signed | Sign (everyone signed) | Signed PDF filed: Documents (the employee's Job Descriptions folder), the employee, the copy's chatter (certificate on the copy only) |
| Awaiting signature → Approved | A signer refuses, or the request is cancelled | Refusal shown in a banner: "The signature was refused: …" |
| any → Superseded | **Re-issue** (HR officer) on an out-of-date copy | New draft from the current approved position version; earlier amended sections carried over when the position is the same |
| Approved / Cancelled → Draft | **Back to draft** (HR officer) | |
| any but Cancelled → Cancelled | **Cancel** (HR officer) | Cancels a pending Sign request |
| | **Send a reminder** (HR officer, Awaiting signature) | Sign email again to whoever is next |
| | **Preview PDF** (anyone who can open it) | Prints the job description report |

Out of date (`_out_of_date` `jd_sign.py:78`, only Approved / Awaiting signature / Signed): position has a newer
approved version; or the person now holds another position, reports to someone else, is in another department, or
has another dotted line. Red banner: "Out of date: <reason> HR re-issues it."

### 3.3 Position job description

**Draft** → **Approve** → **Approved** → (**New version** makes a draft copy, one draft per position) → older
approved becomes **Superseded**. Sections editable only in Draft. **Preview PDF** in any state (template with
placeholders [Employee name], [Line manager], [Date issued], [HR signatory]). Positions in use with Odoo's own Job
Description text got a draft v1 on install (`_import_job_texts` `jd.py:163`).

### 3.4 Contract signature (`models/contract_sign.py`)

**Signature**: **Not sent** → (Send for Signature) → **Awaiting signature** → **Signed**; refused / cancelled /
expired → back to **Not sent** with **Last signature note** (*Refused by X: reason* / *The signature request was
cancelled.* / *The signature request expired.*); **Upload Signed Copy** → **Signed on paper**. Signing never changes
the contract's own status (Running etc.): "Signing does not change the contract status, HR does" (manifest).

Signers, in order (`_contract_signers`): 1. the employee (work email, else private email), 2. **For the company**:
the contract type's **Signs for the company**, else the contract's HR responsible, changeable to any internal user;
**For the Board** instead when the employee has no manager: the **Board signer**, changeable only to another board
portal user; 3. **Witness (optional)** (any contact with an email). The employee and company also initial the foot of
every page (**Initials on every page**, default on). **Copy to the line manager** (default on; not for the Board case)
makes the manager a follower. **Remind every (days)** 3, **Expires after (days)** 14.

Send dialog (16.0.1.21.0 / 1.23.0): **Document**: *Generate from the contract type text* (default when the type has an
approved text) or *Attach a PDF*; **Preview** builds the exact PDF (contract + signature page, logo stamped) with
dashed outlines; warns when initials would cover text; drag the signature/date boxes ("Moved by hand"); **Save as
default for this contract type**, **Reset**, **Clear the contract type's positions**; tick **I have checked the
document, the boxes and the signers**; **Send** stays greyed until previewed, ticked and no problem. Changing the
document, signers or initials makes the preview stale.

### 3.5 Contract text (`models/contract_text.py`)

**Text status**: **No text** → (edit or **Load Starting Text**) → **Draft (not approved)** → **Approve Text** (confirm
"Approve this text? New contracts of this type will be generated from it.") → **Approved** (a numbered version is
frozen). Editing an approved text → Draft again; the last approved version keeps generating ("These changes are not
approved yet: contracts are still generated from …"). **Preview with Sample Values** downloads a sample PDF. Starting
texts exist for Permanent and Fixed-Term (`data/contract_texts/*.html`).

### 3.6 Signature box placement (calculation; `models/jd_sign_boxes.py`, `models/contract_sign_boxes.py`)

Job descriptions (`resolve_layout` `jd_sign_boxes.py:175`): adjusted in the send dialog → saved on that job
description (until sent) → the position's saved default → measured from the page's lines (`pdftotext`) → standard
positions. Contracts (`contract_sign_boxes.py:180`): moved by hand → the contract type's saved positions (kept
against each row's line) → measured → standard. Each dialog says which was used, e.g. "Boxes placed from the lines
measured on this page." / "Standard box positions (pdftotext (poppler-utils) is not installed on the server)."

## 4. Menus, screens and actions

### 4.1 Backend menus (Employees app; section headings as in Odoo 16)

| Menu | Opens | Who | File |
|---|---|---|---|
| **Employees › Employees › Structure Editor** (seq 7) | client `tritel_hr_structure_editor` | HR administrators | `views/structure_menus.xml:16` |
| **Employees › Employees › Organisation Clean-up** (seq 8) | client `tritel_hr_structure_cleanup` | HR administrators | `:18` |
| **Employees › Employees › Employee Documents** (seq 40) | register list | HR officers | `views/employee_document_register_views.xml:162` |
| **Employees › Employees › Document Timeline** (seq 41) | timeline list | HR officers | `:164` |
| **Employees › Job Descriptions** (seq 6, top menu) | | every internal user | `views/jd_menus.xml:7` |
| **Employees › Job Descriptions › Coverage** | client `tritel_hr_jd_coverage` | HR officers | `:8` |
| **Employees › Job Descriptions › Personal Job Descriptions** | list (filter Current) | every internal user (sees own + people below) | `:9` |
| **Employees › Job Descriptions › Position Job Descriptions** | list (filter Current) | HR officers | `:10` |
| **Employees › Configuration › Structure Editor** (seq 3) | same as above | HR administrators | `views/structure_menus.xml:11` |
| **Employees › Configuration › Organisation Clean-up** (seq 4) | same | HR administrators | `:13` |
| **Employees › Configuration › Contract Texts** (seq 4) | contract types, text views | contract managers | `views/contract_text_views.xml:103` |
| **Employees › Configuration › Headings** (seq 6) | editable list "Job Description Headings" | HR officers | `views/jd_menus.xml:11` |
| **Employees › Configuration › Settings › Job Descriptions** block | **HR signer**, **Board signer** | Employees settings | `views/jd_settings_views.xml` |

No menu: **Contracts without a signed copy** (`action_contracts_unsigned`, `views/contract_sign_views.xml:107`), opened
from Project Delivery's Gap Closure.

### 4.2 Client actions (screens)

- **Structure Editor** (`static/src/structure_editor/*`): toolbar search *Find a person, position or department*;
  switch **Positions / People / Departments**; department filter **Whole organisation**; **Dotted lines** tick;
  "**N without a position**" button; **+ Add Position** / **+ Add Department**; **Undo**; **Show panel / Hide panel**;
  draft strip with **Discard Draft** and **Review Changes**; leavers strip "N people have left since this draft
  started: … **Remove from draft**". Drag a position onto another (reports to), onto empty space (park; **Back to
  layout**), onto "Drop here: reports to nobody"; drag a person onto a position (place) or onto someone (attach:
  **Take an existing position** / a new position / **Personal line**); Alt-drag a person onto someone = dotted line.
  Side panel: **Title**, **Department**, **Reports to**, **Heads its department (the holder becomes the department's
  manager)**, **Held by**, **Place someone here**, **+ Add position under this**, **Remove position**; person panel
  **Dotted line to**; department panel **Name**, **Head position**, **+ Add**, **Archive**. Opened also from the
  **Structure Editor** smart button on a position, employee or department form (HR administrators), focused on it.
- **Organisation Clean-up** (`static/src/structure_cleanup/*`): "Open draft from the Structure Editor: …"; sections
  **Changes** (Current / Proposed, reason, what moves, **Keep as exception**, "Coach follows the new manager"),
  **Needs a decision** ("Choose the manager…"), **Exceptions**, **Department changes** (**Keep their department**),
  **Dotted line changes**, **Structure checks**; **Accept all**, **Apply**, **Apply all**, **Refresh**, **Open the
  Structure Editor**; current/proposed chart switch ("Which chart").
- **Job Description Coverage** (`static/src/jd_coverage/*`, `models/jd.py:431`): HR officers. Search *Find a person,
  position or manager*; **All departments**; **Any manager**; **Remind everyone awaiting signature**; **Export**
  (Excel, `/tritel_hr/jd/coverage/xlsx`); tiles: staff · no job description · draft or with the manager · waiting for
  HR approval · approved, not yet sent · awaiting signature · signed and current · out of date; table Person /
  Position / Department / Manager / Job description / Why; click a row opens it.

### 4.3 Forms and lists

- Position form: **Reports to**, **Heads its department**, **Held by** after Department; smart buttons **Structure
  Editor** (HR administrators) and **Job description** (HR officers). Position list: Reports to, Heads its department.
- Employee form: after Coach, **Reporting line kept as an exception** / **Why the exception** (HR administrators);
  smart buttons **Structure Editor**, **Job description** (status + version; HR officers), **Documents** (counted by
  the Employee field); **No employee folder** after Employee Type (HR Settings tab, HR officers).
- Position job description form (`views/jd_position_views.xml`): **Approve**, **Create for everyone in this
  position**, **New version**, **Preview PDF**; **Personal copies** smart button; sections as cards.
- Personal job description form (`views/jd_person_views.xml`): buttons listed in 3.2; banners (out of date, no
  manager, refusal); fields **Reports to**, **Dotted line to**, **Position job description**, **Effective date**, **HR
  responsible**, Signature group (**Signature request**, **Signed**, **Waiting for**, **Sent on**, **Signed on**,
  **Signed document**, **Re-issued from**); tabs **Job description**, **Changes against the position** (badges
  "amended" / "as the position" / "from the structure"). List header buttons **Send for signature**, **Send a
  reminder**, **Re-issue**; filters **Waiting for me**, **Not approved yet**, **To approve**, **Approved**, **Awaiting
  signature**, **Signed**, **Out of date**, **Current**; group by Department, Status.
- **Send for signature** (JD) dialog: PDF with dashed outlines, **Signers, in order**, **Signature boxes** note,
  **Subject**, **Remind every (days)** (3; 0 = none), **Message (optional)**, box editor ("Signature page: drag the
  boxes to adjust them", **No changes / Unsaved changes / Saved**, **Save positions**, **Reset**), tick **I have
  checked the document, the boxes and the signers**, **Send**, **Cancel** / **Save positions and close** / **Close
  without saving**. Several at once: a row each with **Problem** and **View PDF**.
- **Preview** (position job description): **Show for** + **Any employee**, **Show for this person**, **Back to the
  template**, **Version state**, **Their job description**, **Signed, in order**, **Would be signed, in order** with
  **Fix**, **Download**, box editor with **Save positions** / **Reset to measured**.
- Contract form: header **Generate Contract**, **Send for Signature**, **Upload Signed Copy**, **Remind Now**, **Cancel
  Request** (confirm "Cancel this signature request? The contract goes back to Not sent."); banners "**Awaiting
  signature** · N signed · waiting for … · sent …" and "<Signed> on <date> · the signed copy is on this contract, on
  the employee and in Documents › HR › Contracts"; tab **Signature**. Contract list: **Signature** badge. Search
  filters **Running without a signed copy**, **Awaiting signature**, **Signed copy filed**.
- Contract type form/list: **Signs for the company**, **Signature box positions** "Saved by … on …" **Clear**.
- Contract Texts form: **Approve Text**, **Preview with Sample Values**, **Load Starting Text**; tabs **Contract
  Text** (with "Fields you can insert") and **Approved Versions**.
- Documents (`views/employee_documents_views.xml`): **Employee** in search (and group by), list and form. From an
  employee's Documents button: strip "Showing <Employee A>'s documents only. New files go into their folders. Open the
  full Documents app"; preview **Expand** / **Shrink** (Esc shrinks).
- **Employee Documents** register: Employee, Department, Manager, **Contract** (Signed / Signed on paper / Awaiting
  signature / Not sent / No running contract), **Job description** (Signed / Awaiting signature / Being prepared / Out
  of date / Missing / No position), **Payslips (12 months)**, **Shared**, **Last activity**, **Last**, **Documents**;
  row buttons **Documents**, **Timeline**; filters **Missing only**, **Contract not signed**, **Job description not
  signed**, **Leavers**; group by Department (default), Manager. Service accounts excluded.
- **Document Timeline**: When, Employee, **Event**, Document, **By**, **With**, **Note**, **Open**; filters Shared,
  Signed, Downloaded by the employee, Viewed by the employee; group by Employee, Event, Department.

### 4.4 Reports

| Report | File | Notes |
|---|---|---|
| **Job description** (personal; print name "Job description - <person> - <version>") | `report/jd_report.xml:16` | Bound to the Print menu; signature page is the last page |
| **Job description (template)** | `report/jd_report.xml:28` | Position preview |
| **Contract document** | `report/contract_document_report.xml:17` | Generated contract, logo stamped |
| **Contract signature page** | `report/contract_sign_report.xml:17` | Added after the contract when sending |

### 4.5 Portal

| Route | Page | File |
|---|---|---|
| `/my/documents` (`?kind=`, `?doc=`) | **My Documents**: tabs Contracts, Job Descriptions, Payslips, Personal; viewer pane (PDF, images), **‹ Newer** / **Older ›**, **Download**, **Back to the list** | `controllers/employee_documents_portal.py:65` |
| `/my/documents/<id>/view` | the file inline, no-store; logged "Viewed by the employee" once per hour | `:96` |
| `/my/documents/<id>/download` | download, logged "Downloaded by the employee" | `:113` |
| `/tritel_hr/jd/coverage/xlsx` | Coverage export (HR officers) | `controllers/jd_coverage_export.py:13` |

Texts: "Your user isn't linked to an employee. Ask HR to link it.", "These are your files kept by HR. Something
missing or wrong? Contact HR.", "Pick a document to view it here.", "This file can't be shown in the browser" /
"Word, Excel and zip files open on your computer. Download it, or ask HR for a PDF copy." The PDF viewer's own
print/download/open are hidden. Also a **My Documents** entry in the portal user menu and breadcrumbs
(`views/employee_documents_portal.xml`). Tile on the portal launcher (`tritel_portal_home`): **My Documents**,
"Contracts, payslips and job description", section "me", only for users with an employee record.

## 5. Roles

| Who | Odoo right | Gets |
|---|---|---|
| Every internal user | `base.group_user` | **Job Descriptions › Personal Job Descriptions**: their own and everyone below them (`security/jd_rules.xml`, `child_of`); approved position texts; may comment |
| Line managers (anyone above the person) | reporting line | Amend sections and **Why it was amended** while Draft / With manager; **Send to HR for approval**; To-Do "Review the job description of X" |
| Every employee with a user | linked employee | Sign their job description and contract (Sign email); **My Documents** on the portal |
| HR officers | Employees › Officer | Everything on job descriptions (positions, headings, coverage, approve, return, send, remind, re-issue, cancel, preview for a person); **Employee Documents**, **Document Timeline**; employee folders in Documents (Leave & Medical HR officers only; Payslips also payroll); **No employee folder** |
| HR administrators | Employees › Administrator | **Structure Editor**, **Organisation Clean-up** (*The Structure Editor and the Organisation Clean-up are for HR administrators.*), exception fields, Structure Editor buttons |
| Contract managers | Contracts › Administrator | **Generate Contract**, **Send for Signature**, **Upload Signed Copy**, **Remind Now**, **Cancel Request**, **Signature** tab, **Contract Texts**, saving box positions per contract type |
| Board signer | a board portal user (not an employee; in `e_board.group_board_viewer` when the Board portal is installed) set in Employees settings | Signs **For the Board** the job description and contract of anyone with no manager; may refuse |
| HR signer | user in Employees settings (else the copy's **HR responsible**) | Signs every job description last |
| Company signatory | internal user per contract type (**Signs for the company**) | Signs contracts for the company; never on their own contract |
| System administrator | settings | Employees settings (HR signer, Board signer) are on the Employees settings page (Odoo: Employees › Configuration › Settings) |

## 6. Automations and notifications

No crons. To-Do activities: "Review the job description of X" (manager), "Approve the job description of X" (HR
responsible), closed with feedback when acted on. Sign's emails go to each signer in turn; reminders every N days and
expiry (contracts) via `tritel_sign`. Chatter notes on every step (e.g. *Sent for signature: A, then B, then C.*,
*Checked before sending by X (document, signature boxes and signers).*, *Manager changed in the organisation
clean-up: X → Y.*). `tritel_sign` also lists signature requests in **My Actions**.

## 7. Validation messages (verbatim; placeholders shown as in code)

| Message | File |
|---|---|
| *The Structure Editor and the Organisation Clean-up are for HR administrators.* | `models/structure.py:105` |
| *%s cannot report to a position in its own team.* | `models/hr_job.py:34`, `structure.py:286` |
| *%s can only report to a position in the same company.* | `hr_job.py:38` |
| *%s already has a head position.* | `hr_job.py:46` |
| *%s cannot have a dotted line to themselves.* | `structure.py:230` |
| *This draft is no longer open. Reload the Structure Editor.* | `structure.py:273` |
| *Give the new position a title.* | `structure.py:407` |
| *There is already a position called %s in %s. Give the new one its own title.* | `structure.py:414` |
| *%s already holds %s.* | `structure.py:493`, `:554` |
| *Give %s a position first; the department comes from the position.* | `structure.py:521` |
| *%s is held by more than one person: choose who %s reports to.* | `structure.py:558` |
| *%s shares %s with others: choose a new position or a personal line.* | `structure.py:586` |
| *%s cannot report to someone in their own team.* | `structure.py:588` |
| *Nobody holds %s yet, so there is nobody for a personal line to go to.* | `structure.py:613` |
| *Move the people in %s to other positions first.* | `structure.py:645` |
| *Odoo allows one position per title in each department, so the structure can't be applied yet: … Rename one of them in the Structure Editor (or rename or remove the existing position), then apply again.* | `structure.py:954` |
| *%s cannot be put inside one of its own departments.* | `structure_departments.py:196` |
| *Give the department a name.* | `structure_departments.py:221` |
| *The head must be a position in %s.* | `structure_departments.py:231` |
| *%s cannot be archived yet: %s is/are in it. Move them first.* | `structure_departments.py:283` |
| *%s has %s vacant position(s): choose whether to remove them or move them to its parent.* | `structure_departments.py:286` |
| Editor notifications: *Draft discarded. The editor shows the live structure again.*, *A position can't report to one in its own team.*, *Choose the position they take.* | `static/src/structure_editor/structure_editor.js` |
| *Only HR can do this.* | `models/jd.py:94` |
| *Only a draft can be approved.* | `jd.py:128` |
| *Approve the position job description first.* | `jd.py:155` |
| *Everyone in %s already has a copy of version %s.* | `jd.py:163` |
| *Only HR can change that.* | `jd.py:220`, `:303` |
| *You can amend this job description only while it is a draft or with you, and only for people who report to you.* | `jd.py:223` |
| *Only a draft can go to the manager.* | `jd.py:350` |
| *Only their manager or HR can send this job description for approval.* | `jd.py:379` |
| *Say why the job description was amended before sending it to HR.* | `jd.py:381` |
| *This job description cannot be approved in its current state.* | `jd.py:393` |
| *Write why it is returned (Returned by HR because) first.* | `jd.py:407` |
| *This job description cannot be sent for signature yet: %s.* (… *has no work email*; *their manager %s has no work email*; *%s has no manager, so a board member signs for the Board, and no board signer is set (Employees settings › Job Descriptions › Board signer)*; *the board signer %s has no email*; *the HR signer %s has no email*) | `jd_sign.py:167-178` |
| *Only an approved job description can be sent for signature.* | `jd_sign.py:233` |
| *This job description is out of date (%s) Re-issue it first.* | `jd_sign.py:235` |
| *%s: %s has no approved job description* (re-issue) | `jd_sign.py:351` |
| *%s cannot sign job descriptions for the Board: the board signer must be a board portal user who is not an employee.* | `jd_sign.py:414` |
| *Tick "I have checked the document, the boxes and the signers" first.* | `jd_sign_preview.py:212`, `contract_sign_preview.py:280` |
| *These job descriptions cannot be sent yet. Fix them or remove them from the list: …* | `jd_sign_preview.py:215` |
| *Positions can be saved when sending one job description.* / *These signature boxes cannot be saved: %s. Use Reset and try again.* | `jd_sign_preview.py:174`, `:178` |
| *Choose the person to show it for.* | `jd_position_preview.py:277` |
| *Only contract managers can send contracts for signature or file signed copies.* | `contract_sign.py:165` |
| *This contract is already %s.* | `contract_sign.py:260` |
| *This contract cannot be sent for signature yet: %s.* (… *has no work or private email*; *no company signatory is set*; *no board signer is set (Employees settings › Board signer)*; *the company signatory has no email*; *%s (signing for the Board) has no email*; *%s can't sign for the company on their own contract*; *%s is not a board member: %s has no manager, so their contract is signed for the Board*; *the witness %s has no email*) | `contract_sign.py:292-313`, `:371` |
| *The contract file could not be read as a PDF (it may be password-protected). Save it again as a plain PDF and attach it.* | `contract_sign.py:350` |
| *Attach the contract as a PDF.* / *Attach the contract PDF, or generate it from the contract type text.* | `contract_sign.py:528`, `contract_sign_preview.py:171-173` |
| *This contract is awaiting signature in Sign. Cancel the request first.* | `contract_sign.py:556` |
| *Only contract managers can save signature box positions.* | `contract_sign.py:120` |
| *Preview the document first.* / *Preview the document first (again if you changed the document, the signers or the initials since).* | `contract_sign_preview.py:226`, `:277` |
| *Initials would cover text on page %s. Check those pages, or untick "Initials on every page".* | `contract_sign_preview.py:192` |
| *This contract has no contract type to save the positions on.* / *The signature boxes could not be read. Preview again.* | `contract_sign_preview.py:233`, `:236` |
| *These fields are not known: %s. Use only the fields in the list.* | `contract_text.py` (`_check_contract_text`) |
| *Only contract managers can approve contract text.* / *There is no text to approve.* / *There is no starting text for this type.* | `contract_text.py:143-171` |
| *The contract for %(emp)s cannot be generated yet. Missing: %(list)s.* | `contract_text.py` (`_contract_render`) |
| Send dialog banner: "Can't generate yet. Missing: … Fill them in on the contract or employee, or attach a PDF instead." | `views/contract_text_views.xml` |
| *This view shows %(employee)s's documents only, so a file can only be moved between their folders. To move it elsewhere, open it from the Documents app.* | `models/employee_document_scope.py:100` |

## 8. Cross-module touchpoints

- **Accountability** (`tritel_accountability_framework`): reporting lines (employee **Manager**) written by the
  Clean-up drive who reviews whom; the Clean-up lists open performance reviews that move; the **Board signer** was
  pre-filled once from the accountability settings' **Board Reviewer** (`migrations/16.0.1.17.0`); heading guidance
  "match the accountability targets". Documented module: watch it.
- **Time Off** (`tritel_hr_leave`, documented as "Time Off"): Clean-up shows waiting leave requests/allocations that move
  with a manager change (Odoo's approver follows the manager); time-off attachments are filed in **Leave & Medical**
  (HR only, not on My Documents). "No employee folder" parallels "Hide from Time Off views" for service accounts.
- **Project Delivery** (`tritel_project_delivery`, depends on tritel_hr): Gap Closure gap **Running contracts without a
  signed copy** (area People, weekly on Monday), fix hint "Contracts: Send for Signature or Upload Signed Copy", fix
  action `tritel_hr.action_contracts_unsigned` (`tritel_project_delivery/data/gap_data.xml:131`, `models/gap_snapshot.py:450`).
- **Board portal** (`e_board`): the board signer must be a board portal user (`e_board.group_board_viewer`, soft
  reference; tritel_hr does not depend on e_board). Board members sign through Sign's email link ("signed for the
  Board").
- **Tenders** (`tritel_tender_tracker`): Clean-up counts account plans whose management chain changes. Same org-chart
  park/centre/fit behaviour was added to the tender tracker's charts in the same commit (db62004f).
- **Portal launcher** (`tritel_portal_home`): the **My Documents** tile.
- **`tritel_sign`** (not a documented module): reminders, valid-until/expiry, the signed documents register (one entry
  per signed job description/contract), Sign requests in **My Actions**.
- **`tritel_recruitment_cockpit`** (depends on tritel_hr): a new hire's contract goes through this contract signing.

## 9. Gaps / questions for the product owner

1. **Section name.** Proposed sidebar **HR**, URLs `/hr/`, module key `hr` (same string as the role id `hr`). OK, or
   "People" / `people`?
2. **Roles.** Three different rights gate the work: Employees › Administrator (Structure Editor, Clean-up),
   Employees › Officer (job descriptions, documents), Contracts › Administrator (contracts, contract texts). The portal
   has one `hr` role. Add a role `hr-admin` ("HR administrator")? Or write "HR administrators" / "contract managers"
   in text only?
3. **Where do staff find the contract filters?** In Odoo 16 **Employees › Employees › Contracts** opens the contract
   *history* list (`hr_contract.hr_menu_contract_history`), not the contracts list where **Running without a signed
   copy** / **Awaiting signature** / **Signed copy filed** live. `action_contracts_unsigned` has no menu; it is reached
   from Gap Closure only. Add a menu, or document the route through Gap Closure / the employee's Contracts button?
4. **Reminders and expiry depend on `tritel_sign`** (`if 'reminder_days' in Request._fields`), which tritel_hr does not
   depend on. Is `tritel_sign` installed in production? (Pages would then say reminders every 3 days, contracts expire
   after 14.)
5. **Two menu entries** for Structure Editor and Organisation Clean-up (Employees › Employees and Employees ›
   Configuration). Document both, or Employees › Employees only?
6. **Cancel on a signed job description.** `action_cancel` is visible in every state except Cancelled
   (`attrs ... ('state', '=', 'cancelled')`), so HR can cancel a **Signed** copy. Intended? Document as is?
7. **Board signer without the Board portal.** `_board_signer_domain` falls back to "any portal user" when
   `e_board.group_board_viewer` is missing. Confirm production has the Board portal (then: "a board member").
8. **HR signer.** If **HR signer** is empty the **HR responsible** signs, which defaults to whoever created the copy
   ("no HR signer set: whoever creates the copy"). Is an HR signer set in production (don't tell us who)?
9. **Witness** is any contact with an email (`res.partner`, no domain). Internal staff only, or external too?
10. **Personal Job Descriptions for everyone.** The menu is open to every internal user (own and team's). Should
    everyone's how-to say "read your job description here before signing"? Employees can also comment on it.
11. **Signed job description on My Documents.** Expected via Sign filing into the employee's Job Descriptions folder
    (`SOURCE_KINDS['tritel.jd.person'] = 'jd'`), while `_file_signed` attaches the employee copy with `no_document`.
    Please confirm in a test that a signed job description appears under **My Documents › Job Descriptions**.
12. **Payslips on My Documents** come from `documents_hr_payroll`. Are payslips filed to Documents in production, so
    the tab is populated?
13. **People gap page.** Projects pages don't yet cover Gap Closure's People area. Who writes it: Projects sync or
    the HR section?
14. **Recruitment cockpit.** It reuses contract signing for new hires; out of scope for this section?
15. **Contract text wording.** The starting texts carry Tritel's real employment terms (hours, notice, governing law).
    Pages should show only placeholders (`{{employee_name}}`), never the wording. Agree?
16. **Org chart / Coach.** "The Coach field stays the dotted line, shown on the chart only" (manifest). Odoo's own
    Organizational Chart: anything to document, or only the Structure Editor?

## 10. REAL DATA warnings

- **Contracts** hold salaries (`{{salary}}`, `{{salary_words}}`), national ID numbers (`{{id_number}}`), personal email
  and mobile, start/end dates, the company signatory and witness. Never copy any of it; use Employee A / B, "KES
  100,000", "ID 00000000".
- **Sample values in code** (`CONTRACT_FIELDS`, `models/contract_text.py`) use realistic Kenyan names and a real-looking
  company address (P.O Box …, Nairobi) and **Preview with Sample Values** prints the real company name and address.
  Don't reproduce them; use Employee A / Manager B / Company A.
- **Starting contract texts** (`data/contract_texts/permanent.html`, `fixed_term.html`) are Tritel's actual contract
  wording: don't quote them.
- **Structure**: real positions, departments, who reports to whom, the MD at the top, board members, the HR signer and
  board signer are real people. Use generic positions (Head of Sales, Account Manager A), Department A/B.
- **Documents**: folder names are employees' names; the register and timeline show who downloaded or shared what;
  payslips and medical files. Never screenshot a real Documents tree.
- **Migration 16.0.1.26.2** names a real shared mailbox (`SERVICE_NAMES`): don't document which accounts are service
  accounts.
- **Tests** (`tests/*.py`) may use realistic names: use dummy names in pages.

## 11. Inventory estimate (coverage-report)

Run against a scratch copy of `docs-manifest.json` with module `hr` (`addons: [tritel_hr]`, no items): **101
UNCOVERED user-facing items + 17 TECHNICAL** at `ce84633` — 35 fields, 16 view extensions, 12 menus, 11 selections,
10 models, 6 wizards, 4 reports, 4 routes, 3 client actions. Not inventoried by the script but user-facing (cover them
anyway): the contract search filters, **Generate Contract** and the Contract Texts form buttons (new views on core
models), the action **Contracts without a signed copy**, list header buttons, the Coverage tiles, the portal tile.

## 12. Sources

`__manifest__.py`; `models/structure.py`, `structure_departments.py`, `hr_job.py`, `hr_employee.py`, `hr_department.py`;
`models/jd.py`, `jd_heading.py`, `jd_hr.py`, `jd_sign.py`, `jd_sign_boxes.py`, `jd_sign_preview.py`,
`jd_position_preview.py`; `models/contract_sign.py`, `contract_sign_boxes.py`, `contract_sign_preview.py`,
`contract_text.py`; `models/employee_documents.py`, `employee_folders.py`, `employee_document_sources.py`,
`employee_document_events.py`, `employee_document_register.py`, `employee_document_scope.py`,
`employee_document_move.py`; `controllers/employee_documents_portal.py`, `jd_coverage_export.py`; all `views/*.xml`,
`report/*.xml`, `security/*`, `data/*.xml`; `static/src/structure_editor/*`, `structure_cleanup/*`, `jd_coverage/*`,
`jd_box_editor/*`, `documents_scope/*`, `my_documents/*`. Related: `tritel_project_delivery/data/gap_data.xml`,
`tritel_portal_home/models/res_users.py`, `tritel_sign/__manifest__.py`, `tritel_sign/models/sign_register.py`.
