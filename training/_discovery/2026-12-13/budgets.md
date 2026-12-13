# Budgets discovery: tritel_project_delivery bba3de2..ce84633 (16.0.1.19.0 → 16.0.1.45.0) + e_board 16.0.1.5.3

Code read at origin/16.0 (`git show origin/16.0:tritel_project_delivery/<path>`). Commits: ad15b972 (1.19.0), 23767ccb (1.21.0), f17d6455 (1.21.1), b56fa23b / 66294129 (1.22.x), 60b7799a (1.23.0), a80ee479 (1.24.0), 98067db9 (1.29.0), 9eefe8ff (1.30.0), a0fe6219 (1.31.0 + e_board 1.5.3), d4f075bd (1.32.0), eaa6ee61 (1.32.1), 63df145c (1.33.0), 1808a257 (1.45.0).

## 1. What changed, in plain terms

**Menus: there is now a separate Budgets app, and Accounting › Project Budgets is renamed Accounting › Budgets** (`views/budget_menus.xml`; ids are kept and renamed, nothing deleted). The final tree depends on manifest load order: `budget_menus.xml` loads before `spend_tagger`, `cost_account_gaps`, `gap_views` and `cost_lock` files, which move things again.

- **Accounting › Budgets** (finance, accounting managers, Cash Outlook and Gap owner groups; `accounting_menus.xml:5`)
  - Cash Outlook, Gap Closure: top-level items, outside this area
  - **To approve** (Delivery Finance): **Delivery Budgets to Approve** (renamed from "Budgets to Approve"), **Department Budgets to Approve** (new; opens on "Waiting for me"; empty: *"No department budget is waiting for your approval."*), **Costs After Close**
  - **Overview** (Delivery Finance, accounting managers): **Company Spend**, **Budget Overview** (the old "Budget vs Actual" menu id now opens the Budget Overview screen)
  - **Projects** (renamed from "Tracking"): **Delivery Budgets**, **Budget Commitments**, **Link Projects to Tenders**
  - **Departments**: **Department Budgets**
  - **Spend**: **Untagged Spend** (renamed from "Untagged Bank Spend")
  - **Cost accounts** (another area): Orders vs Bills, the "without a cost account" lists, Cost Accounts to Sort Out, Customer Mismatches, and others
- **Accounting › Configuration › Budgets** (renamed from "Project Budgets"): Delivery Settings, Budget Categories, Starter Items, **Department Accounts**, **Operating Categories** (the last two Delivery Finance only)
- **Budgets app** (wallet icon, sequence 48; `department_budget_views.xml:216`). Visible to: department budget owners (heads of department, plus the MD), Company Spend viewers (the MD), the Head of Delivery, gap owners and spend taggers. Finance is not included unless they hold one of those groups (`budget_menus.xml:77-82`, `spend_tagger_views.xml:15`). Items:
  - **Company Spend** (Company Spend viewer, Head of Delivery)
  - Cash Outlook and Gap Closure (other area)
  - **Department Budgets**
  - **Untagged Spend** (spend taggers, heads of department, Head of Delivery)
  - **Setup** is switched off (`active=False`)
- **Project › Delivery › Projects**: new **Budget Overview** (Delivery PM, Delivery Finance, Head of Delivery; `budget_overview_views.xml:10`). **Untagged Spend** is renamed there as well.
- **Purchase › Reporting**: Orders vs Bills, Open Orders Without a Cost Account (later "Orders without a cost account"), Bills without a cost account.

