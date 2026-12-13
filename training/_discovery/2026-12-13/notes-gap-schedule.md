# W4 notes: Gap Closure, schedule changes, budget milestones removed (for W8)

Code: tritel-addons origin/16.0 = ce84633e2abd9fcc5cd5c3e14931937960f148c0. Everything below was checked against the code
(gap_snapshot.py, gap_board.py, gap_views.xml, gap_data.xml, gap_summary_cron.xml, gap_security.xml, gap_board.xml/js,
schedule_change.py, schedule_change_views.xml, baseline.py, baseline_views.xml, my_actions.py, budget_menus.xml,
accounting_menus.xml, menus.xml, cash_outlook.py/cash_outlook_security.xml, delivery_settings.py).

## 0. What W4 changed (for your overview)

New pages
- projects/finance/gap-closure/gap-closure.mdx (concept, order 1)
- projects/finance/gap-closure/own-a-gap.mdx (how-to, order 2)
- projects/finance/gap-closure/gap-closure-board.mdx (report, order 3)
- projects/finance/gap-closure/gap-snapshots.mdx (calculation, order 4)
- projects/concepts/project-schedule.mdx
- projects/workflows/schedule-change.mdx
- projects/how-to/delivery-pm/set-the-first-schedule.mdx
- projects/how-to/delivery-pm/request-a-schedule-change.mdx
- projects/how-to/approvers/approve-a-schedule-change.mdx

New illustrations (src/illustrations/projects/): fin-gap-board, fin-gap-form, fin-gap-snapshots, pm-schedule-tab,
pm-first-schedule, pm-first-schedule-form, schedule-change-form, appr-schedule-change.

Retired (deleted) + redirects in netlify.toml:
- projects/how-to/delivery-pm/set-dates-and-milestones → /projects/how-to/delivery-pm/set-the-first-schedule/
- projects/how-to/approvers/approve-dates → /projects/how-to/approvers/approve-a-schedule-change/
- illustrations projects/pm-baseline-milestones, projects/appr-approve-dates deleted.

Updated pages: projects/concepts/{baselines,approvals,delivery-kpi,client-delays}, projects/workflows/baseline,
projects/how-to/delivery-pm/{build-a-baseline,request-a-revision,fix-a-returned-baseline,send-for-approval},
projects/how-to/approvers/approve-a-large-revision, projects/calculations/{revisions-and-approvals,baseline-due,close-and-kpi},
end-to-end/{project-to-delivery-kpi,opportunity-to-accountability}.
Redrawn illustrations: concept-baseline-form, concept-approvals-matrix, pm-baseline-costs, pm-request-revision,
pm-revision-form, pm-returned-baseline, pm-send-for-approval, appr-md-approve, appr-md-my-actions, calc-revision-approvals.

## 1. Links to the retired pages in files W4 does not own (fix these)

- projects/how-to/delivery-pm/my-actions.mdx:12 (★) `related:` — replace `projects/how-to/approvers/approve-dates` with
  `projects/how-to/approvers/approve-a-schedule-change`.
- roles/delivery.mdx:27 (★) — replace
  `11. [Set the completion date and milestones](/projects/how-to/delivery-pm/set-dates-and-milestones/)` with
  `11. [Set the project's first schedule](/projects/how-to/delivery-pm/set-the-first-schedule/)` and add after item 17
  (Request a revision): `[Request a schedule change](/projects/how-to/delivery-pm/request-a-schedule-change/)` and
  `[The project schedule](/projects/concepts/project-schedule/)` (after "Delivery Budgets and revisions", item 5). Renumber.
- roles/delivery.mdx:44 (★) — replace `1. [Approve a Delivery Budget's dates](/projects/how-to/approvers/approve-dates/)` with
  `1. [Approve a schedule change](/projects/how-to/approvers/approve-a-schedule-change/)`; add
  `[Schedule change workflow](/projects/workflows/schedule-change/)` to the Head of Delivery list.
- No other links to the two retired pages remain under src/content/docs (grep checked after my edits).

## 2. projects/menus.mdx (★)

Under `### To approve` (Project › Delivery), add a row after **Waiting for Me**. The section intro stays; note the new row
is Head of Delivery only:
| **Schedule Changes** | Heads of Delivery only. Schedule changes waiting for your approval, on the **Waiting for Me** filter. When there are none: *Nothing waiting for you*. See [Approve a schedule change](/projects/how-to/approvers/approve-a-schedule-change/). |
(menu_delivery_schedule_changes_mine, sequence 20, groups group_delivery_head; action "Schedule Changes to Approve")

