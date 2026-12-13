# Notes for W8 from W1 (Budgets), 13 Dec 2026

Code: tritel-addons origin/16.0 = ce84633e2abd9fcc5cd5c3e14931937960f148c0. New pages live in
`src/content/docs/projects/finance/budgets/` (all `module: projects`). Everything below is for ★ files I may not edit.

New page slugs (all exist now):
- projects/finance/budgets/budgets-in-tritel (concept, order 1)
- projects/finance/budgets/budget-menus (concept, 2) — matrix `projects/fin-budget-menus`
- projects/finance/budgets/department-budgets (concept, 3)
- projects/finance/budgets/department-budget-approval (workflow, 4)
- projects/finance/budgets/spend-taggers (concept, 5)
- projects/finance/budgets/set-up-department-budgets (how-to, 10)
- projects/finance/budgets/plan-a-department-budget (how-to, 11)
- projects/finance/budgets/approve-a-department-budget (how-to, 12)
- projects/finance/budgets/track-a-department-budget (how-to, 13)
- projects/finance/budgets/approve-an-order-over-a-department-budget (how-to, 14)
- projects/finance/budgets/check-a-bill-against-the-budget (how-to, 15)
- projects/finance/budgets/compare-budget-versions (how-to, 16)
- projects/finance/budgets/budget-tracking-screen (report, 20)
- projects/finance/budgets/budget-overview (report, 21)
- projects/finance/budgets/company-spend (report, 22)
- projects/finance/budgets/orders-vs-bills (report, 23)
- projects/finance/budgets/department-tracking-figures (calculation, 30)
- projects/finance/budgets/delivery-budget-as-a-whole (calculation, 31)

---------------------------------------------------------------------------------------------------------------
## 1. New role ids wanted (src/data/site.ts / roles.yaml)

I used the closest existing ids; please add these and swap them in on my pages if you agree:

| Wanted id | Label | department | Used instead today | Pages to switch |
|---|---|---|---|---|
| `head-department` | Head of department | `line-managers` (or a new `heads-of-department`) | `line-manager` | budgets-in-tritel, budget-menus, department-budgets, department-budget-approval, spend-taggers, plan-a-department-budget, track-a-department-budget, department-tracking-figures |
| `spend-tagger` | Spend tagger | `finance-and-accounts` | `everyone` | spend-taggers |
| `purchasing` (buyers / purchase managers) | Purchasing | `finance-and-accounts` | `finance`, `delivery-finance` | approve-an-order-over-a-department-budget, orders-vs-bills |

---------------------------------------------------------------------------------------------------------------
## 2. projects/menus.mdx

(a) Frontmatter `description`: replace "Accounting › Project Budgets" with "Accounting › Budgets, the Budgets app".

(b) Intro paragraph (line ~26): every "Accounting › Project Budgets" → "Accounting › Budgets"; add a sentence:
"Heads of department, the MD, spend taggers and gap owners have their own **Budgets** app; see [Budget menus by role](/projects/finance/budgets/budget-menus/)."

(c) Role table row "Accounting manager" (line ~33): replace with
`| **Accounting manager** | The Accounting app's own administrator right. Accounting managers see **Accounting › Budgets › Overview › Company Spend**, **Departments › Department Budgets**, **Spend › Untagged Spend** and the **Cost accounts** lists (not **Orders vs Bills**). |`

(d) Replace the whole section "## Accounting › Project Budgets" … up to (not including) "## Purchase › Reporting" with:

```
## Accounting › Budgets

Called **Accounting › Project Budgets** until December 2026; its **Tracking** section is now **Projects**. Delivery Finance sees all of it; accounting managers see **Overview › Company Spend**, **Departments**, **Spend** and the **Cost accounts** lists. Every menu by role: [Budget menus by role](/projects/finance/budgets/budget-menus/).

| Item | What it opens |
|---|---|
| **To approve › Delivery Budgets to Approve** | Delivery budgets, on the **Waiting for me** filter. When there are none: *No budget is waiting for your approval.* |
| **To approve › Department Budgets to Approve** | Department budgets waiting for you, on **Waiting for me**. When there are none: *No department budget is waiting for your approval.* See [Approve a department budget](/projects/finance/budgets/approve-a-department-budget/). |
| **To approve › Costs After Close** | Closed delivery projects, on the **Costs after close to review** filter. When there are none: *No closed project has costs after close waiting for review.* See [Review costs after close](/projects/how-to/approvers/review-costs-after-close/). |
| **Overview › Company Spend** | [Company Spend](/projects/finance/budgets/company-spend/). Delivery Finance and accounting managers. |
| **Overview › Budget Overview** | [Budget Overview](/projects/finance/budgets/budget-overview/), which replaced **Budget vs Actual**. Delivery Finance. |
| **Projects › Delivery Budgets** | The same list as **Project › Delivery › Projects › Delivery Budgets**. |
| **Projects › Budget Commitments** | The [Budget Commitments](/projects/reports/budget-commitments/) report. |
| **Projects › Link Projects to Tenders** | The same list as **Project › Delivery › Setup › Link Projects to Tenders**. Delivery Finance only. See [Link projects to their tenders](/projects/how-to/approvers/link-projects-to-tenders/). |
| **Departments › Department Budgets** | Every department budget. See [Department budgets](/projects/finance/budgets/department-budgets/). |
| **Spend › Untagged Spend** | See [Tag untagged spend](/projects/finance/cost-accounts/tag-untagged-spend/). |
| **Cost accounts › …** | (W2's rows: Cost Account Gaps, Orders without a cost account, Bills without a cost account, **Orders vs Bills** (Delivery Finance; see [Orders vs Bills](/projects/finance/budgets/orders-vs-bills/)), Cost Accounts to Sort Out, Customer Mismatches, Posted without a cost account, Depreciation waiting for a cost account, Departments and cost accounts.) |

**Accounting › Configuration › Budgets** (once **Project Budgets**) holds **Delivery Settings**, **Budget Categories**, **Starter Items**, **Department Accounts** and **Operating Categories** for Delivery Finance.
```
Keep the existing `:::note[Good to know]` but change "**Accounting › Project Budgets**" to "**Accounting › Budgets**".