**Bills in budget tracking (1.19.0, `models/bill_budget.py`, `views/bill_budget_views.xml`).** Vendor bills and refunds now get the same budget check as purchase orders:
- A **Budget status** badge under the title and in the bill list, using the same values as orders: **Within budget**, **No cost account**, **No budget line**, **Budget planned at 0**, **Over budget**.
- A per-line **Budget** column (optional, hidden by default).
- A **Budget impact** tab with the columns Budget line · Planned · Billed (other bills) · Committed (open orders) · This bill · Left after. The tab note reads: *"…"Left after" = planned − posted on other bills − not yet billed on confirmed orders − this bill. A project's delivery budget counts as a whole … Over budget is a flag only: the bill can still be posted."* (`bill_budget.py:259`). A bill's own posted amount is taken out of Actual, so it is not counted twice.
- **Order vs bill** per line: Same as the order / On the bill only / No cost account (order has one) / Differs from the order / No cost account / No order. A banner shows *"Cost account differs from the order"* or *"No cost account (order has one)"*, with **Use the Order's** and **Update the Order** (Update only for "differs"; accounting invoice users).
- When a bill line gets a cost account and its order line has none, the order line gets it too, unless the order is cancelled. The order's chatter logs *"Cost account taken from the bill on N line(s):"*.
- Header **Assign Cost Accounts** on bills (draft or posted, not cancelled; invoicing or purchase users). It works like the order wizard: **Apply to**, mode **100% to one account / Split by %**, **Also update the orders** (default on) and a preview. Errors: *"No lines to change: choose another "Apply to", or tick some lines."*, *"Choose the cost account."*, *"The split adds up to %s%%; it must be 100%%."*, *"%s is cancelled; its lines can't change."* (`wizards/bill_assign_cost_accounts.py:89-98`).
- Bill search filters: **Over budget**, **Budget flags**, **No cost account**, **Cost account not as on the order**, group by **Budget status**.
- **Orders vs Bills** report (list and pivot; opens on "Needs attention").
- Other messages: *"Every bill line already follows its order."*, *"No order line to update (the order may be cancelled)."*
- The nightly order cron now also refreshes bills.

**Delivery budgets as a whole (1.21.0, `purchase_budget.py:267-302`).** Orders and bills are compared with a Delivery Budget's whole cost category (cost account + budgetary position, all months together), whatever their date. Other accounting budgets, including department budgets, still match by date.
- On delivery-budget lines, Committed / Draft / Available / Used are category totals, so every month shows the same figure.
- Tracking is recounted straight away when a bill is posted, reset or cancelled, or when an order is confirmed, cancelled or changed. Before this it waited for the nightly run.
- This retires the current "Good to know" that says an order can be "Over budget" in its month while the project total has room.

**Over-plan warning and one Project button (1.21.1).**
- On purchase orders, **Budget Available** is replaced by a single **Project** smart button (`bill_projects_views.xml:70`, `bill_projects.py:160-190`):
  - one project: value = project code (or name), subtitle **Left N** or **N over**, or **Project** for a non-delivery project
  - several projects: "N" / **Projects**
  - red when a delivery project is over its approved budget or this order goes over the delivery plan
  - opens the project or the list
- The warning banner's title now depends on the order's state: *"This order's unbilled amount is over the delivery plan."* (confirmed or done) or *"Over the delivery plan. You can still confirm; the project manager will be told."*
- Lines read *"P · C: this order adds X; Y was left in the plan (over by Z)."*, *"…the category was already over by Y (now over by Z)."* or *"…nothing was left in the plan (over by X)."* (`tracking.py:300-311`). Orders that add no cost no longer warn.

**Budget Tracking screen (1.22.x).** A full-screen view of one delivery project, opened from the Delivery tab (**Open Budget Tracking**), the Left smart button, the projects list or the **Budget Tracking** button on any budget version.
- Columns: Planned, Committed, Spent, Left. "Expected by now" and "Forecast" were removed in 1.22.1.
- Every figure opens the documents behind it: orders, bills, entries, "Not split yet". Bills that don't follow their order are flagged.
- Chart "Planned spending (cumulative)", collapsed by default (**Show chart / Hide chart**). Excel export with sheets Summary, Documents and Lines.
- Open to the project's PM, the Head of Delivery and Delivery Finance. *"Budget Tracking is open to the project manager, the Head of Delivery and Delivery Finance."*, *"%s has no approved Delivery Budget yet."*, *"Select one project to open its Budget Tracking."*
- The Delivery tab table is unchanged.

