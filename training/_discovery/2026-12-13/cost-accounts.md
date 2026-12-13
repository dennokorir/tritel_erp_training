# Discovery 13 Dec 2026: cost accounts, spend and linking (tritel_project_delivery, bba3de2..ce84633)

Written by the lead from the discovery agent's report. Code read at origin/16.0 (ce84633).

## Menu move (16.0.1.32.0, shared with the budgets area)
**Accounting › Project Budgets** is now **Accounting › Budgets**; its **Tracking** section is now **Projects**;
**Accounting › Configuration › Project Budgets** → **… › Budgets**. Finance works in Accounting. A new **Budgets** app
(root menu_budgets_root) is for heads of department, Company Spend viewers, the Head of Delivery, Gap owners and spend
taggers — Delivery Finance does not see it.
New section **Accounting › Budgets › Cost accounts** (Delivery Finance, accounting managers): Cost Account Gaps · Orders
without a cost account · Bills without a cost account · Orders vs Bills · Cost Accounts to Sort Out (moved from Tracking)
· Customer Mismatches and Posted without a cost account (both sequence 50) · Depreciation waiting for a cost account ·
Departments and cost accounts. **Link Projects to Tenders** stays under **Accounting › Budgets › Projects**.

## A. Project button on bills and orders (16.0.1.20.0, 16.0.1.21.1)
- Vendor bills/refunds: **Project** stat button (project users): projects whose cost account is on the lines; a line with
  no cost account falls back to the delivery project of its order's tender (subtitle **Project (via order)**); a code for
  one project, "N projects" otherwise; only projects the user may open. Bill list **Projects** column; search **Project**
  (name or code), filters **Has a project** / **No project**; bill lines optional **Projects**; Orders vs Bills **Project**.
- Purchase order: one **Project** button replaces **Budget Available** (REMOVED id
  view_ext:purchase.purchase_order_form:button:budget-available) and the old project count: "Left N" / "N over" for a
  tracked delivery project, "N" **Projects** for several; red when a project is over budget or the order goes over the
  delivery plan.
- Over-plan banner: confirmed *"This order's unbilled amount is over the delivery plan."*; RFQ *"Over the delivery plan.
  You can still confirm; the project manager will be told."*; lines *"P · C: this order adds X; Y was left in the plan
  (over by Z)."* / *"…the category was already over by…"* / *"…nothing was left in the plan…"*; silent for fully billed
  or zero orders.
- Open Delivery Project › Existing project: tender customer's projects (incl. branches/contacts) and projects with no
  customer, labelled *"(no customer)"* / "· Other customer"; projects linked to another tender hidden; **All customers**
  box; check *"%(project)s is for %(theirs)s, not %(customer)s. Tick All customers to link it anyway."*

## B. Customer-aware linking (16.0.1.25.0)
- Link to Won Tender from a project: the customer's won tenders first, then no-customer tenders; others with **All
  customers**. Cost account list: customer's accounts, then no-customer, used-by-another last *"(used by P26-0xx)"*;
  *"Cost account %(account)s is for %(theirs)s, not %(customer)s. Tick All customers to use it anyway."*
- Link Projects to Tenders: with no same-customer match a close title match elsewhere: *"Similar title; other customer:
  X"*, *"…the project has no customer"*, *"…the tender has no customer"*; Certain may carry *" · other customer: X"*.
