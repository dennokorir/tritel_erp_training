# HR section (tritel_hr): page plan (slugs are fixed; link only to these)

Module: `tritel_hr` 16.0.1.29.0, at tritel-addons `origin/16.0` = `ce84633`. Read the code with
`git -C <tritel-addons> -c gc.auto=0 show origin/16.0:tritel_hr/<path>` (the local checkout may be on another branch).
Odoo core Employees, Contracts, Sign and Documents are described only where these pages need them; use Odoo 16's labels.
Discovery notes: `hr.md` (section numbers below refer to it).

Section: sidebar **HR**, URLs `/hr/…`, frontmatter `module: hr` (approved 13 Dec 2026).
Add `hr: 'HR'` to `MODULE_LABELS` in `src/data/site.ts` and `hr` to the `module` list in AUTHORING.md.

Pages may also link to: `getting-started/*` (notably `getting-started/my-actions`, `getting-started/chatter-and-activities`,
`getting-started/logging-in`), `roles/<department>`, `reference/glossary`, `reference/states`, `reference/fields/hr`,
`leave/how-to/hr/hide-service-accounts`, `leave/concepts/who-sees-what`, `board/index`, `accountability/index`,
and any slug in the other page plans.

## Proposed manifest entry (`docs-manifest.json` → `modules.hr`)

```json
"hr": {
  "title": "HR",
  "addons": ["tritel_hr"],
  "addons_path": "<same as leave>", "repo_root": "<same as leave>", "track_ref": "origin/16.0",
  "pages_dir": "src/content/docs/hr",
  "watch": [
    { "addon": "tritel_portal_home", "reason": "the My Documents tile on the portal launcher (tritel_hr depends on it)" },
    { "addon": "tritel_sign", "reason": "reminders, expiry (valid until), the signed documents register and My Actions for the job description and contract signature requests" },
    { "addon": "e_board", "reason": "the Board signer must be a board portal user (group_board_viewer)" },
    { "addon": "tritel_accountability_framework", "reason": "the Board Reviewer pre-fills the Board signer; the Clean-up lists open reviews that move with a manager change" },
    { "addon": "tritel_project_delivery", "reason": "Gap Closure's People gap opens Contracts without a signed copy" },
    { "addon": "tritel_hr_leave", "reason": "the Clean-up lists waiting leave requests and allocations; time off files go to Leave & Medical" }
  ],
  "items": {}, "excluded": {}
}
```
Candidate `excluded` (with reasons, decided by the lead): `hr.structure.draft*` internal models (cover through the
Structure Editor pages instead if the script wants a page), `documents.folder.tritel_folder_kind` (shown only as folder
names), report actions used only inside dialogs (`action_report_contract_signature_page`, `action_report_position_jd`)
if they are covered on their dialog pages. Everything else must be mapped to a page.

## Roles

Existing ids used: `everyone`, `line-manager`, `hr`, `board`, `md`, `system-admin`.
Proposed new id (pending §9 Q2): `{ id: hr-admin, label: HR administrator, department: hr }` for Employees ›
Administrator (Structure Editor, Clean-up) and Contracts › Administrator (contracts, contract texts). If not approved,
use `hr` and say in text "HR administrators" (Employees › Administrator) and "contract managers" (Contracts ›
Administrator). In text: "HR officers" = Employees › Officer; "the board signer"; "the HR signer"; "the company
signatory".

## Product decisions (13 Dec 2026)
- **Approved:** section sidebar **HR**, URLs `/hr/…`, frontmatter `module: hr`; new role id **`hr-admin`** (added to
  src/data/roles.yaml); all 41 pages in this sync's single PR (branch docs-sync/2026-12-13).
- **tritel_sign is installed in production:** describe signing reminders and expiry (valid until) as live.
- **Contracts without a signed copy** has no menu: say it opens from the **People** gap on the Gap Closure board
  (/projects/finance/gap-closure/gap-closure/) for people who see that board; describe the Running without a signed copy
  filter on the contracts list as well where it exists; the missing menu goes to the developers' list.