**Compare Budgets (1.23.0, money only since 1.45.0).**
- Shows any two versions side by side: totals, change against the original, MD flag, categories, cost items added / removed / changed, reason and approvals. It has quick picks ("Latest vs the one before", "Original vs latest", "Approved vs draft revision"), **Swap** and Excel export.
- Entry points: **Compare** on the budget, **Review Changes** (approvers, on revisions waiting for them), **Compare side by side** on the Changes tab, and **Compare Budgets** on the project's Delivery tab (2+ versions).
- Open to PM, Head, Delivery Finance and MD. Errors: *"This is the only version of the budget so far."*, *"%s has only one budget version so far."*
- **Budget Tracking** smart button on every version: **Left N** or **N over** (red); help "approved budget minus what is committed on open orders and already spent, before VAT".

**Budget Overview (1.24.0, extended in 1.30.0).**
- Every delivery project with an approved budget, with Budget · Committed · Actual · Left. Each row expands into budgetary positions and "Not split yet".
- Status: over if Left < −0.5; nearly used if committed + actual ≥ 90 % of budget; otherwise on track; "not budgeted" when there is no budget (`budget_overview.py:23-33`).
- Filters: in delivery / all / over, position, project manager, search. The code opens Budget Tracking. Excel export (Projects, Documents).
- Head of Delivery and Delivery Finance see all projects; PMs see their own (*"You can only see the projects you manage."*).
- 1.30.0 adds a **Projects / Departments / All** switch, a year picker and a year-to-date marker. Departments are visible to finance, the Head of Delivery and accounting managers (*"Department budgets in Budget Overview are for finance and the Head of Delivery."*).

**Department Budgets (1.29.0, `department_budget.py`).** A budget for non-project spend.
- Nine **Operating Categories**: Staff costs, Office and premises, Travel and transport, Marketing and events, IT and communication, Licences and compliance, Tendering, Training, Other. Each has a budgetary position "Operating: …" holding expense accounts.
- **Department Accounts**: cost accounts flagged as departments, each with a **Budget owner** (head of department) and **HR departments** (1.31.0).
- Each budget covers one department and year, has versions and the label "Dept · FY 2027 · v1". Rows per category: **Last year actual**, **Budget**, **Change %**, **Spread** (Even / Like last year / By month), Jan–Dec, note.
- **Start from last year** fills last year's actuals, rounded to the thousand, spread like last year. If last year's spend fell in only one month, it spreads evenly.
- States: Draft → Waiting for approval → Approved → Superseded; or Withdrawn.
- Approval flow:
  - The owner, finance or Head of Delivery submits.
  - Delivery Finance clicks **Approve**.
  - The MD clicks **Approve (MD)** after finance, when the total is at least **Department budgets: MD approves from (amount)**. The default is 0, which means always.
  - Other buttons: **Return** (needs a note), **Withdraw**, **Revise** (a new version; reason required).
- On approval an Odoo budget is created with one line per category for the year, even at 0. The previous version is superseded and its Odoo budget cancelled. The owner gets a chatter message.
- Activities: "Approve department budget", "Approve department budget (MD)", "Department budget returned". My Actions groups: "Department budgets to approve" and returned budgets.
- Visibility: owners see their own departments, the MD sees budgets where they are the MD, and finance, the Head of Delivery and accounting managers see all.
- Messages (`department_budget.py:201-371, 553`):
  - *"%s already has a budget for %s: revise it instead."*
  - *"%s is %s; only a draft can be changed. Revise it for a new version."*
  - *"Only the owner, finance or the Head of Delivery can change a draft department budget."*
  - *"Put an amount on at least one category."*
  - *"Say why the budget is being revised."*
  - *"This budget is not waiting for finance, or you are not in Delivery Finance."*
  - *"Set the MD in Delivery Settings: this budget needs the MD's approval."*
  - *"Only the MD approves this budget, after finance."*
  - *"Only a budget waiting for approval can be returned."*
  - *"Only an approver can return this budget."*
  - *"Write a note for the owner before returning the budget."*
  - *"Only a draft or waiting budget can be withdrawn."*
  - *"Only whoever submitted it, finance or the Head of Delivery can withdraw it."*
  - *"Only the approved budget can be revised."*
  - *"Only the owner, finance or the Head of Delivery can revise this budget."*
  - *"A revision of this budget is already in progress."*
  - *"%s: the months add up to %s, not %s."*
  - *"%s is no longer a draft; revise it for a new version."*