Under `### Projects`, add (menu_delivery_schedule_changes, sequence 45, no groups → everyone who sees Project › Delivery):
| **Schedule Changes** | Everyone with a delivery role | Every project's schedule changes, on the **Changes** filter (first schedules are hidden until you remove it). Other filters: **Waiting for Me**, **My Projects**, **Open**, **Waiting for Approval**, **Approved**. When empty: *No schedule changes yet* / *A project's completion date is set by its first schedule. To set or move it, open the project and use its Schedule tab.* See [The project schedule](/projects/concepts/project-schedule/). |

Under the Accounting section (renamed Accounting › Budgets by W1's area), add a row (menu_acc_gap_closure, sequence 6, so it
is first in the menu; groups group_cash_outlook, group_gap_owner):
| **Gap Closure** | The [Gap Closure board](/projects/finance/gap-closure/gap-closure-board/). Delivery Finance, the Head of Delivery, accounting managers and the MD named in Delivery Settings see every gap; gap owners see their own. |

Budgets app section (W1 may already add it), add (menu_budgets_gap_closure, sequence 6; same groups; the Budgets app root
shows to department owners, company spend, Head of Delivery and gap owners):
| **Budgets › Gap Closure** | The same board, for people who can open the Budgets app and either see every gap or own one (the MD, the Head of Delivery, gap owners). |

matrix-menus.yaml: add rows
- under "Project › Delivery": `{action: "To approve › Schedule Changes", cells: [n, n, y, n, n]}` and
  `{action: "Projects › Schedule Changes", cells: [y, y, y, n, n]}`
- under the Accounting group: `{action: Gap Closure, cells: [n, y, y, y, n]}` (accounting managers have Cash Outlook) and add
  a legend/text note that gap owners also see it for their own gaps.
- docs-sync shows: tritel_project_delivery:menu:menu_delivery_schedule_changes_mine, :menu:menu_delivery_schedule_changes,
  :menu:menu_acc_gap_closure, :menu:menu_budgets_gap_closure.

## 3. projects/who-can-do-what.mdx (★) and matrix-baselines.yaml

who-can-do-what.mdx:93 — replace the "partly" note
`- **Add, change and delete cost items and milestones on a draft**: Delivery Finance can change existing cost items, budget lines and milestones on a draft, ...`
with `- **Add, change and delete cost items on a draft**: Delivery Finance can change existing cost items and budget lines on a draft, but can't add or delete them and can't **Submit for Approval**.`
(Budgets hold no milestones since 16.0.1.45.0.)

who-can-do-what.mdx:94 — replace "(dates for the Head of Delivery, costs for Delivery Finance, MD approval for the MD)" with
"(the Head of Delivery's, finance's or the MD's)".

who-can-do-what.mdx:95 — replace the paragraph with:
`**Approve (Head of Delivery)**, **Approve Budget** and **Approve as MD** appear only while the Delivery Budget waits for that approval and it hasn't been given. Finance approval is needed for an original budget (v1) or a revision that changes the costs (every revision must); MD approval only for a revision whose budget is above the limit over v1. Completion dates are approved separately, as schedule changes. See [which approvals a revision needs](/projects/calculations/revisions-and-approvals/).`