- Customer sync: when a project's customer or cost account changes, the account takes the project's customer (not for
  shared accounts or another company's customer); log *"Customer set to X to match project Y."*
- **Customer Mismatches** (Accounting › Budgets › Cost accounts; Project › Delivery › Setup for Head/Finance): Code,
  Project, Project's customer, Cost account, Cost account's customer, **Mismatch** (Account has no customer / Different
  customer), Projects on this account; buttons **Use project's customer** (not for shared), **Project**, **Account**;
  filters Account has no customer, Different customer, Shared accounts; group by Mismatch / Project's customer;
  *"%s cost account(s) now carry the project's customer."*; shared: *"%s is used by %s projects; change it on the cost
  account itself, or give each project its own account."*; empty *"Every project's cost account names the project's
  customer"*. Ids model:delivery.customer.mismatch, selection:delivery.customer.mismatch.kind,
  menu:menu_delivery_customer_mismatches, menu:menu_acc_pb_customer_mismatches.

## C. Untagged Spend (16.0.1.26.0, renamed 16.0.1.31.0)
- Menus: **Project › Delivery › Projects › Untagged Spend** (PM, Finance, Head); **Accounting › Budgets › Spend ›
  Untagged Spend** (Finance, accounting managers); **Budgets › Untagged Spend** (spend taggers, heads of department, Head
  of Delivery).
- Posted expense lines with no cost account from bank statements (bills and journal entries when Delivery Settings turn
  them on). Suggestions **Certain** (project code or tender number in the label, or the order line behind the bill has a
  cost account), **Likely** (customer short name, learned words or habits), **Possible**; each with a reason (*"The
  project code %s is in the label"*, *"%s is the short name of %s"*).
- Screen: KPIs Untagged lines, With a suggestion, Certain; strength filter Any / Certain / Likely / Possible / None;
  **Tag**, **Tag selected to their top suggestion**, **Split by %**, **Accept all Certain (n)**, **Learn from tagged
  lines**, **Split salaries**, **Open entry / Show entry**; note *"Tagging puts the cost account on the posted line.
  Budget Tracking and Budget Overview count it straight away…"*.
- Finance, Head of Delivery, accounting managers and spend taggers see and tag all; PMs only lines suggested for their
  projects; heads of department only their departments; only Finance and spend taggers split or accept all.
- Messages: *"Untagged Spend is for finance, spend taggers, the Head of Delivery, project managers and heads of
  department."* · *"Choose a project or a department account."* · *"A split must add up to 100% (it adds up to %s%)."* ·
  *"Only finance and spend taggers split a line between cost accounts."* · *"You cannot tag spend to that cost account."* ·
  *"Those lines are already tagged or out of reach."* · *"Only finance and spend taggers accept all Certain suggestions at
  once."* · *"Only finance rebuilds what the suggestions learned."*; chatter *"Cost account set to X on N line(s) from
  Untagged Spend by Y."*
- Customer form: **Short names** (companies). Delivery Settings section still titled **Untagged Bank Spend**: Bank
  journals, List lines from, Leave out expense accounts, Department accounts (+16.0.1.31.0). Cron "Untagged Bank Spend:
  learn from tagged lines" 02:30.
- Ids: client_action:action_bank_spend, menu:menu_delivery_bank_spend, menu:menu_acc_pb_bank_spend,
  model:delivery.spend.word, model:delivery.spend.habit (technical), field:res.partner.tritel_short_names,
  cron:ir_cron_bank_spend_learning.

## D. Bank reconciliation suggestions (16.0.1.27.0)
**Project** picker beside the cost split (analytic users): suggestions first ("Certain · …" / "Likely · …" / "Department
· …"); picking sets 100% on that account; a **Suggested** line with **Use**; a Certain suggestion fills an empty split;
nothing booked until **Validate**; PMs see only their projects. Ids
view_ext:account_accountant.view_bank_rec_widget_form:field:project, …:button:use, field:bank.rec.widget.spend_hint,
…spend_account_id.

## E. Sort out old job cost accounts (16.0.1.28.0) and Unlink (16.0.1.37.0)
- Cost Accounts to Sort Out refreshes on open; new columns **Spent this year** (totalled, default sort), **Spent, all
  years**, **Last used**, **Suggested tender**, **Suggested project**, **Why** (*"Tender number %s is in the cost account
  name"*, *"Won tender of the same customer with a similar title (n%)"*, *"Very similar tender title (n%); other customer:
  X"*, *"Project with the same customer and a similar name"*); filters Spent this year, Tender found, No suggestion, No
  customer.
- **Create Project** (no suggested project): Project name, Customer, Tender (won only), Suggestion, Project manager;
  *"Creates a link-only project for this old job: it gets a project code and this cost account, and its costs count as
  project spend. It stays out of delivery tracking…"*; *"%s created; %s now counts as its cost account."*; log *"Created
  from cost account X in Cost Accounts to Sort Out."* Bulk **Action › Create link-only projects** (Finance, Head,
  accounting managers): *"%s project(s) created and linked to their tender."* + *" %s skipped (already linked, or no
  suggested tender: use Create Project on those)."* Link to Project pre-selects the suggestion; Department Account also
  adds it to Untagged Spend's department list.
- **Unlink Cost Account** (project header; Finance, Head, accounting managers): account, Cost lines, Total, Last used,
  Project, Order lines / Bill lines with this account, **Reason**, **Unlink**; warning *"The project loses this cost
  account and its code comes off the account. Its costs no longer count towards the project, and its tracking figures are
  recounted now. Orders and bills keep the account: use Assign Cost Accounts on any that belong to another project. The
  account goes back on Cost Accounts to Sort Out."*; blocked *"%(project)s has a delivery budget that is %(state)s, and
  its budget lines are on this cost account. Withdraw or revise the budget first."*; *"%s has no cost account."*, *"Give
  the reason for unlinking the cost account."*, *"%(account)s is no longer the cost account of %(project)s."*; success
  *"%(account)s is no longer the cost account of %(project)s. It is back on Cost Accounts to Sort Out."* Any cost-account
  change now takes the code off the old account and recounts tracking.
- Ids: field:account.analytic.account.delivery_sort_spend_year, …_total, …_tender_id, …_project_id, …_note;
  view_ext:project.edit_project:button:unlink-cost-account.

## F. Orders and bills without a cost account (16.0.1.34.0)
- **Orders without a cost account** (Accounting › Budgets › Cost accounts; Purchase › Reporting for purchase managers;
  replaces "Open Orders Without a Cost Account"): filters To bill (default), Fully billed, RFQs, With a tender; group by
  Vendor / Purchaser / Tender / Month; columns incl. Lines, Without a cost account, To bill.
- **Bills without a cost account** (Accounting; Purchase › Reporting for billing users): filters Expense lines, Fixed
  assets, From an order, Order has a cost account, No order, Posted, Draft; bulk **Action › Copy cost account from
  order**: *"Cost account copied from the order on N line(s) in M bill(s)."* / *"No line without a cost account comes
  from an order line that has one."*
- Order banner *"N line(s) without a cost account. The spend will not count against any project or department budget.
  Use Action › Assign Cost Accounts or set the analytic distribution on the lines."*; confirming warns (chatter + pop-up)
  *"Confirmed with N line(s) without a cost account. Use Assign Cost Accounts so the spend counts against a project or
  department budget."*; **No cost account** filter = any line. Assign Cost Accounts (orders): **Also set it on bill lines
  from these order lines** (default on), *"N bill line(s) already posted from these order lines have no cost account."*
  My Actions links *"Open orders without a cost account"* (purchase managers), *"Bills without a cost account"* (Finance,
  accounting managers).
- Ids: menu:menu_acc_pb_bills_without_account, menu_purchase_bills_without_account, menu_acc_pb_orders_without_account,
  menu_purchase_orders_without_account; field:purchase.order.gap_line_count, gap_amount, gap_to_bill;
  field:account.move.gap_line_count, gap_amount, gap_asset_count, gap_asset_amount, gap_order_tagged;
  wizard:bill.assign.cost.accounts, bill.assign.cost.accounts.split; view_ext:account.view_move_form:button:assign-cost-accounts.

## G. Cost Account Gaps (16.0.1.35.0, 16.0.1.36.0) and RFQ tiles (16.0.1.36.0, 48.0, 51.1)
- Menus Accounting › Budgets › Cost accounts › Cost Account Gaps; Purchase › Reporting › Cost Account Gaps (purchase
  managers). Orders for Finance and purchasing managers, bills for Finance and billing users. Tiles Orders · to bill,
  Orders · fully billed, RFQs, Bills · from an order, Bills · no order, Bills · fixed assets (company currency, today's
  rate); **Mine**, search, **Accept all Certain (n)**, side panel, **Split by %**, **Budget impact**; reasons *"Tender %s
  has one delivery project"* (Certain), *"Its order %s has this cost account"*, *"%s of the other line(s) on this order go
  here"*, vendor habit, *"%s works in %s"*; tagging via Assign Cost Accounts; errors *"Cost Account Gaps is for finance,
  purchasing managers and billing users."*, *"That cost account is not a project or department account."*, *"Those
  documents have no line without a cost account left."* Ids client_action:action_cost_gaps,
  menu:menu_acc_pb_cost_gaps, menu_purchase_cost_gaps.
- RFQ dashboard (purchase managers, Finance): rows **No cost account** (To bill / Fully billed / RFQs, amber) and **My
  orders**; amount on hover; tiles filter in place (filters No cost account: to bill / fully billed / RFQs); the row
  label links to Cost Account Gaps.

## I. Ranked lookup in Assign Cost Accounts (16.0.1.49.0)
Orders and bills, main field and split rows: the tender's project accounts *"(this tender)"*, *"(suggested for this
tender)"*, *"(department)"*, the tender customer's accounts, the rest; **Search More…** unranked.

## J. Cost accounts at posting (16.0.1.53.0)
- Delivery Settings **"Cost accounts at posting"**: Check cost accounts at posting, Warn from, Block from (default Warn
  from + 14 days), Today (Off / Warning only / Blocking), Accounts without the check, Journals without the check; on with
  no dates blocks at once.
- Expense, direct cost, depreciation and fixed-asset lines must be 100% on active project or department accounts;
  checked at posting of bills, credit notes and entries, at reconciliation Validate, on purchase orders at Request
  Approval / Approvals requests / Confirm, at expense report approval (16.0.1.54.0); exempt exchange differences, cash
  basis, tax, balance-sheet lines.
- Message: *"%(doc)s can't %(verb)s yet."* / *"Heads-up: %(doc)s has spend without a cost account."* + *"N lines have no
  cost account:"* "• label · amount" (up to 8, then *"• …and N more"*, *" (only partly on a cost account)"*) + *"• "X"
  isn't linked to a project or a department yet. Pick another account, or ask finance to sort it out under Cost Accounts
  to Sort Out."* + *"Every expense must sit on a project or a department."* + *"From %s this will stop it."* Warning:
  posts, chatter note and sticky pop-up *"Cost account missing"*. Block: bills/orders get **Assign Cost Accounts** on the
  error; holders of hidden role **Post without a cost account** (nobody by default) get **Post with a reason**
  (Documents, **Reason**, **Post with reason**) → banner *"Posted without a cost account by X on D. Reason: …"*, listed
  under **Posted without a cost account**; errors *"Only finance staff with the "Post without a cost account" role can do
  this."*, *"Give the reason for posting without a cost account."* New list **Depreciation waiting for a cost account**.
  Gap Closure gets a "Posted without a cost account (finance override)" gap.
- Ids: group:group_cost_lock_override, selection:delivery.settings.cost_lock_level, field:account.move.cost_lock_reason,
  …_override_uid, …_override_on, wizard:delivery.cost.lock.override, menu:menu_acc_pb_cost_lock_overrides,
  menu_acc_pb_cost_lock_depreciation.

## K. Salaries and expense claims (16.0.1.54.0)
HR department **Cost account** / **Cost account used** (falls back to parent); list **Accounting › Budgets › Cost
accounts › Departments and cost accounts** (Finance, HR managers; inline); settings **Salary accounts**; **Split by
Department** on a draft entry with salary lines without a cost account (share by wages of contracts running in the
entry's month; **Apply split**); errors *"Only a draft entry can be split by department."*, *"This entry has no salary
line without a cost account."*, *"No running contracts in %s to share the salaries by."* + unmapped-departments message;
posting error adds *"Salary lines: click Split by Department to share them by each department's payroll."*; expense
claims start on the employee's department account. Ids field:hr.department.delivery_cost_account_id, …_used_id,
wizard:delivery.salary.split, delivery.salary.split.line, menu:menu_acc_pb_department_cost_accounts,
view_ext:account.view_move_form:button:split-by-department.

## L. Contract sums across several projects (16.0.1.63.0–65.0)
Sales order **Delivery project** (+ optional line column), editable only by Finance, Head of Delivery, accounting managers
(*"Only finance or the Head of Delivery assign sales orders to delivery projects."*); tender **Split across Projects**
(PMs read-only): tabs Orders, Split out lines, Planned shares (**Planned share as** % of tender / Amount), After Apply
summary, **Apply**; errors *"The planned shares of the projects add up to %.1f%%. Make them 100%%, or clear them."*,
*"The tender has no expected revenue, so a %% share has nothing to apply to. Use amounts."*. Project: old field relabelled
**Tender value**, new **Contract sum** (read-only: *"The contract sum comes from the orders assigned to the project and its
planned share: change those on the tender (Split across Projects)."*); lists Contract sum column, filters Has a contract
sum, Contract sum not set, Contract sum changed on a confirmed schedule; group by Contract sum from. Upgrade kept
hand-set sums until Finance splits the tender. 16.0.1.64.0: Start from Sales Order and invoice suggestions use each
project's own orders. Ids field:sale.order.delivery_project_id, delivery_unassigned_amount,
sale.order.line.delivery_project_id, project.project.contract_sum_note, contract_sum_previous,
selection:contract_sum_source, contract_plan_mode, wizard:delivery.tender.split (+ .order/.line/.project),
view_ext:project.view_project:field:contract-sum. NO-OP: field:tender.initial.delivery_live_count (technical).

## Suggested pages (agent)
NEW how-tos: …/approvers/fix-customer-mismatches, …/approvers/tag-untagged-spend (+ section "When you reconcile"),
…/approvers/unlink-a-cost-account, …/approvers/find-orders-and-bills-without-a-cost-account (Cost Account Gaps + both
lists + RFQ tiles), …/approvers/post-without-a-cost-account, …/approvers/split-salaries-by-department,
…/approvers/split-a-tender-across-projects; NEW concept projects/concepts/cost-accounts-at-posting. UPDATE menus,
who-can-do-what, sort-out-cost-accounts (+appr-sort-cost-accounts), link-projects-to-tenders, assign-cost-accounts
(+appr-assign-cost-accounts), check-an-order-against-the-budget (+appr-order-budget: Project button replaces Budget
Available), concepts/budget-tracking, reports/project-at-a-glance, workflows/budget-status, open-a-delivery-project and
link-an-existing-project (+pm-open-project, pm-link-project), odoo-budget-and-cost-account (section "Find a bill's
project"), concepts/project-codes, delivery-settings (+appr-delivery-settings), tag-orders-to-a-project,
delivery-pm/my-actions, roles/finance-and-accounts, matrix-menus, matrix-closeout-setup.
Placement (agent): a new Finance › Budgets and cost accounts group (folder projects/how-to/finance/), or a "Cost accounts"
sidebar group inside Projects.

## Questions (agent)
1. Salary split banner says *"Set one in Accounting › Project Budgets › Cost accounts › Departments and cost accounts"*
   (menu is Accounting › Budgets › Cost accounts); error says *"Set one under Employees › Configuration › Departments"*.
2. **Departments and cost accounts** is granted to hr.group_hr_manager but its parent Cost accounts allows only Finance and
   accounting managers; same for Bills without a cost account under Purchase › Reporting for billing users.
3. Delivery Settings section still titled **Untagged Bank Spend**.
4. Customer Mismatches and Posted without a cost account both sequence 50.
5. **Create link-only projects** bound to every analytic-account list.
6. Is the posting check switched on in production, and with which dates? (migration leaves it off)
7. Who holds "Post without a cost account" and "Spend tagger"? No purchasing role id in roles data.
8. Contract sum read-only for everyone incl. Finance; Recalculate is the only override?
9. Purchase approvals out of scope (19 Nov) — does that cover the cost check at Request Approval / Approvals?

## Real data not to document
Account codes [account code], [account code], [account code], [account code]; analytic accounts "[a real department account]", "[a real department account]", plan
[a real analytic plan]; customer names in placeholders/help ([real customer short names], [a real place], [a real customer], [a real customer],
[a real site mapping]); comment "13 users are Accounting Managers"; "about [a real amount] this year" (commit fa73ad73);
stop words ([payment-provider names]).