(e) New section after it:
```
## The Budgets app

For heads of department, the MD, the Head of Delivery, spend taggers and gap owners (not Delivery Finance's role).

| Item | Who sees it |
|---|---|
| **Company Spend** | The MD (Company Spend viewer) and the Head of Delivery |
| **Cash Outlook**, **Gap Closure** | Users with Cash Outlook access; Gap Closure also gap owners |
| **Department Budgets** | Heads of department (own departments), the MD, the Head of Delivery |
| **Untagged Spend** | Spend taggers, heads of department, the Head of Delivery |
```

(f) "## Project › Delivery" › "### Projects" table: add rows **Budget Overview** (Delivery PM (own projects), Head of Delivery, Delivery Finance → /projects/finance/budgets/budget-overview/) and rename **Untagged Bank Spend** → **Untagged Spend** if listed.

(g) "## Purchase › Reporting": add row `| **Orders vs Bills** | Purchase managers | [Orders vs Bills](/projects/finance/budgets/orders-vs-bills/) |`.

(h) "## Renamed menus" table, add rows:
```
| **Accounting › Project Budgets** | **Accounting › Budgets** |
| **Accounting › Project Budgets › Tracking** | **Accounting › Budgets › Projects** |
| **Accounting › Project Budgets › To approve › Budgets to Approve** | **Accounting › Budgets › To approve › Delivery Budgets to Approve** |
| **Accounting › Project Budgets › Tracking › Budget vs Actual** | **Accounting › Budgets › Overview › Budget Overview** (a new screen) |
| **Accounting › Configuration › Project Budgets** | **Accounting › Configuration › Budgets** |
| **Budgets › Setup** (Department Accounts, Operating Categories) | **Accounting › Configuration › Budgets** |
```

(i) Matrix `src/illustrations/projects/matrix-menus.yaml`: rename the groups "Accounting › Project Budgets" → "Accounting › Budgets", "Tracking ›" → "Projects ›"; replace row "Tracking › Budget vs Actual, Delivery Budgets, Budget Commitments" with "Overview › Budget Overview; Projects › Delivery Budgets, Budget Commitments" (cells same: [n, p, n, n, n]); add rows
`{action: "To approve › Department Budgets to Approve", cells: [n, p, n, n, n]}`,
`{action: "Overview › Company Spend; Departments › Department Budgets; Spend › Untagged Spend", cells: [n, p, n, y, n]}`,
`{action: "Projects › Budget Overview", cells: [y, y, y, n, n]}` (under Project › Delivery),
`{action: "Reporting › Orders vs Bills", cells: [n, n, n, n, y]}` (Purchase › Reporting);
config group "Accounting › Configuration › Budgets" add "Department Accounts, Operating Categories". Update `desc` (Project Budgets → Budgets) and header: menu_acc_pb_budget_vs_actual stays (now Budget Overview); add menu_delivery_budget_overview, menu_acc_pb_dept_to_approve, menu_acc_pb_overview, menu_acc_pb_departments, menu_acc_pb_spend.
(The full budgets matrix is already in my `fin-budget-menus.yaml`; you could instead embed that one on menus.mdx.)

Other files with "Accounting › Project Budgets" I don't own (grep): projects/index.mdx :56-57, who-can-do-what.mdx :8, :67, :76-80, delivery-settings.mdx :40, matrix-baselines.yaml :22 (W4?), appr-sort-cost-accounts.yaml (W2).

---------------------------------------------------------------------------------------------------------------
## 3. projects/who-can-do-what.mdx

- :67 Accounting managers row: "…under **Accounting › Budgets › Cost accounts › Cost Accounts to Sort Out**; they also see **Company Spend**, **Department Budgets** and **Untagged Spend** under **Accounting › Budgets**."
- :76 table header "Accounting › Project Budgets" → "Accounting › Budgets"; Delivery Finance cell: "**To approve** (Delivery Budgets to Approve, Department Budgets to Approve, Costs After Close); **Overview** (Company Spend, Budget Overview); **Projects** (Delivery Budgets, Budget Commitments, Link Projects to Tenders); **Departments**; **Spend**; **Cost accounts**".
- New section "## Budgets and department budgets" (after "Projects and budgets"):