**Department budget tracking (1.30.0, `department_tracking.py`).**
- A **Tracking** tab on approved and superseded budgets. Per category: **Expected to date**, **Committed**, **Actual**, **Left**, **Status**. Totals add **Expected by today (%)**.
- Formulas:
  - Expected to date = sum of the monthly spread up to the current month (whole amount for past years, 0 for future years).
  - Committed = confirmed orders not yet billed, from the Odoo budget line.
  - Actual = posted cost lines.
  - Left = Budget − Committed − Actual.
- Status (`:31-42`), with used = committed + actual:
  - **Over**: used > budget
  - **Nearly used**: used ≥ 90 % of budget
  - **Ahead of plan**: used > Expected × 1.15
  - **On track**: otherwise
  - **Not budgeted**: budget 0 and something used
- Each row has **Committed** and **Actual** buttons. *"Committed amounts start once the budget is approved."*
- Order gate: a draft order that takes a department category more than **Department budgets: MD approves orders over by (%)** over (default 10) shows a red banner, *"Over a department budget: the MD approves this order before it is confirmed."*, with lines *"Dept · Category: N over (P%)"*.
  - The MD sees **Approve over budget** (confirm *"Approve this order although it takes a department budget over?"*).
  - Confirming without that approval raises *"This order takes a department budget more than %(pct)s%% over: … The MD approves it on the order (Approve over budget) before it can be confirmed, or the department budget is revised."*
  - Below the limit there is an amber warning only.
  - *"Only the MD approves an order this far over a department budget."*
- This is the first **block** on confirming an order. Delivery budgets only flag.

**Spend coverage and Company Spend (1.31.0, `spend_coverage.py`).**
- **Untagged Spend** now also lists bills and journal entries. The other features in this commit are the tagging area's: vendor and staff suggestions, Delivery Settings **Untagged Spend: vendor bills / journal entries / Salary journals**, and Split salaries (finance only, by gross pay).
- **Company Spend** (`tritel_company_spend`) shows the year's posted expense lines before VAT, excluding left-out accounts and exchange differences. A line split between cost accounts counts in each, by its share.
  - Split by kind: **Projects**, **Departments**, **Other cost accounts**, **Untagged**, shown as a stacked bar.
  - Four cards:
    - Projects: Spent; Committed (delivery projects); Over budget N project(s); → Budget Overview
    - Departments: Budget (N approved); Expected by today; Actual · committed; Over; Ahead of plan; → Department Budgets
    - Untagged: amount and share, amber > 10 %; → Untagged Spend
    - Other cost accounts: "Cost accounts on no project and not a department: sort them out."; → Cost Accounts to Sort Out
  - Below the cards: a month chart, a month table and a year picker.
  - Access (`:190-195`): finance, Head of Delivery, accounting managers and the MD. *"Company Spend is for finance, the Head of Delivery and the MD."* The **Company Spend viewer** group is given to the MD in Delivery Settings automatically.
- **e_board** (`/my/board`): a new **Spend against budget** card. It shows This period total; bars for Projects / Departments / Other cost accounts / Untagged; *"Department budgets YYYY: X spent of Y (expected by today Z); over: …"* or *"No approved department budgets for YYYY yet."*; and *"N% of spend has no cost account yet."* when above 10 %. It appears only when Project Delivery is installed (`e_board_controller.py:592-607`).

**Spend taggers (1.33.0).**
- **Spend tagger**: a new role for staff without accounting rights. They can tag any untagged line to any project or department, split by %, and accept **Certain** suggestions.
- **Department spend (heads of department)**: kept in sync with the budget owners. Heads tag lines suggested for their own department, one cost account per line.
- Both work in **Budgets › Untagged Spend**, as does the Head of Delivery. Each tag's note names who tagged it.

