# Notes for W8: cost accounts and spend (W2)

Code: tritel-addons origin/16.0 = ce84633e2abd9fcc5cd5c3e14931937960f148c0. Everything below is for ★ shared files only.
W2's own pages are already written (list at the end). Slugs used below all exist now.

New W2 slugs (all under `projects/finance/cost-accounts/`, `module: projects`):
`cost-accounts` (concept, order 1), `cost-accounts-at-posting` (concept, 2),
`find-orders-and-bills-without-a-cost-account` (10), `tag-untagged-spend` (11; anchors `#split-salaries`,
`#when-you-reconcile-the-bank`), `post-without-a-cost-account` (12), `split-salaries-by-department` (13),
`fix-customer-mismatches` (14), `unlink-a-cost-account` (15), `split-a-tender-across-projects` (16).
Renamed title: `projects/how-to/approvers/assign-cost-accounts` is now **"Set the cost account on order lines and bills"**
(update link text where it says "Set the cost account on order lines", e.g. roles/finance-and-accounts.mdx item 11).
New anchor: `projects/concepts/odoo-budget-and-cost-account/#find-a-bills-project`.

---

## 1. projects/menus.mdx

### 1a. Roles table (top of page)
Replace the **Accounting manager** row's second cell with:
`The Accounting app's own administrator right. Accounting managers see **Accounting › Budgets** (overview, projects, spend and cost accounts), not the approval screens.`
(W1 may word this from the budgets side; the cost-account part is: they see the whole **Cost accounts** section and **Spend › Untagged Spend**.)

Add rows:
| **Billing user** | The Accounting app's **Billing** right. Billing users tag bills with **Assign Cost Accounts** and use the bill tiles of **Cost Account Gaps**. |
| **Spend tagger** | Given by hand, in the user's access rights under **Project Delivery** (**Spend tagger**). Tags untagged spend to any project or department in **Budgets › Untagged Spend**; no accounting rights. |
| **Post without a cost account** | A hidden right, given by a system administrator (nobody has it until then; meant for the head of finance). Lets finance post a document without a cost account, with a reason. |

### 1b. Project › Delivery › Projects table — add row
| **Untagged Spend** | Delivery Project Managers, Delivery Finance, Heads of Delivery | Posted expense lines with no cost account. Project managers see only lines suggested for their own projects. See [Tag untagged spend](/projects/finance/cost-accounts/tag-untagged-spend/). |
(It was called **Untagged Bank Spend**.)

### 1c. Project › Delivery › Setup table — add / change rows
| **Cost Accounts to Sort Out** | Delivery Finance, Heads of Delivery | Cost accounts that belong to no project or department, sorted by this year's spend, with a suggested tender and project. See [Sort out cost accounts with no project](/projects/how-to/approvers/sort-out-cost-accounts/). |
| **Customer Mismatches** | Delivery Finance, Heads of Delivery | Projects whose cost account names another customer, or none. When there are none: *Every project's cost account names the project's customer*. See [Fix customer mismatches](/projects/finance/cost-accounts/fix-customer-mismatches/). |

