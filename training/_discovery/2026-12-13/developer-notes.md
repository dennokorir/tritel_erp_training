# Behaviours for the developers: docs sync 13 Dec 2026 (tritel-addons ce84633)

Collected from notes-budgets, notes-cost-accounts, notes-payments, notes-gap-schedule, notes-ar, notes-accountability
and notes-portal-leave (training/_discovery/2026-12-13/). Each one is described calmly on the pages as today's behaviour;
none is called a bug there. One line each, deduplicated, grouped by area.

## Budgets (department budgets, Budget Overview, Company Spend)

- Budget Overview: a department with status `ahead` shows an empty status pill; the JS STATUS map has no `ahead` entry (budget_overview.js:12).
- Budget Overview's project status and **Over budget only** use the whole project's Left, so a project **Over plan** on one budget line can show On track / Nearly used and is not listed under Over budget only.
- Two definitions of **Ahead of plan**: the department Tracking tab uses committed + actual > expected × 1.15 (department_tracking.py:40); Company Spend and the board card use actual only (spend_coverage.py:239).
- Budget Overview has no year picker: `year` is accepted by the server method but never sent by the screen (always the current year).
- Accounting managers are listed by `_overview_sees_departments` but `_overview_check` doesn't let them open Budget Overview.
- **Budgets › Department Budgets** has no group on its menu; spend taggers and gap owners don't see it only because they can't read the model.
- The MD's **Approve over budget** on an order is never reset (`dept_over_md_approved_by` stays if the order grows later); the gate is checked only in RFQ states; the MD gets no activity or message, so the buyer must ask.
- With no MD set in Delivery Settings, nobody can **Approve over budget**; such orders only go through by revising the department budget.
- Clearing a department account's **Budget owner** doesn't run `_sync_owner_group` (it only syncs on a truthy value), so the old owner keeps the tagging group; owner-group membership is never removed.
- Department budget Approval tab labels are auto-generated (no `string=`): **Submitted By**, **Finance Approved By**, **Md Approved By** ("Md" in lower case), **Approved On**.
- Board **Spend against budget** card: the bars follow the selected period but the department line is the whole year as at today; a period spanning two years counts only the end year's months (spend_coverage.py:256-263).
- Company Spend **Projects** counts every project's cost account, archived and non-delivery included (`active_test=False`); "Over budget N project(s)" counts closed delivery projects too.
- **Compare side by side** help still says "…cost items, dates and approvals" (budget_compare_views.xml) though Compare is money only now.

## Stale menu paths and section names in messages

- Delivery Settings note *Owners and categories: Budgets › Setup.* and the salary-split error *…(Budgets › Setup › Department Accounts)* point at the switched-off **Budgets › Setup** menu (now **Accounting › Configuration › Budgets**).
- The Split by Department window says *Accounting › Project Budgets › Cost accounts › Departments and cost accounts*; its error says *Employees › Configuration › Departments*.
- The Delivery Settings section and the learning cron are still named **Untagged Bank Spend**, though the screen is **Untagged Spend** and covers bills and journal entries.

## Cost accounts and spend

- **Departments and cost accounts** is granted to HR managers, but its parent **Cost accounts** menu opens only to Delivery Finance and accounting managers, so HR managers never see it; the same for **Bills without a cost account** under Purchase › Reporting for billing users (Reporting is for purchase managers).
- Two different HR department → cost account mappings can disagree: `hr.department.delivery_cost_account_id` (Split by Department, expense claims) and `account.analytic.account.hr_department_ids` (Untagged Spend Split salaries, Cost Account Gaps suggestions).
- Split by Department shares by open **and closed** contracts' wages; Untagged Spend's Split salaries uses payslips first, then open contracts.
- **Customer Mismatches** and **Posted without a cost account** both have menu sequence 50.
- **Action › Create link-only projects** is bound to every analytic account list view, not only Cost Accounts to Sort Out.
- Expense report approval is checked only in the block stage (no warning in the warning stage).
- **Unlink Cost Account** is blocked by any delivery budget Waiting for approval or Approved, whether or not its lines use the account (the message says its lines are on this account); an approved budget stays approved until superseded, so most tracked projects can never be unlinked.
- **Use project's customer** silently skips accounts whose customer belongs to another company; the row stays and the success message counts only changed accounts.
- Link Projects to Tenders suggests other-customer tenders (Similar title), but the **Link…** window refuses them until **All customers** is ticked, while the bulk **Link to Suggested Tender** links them without that check.
- **Post with a reason** is not offered in bank reconciliation or on purchase orders; reconciliation in the block stage has no override at all.
- Confirming a purchase order in the warning stage shows only the gaps message, not the cost-lock text; lines on an account that belongs to no project or department pass silently in that stage.
- Cost Account Gaps' per-kind access errors read *Cost Account Gaps: orders are for finance and purchasing managers.* / *…bills are for finance and billing users.*