**Budgets carry money only (1.45.0).**
- The budget **Milestones** tab and the budget-milestone model are removed.
- **Completion date** is now the read-only **Runs to**, which follows the project's approved completion date.
- A first budget needs an approved **first schedule** (**Set First Schedule** banner on the budget; Head of Delivery approves).
- Messages: *"A budget runs to the project's approved completion date. Request a schedule change on the project to move it."*, *"%s has no approved completion date yet. Set its first schedule (Request Schedule Change on the budget or the project's Schedule tab) and have it approved, then submit the budget."*, *"…Approve its first schedule (on the project's Schedule tab) before this budget."* (`baseline.py:233, 308, 377`).
- The approval note now reads "Dates are approved separately, as schedule changes on the project."
- Compare has no dates.

## 2. Classification

| Item | Class | Uncovered / removed ids (prefix `tritel_project_delivery:`) | Pages / illustrations affected | Proposed action |
|---|---|---|---|---|
| Budget menus by role, Budgets app | CHANGED/NEW | menu:menu_acc_pb_dept_to_approve, menu_acc_pb_overview, menu_acc_pb_departments, menu_acc_pb_spend, menu_acc_pb_company_spend, menu_acc_pb_department_budgets, menu_budgets_owners, menu_budgets_categories, menu_budgets_root, menu_budgets_company_spend, menu_budgets_setup, menu_budgets_department, menu_budgets_untagged_spend | projects/menus, who-can-do-what, index, menus/matrix illus `projects/matrix-menus`; every page saying "Accounting › Project Budgets › Tracking" (~25 files, see grep "Project Budgets") | Update text everywhere (Accounting › Budgets › Projects …); regenerate matrix-menus; new menus section "Budgets app" |
| Bills in budget tracking | NEW | view_ext:account.view_move_form:{button:use-the-order-s, button:update-the-order, field:budget, field:order-vs-bill, page:budget-impact, button:assign-cost-accounts}; field:account.move.line.{order_cost_accounts, bill_cost_accounts}; selection:account.move.line.{budget_flag, order_match}; field:account.move.budget_impact_html; selection:account.move.{budget_status, order_account_check}; wizard:bill.assign.cost.accounts(.split); menu:menu_purchase_bill_order_match, menu_acc_pb_bill_order_match, menu_purchase_orders_without_account, menu_acc_pb_orders_without_account | concepts/budget-tracking, odoo-budget-and-cost-account, calculations/purchase-commitments, how-to/approvers/assign-cost-accounts, workflows/budget-status, states/fields yaml | New how-to `projects/how-to/approvers/check-a-bill-against-the-budget` "Check a bill against the budget" (how-to; delivery-finance, finance) + illus `appr-bill-budget`; new section in assign-cost-accounts "On bills"; new report `projects/reports/orders-vs-bills` (report; delivery-finance, finance), unless the cost-accounts area owns it |
| Bill/order → projects (1.20.0, adjacent) | NEW | view_ext:account.view_move_form:{button:action-open-bill-projects, field:projects}; view_ext:account.view_in_invoice_tree:field:projects; view_ext:account.view_account_invoice_filter:field:project; field:account.move.line.{bill_project_names, match_project_names}; field:account.move.bill_project_ids | concepts/delivery-projects | New section "From a bill to its projects" (check that no other agent took 1.20.0) |
| Delivery budgets as a whole | CHANGED | field:crossovered.budget.delivery_baseline_ids | check-an-order-against-the-budget (Good-to-know lines 81 ff. now wrong), concepts/odoo-budget-and-cost-account, calculations/purchase-commitments, budget-lines-and-phasing, faq ("planned at 0"), workflows/budget-status | Update text: whole category, any date; remove the month-by-month disagreement note; regenerate `calc-budget-line-columns` if it shows monthly Available |
| One Project button / over-plan title | CHANGED / REMOVED | field:purchase.order.order_project_label, view_ext:purchase.purchase_order_form:button:action-open-order-projects, field:purchase.order.delivery_over_plan_title; REMOVED view_ext:…:button:budget-available | check-an-order-against-the-budget, concepts/budget-tracking, reports/project-at-a-glance, workflows/budget-status, faq, track-the-budget, calculations/tracking-figures, glossary & fields yaml; illus `appr-order-budget`, `calc-po-over-plan` | Update text: "Budget Available" → **Project** button (Left N / N over); new banner titles and line wording; regenerate both illustrations; replace the removed id in the `# docs-sync: shows` header with `button:action-open-order-projects` |
| Budget Tracking screen | NEW | route:/tritel_project_delivery/budget_tracking/<int:project_id>/xlsx | how-to/delivery-pm/track-the-budget, concepts/budget-tracking, calculations/tracking-figures | New report `projects/reports/budget-tracking` "Budget Tracking screen" (report; delivery-pm, head-delivery, delivery-finance) + illus; update track-the-budget steps |
| Compare Budgets | NEW / CHANGED (1.45) | route:/tritel_project_delivery/budget_compare/…/xlsx | approve-budget, approve-a-large-revision, request-a-revision, concepts/baselines | New how-to `projects/how-to/approvers/compare-budget-versions` "Compare two budget versions" (head-delivery, delivery-finance, md, delivery-pm) + illus; mention Review Changes in the approve pages |
| Budget Overview | NEW / replaces Budget vs Actual | menu:menu_delivery_budget_overview, client_action:action_budget_overview, route:…/budget_overview/xlsx | reports/projects-over-budget (describes Budget vs Actual), menus, index, who-can-do-what, states yaml (Over plan / Fully committed filters) | Rewrite projects-over-budget as "Budget Overview" (keep slug, old name in keywords); new illus `report-budget-overview` |
| Department Budgets | NEW | model:delivery.operating.category, field:account.analytic.account.department_owner_id, model:delivery.department.budget, selection:…budget.state, model:…budget.line, selection:…line.spread, group:group_department_owner | none | New section/pages (see §3): concept "Department budgets", workflow "Department budget approval" (+ states yaml), how-to "Plan my department's budget" (head of department), how-to "Approve a department budget" (delivery-finance, md), how-to "Set up department accounts and categories" (delivery-finance); illus for each how-to; glossary terms Operating category, Department account, Budget owner, Spread |
| Department tracking & MD gate | NEW | selection:delivery.department.budget.line.track_status, field:purchase.order.dept_over_md_approved_by, field:purchase.order.dept_over_note, view_ext:purchase.purchase_order_form:button:approve-over-budget | check-an-order-against-the-budget (new block!), delivery-settings (two new fields) | New calculation page "Department budget tracking figures"; new how-to "Approve an order over a department budget" (md); update delivery-settings |
| Company Spend + board card | NEW | group:group_company_spend, client_action:action_company_spend, menu:menu_acc_pb_company_spend/menu_budgets_company_spend (listed above), model:delivery.spend.vendor, field:account.analytic.account.hr_department_ids | board/concepts/the-board-portal, board/how-to/read-performance (lists board cards) | New report "Company Spend" (finance, delivery-finance, head-delivery, md) + illus; update board pages with a "Spend against budget" card section |
| Untagged Spend rename, taggers | CHANGED / NEW | client_action:tritel_project_delivery.action_bank_spend, menu:…menu_delivery_bank_spend, …menu_acc_pb_bank_spend, menu:menu_delivery_bank_spend, menu_acc_pb_bank_spend, client_action:action_bank_spend, group:group_spend_tagger, group:group_department_spend | none (no Untagged Bank Spend page exists) | Belongs with the bank-spend/tagging area (1.26.0). If no one owns it: new how-to "Tag untagged spend" (spend tagger, head of department, delivery-pm, delivery-finance) |
| Budget milestones removed | REMOVED | REMOVED model:project.delivery.baseline.milestone | set-dates-and-milestones, approve-dates, concepts/baselines, approvals, send-for-approval, fix-a-returned-baseline, my-actions, faq, cost-types-and-categories, end-to-end/project-to-delivery-kpi, report-project-buttons; illus `pm-baseline-milestones`, `appr-approve-dates` | Replaced by project Schedule tab + first schedule (schedule-change area). Rewrite set-dates-and-milestones around Schedule tab / Set First Schedule (or retire + redirect to the schedule page if the schedule agent makes one); regenerate both illustrations; drop the id from headers |
| Other areas touching Budgets menus | out of area | cron:ir_cron_bank_spend_learning, bank_rec_spend ids, bank_spend models/fields, cost_account_gaps/cleanup/lock/salaries ids, menu_budgets_cash_outlook, menu_budgets_gap_closure, menu_acc_pb_cost_accounts and children, split-by-department | — | Excluded here; owners: bank spend, cost-account gaps/lock, cash outlook, gap closure agents. Menus page must still show their rows |