matrix-baselines.yaml:
- row 28 `Add, change and delete cost items and milestones on a draft` → `Add, change and delete cost items on a draft`
- row 32 `{action: Approve Dates, ...}` → `{action: Approve (Head of Delivery), cells: [n, y, n, n, n]}`
- row 22 label: `Accounting › Project Budgets (Budgets to Approve and the rest)` → `Accounting › Budgets (Delivery Budgets to Approve and the rest)`
- add a group:
  `- {group: Schedule changes}`
  `- {action: Set First Schedule or Request Schedule Change, cells: [y, y, n, n, n]}`
  `- {action: Submit for Approval or Withdraw a schedule change, cells: [y, y, n, n, n]}`
  `- {action: Approve (Head of Delivery) a schedule change, cells: [n, y, n, n, n]}`
  `- {action: Approve (MD) a change past the days limit, cells: [n, n, n, y, n]}`
  `- {action: See schedule changes, cells: [y, y, y, p, n]}` (finance: read only; MD through My Actions and the to-do)
  `- {action: Edit milestone dates on the project's Schedule tab, cells: [y, y, n, n, n]}`
  (Any user in group_delivery_pm can start/submit, not only the project's own manager — schedule_change.py _compute_can_approve.)
- docs-sync shows: add tritel_project_delivery:model:project.schedule.change.

New section for who-can-do-what.mdx (suggested heading `## Gap Closure`), with text:
`Delivery Finance, the Head of Delivery, accounting managers and the MD named in Delivery Settings (everyone who can open the Cash Outlook) see and change every gap. A gap's **Owner** sees and changes only the gaps they own: naming someone as **Owner** gives them access, and handing over their last gap takes it away. Nobody creates or deletes gaps. See [Gap Closure](/projects/finance/gap-closure/gap-closure/).`
Matrix rows if you add them (columns: Gap owner, Delivery Finance, Head of Delivery, Accounting manager, MD):
`See every gap [n, y, y, y, y]`, `See and change own gaps [y, y, y, y, y]`, `Take Snapshot Now, Pause, Resume, Close, Reset Starting Point [p, y, y, y, y]` (p: own gaps),
`Snapshot now on the board [p, y, y, y, y]`, `Get the Monday summary [y, p, n, n, n]` (finance: for gaps with no owner).
Code: gap_security.xml (rules), ir.model.access.csv (gap: cash_outlook r/w/c no delete; gap_owner r/w), cash_outlook_security.xml
(implied by delivery_finance, delivery_head, account.group_account_manager), cash_outlook.py:408-419 (the MD in Delivery
Settings is added to Cash Outlook). The group "Gap owner" (group_gap_owner) is kept in sync with the Owner field
(gap_snapshot.py _sync_owner_group).

## 4. projects/how-to/delivery-pm/my-actions.mdx (★)

- line 48: `*Approve dates: P26-049 · Data Centre Upgrade*` → `*Approve: P26-049 · Data Centre Upgrade*` (check the exact toast
  label in my_actions.py if you keep a specific example; the Head's budget button is now **Approve**).
- table: `| **Budgets to approve: dates** | Head of Delivery | **Approve dates**, **Return** |` →
  `| **Budgets to approve: Head of Delivery** | Head of Delivery | **Approve**, **Return** |`
  (my_actions.py: group title "Budgets to approve: Head of Delivery", button "Approve", hint "Approve the budget, or return it with a note.")
- `**Revisions to approve (MD)**` hint is now "This revision moves the budget past the limit in Delivery Settings."
- add rows (my_actions.py 148-163, 219-229):
  `| **Schedule changes sent back to you** | Project managers (projects they manage, or changes they started) | (open it) |`
  `| **Schedule changes in progress** | Project managers | **Withdraw** |`
  `| **Schedule changes to approve** | Head of Delivery | **Approve**, **Return** |`
  `| **Schedule changes to approve (MD)** | The MD named in Delivery Settings | **Approve**, **Return** |`
  Hints: "Make the approver's changes, then submit it again." / "Finish and submit it, or withdraw it." /
  "Approving moves the completion date, open budgets and the accounting budget end date." /
  "These move the completion date more than the set number of days after the first approved date."
  Item detail: customer · "completion 15 Apr 2027 → 10 May 2027" · reason (approvers also see "+40 days vs first approved").
- Schedule changes also appear in **Waiting on others** for whoever submitted them or manages the project.
- line 72 / hint for **Overdue milestones**: the hint now reads *On projects you manage. Mark them reached, or change their date on the project's Schedule tab.*
- line 78: "For example **Approve dates** gives the Head of Delivery's approval" → "For example **Approve** under **Budgets to approve: Head of Delivery** gives the Head of Delivery's approval".
- Gap Closure has no My Actions group; owners get the Monday summary message instead.

## 5. projects/how-to/approvers/delivery-settings.mdx (★) and appr-delivery-settings.yaml

- line 45: replace with
  `3. Under **MD approval of revisions**, choose the **MD** (one person) and the limits: **MD approval above budget increase (%)** (10), for budget revisions, and **MD approval above date extension (days)** (30), for schedule changes: the MD also approves a change whose new completion date is more than this many days after the project's first approved completion date.`
- add to "What happens next"/notes: `The days limit applies to schedule changes only; budget revisions go to the MD on money alone. Both limits are read live, so changes already waiting may start or stop needing the MD.` and
  `The **MD** you name also gets the Cash Outlook and sees every gap in Gap Closure.` (cash_outlook.py:408-419)
- Field help (delivery_settings.py): md_days "A schedule change also needs the MD when the new completion date is this many days after the first approved one."
- appr-delivery-settings.yaml needs no change of labels (the section is still "MD approval of revisions"); bump verified_commit only.

## 6. getting-started/my-actions.mdx (★) and other pages outside W4's row

- getting-started/my-actions.mdx:30 — `**Budgets to approve: dates**` → `**Budgets to approve: Head of Delivery**`; add
  "schedule changes to submit or approve" to the Projects row.
- getting-started/chatter-and-activities.mdx:24 (not ★, no owner) — example to-do `*Approve delivery budget: dates*` →
  `*Approve delivery budget: Head of Delivery*` (baseline.py ROLE_SUMMARY).
- projects/how-to/approvers/remind-overdue-baselines.mdx:47 (no owner) — `**Budgets to approve: dates**` →
  `**Budgets to approve: Head of Delivery**`.
- projects/calculations/budget-lines-and-phasing.mdx:43 (no owner) — "to the **Completion date** plus" → "to the project's
  approved completion date (the budget's **Runs to**) plus".
- illustrations whose budget-form tabs still list **Milestones** (the tab is gone; tabs are now Costs, Changes [revisions],
  Summary by category, Approvals) and/or show **Completion date** (now the read-only **Runs to**):
  appr-approve-budget.yaml (W1), concept-cost-items.yaml, pm-pay-months.yaml (also `Completion date` → `Runs to`),
  pm-spend-plan.yaml, pm-whole-order.yaml, calc-odoo-budget-lines.yaml (`Completion date` → `Approved completion date`).
- projects/faq.mdx (★):
  - line 8 keywords keep "completion date locked".
  - line 43-45: replace the answer with
    `The completion date belongs to the project, not to the budget. It is set by the project's first schedule and moved only by an approved schedule change: *The completion date of Data Centre Upgrade comes from its approved schedule. Request a schedule change on its Schedule tab to move it.* Open the project's **Schedule** tab and click **Request Schedule Change**. See [Request a schedule change](/projects/how-to/delivery-pm/request-a-schedule-change/).`
  - line 65: `Its budget is more than 10% above the original (v1), using the limit in Delivery Settings. It is always measured against v1, never against the version before. Dates don't count: a later completion date goes to the MD as a schedule change when it is more than 30 days after the first approved date. See [...]` (keep the link).
  - line 69: `A revision must change the budget: a category total or a cost item. Moving only payment months, the basis or the reference of items does not count, and dates can't be changed on a budget at all (*This revision changes nothing in the budget compared with v1. To move dates, request a schedule change on the project.*). See [revisions](...).`
  - new Q: `## Why can't I submit my first budget?` → `The project's first schedule isn't approved yet: *Data Centre Upgrade has no approved completion date yet. Set its first schedule (Request Schedule Change on the budget or the project's Schedule tab) and have it approved, then submit the budget.* See [Set the project's first schedule](/projects/how-to/delivery-pm/set-the-first-schedule/).`
- projects/index.mdx (★):
  - line 44: "...and sets a completion date and milestone dates. Together these make the project's **Delivery Budget**" →
    "...The completion date is set separately on the project's **Schedule** tab with its first schedule. The costs make the project's **Delivery Budget** (once called the delivery baseline)..."
  - line 69 mermaid `B["Delivery Budget (costs, dates)"]` → `B["Delivery Budget (costs)"]` and consider a node `S["First schedule (completion date)"]`.
  - line 82: "**Delivery Budget:** the list of costs and the months they are paid. It runs to the project's approved completion date, which is set by the first schedule and moved by schedule changes. ..." (+ link /projects/concepts/project-schedule/)
  - line 83: "**Approvals:** the Head of Delivery approves every budget and every schedule change, Delivery Finance approves the budget's costs, and the MD also approves large revisions and long schedule slips."
  - line 94: "Approves the dates of every Delivery Budget and revision" → "Approves every first schedule, schedule change, Delivery Budget and revision".
  - line 96: "Also approves a revision that raises the budget beyond the set limit, and a schedule change that ends the project more than the set days after its first approved date."
  - lines 118-119: "The budget is drafted. The project manager sets the first schedule (completion date) on the **Schedule** tab, and keys the cost items and the months they are paid..." / "When every approval needed is in, it is **Approved**: the exchange rates are fixed and the accounting budget is created."
  - Add "Gap Closure" pointer in the finance paragraph if there is one: [Gap Closure](/projects/finance/gap-closure/gap-closure/).
- projects/how-to/approvers/cost-types-and-categories.mdx: listed in the manifest for the removed budget-milestone model; its
  text is about Standard Milestones (still in the code) and needs no change.

## 7. Glossary (src/data/glossary/projects.yaml, ★)

Replace definitions:
- Project Delivery: "...with an approved Delivery Budget of costs and an approved schedule, tracks its spend, ..."
- Delivery Budget: `The money plan a delivery project is measured against - its cost items and the months they are paid. It runs to the project's approved completion date, which is set by schedule changes, not on the budget. Each version is numbered budget v1, v2 and so on; it used to be called the delivery baseline.` (add `see: projects/concepts/project-schedule` too)
- Original budget: `Version 1 of a project's Delivery Budget. It can be submitted once the project's first schedule is approved, and is approved by the Head of Delivery and Delivery Finance.`
- Budget revision: `A new version of an approved Delivery Budget, copied from it to change the costs. It needs a reason and goes through approval again; the approved version stays in force until then. Dates move through schedule changes instead.`
- Approved completion date: `The project's completion date, set by its first schedule and moved only by approved schedule changes. It is the project's end date, the date its budgets run to and, plus approved client delays, the deadline for the on-time result.` see: [projects/concepts/project-schedule, projects/concepts/delivery-kpi]
New terms (none of these exist in any glossary file today):
- term: First schedule — aliases: [Set First Schedule] — `Schedule change number 1 on a delivery project: it sets the project's first approved completion date. The project manager submits it and the Head of Delivery approves it; the first Delivery Budget can be submitted once it is approved.` see: [projects/how-to/delivery-pm/set-the-first-schedule]
- term: Schedule change — aliases: [Request Schedule Change, extension of time] — `A request to move a delivery project's approved completion date, with a reason. The Head of Delivery approves it, and the MD too when the new date is more than the set number of days after the first approved one.` see: [projects/concepts/project-schedule, projects/workflows/schedule-change]
- term: Runs to — `The date a Delivery Budget runs to: always the project's approved completion date. It can't be changed on the budget.` see: [projects/concepts/baselines]
- term: Days after the first approved date — `How far a project's completion date has moved since its first schedule. Above the limit in Delivery Settings, a schedule change also needs the MD.` see: [projects/concepts/project-schedule]
- term: Gap Closure — `Finance's board of 21 kinds of record that need fixing (orders without a cost account, unmatched payments, projects without a schedule, unsigned contracts), counted on a rhythm to show whether each is closing.` see: [projects/finance/gap-closure/gap-closure]
- term: Gap owner — `The person named as Owner of a gap in Gap Closure. They see the gap, get its messages and the Monday summary.` see: [projects/finance/gap-closure/own-a-gap]
- term: Gap snapshot — aliases: [Starting point] — `A count of a gap's records on its rhythm, with every record found. The first one is the gap's starting point.` see: [projects/finance/gap-closure/gap-snapshots]
  (Check there is no "Snapshot" term in accountability.yaml that would clash; I found none named "Gap snapshot"/"Starting point".)

## 8. Fields (src/data/fields/projects.yaml, ★)

Delivery Budget screen:
- line 54 `Completion date` → `{label: Runs to, meaning: "The project's approved completion date. Read only: it moves through a schedule change on the project.", where: Form}`
- remove line 64 (Days vs previous), line 66 (Days vs original), the `Milestone` and `Planned date` rows (Milestones tab, gone).
- line 79 `Dates approved by` → `{label: Head of Delivery approval, meaning: "The Head of Delivery who approved the budget.", where: Approvals tab}`
- line 16 (project Delivery tab) Approved completion date meaning → `"Set by the project's first schedule and moved only by approved schedule changes. The project's end date follows it."`
- line 44 Approved completion date at close → `"The project's approved completion date when the project closed."`
- line 145 MD approval above date extension (days) → `"A schedule change whose new completion date is more than this many days after the first approved one also needs the MD. 30 by default."`
New screens:
- name: Project Schedule tab; where: Project › Delivery › Projects › My Delivery Projects, a project's Schedule tab
  - Approved completion date — The completion date in force. (Completion)
  - First approved completion — The date set by the first schedule. (Completion)
  - Days after the first approved date — Days between the two. (Completion)
  - Change in progress (schedule_open_id, no string: shown as "Schedule Open" — I did not name it on the pages) — skip or say "the change in draft or waiting"
  - Milestones: Name, Date, Payment, Amount, Reached — "Edited here; every date change is logged. No open milestone after the approved completion date, except Retention and Recurring." (Milestones)
  - History: #, Kind, Approved completion now, New completion date, Shift (days), Reason, Approved On, Status (History)
- name: Schedule change; where: Project › Delivery › Projects › Schedule Changes
  - Project, Customer, Kind (First schedule / Change), Approved completion now ("The approved completion date when the change was submitted."), New completion date, Shift (days) ("New date minus the approved one."), First approved completion, Days after the first approved date ("New date minus the first approved one. Above the Delivery Settings limit, the MD approves too."), Reason, Note for the project manager ("Why the change is returned. Required before Return."), Submitted by, Submitted on, Head of Delivery approval, MD approval, Approved On, From budget ("The original budget that set the first schedule, for projects that existed before schedule changes.")
- name: Gap; where: Accounting › Budgets › Gap Closure (click a card)
  - Now group: At the start, Now, Closed since the start, New since the start, Amount now, Oldest open (days), Trend (Falling / Flat / Growing)
  - Settings: Area, Owner, Rhythm (Daily / Weekly / Monthly), On (weekday), Day of month, Target, Next snapshot, Starting point on, Last snapshot on, Snapshots at zero in a row
  - Tabs: Still open, Closed since the start, New since the start (Record, First seen, Closed on, Days open, Came back, Amount), Snapshots (Date, Open, Closed, New, Amount, Starting point, Counts only)
  - What counts / Fixed in (text under the groups)

## 9. States (src/data/states/projects.yaml, ★)

Delivery Budget (existing):
- Draft meaning → `"The version is being written: cost items, pay months and, for a revision, the reason. It runs to the project's approved completion date. Only a draft can be edited or deleted."`
- Waiting for approval meaning → `"Locked and with the approvers. The Head of Delivery approves every version, Delivery Finance the budget (when needed) and the MD revisions past the budget limit, in any order."`
- Approved meaning → `"In force. The accounting budget and budget tracking follow it. Exchange rates are fixed."`
New workflow "Schedule change", link "/projects/workflows/schedule-change/":
- Draft — "Being prepared: the new completion date and, for a change, the reason. Only a draft can be edited." — next "Waiting for approval (Submit for Approval); Withdrawn (Withdraw)" — who "Delivery project manager or Head of Delivery"
- Waiting for approval — "With the Head of Delivery, and the MD when the new date is more than the set days after the first approved date." — next "Approved (all approvals given); Draft (Return); Withdrawn (Withdraw)" — who "Head of Delivery, MD; whoever submitted it"
- Approved — "In force: the project's approved completion date, end date, open budgets and accounting budget end date follow it." — next "—" — who "The system"
- Withdrawn — "Abandoned. Kept on record; can be deleted." — next "—" — who "—"
New workflow "Gap" (no workflow page; link "/projects/finance/gap-closure/own-a-gap/"):
- Active — "Snapshots are taken on the gap's rhythm." — next "Paused (Pause, or 4 snapshots in a row at zero); Closed (Close)" — who "Gap owner, finance"
- Paused — "No snapshots until resumed." — next "Active (Resume); Closed (Close)" — who "Gap owner, finance"
- Closed — "No longer tracked; history kept." — next "Active (Resume)" — who "Gap owner, finance"

## 10. Role ids / roles pages (★)

- No role id fits **gap owners** (any internal user named as a gap's Owner). The Gap Closure pages use
  [delivery-finance, finance, head-delivery, md]. Requested new id: `gap-owner` ("Gap owner", department finance-and-accounts
  or everyone), to add to own-a-gap.mdx and gap-closure-board.mdx roles.
- roles/finance-and-accounts.mdx: add after item 16 (or in a new "Gap Closure" sub-list):
  `[Gap Closure](/projects/finance/gap-closure/gap-closure/)`, `[Read the Gap Closure board](/projects/finance/gap-closure/gap-closure-board/)`,
  `[Own a gap: snapshot, pause, close and reset](/projects/finance/gap-closure/own-a-gap/)`, `[How gap snapshots count](/projects/finance/gap-closure/gap-snapshots/)`.
- roles/md-and-board.mdx, "The Managing Director" section: add `[Approve a schedule change](/projects/how-to/approvers/approve-a-schedule-change/)`,
  `[Approve a large revision](/projects/how-to/approvers/approve-a-large-revision/)` (if not there), `[Read the Gap Closure board](/projects/finance/gap-closure/gap-closure-board/)`.
- roles/delivery.mdx: see §1; also add `[Read the Gap Closure board](/projects/finance/gap-closure/gap-closure-board/)` to the Head of Delivery list (Heads see every gap).
- finance/index.mdx: Gap Closure group = the four pages in order concept → own-a-gap → board → snapshots.

## 11. What's new (whats-new.mdx, ★) — suggested entry text

`## 13 December 2026: Project schedules and Gap Closure` (or fold into the sync's single entry)

**Project schedules: budgets carry money only.** A delivery project's completion date now belongs to the project. The project manager sets it with **Set First Schedule** on the project's new **Schedule** tab, and the Head of Delivery approves it; a project's first Delivery Budget can be submitted only once its first schedule is approved. After that the date moves only through **Request Schedule Change**, with a reason; the MD also approves when the project would end more than the set days (30) after its first approved date. Milestone dates are edited on the **Schedule** tab. Delivery Budgets no longer have a **Milestones** tab or day figures: they **Runs to** the approved completion date, the Head of Delivery approves every budget with **Approve (Head of Delivery)**, and the MD rule on revisions is money only.
- For project managers: [Set the project's first schedule](/projects/how-to/delivery-pm/set-the-first-schedule/), [Request a schedule change](/projects/how-to/delivery-pm/request-a-schedule-change/), [The project schedule](/projects/concepts/project-schedule/).
- For the Head of Delivery and the MD: [Approve a schedule change](/projects/how-to/approvers/approve-a-schedule-change/) (**Project › Delivery › To approve › Schedule Changes**; My Actions **Schedule changes to approve**).
- "Set the completion date and milestones" and "Approve a Delivery Budget's dates" were retired; their addresses redirect to the new pages.

**Gap Closure.** Finance, the Head of Delivery and the MD can follow 21 kinds of record that need fixing — orders and bills without a cost account, unmatched payments, open orders past their date, projects without a schedule, budget or payment schedule, unsigned employee contracts — on the **Gap Closure** board (**Accounting › Budgets › Gap Closure**, **Budgets › Gap Closure**). Each gap is counted on its own rhythm, shows what was closed and what is new since its starting point, and its owner gets a summary every Monday. See [Gap Closure](/projects/finance/gap-closure/gap-closure/), [Read the Gap Closure board](/projects/finance/gap-closure/gap-closure-board/) and [Own a gap](/projects/finance/gap-closure/own-a-gap/).

## 12. docs-manifest.json (★)

projects module:
- `watch`: add `{"addon": "tritel_hr", "reason": "tritel_project_delivery depends on it: the People gap in Gap Closure"}`.
- REMOVE item `tritel_project_delivery:model:project.delivery.baseline.milestone`.
- In every item (24 items reference them): replace page `projects/how-to/delivery-pm/set-dates-and-milestones` with
  `projects/how-to/delivery-pm/set-the-first-schedule` and `projects/how-to/approvers/approve-dates` with
  `projects/how-to/approvers/approve-a-schedule-change` (de-duplicate); drop illustrations `projects/pm-baseline-milestones`
  and `projects/appr-approve-dates` (replace with `projects/pm-schedule-tab` / `projects/appr-schedule-change` where the item
  is the budget/approval flow).

New item mappings (pages; illustrations incl. mermaid where present):
- tritel_project_delivery:model:delivery.gap → pages projects/finance/gap-closure/{gap-closure,own-a-gap,gap-closure-board,gap-snapshots}; ill. projects/finance/gap-closure/gap-closure#mermaid-1, projects/fin-gap-board, projects/fin-gap-form
- :selection:delivery.gap.area → gap-closure, gap-closure-board; ill. projects/fin-gap-board
- :selection:delivery.gap.rhythm → gap-snapshots, own-a-gap; ill. projects/fin-gap-form, projects/fin-gap-board
- :selection:delivery.gap.weekday → gap-snapshots, own-a-gap; ill. projects/fin-gap-form
- :selection:delivery.gap.state → own-a-gap, gap-closure-board, gap-closure; ill. projects/fin-gap-form, projects/fin-gap-board
- :selection:delivery.gap.trend → gap-snapshots, gap-closure-board; ill. projects/fin-gap-snapshots, projects/fin-gap-form
- :model:delivery.gap.snapshot → gap-snapshots, own-a-gap, gap-closure; ill. projects/fin-gap-snapshots, projects/fin-gap-form, gap-closure#mermaid-1
- :model:delivery.gap.item → gap-snapshots (Counts only / 90 days), own-a-gap
- :model:delivery.gap.record → gap-snapshots, own-a-gap, gap-closure; ill. projects/fin-gap-snapshots, projects/fin-gap-form, gap-closure#mermaid-1
- :selection:delivery.gap.record.state → gap-snapshots; ill. projects/fin-gap-snapshots
- :client_action:action_gap_board → gap-closure-board, gap-closure, own-a-gap; ill. projects/fin-gap-board, gap-closure#mermaid-1
- :menu:menu_acc_gap_closure → gap-closure-board, own-a-gap, gap-closure, projects/menus; ill. projects/fin-gap-board, projects/fin-gap-form, projects/matrix-menus
- :menu:menu_budgets_gap_closure → gap-closure-board, own-a-gap, gap-closure, projects/menus; ill. projects/fin-gap-board, projects/matrix-menus
- :cron:ir_cron_gap_snapshots → gap-snapshots, own-a-gap, gap-closure; ill. gap-closure#mermaid-1
- :cron:ir_cron_gap_weekly_summary → own-a-gap (The Monday summary), gap-snapshots, gap-closure; ill. gap-closure#mermaid-1
- :group:group_gap_owner → gap-closure (Who sees), own-a-gap, gap-closure-board, projects/who-can-do-what
- :model:project.schedule.change → projects/concepts/project-schedule, projects/workflows/schedule-change, projects/how-to/delivery-pm/{set-the-first-schedule,request-a-schedule-change}, projects/how-to/approvers/approve-a-schedule-change, projects/concepts/approvals; ill. projects/pm-schedule-tab, projects/pm-first-schedule, projects/pm-first-schedule-form, projects/schedule-change-form, projects/appr-schedule-change, projects/concept-approvals-matrix, projects/concepts/project-schedule#mermaid-1, projects/workflows/schedule-change#mermaid-1
- :selection:project.schedule.change.kind → project-schedule, schedule-change (workflow), set-the-first-schedule; ill. projects/pm-schedule-tab, projects/pm-first-schedule-form, projects/schedule-change-form, project-schedule#mermaid-1, schedule-change#mermaid-1
- :selection:project.schedule.change.state → workflows/schedule-change, approve-a-schedule-change; ill. schedule-change#mermaid-1, projects/appr-schedule-change, projects/pm-schedule-tab, projects/pm-first-schedule-form, projects/schedule-change-form
- :field:project.project.schedule_change_ids → project-schedule (History); ill. projects/pm-schedule-tab
- :field:project.project.first_completion_date → project-schedule, request-a-schedule-change, approve-a-schedule-change; ill. projects/pm-schedule-tab, projects/schedule-change-form, project-schedule#mermaid-1
- :field:project.project.schedule_slip_days → project-schedule, request-a-schedule-change; ill. projects/pm-schedule-tab, projects/schedule-change-form, project-schedule#mermaid-1
- :field:project.project.schedule_open_id → project-schedule (item 1: Open Change in Progress), set-the-first-schedule (note); ill. projects/pm-schedule-tab, projects/pm-first-schedule (or mark TECHNICAL: it has no label of its own)
- :menu:menu_delivery_schedule_changes_mine → approve-a-schedule-change, project-schedule, projects/menus; ill. projects/appr-schedule-change, schedule-change#mermaid-1, projects/matrix-menus
- :menu:menu_delivery_schedule_changes → project-schedule, request-a-schedule-change, projects/menus; ill. schedule-change#mermaid-1, projects/matrix-menus
- Not mine (payment milestones, W3): :field:project.project.payment_schedule_warning, :view_ext:project.project_milestone_view_form:button:action-ctx-schedule.
- `res.users.gap_board_prefs` is not in the coverage list; if the scanner picks it up, mark TECHNICAL (it stores the board's remembered filters; described in gap-closure-board "Filters are remembered").
- Existing item tritel_project_delivery:field:project.project.approved_completion_date: add pages project-schedule, set-the-first-schedule, request-a-schedule-change, approve-a-schedule-change; ill. projects/pm-schedule-tab, projects/pm-first-schedule.

## 13. Answers to the discovery report's questions (B–D), from the code

- Q6 timing: cron nextcall 02:00 / 02:30 server time (UTC) = about 05:00 / 05:30 East Africa time. Pages say "about 05:00" and "about 05:30 every Monday".
- Q7 the MD: cash_outlook.py:408-419 adds the MD named in Delivery Settings to group_cash_outlook when md_user_id is set, so the MD sees every gap. Confirmed.
- Q8 "Dates approved": baseline.py:384 still posts *Dates approved* when the Head approves a budget. Described calmly (approvals concept, budget workflow).
- Q10 gap owner role: see §10.
- Q9 menu name: code says Accounting › Budgets (budget_menus.xml renames menu_acc_project_budgets). Pages use **Accounting › Budgets › Gap Closure** and **Accounting › Budgets › To approve › Delivery Budgets to Approve**.

## 14. Behaviours for the developers (described calmly on the pages; listed here for the lead)

1. baseline.py:384 — the Head of Delivery's budget approval still posts *Dates approved*, though budgets carry no dates.
2. gap_snapshot.py action_reset_baseline — the chatter message *Starting point reset to the snapshot of %s* prints the snapshot time in UTC (fields.Datetime.to_string), e.g. 02:00:00 for the 05:00 EAT run.
3. schedule_change.py _compute_can_approve — `can_submit` is true for ANY user in group_delivery_pm (not only the project's manager), although the message says "Only the project manager or the Head of Delivery can submit". Same for starting a change (action_request_schedule_change).
4. schedule_change.py — the milestone date guard on the Schedule tab (_schedule_guard) does not exclude payment milestones closed short; the check at submit (_milestones_after) does. Pages say closed-short milestones are left out only at submit.
5. The Projects › Schedule Changes action opens on the **Changes** filter, so first schedules are hidden by default.
6. gap_board.py — the Budgets app menu root (budget_menus.xml) does not include group_cash_outlook / group_delivery_finance, so Delivery Finance users without another Budgets-app group only reach Gap Closure through Accounting.
7. Gap "Projects not linked to a won tender" counts every active non-delivery project, including those marked **No tender** (gap_snapshot.py _gap_projects_not_linked: domain delivery_project = False only).
8. Gap "Payments and receipts not matched to the bank" amount is signed (payments +, receipts −), so the amount can be near zero with many open records.
9. budget_compare_views.xml — W1 notes the **Compare side by side** hint still mentions dates.