## Payments and cash

- Payment Milestones (analysis) **Open** filter is `payment_status != 'paid'`, so it includes Closed short (the board's Open excludes it).
- The invoice's **Payment milestones** field domain and the pick window use `payment_status != 'paid'`, so closed-short milestones can still be picked; *Paying this invoice closes: …* counts closed-short milestones as open.
- `_sync_cash_outlook_md` only adds the MD to the Cash Outlook group; a previous MD keeps access.
- A Delivery Finance user without Accounting access can't reach the Cash Outlook or Gap Closure: the Budgets app root excludes Delivery Finance and the Cash Outlook group (gap_board / budget_menus.xml).
- *Invoice:*, *Close short:* and *Lower sales order lines:* to-dos go only to Delivery Finance users; accounting managers can act but get no to-do.
- The money bar, project card percentages and schedule strip use the full amount, ignoring closed short (shown as Not reached); the statusbar shows Paid for Closed short.
- The Payment Schedule tab shows on any project with a tender; suggestions, the "no schedule" line and Cash Outlook rows are for delivery projects only.
- The **Closed short** chip on the board includes pending requests.
- **Collected this quarter** counts only `paid` milestones, not closed-short milestones paid this quarter.
- Withholding VAT reads `getattr(company, 'whvat_rate', 2.0)` and the partner flag `whvat_withholds_from_us` from another module.
- Unticking **Reached** doesn't remove finance's *Invoice:* to-do (it clears only once invoiced or closed short).
- Cash Outlook **Position** compares collected (VAT incl.) with Spent (before VAT, from tracking).
- The Head of Delivery may recalculate the contract sum in code (`can_split`) but the refresh icon on the tab is shown only to Delivery Finance and accounting managers.

## Schedule changes and Gap Closure

- The Head of Delivery's budget approval still posts *Dates approved* (baseline.py:384), though budgets carry no dates.
- `can_submit` on a schedule change (and starting one with action_request_schedule_change) is true for any user in group_delivery_pm, not only the project's manager, although the message says "Only the project manager or the Head of Delivery can submit".
- The Schedule tab's milestone date guard (`_schedule_guard`) doesn't exclude payment milestones closed short; the check at submit (`_milestones_after`) does.
- **Projects › Schedule Changes** opens on the **Changes** filter, so first schedules are hidden by default.
- The gap chatter message *Starting point reset to the snapshot of %s* prints the snapshot time in UTC (e.g. 02:00:00 for the 05:00 EAT run).
- Gap "Projects not linked to a won tender" counts every active non-delivery project, including those marked **No tender** (`_gap_projects_not_linked`).
- Gap "Payments and receipts not matched to the bank" amount is signed (payments +, receipts −), so it can be near zero with many open records.

## AR Collections (tritel_tender_tracker)

- The account-manager row's **Log contact** passes the account manager's employee id as a partner id (`logContact(row.am_id, …)`), so the note lands on whichever contact has that id.
- **Send Hour** (`send_hour`) is never read; the cron runs once a day.
- **Last Sent** advances even when nobody was sent the email.
- The "as of … EAT" stamp is UTC (`fields.Datetime.now().isoformat()` labelled EAT in the JS).
- Accountants (`account.group_account_user`) get AR user = own portfolio only, usually empty; finance needs `group_account_manager` to see everyone. Head of Channel sees only themselves, not their team.
- Contract basis differs: the statement's Linked Tender window uses `expected_revenue` (tender currency); the form and pipeline use `expected_revenue_cc`.
- **To Invoice** ignores closed short (`max(contract − invoiced, 0)`), while *Next* uses the milestone's left amount (amount − short − invoiced).
- Monthly with no previous send fires on the 1st of the month whatever the weekday (weekends included); Daily also sends at weekends.
- The pipeline's account-manager filter uses the tender's `account_manager_id`; the By Account Manager tab uses the customer's.
- Not verified: the tender form's Collections tab and smart buttons have no groups; whether a user without accounting or sales access can open a won tender without an access error on `customer_invoice_ids` was not tested.

## Tooling (coverage scanner)

- `delivery.settings` fields `dept_md_threshold` and `dept_over_md_pct` (and the other settings fields) are not inventory items; settings are documented on the Delivery Settings page only.
- tender.initial fields `ar_collected`, `ar_outstanding`, `ar_to_invoice`, `ar_collection_pct`, `ar_pipeline_exclude`, `ar_pipeline_exclude_reason` and view `view_tender_form_collection_inherit` are not picked up by the scanner (pages exist: tenders/collections/*).
- `res.users.gap_board_prefs` (the Gap Closure board's remembered filters) is not inventoried; treat as technical if it appears.
- Addon `tritel_sign` is cited by HR pages but not tracked or watched yet (for the lead's HR module).

## HR (tritel_hr) — from the HR writers (details in notes-hr.md)
- Structure: department changes made in the Clean-up without an open draft are listed but never applied (dept_accept only reaches _apply_live while a draft is open); workaround documented.
- Structure: "Needs a decision" rows without options always say "Give this person a position in the Structure Editor", even for people who have one.
- Structure: when every position above someone is vacant to the top, the Clean-up says their position "doesn't report to any position yet".
- Structure: Exceptions can't be ended in the Clean-up (read-only tab); kept exceptions still go to Needs a decision when the position above has several holders.
- Structure: Refresh discards unapplied decisions without warning; one shared draft per company ("This draft is no longer open…").
- Job descriptions: Cancel works in every status, Signed included; on an awaiting copy the messages say "back to Approved" then show Cancelled.
- Job descriptions: Re-issue above the list works on any ticked copy; "Create for everyone in this position" leaves old signed copies out of date, so re-issuing later makes a second copy.
- Job descriptions: Coverage's "Remind everyone awaiting signature", Export and tile counts ignore the filters/search; copies being prepared never go out of date.
- Job descriptions: PROBLEMS['no_manager'] in jd_position_preview.py is never produced; two live signature requests are possible for one person.
- Contracts: "Contracts without a signed copy" has no menu (Gap Closure People gap or Payroll › Contracts only).
- Contracts: banners and the paper-upload window still say Documents › HR › Contracts; the copy is filed in HR › Employees › <employee> › Contracts. Sign template code still recreates the flat HR › Contracts / Job Descriptions folders.
- Contracts: "Expires after (days)" = 0 silently becomes Sign's default (30 days); an expired request writes "cancelled" then "expired".
- Contracts: Preview with Sample Values prints the real company name and address; the Board signer help text shows "(16.0.1.22.0)"; the Signature tab hint predates generated contracts.
- Documents: files uploaded straight into an employee folder from the Documents app get no Employee unless the Contact is theirs (missing from My Documents and the register); moves between folders aren't logged; "Sent for signature" timeline events have no document.
- Rights: contract managers can't reach Contract Texts without HR officer; HR administrators don't get the contract manager right; Employment Types opens as a list only, so the contract type form (box positions, Clear) is reached only from a contract.
- Labels: mixed title-case auto labels next to sentence-case custom labels on the personal job description.