## 3. Where it belongs

**Recommendation: a new top-level section "Budgets"** (module id `budgets`). Keep the project-budget pages (Delivery Budget, Budget Tracking, Compare, the project side of Budget Overview) in Projects, and cross-link them.

Reasons:
1. The code now has its own **Budgets** app (`menu_budgets_root`), and **Accounting › Budgets** covers "projects and departments together" (`budget_menus.xml:3`). Both are outside Project.
2. The audience is new and non-delivery: heads of department, spend taggers, the MD and accounting managers. Many of them never open Projects ("several have no Accounting rights", commit d4f075bd).
3. Department budgets, Untagged Spend, Company Spend, the MD order gate, Cash Outlook and Gap Closure form one finance story ("Phase 3 of department budgets").
4. Putting them under Projects would mislead heads of department who search by role.

Alternative: a "Finance" section, if the product owner expects more finance modules. "Budgets" matches the app name on screen.

## 4. Questions for the product owner

1. **New roles?** Heads of department ("Department budget owner") and **Spend tagger** have no id in `roles.yaml`. Should we add `head-department` and `spend-tagger`?
2. **Delivery Finance and the Budgets app.** Finance is not in the Budgets app's groups (`budget_menus.xml:78-81`), yet the 1.29.0 commit said finance had it. Should we document that finance uses Accounting › Budgets only?
3. **Stale wording in the code.** These texts still send users to "Budgets › Setup", which is now switched off:
   - Delivery Settings note: "Owners and categories: Budgets › Setup." (`department_budget_views.xml`, settings block)
   - Salary-split error: *"Link these HR departments to a department account first (Budgets › Setup › Department Accounts)"* (`spend_coverage.py:177`)
   The real path is Accounting › Configuration › Budgets. Should we quote them as they are, with a Good-to-know note?