```
| Action | Who |
|---|---|
| Draft and submit a department budget | Its budget owner (head of department), Delivery Finance, the Head of Delivery |
| Approve a department budget | Delivery Finance first, then the MD (when the total is at least **Department budgets: MD approves from (amount)**; 0 = always) |
| Return a department budget | Delivery Finance, the MD (when it waits for them), the Head of Delivery |
| Withdraw a waiting department budget | Whoever submitted it, Delivery Finance, the Head of Delivery |
| Revise an approved department budget | Its owner, Delivery Finance, the Head of Delivery |
| See department budgets | Owners: their own; the MD: those they approve; Delivery Finance, Head of Delivery, accounting managers: all |
| Approve an order over a department budget (Approve over budget) | The MD only |
| Set department owners, operating categories, MD thresholds | Delivery Finance (Accounting › Configuration › Budgets) |
| Open Company Spend | Delivery Finance, the Head of Delivery, accounting managers, the MD |
| Open Budget Overview | Project managers (own projects), the Head of Delivery and Delivery Finance (all; departments too), accounting managers see department rows only via the switch if they reach the screen |
| Open Budget Tracking for a project | Its project manager, the Head of Delivery, Delivery Finance |
| Compare budget versions | The project manager, the Head of Delivery, Delivery Finance, the MD |
| Tag untagged spend | Finance, Head of Delivery, accounting managers and spend taggers: any line; heads of department: lines suggested for their departments; PMs: their projects |
| Use the Order's / Update the Order on a bill | Users who can create invoices in Accounting |
```
(Correct my "accounting managers" Budget Overview cell if you prefer: `_overview_check` lets in only finance, Head and PMs; accounting managers can't open Budget Overview at all, though `_overview_sees_departments` lists them. Simplest: drop them from that row.)

---------------------------------------------------------------------------------------------------------------
## 4. projects/index.mdx

- :56 Delivery Finance row: "… and **Accounting › Budgets**: **To approve** (Delivery Budgets to Approve, Department Budgets to Approve, Costs After Close), **Overview** (Company Spend, Budget Overview), **Projects** (Delivery Budgets, Budget Commitments, Link Projects to Tenders), **Departments**, **Spend** and **Cost accounts**. The set-up lists are also under **Accounting › Configuration › Budgets**."
- :57 Accounting manager row: "**Accounting › Budgets**: Company Spend, Department Budgets, Untagged Spend and the Cost accounts lists."
- Add row: `| A head of department or the MD | The **Budgets** app: **Department Budgets** (and for the MD **Company Spend**). See [Budgets in Tritel](/projects/finance/budgets/budgets-in-tritel/). |`

---------------------------------------------------------------------------------------------------------------
## 5. projects/faq.mdx

Replace the two answers at :79-85:

```
## Why does my order show "Budget planned at 0" or "Over budget" when the project has money left?

The order's **Budget status** compares it with the accounting budget of each cost category it touches, all months together, whatever the order's date. **Budget planned at 0** means the whole category plans nothing; **Over budget** means the category as a whole would be over, even if other categories of the project have money left. Neither stops the order being confirmed. See [A delivery budget counts per category as a whole](/projects/finance/budgets/delivery-budget-as-a-whole/).

## Why do "Budget status" and the Project button on my order disagree?

They measure different things. **Budget status** compares the order with each cost category it touches. The **Project** button (which replaced **Budget Available**) shows what is left of the project's whole Delivery Budget, and turns red when the project is over its approved budget or the order would take a budget line over its plan. See [Check a purchase order against the budget](/projects/how-to/approvers/check-an-order-against-the-budget/).
```
Also :91 "Why do the smart buttons show different figures from the tracking table?" — figures now recount as soon as a bill is posted/order confirmed (models/tracking_refresh.py); adjust "last refresh" wording if it says nightly only.
New FAQ entries (suggested):
```
## Where did Budget vs Actual go?

It became **Budget Overview**: **Accounting › Budgets › Overview › Budget Overview**, or **Project › Delivery › Projects › Budget Overview**. See [Budget Overview](/projects/finance/budgets/budget-overview/).

## Why can't the buyer confirm an order for my department?

It takes a department budget category more than the set share over (10% unless changed). The MD clicks **Approve over budget** on the order first. See [Approve an order over a department budget](/projects/finance/budgets/approve-an-order-over-a-department-budget/).
```

---------------------------------------------------------------------------------------------------------------
## 6. projects/how-to/approvers/delivery-settings.mdx (+ appr-delivery-settings.yaml)

- Step 1: "Accounting › Configuration › Project Budgets › Delivery Settings" → "Accounting › Configuration › Budgets › Delivery Settings".
- Step 3: add "The **MD** also approves department budgets and orders far over a department budget."
- New step (after Accounting budget mapping / Apply mapping block, matching the form where the separator **Department Budgets** follows **Apply mapping**):
  "Under **Department Budgets**, set **Department budgets: MD approves from (amount)** (0: every department budget needs the MD) and **Department budgets: MD approves orders over by (%)** (10: an order that takes a department category more than this share over needs the MD's **Approve over budget**). See [Set up department accounts and categories](/projects/finance/budgets/set-up-department-budgets/)."
- Good to know: the form note *Owners and categories: Budgets › Setup.* points to a switched-off menu; the screens are under **Accounting › Configuration › Budgets**.
- Illustration appr-delivery-settings: add a "Department Budgets" block with the two fields (callout = the new step).
- Sources: + models/department_budget.py, models/department_tracking.py, views/department_budget_views.xml, views/department_tracking_views.xml.

---------------------------------------------------------------------------------------------------------------
## 7. projects/how-to/delivery-pm/my-actions.mdx and getting-started/my-actions.mdx

"What you may see" table, add rows:
```
| **Department budgets to approve** | Delivery Finance (waiting for finance) and the MD (after finance); each item shows the amount and *Finance* or *MD* | (open it) |
| **Department budgets sent back to you** | Heads of department, for returned drafts, with the approver's note | (open it) |
```
Group hints: *Open the budget to approve it, or return it to the owner with a note.* / *Change the budget and submit it again.* (department_budget.py:569-576).

---------------------------------------------------------------------------------------------------------------
## 8. Glossary (src/data/glossary/projects.yaml)

Replace `Budget Available`:
```
- term: Project button
  aliases: [Budget Available, Left in delivery plan]
  definition: The smart button on a purchase order (and on a vendor bill) showing the project it is for. On an order for a delivery project it shows what is left of the approved Delivery Budget, or how much the project is over, in red when the project is over budget or the order goes over its delivery plan.
  module: projects
  see: [projects/how-to/approvers/check-an-order-against-the-budget, projects/reports/project-at-a-glance]
```
Update `Budget status` definition: "…in budget tracking it is the project's position against plan (No approved budget, On track, Fully committed, Over plan); on a purchase order or vendor bill it says how the document stands against the accounting budget (Within budget, No cost account, No budget line, Budget planned at 0, Over budget)." Change "budget tracking and Budget vs Actual" → "budget tracking". Add `projects/finance/budgets/check-a-bill-against-the-budget` to see.

New terms (check W2 hasn't defined "Spend tagger"/"Untagged spend"; "Department account" exists already — add `see: projects/finance/budgets/department-budgets` to it):
```
- term: Department budget
  aliases: [department budgets, operating budget]
  definition: What one department plans to spend in one financial year, by operating category and month. The head of department plans it, Delivery Finance and then the MD approve it, and orders, bills and bank spend on the department account are measured against it.
  module: projects
  see: [projects/finance/budgets/department-budgets, projects/finance/budgets/department-budget-approval]
- term: Operating category
  aliases: [operating categories]
  definition: One of the nine groups a department budget is planned in, such as Staff costs or Travel and transport. Each holds a set of expense accounts, so spend lands in its category from its account alone.
  module: projects
  see: [projects/finance/budgets/department-budgets, projects/finance/budgets/set-up-department-budgets]
- term: Budget owner
  definition: The person set on a department account, usually the head of department, who drafts and submits the department's budget and tags spend suggested for the department.
  module: projects
  see: [projects/finance/budgets/set-up-department-budgets]
- term: Spread
  definition: How a department budget category's yearly amount is split over the months - Even, Like last year or By month. Expected to date adds up the spread to the current month.
  module: projects
  see: [projects/finance/budgets/plan-a-department-budget]
- term: Expected to date
  definition: On a department budget, the monthly spread added up from January to the current month - what should have been spent by now.
  module: projects
  see: [projects/finance/budgets/department-tracking-figures]
- term: Ahead of plan
  definition: A department budget category whose committed and actual spend is more than 15% above Expected to date (on Company Spend and the board card, actual spend only). A warning, not a block.
  module: projects
  see: [projects/finance/budgets/department-tracking-figures]
- term: Nearly used
  definition: A budget (or category) whose committed and actual spend is at least 90% of it, in Budget Overview and on a department budget's Tracking tab.
  module: projects
  see: [projects/finance/budgets/budget-overview, projects/finance/budgets/department-tracking-figures]
- term: Approve over budget
  definition: The MD's button on a request for quotation that takes a department budget category more than the set share over. Until the MD clicks it the order can't be confirmed.
  module: projects
  see: [projects/finance/budgets/approve-an-order-over-a-department-budget]
- term: Budget Overview
  aliases: [Budget vs Actual]
  definition: The screen listing every delivery project with an approved budget (and, for finance and the Head of Delivery, every approved department budget) with Budget, Committed, Actual, Left and a status. It replaced Budget vs Actual.
  module: projects
  see: [projects/finance/budgets/budget-overview]
- term: Budget Tracking screen
  definition: A full screen of one delivery project's Planned, Committed, Spent and Left per budget line, where each figure opens the orders, bills and entries behind it.
  module: projects
  see: [projects/finance/budgets/budget-tracking-screen]
- term: Company Spend
  definition: The screen showing the year's posted spend for the whole company split into Projects, Departments, Other cost accounts and Untagged, with cards for delivery projects and department budgets. For finance, the Head of Delivery and the MD.
  module: projects
  see: [projects/finance/budgets/company-spend]
- term: Spend tagger
  definition: A role for staff without accounting rights who tag untagged spend to any project or department in Budgets › Untagged Spend.
  module: projects
  see: [projects/finance/budgets/spend-taggers, projects/finance/cost-accounts/tag-untagged-spend]
- term: Order vs bill
  definition: On a vendor bill line, how its cost account compares with its purchase order line's - Same as the order, On the bill only, No cost account (order has one), Differs from the order, No cost account or No order.
  module: projects
  see: [projects/finance/budgets/orders-vs-bills, projects/finance/budgets/check-a-bill-against-the-budget]
```
Also the existing `Spend plan` definition says it "drives … the monthly accounting budget lines" — still true; optional add "orders and bills count against each category as a whole".
`Over-plan warning` definition: banner title is now *Over the delivery plan. You can still confirm; the project manager will be told.* (RFQ) or *This order's unbilled amount is over the delivery plan.* (confirmed).

---------------------------------------------------------------------------------------------------------------
## 9. Fields (src/data/fields/projects.yaml)

- :18 Budget tracking › Budget status: "Also a column in Budget vs Actual." → "Also a column in the Delivery Projects list."
- :188 replace the **Budget Available** row with:
  `- {label: Project, meaning: "The project the order is for: its code with Left N (what is left of the approved Delivery Budget) or N over; Projects with a count for several. Red when a delivery project is over its approved budget or this order goes over its delivery plan. Replaced Budget Available.", where: Smart button}`
- :189-190 Budget line / Planned meanings: add "For a delivery budget, the whole category, all months together."
- New screens:
```
  - name: Vendor bill (budget)
    where: Accounting › Vendors › Bills (open a bill)
    fields:
      - {label: Budget status, meaning: "The most serious budget flag on the bill's lines: Within budget, No cost account, No budget line, Budget planned at 0 or Over budget.", where: Under the title; bill list}
      - {label: Order vs bill, meaning: "The line's cost account against its order line's: Same as the order, On the bill only, No cost account (order has one), Differs from the order, No cost account, No order.", where: Invoice Lines}
      - {label: Budget, meaning: "The line's budget flag (hidden by default).", where: Invoice Lines}
      - {label: Billed (other bills), meaning: "Posted spend on the budget line from other bills and entries.", where: Budget impact tab}
      - {label: Committed (open orders), meaning: "Confirmed orders not yet billed on the budget line, before tax.", where: Budget impact tab}
      - {label: This bill, meaning: "This bill's amount on the budget line.", where: Budget impact tab}
      - {label: Left after, meaning: "Planned − Billed (other bills) − Committed (open orders) − This bill. A flag only: the bill can still be posted.", where: Budget impact tab}
      - {label: Project, meaning: "The project(s) the bill's cost accounts belong to; Project (via order) when it comes from the order's tender.", where: Smart button}
  - name: Department Budget
    where: Budgets › Department Budgets (or Accounting › Budgets › Departments › Department Budgets)
    fields:
      - {label: Department, meaning: "The department account the budget is for.", where: Header}
      - {label: Year, meaning: "The financial year (January to December); a new budget starts on next year.", where: Header}
      - {label: Owner, meaning: "The department account's budget owner.", where: Header}
      - {label: Last year actual, meaning: "What the department spent last year, from Start from last year.", where: Header and Budget by category}
      - {label: Budget, meaning: "This year's amount.", where: Header and Budget by category}
      - {label: Change (%), meaning: "Budget against Last year actual.", where: Header; Change % on each row}
      - {label: Spread, meaning: "Even, Like last year or By month.", where: Budget by category}
      - {label: Jan … Dec, meaning: "The monthly amounts; typed only with By month.", where: Budget by category}
      - {label: Reason for revision, meaning: "Why a version from v2 on changes the budget; needed to submit.", where: Under the header}
      - {label: Note for the owner, meaning: "Why an approver returns the budget; needed to Return.", where: Approval tab}
      - {label: MD, meaning: "The MD from Delivery Settings, who approves after finance.", where: Approval tab}
      - {label: Expected to date, meaning: "The monthly spread up to this month.", where: Tracking tab}
      - {label: Expected by today (%), meaning: "Expected to date as a share of the year's budget.", where: Tracking tab}
      - {label: Committed, meaning: "Confirmed orders not billed yet on the department account and category.", where: Tracking tab}
      - {label: Actual, meaning: "Posted bills, bank spend and journal entries on the department account and category.", where: Tracking tab}
      - {label: Left, meaning: "Budget − Committed − Actual.", where: Tracking tab}
      - {label: Status, meaning: "On track, Ahead of plan, Nearly used, Over or Not budgeted.", where: Tracking tab}
  - name: Department Accounts and Operating Categories
    where: Accounting › Configuration › Budgets
    fields:
      - {label: Budget owner, meaning: "The head of department who plans the department's budget.", where: Department Accounts}
      - {label: HR departments, meaning: "The HR departments whose staff and salaries the account covers.", where: Department Accounts}
      - {label: Expense accounts, meaning: "The accounts whose spend lands in the category.", where: Operating Categories}
      - {label: What goes in, meaning: "A description for owners.", where: Operating Categories}
  - name: Delivery Settings (department budgets)
    where: Accounting › Configuration › Budgets › Delivery Settings
    fields:
      - {label: "Department budgets: MD approves from (amount)", meaning: "Department budgets of this total or more also need the MD. 0: every one does.", where: Department Budgets}
      - {label: "Department budgets: MD approves orders over by (%)", meaning: "An order taking a department category more than this share over needs the MD's Approve over budget before it is confirmed (10).", where: Department Budgets}
```

---------------------------------------------------------------------------------------------------------------
## 10. States (src/data/states/projects.yaml)

Add (link `/projects/finance/budgets/department-budget-approval/`, workflow "Department budget"):
```
- module: projects
  workflow: "Department budget"
  link: "/projects/finance/budgets/department-budget-approval/"
  state: "Draft"
  meaning: "Being planned by the owner. Only a draft can be changed."
  next: "Waiting for approval (Submit for approval); Withdrawn (Withdraw)"
  who: "Budget owner, Delivery Finance, Head of Delivery"
- module: projects
  workflow: "Department budget"
  link: "/projects/finance/budgets/department-budget-approval/"
  state: "Waiting for approval"
  meaning: "Locked and with Delivery Finance, then the MD when the total is at least the MD threshold (0 = always)."
  next: "Approved (last approval); Draft (Return); Withdrawn (Withdraw)"
  who: "Delivery Finance, MD; Head of Delivery can return; submitter, finance or Head can withdraw"
- module: projects
  workflow: "Department budget"
  link: "/projects/finance/budgets/department-budget-approval/"
  state: "Approved"
  meaning: "In force for the year; its accounting budget is running and spend on the department account is measured against it."
  next: "Superseded (when a revision is approved)"
  who: "The system"
- module: projects
  workflow: "Department budget"
  link: "/projects/finance/budgets/department-budget-approval/"
  state: "Superseded"
  meaning: "Replaced by a later approved version; its accounting budget is cancelled."
  next: "—"
  who: "—"
- module: projects
  workflow: "Department budget"
  link: "/projects/finance/budgets/department-budget-approval/"
  state: "Withdrawn"
  meaning: "Abandoned before approval; the next budget for the department and year takes the next version number."
  next: "—"
  who: "—"
```
Existing "Delivery Budget › Approved" meaning mentions "milestones" — W4's area (budgets carry money only).

---------------------------------------------------------------------------------------------------------------
## 11. Role learning paths (src/content/docs/roles/*.mdx)

- finance-and-accounts.mdx: add after "Check a purchase order against the budget":
  [Budgets in Tritel](/projects/finance/budgets/budgets-in-tritel/), [Check a bill against the budget](/projects/finance/budgets/check-a-bill-against-the-budget/), [Orders vs Bills](/projects/finance/budgets/orders-vs-bills/), [Set up department accounts and categories](/projects/finance/budgets/set-up-department-budgets/), [Approve a department budget](/projects/finance/budgets/approve-a-department-budget/), [Budget Overview](/projects/finance/budgets/budget-overview/), [Company Spend](/projects/finance/budgets/company-spend/), [A delivery budget counts per category as a whole](/projects/finance/budgets/delivery-budget-as-a-whole/). Fix any "Accounting › Project Budgets" wording.
- delivery.mdx (PM + Head): [The Budget Tracking screen](/projects/finance/budgets/budget-tracking-screen/), [Budget Overview](/projects/finance/budgets/budget-overview/), [Compare two budget versions](/projects/finance/budgets/compare-budget-versions/); Head also [Company Spend](/projects/finance/budgets/company-spend/).
- md-and-board.mdx (MD): [Department budgets](/projects/finance/budgets/department-budgets/), [Approve a department budget](/projects/finance/budgets/approve-a-department-budget/), [Approve an order over a department budget](/projects/finance/budgets/approve-an-order-over-a-department-budget/), [Company Spend](/projects/finance/budgets/company-spend/), [Compare two budget versions](/projects/finance/budgets/compare-budget-versions/).
- line-managers.mdx (heads of department, until `head-department` exists): [Department budgets](/projects/finance/budgets/department-budgets/), [Plan a department budget](/projects/finance/budgets/plan-a-department-budget/), [Track a department budget](/projects/finance/budgets/track-a-department-budget/), [Spend taggers and heads of department](/projects/finance/budgets/spend-taggers/).
- everyone.mdx (spend taggers): [Spend taggers and heads of department](/projects/finance/budgets/spend-taggers/).

---------------------------------------------------------------------------------------------------------------
## 12. What's new (whats-new.mdx), suggested lines

```
**Budgets (Finance and budgets section):**
- Departments now have a yearly **department budget**: heads of department plan it in the new **Budgets** app (start from last year's actuals), Delivery Finance and then the MD approve it, and its **Tracking** tab shows Expected to date, Committed, Actual and Left. See [Department budgets](/projects/finance/budgets/department-budgets/).
- An order that takes a department category more than 10% over needs the MD's **Approve over budget** before it can be confirmed. See [Approve an order over a department budget](/projects/finance/budgets/approve-an-order-over-a-department-budget/).
- **Accounting › Project Budgets** is now **Accounting › Budgets** (Tracking → Projects); **Budget vs Actual** is replaced by [Budget Overview](/projects/finance/budgets/budget-overview/). Every menu: [Budget menus by role](/projects/finance/budgets/budget-menus/).
- Delivery budgets count **per category as a whole**, whatever the order or bill date: [A delivery budget counts per category as a whole](/projects/finance/budgets/delivery-budget-as-a-whole/). The PO **Budget Available** button is now the **Project** button.
- Vendor bills get a **Budget status**, a **Budget impact** tab and an **Order vs bill** check: [Check a bill against the budget](/projects/finance/budgets/check-a-bill-against-the-budget/), [Orders vs Bills](/projects/finance/budgets/orders-vs-bills/).
- New screens: [The Budget Tracking screen](/projects/finance/budgets/budget-tracking-screen/), [Compare two budget versions](/projects/finance/budgets/compare-budget-versions/), [Company Spend](/projects/finance/budgets/company-spend/) (and the board's **Spend against budget** card).
- Spend taggers and heads of department tag untagged spend: [Spend taggers and heads of department](/projects/finance/budgets/spend-taggers/).
```

---------------------------------------------------------------------------------------------------------------
## 13. finance/index.mdx (landing) — Budgets group, suggested order

Concept: budgets-in-tritel, budget-menus, department-budgets, department-budget-approval, spend-taggers. Tasks: set-up, plan, approve (dept), track (dept), approve-an-order-over…, check-a-bill…, compare-budget-versions, plus existing check-an-order-against-the-budget, approve-budget, review-costs-after-close, track-the-budget. Reports: budget-tracking-screen, budget-overview, company-spend, orders-vs-bills, existing budget-commitments, projects-over-budget, project-at-a-glance. Calculations: department-tracking-figures, delivery-budget-as-a-whole, existing tracking-figures, purchase-commitments.

---------------------------------------------------------------------------------------------------------------
## 14. Board pages (owned by W6 except my paragraphs)

I added: board/how-to/read-performance.mdx section "## The Spend against budget card" (+ its Good to know) and one paragraph in board/concepts/the-board-portal.mdx ("On the same tab, the **Spend against budget** card …"). W6 owns frontmatter: please add to both pages' `sources`: `tritel_project_delivery/models/spend_coverage.py` and set verified_commit to the full e_board/ce84633 hash; add keywords "spend against budget", "department budgets"; related `projects/finance/budgets/company-spend`. Manifest: e_board template for the card isn't a separate id (it's in portal_e_board_templates.xml).

---------------------------------------------------------------------------------------------------------------
## 15. docs-manifest.json — page mappings for uncovered ids (prefix tritel_project_delivery:)

Pages are slugs under `projects/finance/budgets/` unless a path is given; illustrations under `src/illustrations/projects/`.

| Id | pages | illustrations |
|---|---|---|
| group:group_department_owner | department-budgets, set-up-department-budgets | — |
| group:group_spend_tagger | spend-taggers | — |
| group:group_department_spend | spend-taggers, set-up-department-budgets | — |
| group:group_company_spend | company-spend | fin-company-spend.yaml |
| menu:menu_acc_pb_dept_to_approve | approve-a-department-budget, budget-menus | fin-dept-approve.yaml, fin-budget-menus.yaml |
| menu:menu_acc_pb_overview, menu:menu_acc_pb_departments, menu:menu_acc_pb_spend | budget-menus | fin-budget-menus.yaml |
| menu:menu_acc_pb_company_spend, menu:menu_budgets_company_spend | company-spend, budget-menus | fin-company-spend.yaml, fin-budget-menus.yaml |
| menu:menu_acc_pb_department_budgets, menu:menu_budgets_department | department-budgets, plan-a-department-budget, budget-menus | fin-dept-plan.yaml, fin-budget-menus.yaml |
| menu:menu_budgets_owners, menu:menu_budgets_categories | set-up-department-budgets, budget-menus | fin-dept-setup.yaml, fin-budget-menus.yaml |
| menu:menu_budgets_root, menu:menu_budgets_setup | budget-menus, budgets-in-tritel | fin-budget-menus.yaml |
| menu:menu_budgets_untagged_spend | spend-taggers, budget-menus (+ W2 tag-untagged-spend) | fin-budget-menus.yaml |
| menu:menu_budgets_cash_outlook, menu:menu_budgets_gap_closure | budget-menus (+ W3/W4 pages) | — |
| menu:menu_delivery_budget_overview, client_action:action_budget_overview | budget-overview | fin-budget-overview.yaml, fin-budget-menus.yaml |
| route:/tritel_project_delivery/budget_overview/xlsx | budget-overview | fin-budget-overview.yaml |
| route:/tritel_project_delivery/budget_tracking/<int:project_id>/xlsx | budget-tracking-screen | fin-budget-tracking.yaml |
| route:/tritel_project_delivery/budget_compare/<int:project_id>/<int:a_id>/<int:b_id>/xlsx | compare-budget-versions | fin-compare-budgets.yaml |
| client_action:action_company_spend | company-spend, budgets-in-tritel | fin-company-spend.yaml, budgets-in-tritel#mermaid-1 |
| menu:menu_purchase_bill_order_match, menu:menu_acc_pb_bill_order_match | orders-vs-bills, budget-menus | fin-orders-vs-bills.yaml, fin-budget-menus.yaml |
| field:account.move.line.bill_cost_accounts, field:account.move.line.order_cost_accounts | orders-vs-bills | fin-orders-vs-bills.yaml |
| view_ext:account.view_move_form:button:use-the-order-s, …:button:update-the-order, …:field:budget, …:field:order-vs-bill, …:page:budget-impact, …:button:assign-cost-accounts | check-a-bill-against-the-budget | fin-bill-budget.yaml |
| field:account.move.budget_impact_html, selection:account.move.budget_status, selection:account.move.order_account_check, selection:account.move.line.budget_flag, selection:account.move.line.order_match | check-a-bill-against-the-budget (order_match also orders-vs-bills) | fin-bill-budget.yaml |
| view_ext:account.view_move_form:button:action-open-bill-projects, field:account.move.bill_project_ids, field:account.move.line.bill_project_names | projects/reports/project-at-a-glance (W2 may also map) | — |
| field:purchase.order.order_project_label, view_ext:purchase.purchase_order_form:button:action-open-order-projects | projects/how-to/approvers/check-an-order-against-the-budget, projects/reports/project-at-a-glance, projects/concepts/budget-tracking | appr-order-budget.yaml, projects/workflows/budget-status#mermaid-2 |
| field:purchase.order.delivery_over_plan_title | projects/calculations/tracking-figures, projects/how-to/approvers/check-an-order-against-the-budget | calc-po-over-plan.yaml, projects/workflows/budget-status#mermaid-2 |
| view_ext:purchase.purchase_order_form:button:approve-over-budget, field:purchase.order.dept_over_md_approved_by, field:purchase.order.dept_over_note | approve-an-order-over-a-department-budget, department-tracking-figures | fin-order-dept-over.yaml, fin-calc-dept-order-gate.yaml |
| model:delivery.operating.category, field:account.analytic.account.department_owner_id, field:account.analytic.account.hr_department_ids | set-up-department-budgets, department-budgets | fin-dept-setup.yaml |
| model:delivery.department.budget, model:delivery.department.budget.line, selection:delivery.department.budget.line.spread | department-budgets, plan-a-department-budget | fin-dept-plan.yaml, budgets-in-tritel#mermaid-1 |
| selection:delivery.department.budget.state | department-budget-approval, approve-a-department-budget | department-budget-approval#mermaid-1, fin-dept-approve.yaml |
| selection:delivery.department.budget.line.track_status | track-a-department-budget, department-tracking-figures | fin-dept-tracking.yaml, fin-calc-dept-tracking.yaml |
| field:crossovered.budget.delivery_baseline_ids | delivery-budget-as-a-whole | fin-calc-delivery-whole.yaml, budgets-in-tritel#mermaid-1 |
| REMOVED view_ext:purchase.purchase_order_form:button:budget-available | drop from manifest (header in appr-order-budget.yaml now names action-open-order-projects) | |

Ids in my report table I left to others: client_action:action_bank_spend / menu_*bank_spend / cron:ir_cron_bank_spend_learning / model:delivery.spend.vendor / spend word & habit (W2), wizard:bill.assign.cost.accounts(.split) (W2, assign-cost-accounts), menu_acc_pb_bills_without_account etc. (W2). Not in the coverage list (so not used in headers): field:delivery.settings.dept_md_threshold, dept_over_md_pct (reported MISSING by coverage-report — probably TECHNICAL/settings fields; please check whether they should be items).

---------------------------------------------------------------------------------------------------------------
## 16. Things in the discovery report that are wrong against the code

- **Budget Overview has no year picker.** 1.30.0 added the Projects/Departments/All switch and a "where spending should be by today" marker, but the screen (`budget_overview.xml`/`.js`) always uses the current year; `year` is accepted by the server method but never sent. Only **Company Spend** has a year picker (‹ 2027 ›).
- **Budget Tracking chart** label on screen is "Planned spending vs spent, by month" (collapsed, Show chart/Hide chart), not "Planned spending (cumulative)".
- **Accounting managers and Budget Overview**: `_overview_check` admits only Delivery Finance, Head of Delivery and PMs; accounting managers can't open it although `_overview_sees_departments` lists them. (Menu is Delivery Finance-only anyway.)
- **Head of Delivery and Accounting › Budgets**: the Accounting › Budgets root is for Delivery Finance, accounting managers, Cash Outlook and Gap owner groups only; the Head of Delivery works in the Budgets app and Project › Delivery.
- **Budgets › Department Budgets** has no group on the menu; spend taggers and gap owners don't see it only because they have no access to the model (Odoo hides menus whose model you can't read).

---------------------------------------------------------------------------------------------------------------
## 17. Behaviours for the developers (described calmly on the pages)

1. Budget Overview: a department with status `ahead` shows an empty status pill — the JS STATUS map has no `ahead` entry (budget_overview.js:12). Page says "shows no status label here".
2. Budget Overview project status and "Over budget only" use the whole project's Left, so a project **Over plan** on one budget line (My Actions, Delivery tab) can show **On track**/**Nearly used** and is not in "Over budget only".
3. Two definitions of **Ahead of plan**: Tracking tab uses committed + actual > expected × 1.15 (department_tracking.py:40); Company Spend and the board card use actual only (spend_coverage.py:239).
4. MD's over-budget approval on an order is never reset (`dept_over_md_approved_by` stays when the order grows later); the gate is checked only in RFQ states; the MD is not notified (no activity/message) — the buyer must ask.
5. No MD in Delivery Settings → nobody can **Approve over budget**; such orders can only go through by revising the department budget.
6. Clearing a department account's **Budget owner** (setting it empty) doesn't run `_sync_owner_group` (write only syncs when the new value is truthy), so the old owner keeps the tagging group until another owner change. Owner-group membership is never removed.
7. Stale texts: Delivery Settings note *Owners and categories: Budgets › Setup.* and salary-split error *…(Budgets › Setup › Department Accounts)* point at the switched-off Setup menu; "Compare side by side" help still says "…cost items, dates and approvals" (budget_compare_views.xml) though Compare is money only.
8. Approval tab labels are auto-generated: **Submitted By**, **Finance Approved By**, **Md Approved By**, **Approved On** (fields have no string=), so "Md" shows in lower case.
9. Board card: bars follow the selected period but the department line is the whole year as at today; a period spanning two years counts only the end year's months (spend_coverage.py:256-263).
10. Company Spend "Projects" counts every project's cost account including archived/non-delivery (active_test=False); "Over budget N project(s)" counts closed delivery projects too.