- Defaults kept: document both menu entries for the Structure Editor (Employees › Employees first); describe **Cancel** as
  available in every status (calm Good to know); NEVER quote contract wording (show only the fill-in fields), no real
  names, salaries, IDs, signatories, company name/address; dummy data Employee A–D, Department A, Company A, round KES.
- Module plumbing already done by the lead: `hr` in content.config MODULES, `hr: 'HR'` in site.ts and build-index
  labels, AUTHORING.md module list, the HR sidebar section in astro.config.mjs (groups hr/concepts, hr/workflows,
  hr/how-to/{everyone,line-managers,hr,board}, hr/calculations; links /hr/, /hr/who-can-do-what/, /hr/menus/, /hr/faq/).
- Shared files (roles/*.mdx, getting-started/*, whats-new, docs-manifest.json, other modules' pages): don't edit them —
  write what's needed into `training/_discovery/2026-12-13/notes-hr.md` for the lead (one file; append under a heading
  per agent: "## H1", "## H2", …). Each agent owns only its own /hr/ pages, its illustrations under
  src/illustrations/hr/, and: H4 owns src/data/{glossary,fields}/hr.yaml, H3 owns src/data/states/hr.yaml (H2 sends its
  job-description states to H3 via notes-hr.md "## H2 → H3").
- Do not run `npm run build`/`generate` (others write concurrently). Check illustrations with
  `node training-portal/scripts/render-illustrations.mjs <yaml>`.

## Agent H1: overview, structure (Structure Editor, Clean-up)
| Slug | Title | Type | Roles | Illustration |
|---|---|---|---|---|
| hr/index | HR | overview (what Tritel adds to Employees: structure, job descriptions, contracts, documents, My Documents; who uses what; Mermaid `flowchart TD` map incl. Leave, Accountability, Board, Project Delivery) | everyone, line-manager, hr, hr-admin, board | Mermaid map |
| hr/concepts/positions-and-reporting-lines | Positions, reporting lines and dotted lines | concept (position reports to position; head position = department manager; manager follows the structure; acting; several holders; personal line; kept exception; Coach = dotted line) | hr, hr-admin, line-manager | Mermaid `flowchart TD` (positions vs people) |
| hr/workflows/structure-change | Structure change workflow | workflow (draft Open → Applied / Discarded; swimlane HR administrator: edit → Review Changes → decide → Apply; System writes managers, heads, departments; what moves) | hr-admin | `stateDiagram-v2` + swimlane |
| hr/how-to/hr/structure-editor | Change who reports to whom in the Structure Editor | how-to (open from menu or smart button; Positions/People; search; drag position; park / Back to layout; Drop here: reports to nobody; add/remove position; place a person; attach dialog: Take an existing position / new position / Personal line; Undo; Discard Draft; leavers strip; people without a position) | hr-admin | `hr/structure-editor.yaml` (screen: toolbar, canvas cards, side panel, draft strip) + `hr/structure-attach-dialog.yaml` |
| hr/how-to/hr/structure-departments | Reorganise departments in the Structure Editor | how-to (Departments switch; drag under another (head position follows?); rename; Head position; + Add; Archive with blockers / vacant positions choice; park) | hr-admin | `hr/structure-departments.yaml` |
| hr/how-to/hr/dotted-lines | Set or remove a dotted line | how-to (person panel Dotted line to; Alt-drag; Dotted lines tick; applied from the Clean-up) | hr-admin | `hr/structure-dotted-line.yaml` |
| hr/how-to/hr/organisation-clean-up | Review and apply changes in the Organisation Clean-up | how-to (Changes, Needs a decision, Exceptions, Department changes, Dotted line changes; Keep as exception + reason; Coach follows; Accept all / Apply / Apply all; undecided warning; title clash message) | hr-admin | `hr/organisation-clean-up.yaml` |
| hr/how-to/hr/structure-checks | Fix what the structure checks flag | how-to/reference (each check: Same title twice in a department (blocks Apply), Archived but still held, No position, Position in another department, Nobody holds it, No head, Nobody in it, Inside a department with the same name, No job description, No personal email, No personal mobile → what to do) | hr-admin, hr | `hr/structure-checks.yaml` |
| hr/calculations/proposed-manager | How the proposed manager is worked out | calculation (rule; acting; choose; top; no position; personal line; kept exception; dotted line follows; worked example with Employee A–D) | hr-admin, line-manager | `hr/proposed-manager.yaml` (type calc) + Mermaid |

## Agent H2: job descriptions
| Slug | Title | Type | Roles | Illustration |
|---|---|---|---|---|
| hr/concepts/job-descriptions | Job descriptions: position and personal | concept (headings; position versions Draft/Approved/Superseded; personal copies; amended; Working relationships from the structure; out of date; for the Board at the top) | everyone, line-manager, hr | Mermaid `flowchart TD` |
| hr/workflows/job-description | Job description workflow | workflow (Draft → With manager → To approve → Approved → Awaiting signature → Signed; Cancelled, Superseded; no-manager path; refusal → Approved; swimlane HR, Manager, Employee, Board signer, HR signer, Sign). Also `src/data/states/hr.yaml` entries for it | everyone, line-manager, hr, board | `stateDiagram-v2` + swimlane |
| hr/how-to/hr/position-job-description | Write and approve a position job description | how-to (Job description smart button on the position or Position Job Descriptions; edit sections; Approve; New version; Create for everyone in this position; headings under Configuration › Headings) | hr | `hr/position-jd-form.yaml` |
| hr/how-to/hr/preview-a-position | Preview a position's job description for a person | how-to (Preview PDF; Show for / Any employee; signers with Fix; Their job description; save default box positions; Reset to measured) | hr | `hr/position-preview.yaml` |
| hr/how-to/line-managers/amend-a-job-description | Review and amend your team member's job description | how-to (To-Do; Personal Job Descriptions › Waiting for me; edit sections; Changes against the position; Why it was amended; Send to HR for approval; returned copies) | line-manager | `hr/person-jd-manager.yaml` |
| hr/how-to/hr/approve-a-job-description | Approve or return a personal job description | how-to (To approve filter; check changes; Approve; Return to manager with reason; Send to manager; Back to draft; Cancel) | hr | `hr/person-jd-hr.yaml` |
| hr/how-to/hr/send-job-description-for-signature | Send a job description for signature | how-to (one or several; dialog: PDF with outlines, signers, problems, subject, reminders, message, drag boxes, Save positions, tick, Send; Send a reminder) | hr | `hr/jd-send-dialog.yaml` |
| hr/how-to/hr/job-description-coverage | Track job descriptions with Coverage | how-to (tiles; department/manager filters; search; Why column; open a row; Remind everyone awaiting signature; Export) | hr | `hr/jd-coverage.yaml` |
| hr/how-to/hr/reissue-a-job-description | Re-issue an out-of-date job description | how-to (Out of date filter/banner; Re-issue one or many; carried amendments; what happens to the old copy and a pending request) | hr | `hr/jd-reissue.yaml` |
| hr/how-to/everyone/sign-my-job-description | Read and sign my job description | how-to (Sign email; signing order; refuse with a reason; read it first under Job Descriptions › Personal Job Descriptions; find the signed copy on My Documents) | everyone | `hr/sign-email-jd.yaml` |
| hr/calculations/job-description-status | Job description status and "out of date" | calculation (Coverage groups and labels, the Why texts; out-of-date rules in order; register mapping Being prepared / Missing) | hr, line-manager | `hr/jd-status.yaml` (type calc) |

## Agent H3: contracts and signing
| Slug | Title | Type | Roles | Illustration |
|---|---|---|---|---|
| hr/concepts/contracts-through-sign | Employee contracts through Sign | concept (Signature status vs contract status; signature page; initials; logo; signers and order; for the Board; witness; copy to manager; where the signed copy goes) | hr-admin, hr, everyone | Mermaid `flowchart TD` |
| hr/workflows/contract-signature | Contract signature workflow | workflow (Not sent → Awaiting signature → Signed; refused / cancelled / expired → Not sent with note; Signed on paper). Also `src/data/states/hr.yaml` entries; Contract Text status (No text / Draft (not approved) / Approved) as a second small diagram | hr-admin | `stateDiagram-v2` ×2 |
| hr/how-to/hr/contract-texts | Write and approve a contract text | how-to (Configuration › Contract Texts; Load Starting Text; insert fields; Preview with Sample Values; Approve Text; Approved Versions; editing an approved text) | hr-admin | `hr/contract-text-form.yaml` |
| hr/how-to/hr/generate-a-contract | Generate a contract from the approved text | how-to (Generate Contract; missing-field stop; Generated from / Generated on / Generated document) | hr-admin | `hr/contract-generate.yaml` |
| hr/how-to/hr/send-contract-for-signature | Send a contract for signature | how-to (Send for Signature; Document: generate / attach; signers; witness; initials; reminders/expiry; message; Preview; initials warning; drag boxes; Save as default for this contract type; tick; Send) | hr-admin | `hr/contract-send-dialog.yaml` |
| hr/how-to/hr/follow-a-contract-signature | Follow, remind or cancel a contract signature | how-to (banner; Signature tab; Remind Now; Cancel Request; filters Running without a signed copy / Awaiting signature / Signed copy filed; Gap Closure's People gap) | hr-admin | `hr/contract-awaiting.yaml` |
| hr/how-to/hr/upload-a-paper-contract | File a contract signed on paper | how-to (Upload Signed Copy; Signed on; where it is filed) | hr-admin | `hr/contract-paper.yaml` |
| hr/how-to/hr/signers | Set the HR signer, board signer and company signatory | how-to (Employees settings › Job Descriptions: HR signer, Board signer (rules); contract type Signs for the company; clearing saved box positions) | hr-admin, system-admin | `hr/signer-settings.yaml` |
| hr/how-to/everyone/sign-my-contract | Sign my employment contract | how-to (email; initials on each page; signing order; refuse; expiry; where to find the signed copy) | everyone | `hr/sign-email-contract.yaml` |
| hr/how-to/board/sign-for-the-board | Sign for the Board | how-to (why the board member signs (no manager); job description and contract; order; refuse with a reason) | board, md | `hr/sign-for-the-board.yaml` |
| hr/calculations/contract-fields | What each contract field is filled with | calculation/reference (the 17 `{{fields}}` and where each comes from; term in months; salary in words; The Board / Board of Directors at the top; personal email/mobile fallbacks; what stops Generate). Dummy values only | hr-admin | `hr/contract-fields.yaml` (type calc: term months + salary words example) |
| hr/calculations/signature-boxes | Where the signature boxes go | calculation (order of precedence for job descriptions and contracts; measured vs standard; pdftotext missing; snapping; saved per position / per contract type) | hr, hr-admin | `hr/signature-boxes.yaml` (type calc) |

## Agent H4: documents, My Documents, reference pages
| Slug | Title | Type | Roles | Illustration |
|---|---|---|---|---|
| hr/concepts/employee-documents | Employee documents and folders | concept (Employee field; folder tree HR › Employees › <employee> › five sub-folders; Leavers; who sees which folder; what is filed where automatically; one entry per file; service accounts) | hr, everyone | Mermaid `flowchart TD` (folder tree) |
| hr/how-to/hr/employee-documents-register | Check who is missing a signed contract or job description | how-to (Employee Documents; columns; Missing only / Contract not signed / Job description not signed / Leavers; group by; Documents / Timeline) | hr | `hr/documents-register.yaml` |
| hr/how-to/hr/document-timeline | See what happened to an employee's documents | how-to (Document Timeline; events; filters; Open) | hr | `hr/document-timeline.yaml` |
| hr/how-to/hr/an-employees-documents | Open and file an employee's documents | how-to (Documents smart button; scoped folder panel and strip; upload lands in Personal; moving refused outside their folders; Expand / Shrink preview; Employee field by hand) | hr | `hr/employee-documents-scope.yaml` |
| hr/how-to/hr/service-accounts | Keep service accounts out of employee folders | how-to (No employee folder; what happens to an existing folder; register excludes them; link to Time Off's hide service accounts) | hr | `hr/no-employee-folder.yaml` |
| hr/how-to/everyone/my-documents | View and download My Documents | how-to (portal launcher tile / user menu; tabs; viewer pane; Newer / Older; Download; files that can't be shown; not linked message; Leave & Medical stays with HR; views and downloads are logged) | everyone | `hr/my-documents-portal.yaml` |
| hr/who-can-do-what | Who can do what | reference (type: matrix; columns Everyone, Line manager, HR officer, HR administrator, Contract manager, Board signer) | everyone, line-manager, hr, hr-admin, board | `hr/who-can-do-what.yaml` (matrix) |
| hr/menus | HR menus | reference (every menu in hr.md §4.1 with section headings, who sees it; smart buttons; portal routes) | hr, hr-admin, everyone | `hr/menus.yaml` (matrix) |
| hr/faq | HR FAQ | faq (e.g. Why can't I send this job description? Why is it out of date? Who signs for the MD? Why is Send greyed? Where is the signed contract? Why can't I see my colleague's folder? Why does My Documents say I'm not linked? Can I cancel a signed job description? What happens to leave approvals when a manager changes?) | everyone, line-manager, hr, hr-admin | none |
Also: `src/data/glossary/hr.yaml`, `src/data/fields/hr.yaml` (screens: Position form, Employee form additions,
Position/Personal job description, JD send dialog, Contract Signature tab, Send for Signature dialog, Contract Texts,
Employee Documents register, Document Timeline, My Documents), `src/data/states/hr.yaml` entries for document statuses
(register Contract/Job description columns) — H2 and H3 add their workflow states to the same file in separate blocks.

## Glossary terms (`src/data/glossary/hr.yaml`; none may duplicate an existing term)
Structure Editor · Organisation Clean-up · Structure draft · Position (alias job position) · Reports to (position) ·
Head position (alias Heads its department) · Acting manager · Personal line · Kept exception (alias Reporting line kept
as an exception) · Dotted line (alias Coach) · Parked position · Structure checks · Position job description · Personal
job description · Job description heading · Amended (job description) · Out of date (job description) · Re-issue ·
Job description coverage · HR signer · Board signer (alias For the Board) · Company signatory (alias Signs for the
company) · Witness · Signature page · Initials · Contract text · Approved version (contract text) · Generate Contract ·
Signed on paper · Employee folder · Leavers folder · Employee Documents register · Document timeline · My Documents ·
No employee folder.
Do **not** redefine: Organogram (tenders, customer org chart), Line manager (accountability), Board member (board),
Portal (general). Link to them.

## Integration (lead)
Manifest entry `hr` (above); sidebar group "HR" in `astro.config.mjs` (Overview; groups Concepts, Workflows, How-to:
everyone, How-to: line managers, How-to: HR, How-to: Board, How it's calculated; Who can do what; HR menus; FAQ);
`MODULE_LABELS`; roles.yaml (`hr-admin` if approved); learning paths `roles/everyone` (sign my job description, sign my
contract, My Documents), `roles/line-managers` (amend a job description), `roles/hr` (all HR how-tos),
`roles/md-and-board` (sign for the Board); `getting-started/my-actions` (Sign requests, if tritel_sign confirmed);
cross-links from `projects` (People gap → `hr/how-to/hr/follow-a-contract-signature`), `leave/how-to/hr/hide-service-accounts`
(→ `hr/how-to/hr/service-accounts`), `accountability` (reporting lines → `hr/concepts/positions-and-reporting-lines`);
What's new; build; coverage report to 0 UNCOVERED.

Page count: 41 (H1 9, H2 11, H3 12, H4 9) + glossary, fields, states. Illustrations: 33 YAML wireframes/calcs/matrices
+ ~10 Mermaid diagrams. Every how-to has its own wireframe (callout numbers = steps). Draw from the view XML / OWL
templates named in hr.md §4; dummy data only (Employee A–D, Head of Sales, Department A, Company A, KES round numbers).

File ownership: each agent owns its slugs' `.mdx` files under `src/content/docs/hr/` and its `src/illustrations/hr/*.yaml`;
H4 owns `glossary/hr.yaml` and `fields/hr.yaml` (H1–H3 send their terms and fields to H4 in their hand-back); H2 and H3
each append their own block to `states/hr.yaml` (H2 job description, H3 contract signature and contract text; H4 the
register statuses). Nobody edits `astro.config.mjs`, `docs-manifest.json`, `site.ts` or `roles.yaml`: the lead does.