4. **"Ahead of plan" has two definitions.** The department Tracking tab uses committed + actual > expected × 1.15 (`department_tracking.py:40`). Company Spend and the board card use actual only (`spend_coverage.py:239`). Which one should the docs explain?
5. **Company Spend access.** `_company_check` lets in finance, the Head, accounting managers and the MD. The Budgets-app menu shows only to Company Spend viewers and the Head. Can Delivery Finance users without an accounting right open it at all?
6. **The MD's rights.** The MD gets the "Department budget owner" group but not "Department spend" (`department_budget.py:440`). So the MD sees all budgets where they are the MD (in practice all of them) but cannot tag. Is that intended?
7. **The board card period.** It mixes the board's period (spend bars) with whole-year department figures as at today (`spend_coverage.py:256-263`). Should we say so?
8. **Stale help text.** The "Compare side by side" help still says "Totals, categories, cost items, dates and approvals" (`budget_compare_views.xml`), but Compare is now money only.
9. **Company Spend scope.** It counts projects including inactive ones (`active_test=False`). Is that intended?
10. **MD threshold default.** `dept_md_threshold` defaults to 0, so every department budget needs the MD. Is that the live setting?
11. **Is Budget vs Actual gone?** Its list action is kept "for existing links". Can we document it as gone?

## 5. Real data: do not document

- Commit 23767ccb message: order **[a real order]**, bill **[a real bill]**, project **[a real project code]** and amount **[a real amount]**.
- `department_budget.py:32-42`: the seeded expense-account codes ([account code], 750100 …, NOT_OPERATING list). This is Tritel's chart of accounts. Describe the categories by name only.
- `spend_coverage.py:33`: the docstring example vendor "[a real vendor]" → "Finance & Admin". `HR_HINTS` (`:23-29`) mirrors real department names (finance, HR, commercial, channel, delivery). Use Department A/B.
- `spend_coverage.py:109`: payroll codes `GROSS`, `[payroll code]`. These are internal; don't mention them.
- The migrations (1.19/1.21/1.29/1.31/1.45) hold no names or logins. The 16.0.1.14.0 `ROLE_PLAN` logins remain excluded, as before.