### 1d. Replace the "Accounting › Project Budgets" section heading and its cost-account rows
Heading: `## Accounting › Budgets` (W1 owns the rest of this section's wording; below are the W2 rows).

**Projects** sub-table (was Tracking) — W2 row:
| **Projects › Link Projects to Tenders** | The same list as **Project › Delivery › Setup › Link Projects to Tenders**. Delivery Finance only. See [Link projects to their tenders](/projects/how-to/approvers/link-projects-to-tenders/). |

**Spend** — W2 row:
| **Spend › Untagged Spend** | Delivery Finance, accounting managers | Posted bank, petty-cash, bill and journal lines with no cost account, with suggestions. See [Tag untagged spend](/projects/finance/cost-accounts/tag-untagged-spend/). |

New sub-section `### Cost accounts` (Delivery Finance and accounting managers):
| Item | What it opens |
|---|---|
| **Cost Account Gaps** | Orders and bills with lines without a cost account, in six tiles, with a suggestion for each. See [Find and tag orders and bills without a cost account](/projects/finance/cost-accounts/find-orders-and-bills-without-a-cost-account/). |
| **Orders without a cost account** | Purchase orders with a line without a cost account, on the **To bill** filter. |
| **Bills without a cost account** | Vendor bills with expense or fixed asset lines without a cost account, on **Expense lines** and **Posted**. |
| **Orders vs Bills** | Bill lines beside the order lines they come from, with the **Project** behind each. |
| **Cost Accounts to Sort Out** | See [Sort out cost accounts with no project](/projects/how-to/approvers/sort-out-cost-accounts/). |
| **Customer Mismatches** | See [Fix customer mismatches](/projects/finance/cost-accounts/fix-customer-mismatches/). |
| **Posted without a cost account** | Documents posted without a cost account, with the reason. When there are none: *Nothing posted without a cost account.* See [Post without a cost account](/projects/finance/cost-accounts/post-without-a-cost-account/). |
| **Depreciation waiting for a cost account** | Draft depreciation entries the nightly run couldn't post. When there are none: *No depreciation entry is waiting.* |
| **Departments and cost accounts** | Each HR department and the cost account its salaries and expense claims go to (editable in the list). See [Split salaries by department](/projects/finance/cost-accounts/split-salaries-by-department/). |
Intro sentence for the sub-section: `Everything about lines and accounts without a home. See [Cost accounts: where every expense belongs](/projects/finance/cost-accounts/cost-accounts/).`

**Accounting › Configuration › Budgets** (W1 owns): it also holds **Department Accounts** (each department account's **Budget owner** and **HR departments**) — mention for W1/W8 only if not already there.

### 1e. Budgets app section (W1 likely adds it) — W2 row
| **Untagged Spend** | Spend taggers, heads of department, the Head of Delivery | Untagged spend; heads of department see only lines suggested for their departments. See [Tag untagged spend](/projects/finance/cost-accounts/tag-untagged-spend/). |

### 1f. Purchase › Reporting table — add rows
| **Cost Account Gaps** | Purchase managers | The orders tiles of Cost Account Gaps. See [Find and tag orders and bills without a cost account](/projects/finance/cost-accounts/find-orders-and-bills-without-a-cost-account/). |
| **Orders without a cost account** | Purchase managers | Orders with lines without a cost account. Was **Open Orders Without a Cost Account**. |
| **Bills without a cost account** | Billing users (who can see Purchase › Reporting) | Bills with lines without a cost account. |
| **Orders vs Bills** | Purchase managers | (if not already listed) |

### 1g. Renamed menus table — add rows
| **Accounting › Project Budgets › Tracking › Cost Accounts to Sort Out** | **Accounting › Budgets › Cost accounts › Cost Accounts to Sort Out** |
| **Accounting › Project Budgets › Tracking › Customer Mismatches**, **Orders vs Bills** | **Accounting › Budgets › Cost accounts › Customer Mismatches**, **Orders vs Bills** |
| **… › Open Orders Without a Cost Account** (Accounting and Purchase › Reporting) | **Orders without a cost account** (Accounting › Budgets › Cost accounts, Purchase › Reporting) |
| **Untagged Bank Spend** (Project › Delivery › Projects; Accounting › Project Budgets › Tracking) | **Untagged Spend** (Project › Delivery › Projects; **Accounting › Budgets › Spend**; **Budgets**) |
| **Accounting › Project Budgets › Tracking › Link Projects to Tenders** | **Accounting › Budgets › Projects › Link Projects to Tenders** |

### 1h. Code facts for the menus page (W8 can quote)
- `menu_acc_pb_cost_accounts` "Cost accounts", parent Budgets, seq 45, groups delivery_finance + account_manager.
- Items: Cost Account Gaps (5), Orders without (10), Bills without (20), Orders vs Bills (30), Cost Accounts to Sort Out (40),
  Customer Mismatches (50), Posted without a cost account (50), Depreciation waiting (60), Departments and cost accounts (70; groups delivery_finance + hr.group_hr_manager).
- Accounting › Budgets › Spend (seq 40) › Untagged Spend. Budgets app › Untagged Spend (seq 20; spend taggers, department_spend, head of delivery).

---

## 2. projects/who-can-do-what.mdx

### 2a. "Others" table (Who / What they can do here) — replace/add rows
| **Accounting managers** | Everything under **Accounting › Budgets › Cost accounts** and **Spend › Untagged Spend**: tag, split and accept Certain suggestions, sort out cost accounts (including **Create Project**), fix customer mismatches, **Unlink Cost Account**, and **Split across Projects** on a tender. |
| **Purchase users** | Set the cost account on order lines with **Assign Cost Accounts**, and see each order's **Budget status** and **Project** button. |
| **Purchase managers** | **Budget Commitments**, **Cost Account Gaps** (orders), **Orders without a cost account** and **Orders vs Bills** under **Purchase › Reporting**; the **No cost account** row on the RFQ dashboard; *Open orders without a cost account* in My Actions. |
| **Billing users** | **Assign Cost Accounts** and **Action › Copy cost account from order** on bills; the bill tiles of **Cost Account Gaps**; **Split by Department** on a draft salary entry. |
| **HR managers** | Set each department's **Cost account** (department form, or **Departments and cost accounts**). |
| **Spend taggers** | Tag any untagged spend to any project or department in **Budgets › Untagged Spend**, split lines and accept all Certain suggestions. |
| **Heads of department** | Tag untagged spend suggested for their own department in **Budgets › Untagged Spend** (one account per line). |
| **Post without a cost account** (hidden role) | Post a bill or journal entry without a cost account, giving a reason. |

### 2b. "Menus by role" table
Change the column heading **Accounting › Project Budgets** → **Accounting › Budgets**; in the Delivery Finance cell replace
`**Tracking**: … **Cost Accounts to Sort Out**, **Link Projects to Tenders**` with
`**Projects**: … **Link Projects to Tenders**; **Spend**: **Untagged Spend**; **Cost accounts**: **Cost Account Gaps**, **Orders without a cost account**, **Bills without a cost account**, **Orders vs Bills**, **Cost Accounts to Sort Out**, **Customer Mismatches**, **Posted without a cost account**, **Depreciation waiting for a cost account**, **Departments and cost accounts**`
and `Accounting › Configuration › Project Budgets` → `Accounting › Configuration › Budgets`.
Project › Delivery cells: Delivery PM add **Untagged Spend** under Projects; Head of Delivery add **Untagged Spend** (Projects) and **Customer Mismatches** (Setup); Delivery Finance add **Untagged Spend** and **Customer Mismatches**.
Accounting managers row: `**Projects**, **Spend** and **Cost accounts** (see Others above)` instead of "Tracking › Cost Accounts to Sort Out only".

### 2c. matrix-closeout-setup.yaml (columns: Delivery PM, Head of Delivery, Delivery Finance, MD, Everyone with project access)
Add a group after "Budget tracking and orders":
```yaml
  - {group: Cost accounts and spend}
  - {action: Tag untagged spend, cells: [p, y, y, n, n]}
  - {action: Split a line or accept all Certain suggestions, cells: [n, y, y, n, n]}
  - {action: Split salaries in Untagged Spend, cells: [n, y, y, n, n]}
  - {action: Cost Account Gaps (Accounting or Purchase menus), cells: [n, n, y, n, n]}
  - {action: "Create Project, Link, Department Account or Archive in Cost Accounts to Sort Out", cells: [n, y, y, n, n]}
  - {action: Customer Mismatches, cells: [n, y, y, n, n]}
  - {action: Unlink Cost Account on a project, cells: [n, y, y, n, n]}
  - {action: "Split across Projects (apply)", cells: [p, y, y, n, n]}
  - {action: Post without a cost account, cells: [n, n, n, n, n]}
```
(Change the existing `Cost Accounts to Sort Out` row to the "Create Project, Link…" row above, or keep it and drop that new one.)
Notes under the picture to add: PM partly = only lines suggested for their own projects, one account per line;
PM partly on Split across Projects = can open it read-only; Post without a cost account is a separate hidden role
(nobody has it by default); Cost Account Gaps also opens to purchase managers (orders) and billing users (bills).
Header comment to add: `# docs-sync: shows tritel_project_delivery:group:group_cost_lock_override, tritel_project_delivery:group:group_spend_tagger, tritel_project_delivery:client_action:action_bank_spend, tritel_project_delivery:client_action:action_cost_gaps, tritel_project_delivery:wizard:delivery.tender.split`
Code basis: bank_spend.py FINANCE_GROUPS = delivery_finance, delivery_head, account_manager (+ spend tagger for tag-all);
cost_gaps_screen._can: orders = finance groups or purchase manager, bills = finance groups or account.group_account_invoice;
SORT_GROUPS (project_code.py) for sort/unlink/create; customer mismatch menus; contract_split.SPLIT_GROUPS = finance, head, account_manager.

---

## 3. projects/how-to/approvers/delivery-settings.mdx (+ appr-delivery-settings.yaml)

Add `tritel_project_delivery/models/cost_lock.py`, `views/cost_lock_views.xml`, `models/cost_lock_salaries.py`,
`views/cost_lock_salaries_views.xml`, `models/bank_spend.py`, `views/bank_spend_views.xml`, `models/spend_coverage.py`,
`views/spend_coverage_views.xml` to sources. On the form the section **Cost accounts at posting** comes right after the
first group (KPI rules), and **Untagged Bank Spend** is the last section.

New step (after KPI rules), text:
> Under **Cost accounts at posting**, set when expense lines must be on a project or department cost account:
> - **Check cost accounts at posting**: the check is on;
> - **Warn from**: from this day a posting without a cost account goes through with a warning;
> - **Block from**: from this day it is stopped (filled in two weeks after **Warn from** unless you choose another day);
> - **Today** shows where it stands: **Off**, **Warning only** or **Blocking**;
> - **Accounts without the check** and **Journals without the check**: expense accounts and journals that never need a cost account;
> - **Salary accounts**: the accounts whose lines **Split by Department** shares out on a salary entry.
> See [Cost accounts at posting](/projects/finance/cost-accounts/cost-accounts-at-posting/).

New last step, text:
> Under **Untagged Bank Spend** (the section for [Untagged Spend](/projects/finance/cost-accounts/tag-untagged-spend/)), choose the
> **Bank journals** it lists (empty: every bank and cash journal), **List lines from** (empty: every year), whether it lists
> **Untagged Spend: vendor bills** and **Untagged Spend: journal entries** (both on), the **Salary journals** (empty: journals
> named Salary…), the **Leave out expense accounts** (never project costs, such as bank charges) and the
> **Department accounts** offered for department spend.

What happens next, add:
> - Moving **Block from** or **Warn from** changes the check at once for every posting from then on. Switching the check on with neither date blocks straight away.
> - **Department accounts** is also filled when finance clicks **Department Account** in Cost Accounts to Sort Out.

Good to know, add (calm):
> - The section for Untagged Spend is still titled **Untagged Bank Spend**, although it now also covers bills and journal entries.

Picture (appr-delivery-settings.yaml): add two blocks, e.g.
```yaml
  - heading: Cost accounts at posting
    n: <step>
  - fields:
      - [{label: Check cost accounts at posting, value: "☑"}, {label: Accounts without the check, value: ""}]
      - [{label: Warn from, value: 01/12/2026}, {label: Journals without the check, value: ""}]
      - [{label: Block from, value: 15/12/2026}, {label: Salary accounts, value: Salaries and wages}]
      - [{label: Today, value: {…badge}: Warning only}]
  - heading: Untagged Bank Spend
    n: <step>
  - fields:
      - [{label: Bank journals, value: "Every bank and cash journal"}, {label: Leave out expense accounts, value: Bank charges}]
      - [{label: List lines from, value: "Every year"}, {label: Department accounts, value: "Department A, Department B"}]
```
(Do not use real account codes; field `Today` is a badge field.)
docs-sync ids: field cost_lock_* on delivery.settings, `selection:delivery.settings.cost_lock_level`.

The menu path in step 1: **Accounting › Configuration › Budgets › Delivery Settings** (was Project Budgets) — W1/W8.

---

## 4. projects/how-to/delivery-pm/my-actions.mdx — "What you may see" table, add rows
| **Open orders without a cost account** | Purchase managers | **Open the list** (count shown; *Their spend counts against no budget until each line has a cost account.*) |
| **Bills without a cost account** | Delivery Finance, accounting managers | **Open the list** (count shown; *Posted vendor bills with expense lines on no project or department.*) |
Note: these are links with a count, not to-dos (models/cost_account_gaps.py ProjectMyActionsGaps). Link both to
[Find and tag orders and bills without a cost account](/projects/finance/cost-accounts/find-orders-and-bills-without-a-cost-account/).

---

## 5. Glossary — src/data/glossary/projects.yaml

Replace **Cost account** definition:
`The analytic account on a line that says who the money was spent for: a project's (it carries the project code) or a department's. An order, bill, expense or bank line counts against a budget only when it carries one.`
see: `[projects/finance/cost-accounts/cost-accounts, projects/concepts/odoo-budget-and-cost-account]`

Replace **Department account** definition:
`A cost account marked as belonging to a department rather than a project. It gets no project code, stays off Cost Accounts to Sort Out, and is listed in Accounting › Configuration › Budgets › Department Accounts.`
see: `[projects/finance/cost-accounts/cost-accounts, projects/how-to/approvers/sort-out-cost-accounts]`

Replace **Cost Accounts to Sort Out** definition:
`The list of cost accounts that belong to no project and are not department accounts, biggest spend this year first, with a suggested tender and project. Each is linked to a project, given a new link-only project, marked as a department account or archived.`

**Budget Available** (W1 may handle): it was removed; suggest adding `Budget Available` as an alias of a new term **Project button** (below) and deleting the old term.

New terms (module: projects):
```yaml
- term: Untagged Spend
  aliases: [Untagged Bank Spend]
  definition: The screen that lists posted bank, petty-cash, bill and journal lines with no cost account, suggests the project or department each belongs to, and tags them.
  module: projects
  see: [projects/finance/cost-accounts/tag-untagged-spend]
- term: Spend tagger
  definition: A role for staff who tag untagged spend to any project or department in Budgets › Untagged Spend, without accounting rights.
  module: projects
  see: [projects/finance/cost-accounts/tag-untagged-spend]
- term: Cost Account Gaps
  definition: One screen for purchase orders and vendor bills with lines without a cost account, in six tiles, with a suggested cost account for each document.
  module: projects
  see: [projects/finance/cost-accounts/find-orders-and-bills-without-a-cost-account]
- term: Cost accounts at posting
  aliases: [cost account check]
  definition: The check that expense lines sit wholly on a project or department cost account before they are posted, reconciled, approved or confirmed. It warns first, then blocks, from the dates in Delivery Settings.
  module: projects
  see: [projects/finance/cost-accounts/cost-accounts-at-posting]
- term: Post without a cost account
  definition: A role, held by nobody until a system administrator gives it, that lets finance post a document without a cost account by giving a reason. Such documents are listed under Posted without a cost account.
  module: projects
  see: [projects/finance/cost-accounts/post-without-a-cost-account]
- term: Customer Mismatches
  definition: The list of projects whose cost account names another customer, or none. Use project's customer puts the project's customer on the account.
  module: projects
  see: [projects/finance/cost-accounts/fix-customer-mismatches]
- term: Link-only project
  definition: A project created from an old job's cost account in Cost Accounts to Sort Out. It has a project code and the cost account, so its costs count as project spend, but it is not a delivery project.
  module: projects
  see: [projects/how-to/approvers/sort-out-cost-accounts]
- term: Short names
  definition: How staff write a customer in statement labels, set on the customer form. Untagged Spend uses them to suggest the customer's projects.
  module: projects
  see: [projects/finance/cost-accounts/tag-untagged-spend]
- term: Project button
  aliases: [Budget Available]
  definition: The smart button on a purchase order or vendor bill that shows the project it is for (its code, or the number of projects) and opens it. On an order for a tracked delivery project it also shows what is left of the budget.
  module: projects
  see: [projects/concepts/odoo-budget-and-cost-account]
```
If W3 has not defined them (check first; one definition only):
```yaml
- term: Contract sum
  definition: What a project's payment schedule is based on - the VAT-included total of the confirmed sales orders assigned to the project, or its planned share of the tender until it has orders. Set on the tender with Split across Projects.
  module: projects
  see: [projects/finance/cost-accounts/split-a-tender-across-projects]
- term: Tender value
  aliases: [Contract value]
  definition: On a delivery project, the tender's expected revenue in the tender's currency. Shown beside the project's own Contract sum.
  module: projects
  see: [projects/concepts/delivery-projects]
```

---

## 6. Fields — src/data/fields/projects.yaml

**Delivery project, Delivery tab**: replace the **Contract value** entry with
`{label: Tender value, meaning: "The tender's Expected Revenue, in the tender's currency. Was called Contract value.", where: Tender}`
and add `{label: Contract sum, meaning: "VAT-included total of the confirmed sales orders assigned to this project, or its planned share of the tender. Read-only; set with Split across Projects on the tender.", where: Tender}`.
Also the **Approved completion date** entry (W4 may own the wording): "Set by the first approved schedule, then moved only by approved schedule changes."

**Delivery Settings**: `where:` → `Project › Delivery › Setup › Delivery Settings (or Accounting › Configuration › Budgets › Delivery Settings)`; add
```yaml
      - {label: Check cost accounts at posting, meaning: "Expense lines need a project or department cost account before they are posted, reconciled, approved or confirmed.", where: Cost accounts at posting}
      - {label: Warn from, meaning: "From this day a posting without a cost account goes through with a warning.", where: Cost accounts at posting}
      - {label: Block from, meaning: "From this day it is stopped. Two weeks after Warn from unless finance sets another day.", where: Cost accounts at posting}
      - {label: Today, meaning: "Off, Warning only or Blocking.", where: Cost accounts at posting}
      - {label: Accounts without the check, meaning: "Expense accounts that never need a cost account.", where: Cost accounts at posting}
      - {label: Journals without the check, meaning: "Journals whose entries never need a cost account. Exchange differences and cash basis entries are always exempt.", where: Cost accounts at posting}
      - {label: Salary accounts, meaning: "Lines on these accounts in a journal entry can be shared across departments with Split by Department.", where: Cost accounts at posting}
      - {label: Bank journals, meaning: "Statements whose expense lines Untagged Spend lists. Empty: every bank and cash journal.", where: Untagged Bank Spend}
      - {label: List lines from, meaning: "Untagged Spend lists lines from this date. Empty: every year.", where: Untagged Bank Spend}
      - {label: "Untagged Spend: vendor bills", meaning: "Also list vendor bill lines without a cost account.", where: Untagged Bank Spend}
      - {label: "Untagged Spend: journal entries", meaning: "Also list other journal entries, such as salaries and accruals (not exchange differences).", where: Untagged Bank Spend}
      - {label: Salary journals, meaning: "Entries in these journals can be split by department with Split salaries. Empty: journals named Salary...", where: Untagged Bank Spend}
      - {label: Leave out expense accounts, meaning: "Never project costs, such as bank charges.", where: Untagged Bank Spend}
      - {label: Department accounts, meaning: "Cost accounts offered for spend that belongs to a department rather than a project.", where: Untagged Bank Spend}
```

**Link to Won Tender window**: add
`{label: All customers, meaning: "Also list other customers' projects, tenders and cost accounts. Without it the lists show the customer's own (branches and contacts included) and those with no customer.", where: "Beside Existing project"}`

**Link Projects to Tenders**: `where:` → `"Project › Delivery › Setup › Link Projects to Tenders, or Accounting › Budgets › Projects › Link Projects to Tenders"`; **Match** meaning add: "…or, when the customer has none, another customer's won tender with a very similar title (Possible)."; **Why** meaning: "Why the tender is suggested: the tender number was found, a won tender for the same customer, or a similar title (other customer, or no customer)."

New screens:
```yaml
  - name: Cost Accounts to Sort Out
    where: Accounting › Budgets › Cost accounts › Cost Accounts to Sort Out (or Project › Delivery › Setup)
    fields:
      - {label: Spent this year, meaning: "Posted expenses on the account since 1 January, refreshed when the list opens. The list is sorted by it.", where: Column}
      - {label: "Spent, all years", meaning: "Posted expenses on the account, all years.", where: Column}
      - {label: Last used, meaning: "Date of the latest cost on the account.", where: Column}
      - {label: Suggested tender, meaning: "The won tender the account most likely belongs to.", where: Column}
      - {label: Suggested project, meaning: "An existing project without a cost account that the account most likely belongs to.", where: Column}
      - {label: Why, meaning: "Why the tender or project is suggested.", where: Column}
  - name: Cost Account Gaps
    where: Accounting › Budgets › Cost accounts › Cost Account Gaps (or Purchase › Reporting)
    fields:
      - {label: "Orders · to bill, Orders · fully billed, RFQs", meaning: "Purchase orders with lines without a cost account: confirmed with something still to bill, confirmed and fully billed, or not yet confirmed. Count and amount in company currency.", where: Tiles}
      - {label: "Bills · from an order, Bills · no order, Bills · fixed assets", meaning: "Posted vendor bills with untagged expense lines, by whether they came from an order, and bills with untagged fixed asset lines.", where: Tiles}
      - {label: Without a cost account, meaning: "Subtotal of the document's lines without a cost account.", where: Column}
      - {label: Suggestion, meaning: "Up to three cost accounts, Certain, Likely or Possible (Dept for a department), with the reasons in the side panel.", where: Column}
  - name: Untagged Spend
    where: Accounting › Budgets › Spend › Untagged Spend; Project › Delivery › Projects › Untagged Spend; Budgets › Untagged Spend
    fields:
      - {label: Untagged lines, meaning: "Posted expense lines with no cost account in the current filters.", where: Top}
      - {label: With a suggestion, meaning: "How many of them have at least one suggestion.", where: Top}
      - {label: Certain, meaning: "How many have a Certain top suggestion: the project code or tender number in the label, or the order behind a bill line has the cost account.", where: Top}
      - {label: Source, meaning: "All, Bank, Bills or Entries.", where: Filters}
      - {label: Expenses, meaning: "Possible project costs (leaves out the accounts finance excludes), All expenses, or Left-out accounts only.", where: Filters}
  - name: Orders and bills without a cost account
    where: Accounting › Budgets › Cost accounts (or Purchase › Reporting)
    fields:
      - {label: Lines, meaning: "Lines without a cost account on the order or bill.", where: Column}
      - {label: Without a cost account, meaning: "Their subtotal before VAT.", where: Column}
      - {label: To bill, meaning: "An untagged order line still has something to bill.", where: Orders column}
      - {label: Order has one, meaning: "An untagged bill line comes from an order line that has a cost account: Copy cost account from order fills it.", where: Bills column}
  - name: Customer Mismatches
    where: Accounting › Budgets › Cost accounts › Customer Mismatches (or Project › Delivery › Setup)
    fields:
      - {label: Mismatch, meaning: "Account has no customer, or Different customer.", where: Column}
      - {label: Projects on this account, meaning: "How many projects use the cost account. Above 1, change the customer on the account itself.", where: Column}
  - name: Post without a cost account window
    where: Post with a reason, on the cost account check's message
    fields:
      - {label: Documents, meaning: "The documents to post.", where: Window}
      - {label: Reason, meaning: "Why they are posted without a cost account. Shown in a banner on each and listed under Posted without a cost account.", where: Window}
  - name: Departments and cost accounts
    where: Accounting › Budgets › Cost accounts › Departments and cost accounts (or the department form)
    fields:
      - {label: Cost account, meaning: "The department cost account the department's salaries and expense claims go to. Empty: the parent department's.", where: Column}
      - {label: Cost account used, meaning: "Its own cost account, or the nearest parent department's.", where: Column}
  - name: Split across Projects
    where: Split across Projects on a tender (or on a project's Payment Schedule tab)
    fields:
      - {label: Project, meaning: "On the Orders tab: the project of the tender each confirmed sales order goes to.", where: Orders tab}
      - {label: Different project, meaning: "On Split out lines: only for a line that goes to another project than its order.", where: Split out lines tab}
      - {label: Planned share as, meaning: "% of tender or Amount: the project's share used until orders are assigned to it.", where: Planned shares tab}
      - {label: Contract sum now, meaning: "The project's contract sum today; After Apply shows it after the change.", where: Planned shares tab and summary}
      - {label: From, meaning: "Assigned orders, Planned share, Kept from before the split, or Not set.", where: Planned shares tab and summary}
  - name: Unlink Cost Account window
    where: Unlink Cost Account on a project
    fields:
      - {label: Order lines with this account, meaning: "Purchase order lines (not cancelled) that still carry the account; they keep it.", where: Window}
      - {label: Bill lines with this account, meaning: "Vendor bill lines (not cancelled) that still carry the account; they keep it.", where: Window}
      - {label: Reason, meaning: "Why the account is unlinked; recorded on the project and the account.", where: Window}
```

---

## 7. States — src/data/states/projects.yaml (optional; not a document workflow)
If W8 wants the posting check in the states reference:
```yaml
# ── Cost account check at posting ──────────────────────────────────────
- module: projects
  workflow: "Cost accounts at posting"
  link: "/projects/finance/cost-accounts/cost-accounts-at-posting/"
  state: "Off"
  meaning: "No check: documents post without a cost account."
  next: "Warning only (Warn from reached); Blocking (Block from reached, or switched on with no dates)"
  who: "Delivery Finance, in Delivery Settings"
- module: projects
  workflow: "Cost accounts at posting"
  link: "/projects/finance/cost-accounts/cost-accounts-at-posting/"
  state: "Warning only"
  meaning: "Documents with expense lines on no project or department go through; the person gets a Cost account missing pop-up and a note goes on the document."
  next: "Blocking (Block from reached)"
  who: "Delivery Finance, in Delivery Settings"
- module: projects
  workflow: "Cost accounts at posting"
  link: "/projects/finance/cost-accounts/cost-accounts-at-posting/"
  state: "Blocking"
  meaning: "Such documents are stopped until their lines have a cost account, unless a holder of Post without a cost account posts them with a reason."
  next: "Off (check switched off)"
  who: "Delivery Finance, in Delivery Settings"
```

---

## 8. Roles paths

**roles/finance-and-accounts.mdx** (Project Delivery list): rename item 11 to
`[Set the cost account on order lines and bills](/projects/how-to/approvers/assign-cost-accounts/)` and insert, after
"The accounting budget and the cost account":
- `[Cost accounts: where every expense belongs](/projects/finance/cost-accounts/cost-accounts/)`
- `[Cost accounts at posting](/projects/finance/cost-accounts/cost-accounts-at-posting/)`
and after "Sort out cost accounts with no project":
- `[Find and tag orders and bills without a cost account](/projects/finance/cost-accounts/find-orders-and-bills-without-a-cost-account/)`
- `[Tag untagged spend](/projects/finance/cost-accounts/tag-untagged-spend/)`
- `[Split salaries by department](/projects/finance/cost-accounts/split-salaries-by-department/)`
- `[Post without a cost account](/projects/finance/cost-accounts/post-without-a-cost-account/)`
- `[Fix customer mismatches](/projects/finance/cost-accounts/fix-customer-mismatches/)`
- `[Unlink a cost account from a project](/projects/finance/cost-accounts/unlink-a-cost-account/)`
- `[Split a tender across its projects](/projects/finance/cost-accounts/split-a-tender-across-projects/)`

**roles/delivery.mdx**: for project managers add `[Tag untagged spend](/projects/finance/cost-accounts/tag-untagged-spend/)`
(their own projects' lines); for the Head of Delivery add Tag untagged spend, Fix customer mismatches, Unlink a cost account,
Split a tender across its projects.

**roles/hr.mdx**: add `[Split salaries by department](/projects/finance/cost-accounts/split-salaries-by-department/)` (HR managers set each department's cost account).

New role paths once ids exist: spend tagger → Cost accounts concept + Tag untagged spend; purchasing → Find and tag orders and bills,
Set the cost account on order lines and bills, Check a purchase order against the budget.

---

## 9. New role ids wanted (src/data/site.ts / roles.yaml)
- `purchasing` — "Purchasing" (purchase users and managers): used for Find and tag orders and bills, Assign Cost Accounts. W2 pages used `finance`/`delivery-finance` meanwhile.
- `spend-tagger` — "Spend tagger": Tag untagged spend. Used `finance` meanwhile.
- `head-of-department` — heads of department (Budgets app; W1 likely wants it too): Tag untagged spend. Used nothing extra meanwhile.
- `billing` could fold into `finance` (no new id needed).
Pages to add the ids to once they exist: tag-untagged-spend (spend-tagger, head-of-department), find-orders-and-bills-without-a-cost-account (purchasing), assign-cost-accounts (purchasing), cost-accounts concept (purchasing, spend-tagger).

---

## 10. What's new (whats-new.mdx) — lines for the 13 Dec 2026 entry
**For finance:**
- Everything about expenses with no home is in one place, **Accounting › Budgets › Cost accounts**. See [Cost accounts: where every expense belongs](/projects/finance/cost-accounts/cost-accounts/).
- **Cost Account Gaps** shows orders and bills without a cost account in six tiles with a suggested account each; **Orders without a cost account** and **Bills without a cost account** replace *Open Orders Without a Cost Account*, with **Copy cost account from order** for bills. See [Find and tag orders and bills without a cost account](/projects/finance/cost-accounts/find-orders-and-bills-without-a-cost-account/).
- Expense lines must be on a project or department cost account before they are posted, reconciled, approved or confirmed: first a warning, then a block, from the dates in Delivery Settings. Finance staff with the new **Post without a cost account** role can post with a reason. See [Cost accounts at posting](/projects/finance/cost-accounts/cost-accounts-at-posting/) and [Post without a cost account](/projects/finance/cost-accounts/post-without-a-cost-account/).
- **Untagged Spend** (was Untagged Bank Spend) now covers bills and journal entries, learns from tagged lines every night, splits salaries by department, and its suggestions also appear as **Project** in the bank reconciliation window. See [Tag untagged spend](/projects/finance/cost-accounts/tag-untagged-spend/).
- **Split by Department** shares a draft salary entry across department cost accounts. See [Split salaries by department](/projects/finance/cost-accounts/split-salaries-by-department/).
- **Cost Accounts to Sort Out** shows this year's spend and a suggested tender and project, and can **Create Project** for an old job. See [Sort out cost accounts with no project](/projects/how-to/approvers/sort-out-cost-accounts/).
- **Unlink Cost Account** takes a wrongly linked account off a project. See [Unlink a cost account from a project](/projects/finance/cost-accounts/unlink-a-cost-account/).
- **Customer Mismatches** lists projects whose cost account names another customer. See [Fix customer mismatches](/projects/finance/cost-accounts/fix-customer-mismatches/).
- **Assign Cost Accounts** now works on bills, fills bill lines from tagged orders, and lists the tender's own accounts first. See [Set the cost account on order lines and bills](/projects/how-to/approvers/assign-cost-accounts/).
- A tender delivered as several projects gets a **Contract sum** per project with **Split across Projects**. See [Split a tender across its projects](/projects/finance/cost-accounts/split-a-tender-across-projects/).

**For purchasing:**
- The RFQ dashboard has a **No cost account** row; Purchase › Reporting has **Cost Account Gaps**. The **Project** button replaces **Budget Available** on purchase orders.

**For project managers and the Head of Delivery:**
- **Open Delivery Project** and **Link to Won Tender** list the customer's projects, tenders and cost accounts first; tick **All customers** for others. See [Open a delivery project from a won tender](/projects/how-to/delivery-pm/open-a-delivery-project/).
- Bills show a **Project** button, so you can see a bill's project. See [Find a bill's project](/projects/concepts/odoo-budget-and-cost-account/#find-a-bills-project).
- On the project, **Contract value** is now **Tender value**, next to the project's own **Contract sum**.

**Spend taggers and heads of department:** tag untagged spend in **Budgets › Untagged Spend**.

---

## 11. FAQ (projects/faq.mdx) — suggested entries
- `## Why can't I post this bill?` → "Its expense lines have no project or department cost account, and the check at posting is blocking. Click **Assign Cost Accounts** on the message. See [Cost accounts at posting](/projects/finance/cost-accounts/cost-accounts-at-posting/)."
- `## Which project is this bill for?` → "Use the **Project** button on the bill. See [Find a bill's project](/projects/concepts/odoo-budget-and-cost-account/#find-a-bills-project)."
- `## Where did Budget Available go?` → "It is now the **Project** button on the order." (W1 may write this.)

---

## 12. Finance landing page (finance/index.mdx) — Cost accounts and spend group
Order: concept `cost-accounts`, `cost-accounts-at-posting`; then how-tos `find-orders-and-bills-without-a-cost-account`,
`tag-untagged-spend`, `post-without-a-cost-account`, `split-salaries-by-department`, `fix-customer-mismatches`,
`unlink-a-cost-account`, `split-a-tender-across-projects`; plus existing pages kept at their URLs:
`projects/how-to/approvers/sort-out-cost-accounts`, `projects/how-to/approvers/assign-cost-accounts`,
`projects/how-to/approvers/tag-orders-to-a-project`, `projects/how-to/approvers/link-projects-to-tenders`,
`projects/concepts/odoo-budget-and-cost-account`, `projects/concepts/project-codes`.

---

## 13. Manifest page mappings (docs-manifest.json, module projects; prefix `tritel_project_delivery:`)
| Item id | Pages |
|---|---|
| menu:menu_acc_pb_cost_accounts | projects/finance/cost-accounts/cost-accounts, projects/menus |
| client_action:action_cost_gaps, menu:menu_acc_pb_cost_gaps, menu:menu_purchase_cost_gaps | projects/finance/cost-accounts/find-orders-and-bills-without-a-cost-account, projects/finance/cost-accounts/cost-accounts |
| menu:menu_acc_pb_orders_without_account, menu:menu_purchase_orders_without_account, menu:menu_acc_pb_bills_without_account, menu:menu_purchase_bills_without_account | projects/finance/cost-accounts/find-orders-and-bills-without-a-cost-account, projects/finance/cost-accounts/cost-accounts, projects/menus |
| field:purchase.order.gap_line_count, field:purchase.order.gap_amount, field:purchase.order.gap_to_bill | projects/finance/cost-accounts/find-orders-and-bills-without-a-cost-account |
| field:account.move.gap_line_count, field:account.move.gap_amount, field:account.move.gap_asset_count, field:account.move.gap_asset_amount, field:account.move.gap_order_tagged | projects/finance/cost-accounts/find-orders-and-bills-without-a-cost-account |
| wizard:bill.assign.cost.accounts, wizard:bill.assign.cost.accounts.split, view_ext:account.view_move_form:button:assign-cost-accounts | projects/how-to/approvers/assign-cost-accounts |
| model:delivery.customer.mismatch, selection:delivery.customer.mismatch.kind, menu:menu_acc_pb_customer_mismatches, menu:menu_delivery_customer_mismatches | projects/finance/cost-accounts/fix-customer-mismatches (menus also projects/menus) |
| client_action:action_bank_spend, menu:menu_delivery_bank_spend, menu:menu_acc_pb_bank_spend | projects/finance/cost-accounts/tag-untagged-spend, projects/menus |
| menu:menu_budgets_untagged_spend, group:group_spend_tagger, group:group_department_spend (if emitted) | projects/finance/cost-accounts/tag-untagged-spend, projects/who-can-do-what |
| model:delivery.spend.word, model:delivery.spend.habit, cron:ir_cron_bank_spend_learning, field:res.partner.tritel_short_names | projects/finance/cost-accounts/tag-untagged-spend |
| view_ext:account_accountant.view_bank_rec_widget_form:field:project, view_ext:account_accountant.view_bank_rec_widget_form:button:use, field:bank.rec.widget.spend_hint, field:bank.rec.widget.spend_account_id | projects/finance/cost-accounts/tag-untagged-spend |
| field:account.analytic.account.delivery_sort_spend_year, …delivery_sort_spend_total, …delivery_sort_tender_id, …delivery_sort_project_id, …delivery_sort_note | projects/how-to/approvers/sort-out-cost-accounts |
| view_ext:project.edit_project:button:unlink-cost-account | projects/finance/cost-accounts/unlink-a-cost-account |
| group:group_cost_lock_override | projects/finance/cost-accounts/post-without-a-cost-account, projects/finance/cost-accounts/cost-accounts-at-posting |
| selection:delivery.settings.cost_lock_level | projects/finance/cost-accounts/cost-accounts-at-posting, projects/how-to/approvers/delivery-settings |
| field:account.move.cost_lock_reason, field:account.move.cost_lock_override_uid, field:account.move.cost_lock_override_on, wizard:delivery.cost.lock.override | projects/finance/cost-accounts/post-without-a-cost-account |
| menu:menu_acc_pb_cost_lock_overrides, menu:menu_acc_pb_cost_lock_depreciation | projects/finance/cost-accounts/cost-accounts, projects/finance/cost-accounts/cost-accounts-at-posting |
| field:hr.department.delivery_cost_account_id, field:hr.department.delivery_cost_account_used_id, wizard:delivery.salary.split, wizard:delivery.salary.split.line, menu:menu_acc_pb_department_cost_accounts, view_ext:account.view_move_form:button:split-by-department | projects/finance/cost-accounts/split-salaries-by-department |
| field:sale.order.delivery_project_id, field:sale.order.delivery_unassigned_amount, field:sale.order.line.delivery_project_id, field:project.project.contract_sum_note, field:project.project.contract_sum_previous, selection:project.project.contract_sum_source, selection:project.project.contract_plan_mode, wizard:delivery.tender.split, wizard:delivery.tender.split.order, wizard:delivery.tender.split.line, wizard:delivery.tender.split.project | projects/finance/cost-accounts/split-a-tender-across-projects (W3's payment pages may add themselves) |
| view_ext:project.view_project:field:contract-sum | projects/concepts/delivery-projects, projects/finance/cost-accounts/split-a-tender-across-projects |
| field:account.move.bill_project_ids and the bill/order **Project** buttons (whatever ids the extractor emits for bill_projects_views.xml) | projects/concepts/odoo-budget-and-cost-account |
| view_ext:purchase.purchase_order_form:button:budget-available | REMOVED: drop from the manifest (was on W1's check-an-order page) |
| field:tender.initial.delivery_live_count | technical, NO-OP (no page) |
Existing ids whose page lists should gain the new W2 pages: menu:menu_acc_pb_cost_accounts_to_sort and
menu:menu_delivery_cost_accounts_to_sort (+ projects/finance/cost-accounts/cost-accounts), wizard:delivery.cost.account.sort
(+ projects/finance/cost-accounts/unlink-a-cost-account), wizard:purchase.assign.cost.accounts (+ find-orders-and-bills…).

---

## 14. Behaviours for the developers (described calmly on the pages; listed here for the lead)
1. Salary messages point to old menus: the Split by Department window says *Accounting › Project Budgets › Cost accounts › Departments and cost accounts*; its error says *Employees › Configuration › Departments*; Untagged Spend's Split salaries says *Budgets › Setup › Department Accounts* (that menu is deactivated; it is now Accounting › Configuration › Budgets › Department Accounts).
2. **Departments and cost accounts** is granted to HR managers, but its parent **Cost accounts** opens only to Delivery Finance and accounting managers, so HR managers never see it. Same for **Bills without a cost account** under Purchase › Reporting for billing users (Reporting is for purchase managers).
3. Two different HR department → cost account mappings: `hr.department.delivery_cost_account_id` (Split by Department, expense claims) and `account.analytic.account.hr_department_ids` (Untagged Spend Split salaries, Cost Account Gaps "works in" suggestions). They can disagree. Split by Department uses open **and closed** contracts' wages; Split salaries uses payslips first, then open contracts.
4. Delivery Settings section and the cron are still named **Untagged Bank Spend**.
5. **Customer Mismatches** and **Posted without a cost account** both have sequence 50.
6. **Action › Create link-only projects** is bound to every analytic account list view (not only Cost Accounts to Sort Out).
7. Expense report approval is checked only in the block stage (no warning in the warning stage).
8. Unlink Cost Account is blocked by any delivery budget **Waiting for approval** or **Approved**, whether or not its lines use the account, while the message says its lines are on this account. An approved budget stays approved until superseded, so most tracked projects can never be unlinked.
9. Use project's customer silently skips accounts whose customer belongs to another company; the row stays and the success message counts only changed accounts.
10. Link Projects to Tenders suggests other-customer tenders (Similar title; other customer), but the **Link…** window then refuses them until **All customers** is ticked; the bulk **Link to Suggested Tender** links them without that check.
11. Post with a reason is not offered in bank reconciliation or on purchase orders (by design?) — reconciliation in the block stage has no override at all.
12. Confirming a PO in the warning stage shows only the gaps message (missing lines), not the cost-lock text; lines on an account that is on no project/department pass silently in that stage.
13. Cost Account Gaps' per-kind access error reads *Cost Account Gaps: orders are for finance and purchasing managers.* / *…bills are for finance and billing users.*

## 15. Discovery report vs code (corrections)
- A: other customers' projects in Open Delivery Project are labelled "<name> · <customer name>", not "· Other customer".
- C: "only Finance and spend taggers split or accept all" — "Finance" here means Delivery Finance, the Head of Delivery and accounting managers (FINANCE_GROUPS). Split salaries and Learn from tagged lines are for those three only (not spend taggers).
- J: in the block stage, holders of Post without a cost account get **Post with a reason** *instead of* **Assign Cost Accounts** on bills; purchase orders and reconciliation never get the override.
- K: Split by Department shares by contracts in state open or close overlapping the month.
- G: besides the general error there are per-kind errors (item 13 above).
- Departments and cost accounts is in the Cost accounts section (sequence 70), groups Delivery Finance + HR managers.
