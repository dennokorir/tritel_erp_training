# Discovery report: Payment milestones, invoicing and cash (tritel_project_delivery 16.0.1.38.0 to 16.0.1.72.0)

I worked read-only and changed no repo. All 102 uncovered ids from my files are listed one per line in `/tmp/claude-1000/s/256073242876/scratchpad/pm-ids.txt`. I saved the code as read at origin/16.0 (ce84633) in `/tmp/claude-1000/s/256073242876/scratchpad/pm/`. **None of this area is documented in the portal yet.** The only mention is "payment schedule" as a keyword on `phase-the-spend.mdx`, and that page is about the spend plan, which is a different thing.

## 1. Plain-language summary

### What a payment milestone is
- A project milestone gets a **Payment** type:
  - **Work (no payment)** is the default and is a plain milestone.
  - **Advance**, **Work payment**, **Retention** and **Recurring** make it a payment milestone.
- **Amount as**: **% of contract** or **Fixed amount**.
  - Amounts include VAT and are in company currency, so they compare with invoice totals.
  - A % milestone's amount is **Contract sum** × % ÷ 100. It follows the contract sum while the schedule is in draft.
- Other fields:
  - **Bills these order lines**, shown as **Order lines**: the tender's confirmed sales order lines.
  - **Order**: the order lines' order, or else the tender's only confirmed order.
  - **Due days after handover**: retention only. Default from Delivery Settings **Retention due after handover (days)** = 365.
  - **Payment due**: the milestone **Date**. For retention it is the confirmed handover date (or the planned completion date until then) plus the retention days.
  - **Series**: recurring milestones only.
  - **Acceptance**: attached certificate or sign-off.
  - **Mark reached on its date**: recurring only.
- **Payment Schedule tab** on the project form:
  - It shows only when the project has a tender (any project, not only delivery projects).
  - Fields: **Contract sum** (with a refresh icon for finance), **Closed short** (when there is any), **Scheduled**, **Scheduled (%)** bar, **Payment schedule** badge (**Draft** or **Confirmed**), **Confirmed by**, **Confirmed on**, and an editable list with **On its date**, **Reached**, **Status**, **Invoiced** and **Paid**.
  - Warnings:
    - *"No contract sum: assign the tender's orders or set a planned share (Split across Projects on the tender), or use fixed amounts."*
    - *"The schedule covers 87.5% of the contract value, not 100%."* This shows when the gap is more than 0.5 points.

### How a schedule is made
- **Start from Sales Order**:
  - Lists the project's own confirmed order lines that are not already in any schedule.
  - Columns: **Add**, **Order**, **Order line**, **Amount (VAT incl.)**, **Invoiced (%)**, **Payment milestone**. Lines with the same **Payment milestone** name become one milestone.
  - You choose a **Type**, then click **Add to Schedule**.
- **Split an Order Line** (16.0.1.58.0), for lump-sum orders:
  - Pick one line, then give rows with **Milestone**, **Type**, **Share (%)**, **Amount**, **Due** and **Due days after handover**.
  - Default rows: Advance payment 20%, Delivery 40%, Acceptance 30%, Retention 10%.
  - Shares must total 100%. The last row takes the rounding, and every milestone keeps the line.
- **Add Recurring**:
  - Fields: **Name** (default "Maintenance"), **Amount each**, **First due**, **Every (months)** (default 3), **How many** (default 4), **Mark reached on its date** (ticked by default).
  - It creates milestones named "Maintenance (1/4)" and so on, with **Series** "Maintenance · every 3 month(s)".
- You can also add milestones by hand.
- Who edits a draft schedule: the project's PM, the Head of Delivery, Project administrators and finance (Delivery Finance or Accounting manager).
- **Confirm Schedule** (finance only):
  - Confirm prompt: *"Confirm this payment schedule? Amounts and types are then locked; finance can reopen it with a reason."*
  - It locks type, amount mode, %, amount, order lines and retention days.
- **Reopen Schedule** (finance only) needs a **Reason**, which is logged.

### Status (stored, recalculated from linked invoices)
- The statuses are **Planned**, **Reached**, **Partly invoiced**, **Invoiced**, **Payment received**, **Paid** and **Closed short**.
- **Fully invoiced** means invoiced ≥ (amount − closed short) − max(1, 0.5%).
- **Payment received** means every invoice is paid or "in payment" (registered, not yet matched to the bank).
- When a milestone becomes **Paid**:
  - It is marked reached and gets **Paid on**.
  - The project gets the note *"Payment milestone X closed: paid on 01 Mar 2026 (INV/…)."*, and the PM is notified.
  - If an invoice is reversed or reset, the milestone reopens with the note *"…reopened: its invoices no longer cover a paid amount…"*.
- The milestone form also shows a statusbar: **Planned / Due / Reached / Invoiced / Paid** (Closed short shows as Paid). This is separate from the status.

### Who's waiting, flags and expected cash
- **Flags**:
  - **Due soon**: Planned and due within **"Due soon" within (days)**, default 14.
  - **Work late**: Planned and past due.
  - **Not invoiced**: Reached at least **Flag "not invoiced" after (days)** days ago, default 5.
  - **Payment overdue**: Invoiced or partly invoiced, with an invoice past its due date.
- **Waiting on**:
  - **Waiting on us**: reached, work late, or partly invoiced and not overdue.
  - **Waiting on the client**: invoiced, payment received, or partly invoiced and overdue.
  - **Coming up**: everything else that is open.
  - **Paid**: paid or closed short.
- **Expected cash**:
  - Once invoiced, it is the latest invoice due date.
  - Paid or closed short: the paid date.
  - Otherwise: max(due date, today) + **Days to invoice after reaching** (default 7) + the payment-term days. Terms come from the order, else the customer, else the tender customer. With no terms it uses 30 days.
  - Worked example: due 10 Mar, today 1 Mar, lag 7, 30-day terms → 16 Apr.
- **Outstanding** = amount − closed short − paid.
- **Days late**:
  - Payment overdue: counted from the earliest overdue invoice due date.
  - Work late: counted from the due date.
  - Not invoiced: counted from the reached date.

### Reached: manual or recurring
- The PM ticks **Reached**, or uses **Mark reached** in My Actions.
- Each Delivery Finance user then gets a to-do **"Invoice: <milestone>"**. Its note gives the amount (VAT included), the order lines and the acceptance. The to-do clears once the milestone is invoiced.
- **Recurring, from 16.0.1.66.0.** Each night, before the flags run, a recurring milestone is marked reached on its date when all of these hold:
  - **Mark reached on its date** is ticked.
  - The date is today or earlier, and on or after **Mark recurring payments reached from** in Delivery Settings. Clearing that setting turns the feature off. The upgrade set it to the upgrade day.
  - The schedule is confirmed and the project is active and not closed.
  - The milestone is not closed short.
- The reached date becomes the due date.
- The to-do headline reads *"…recurring payment reached automatically on its date (…)."*
- Each project gets one note per night: *"Reached automatically on its date (recurring payment, for finance to invoice):"*
- Delivery, advance and retention milestones stay manual.

### Closed short (16.0.1.71.0 and 16.0.1.72.0)
- **Close the Rest** is on the milestone form and on each schedule line. The schedule editors (PM and the others above) use it, and must give a reason.
  - Example placeholder text: *"Why: for example, Site 3 withdrawn by the client (letter of 2 Dec)"*.
- Close short states: **Not closed short → Close short requested → Closed short**.
- If finance asks, it is confirmed at once. Otherwise Delivery Finance users get the to-do **"Close short: <name>"** and the My Actions group **Close short to confirm**.
- Finance buttons:
  - **Confirm Close Short**, with the prompt *"Close the rest of this milestone short? It will no longer be expected or invoiced."*
  - **Return the Request**, with a note. The requester is notified.
  - **Reopen**, with a reason.
- On confirm:
  - **Closed short** = amount − invoiced at that moment. The milestone amount stays, so the schedule still adds up to the contract.
  - Nothing invoiced: the status becomes Closed short at once.
  - Part invoiced: it stays Invoiced until that invoice is paid, then becomes Closed short.
  - Finance gets one to-do **"Lower sales order lines: <name>"** listing order lines not fully invoiced. Nothing on the order changes.
- Closed-short milestones leave the Open view, the tiles, the flags, the PM's **Overdue milestones**, the "reached, not invoiced" gap, Cash Outlook and suggestions.
- Totals show beside the contract sum: on the tab, on the board project and tender headers, and on the project card.
- Worked example: amount 1,000,000 with 400,000 invoiced → closes 600,000 short. The milestone becomes Closed short once the 400,000 invoice is paid.

### Linking invoices to milestones
- **Automatic link on posting**: the invoice bills an order line that belongs to exactly one payment milestone. Back-fill applies the same rule.
- **Suggestions** (16.0.1.57.0) are scored for posted invoices of delivery projects' customers dated since the project started:
  - **Certain**: the invoice bills the milestone's own order line, or it is a down payment on the project's order when the project has exactly one open Advance. Certain links are made automatically, with notes.
  - **Likely**: same project, plus one of: a shared order line, amount within 2%, or it is the next milestone without an invoice.
  - **Possible**: same customer only. At most 2 per invoice.
  - Reasons shown use the code's wording, e.g. "bills its order line", "amount matches 20%", "dated near its due date" (within 60 days), "wording matches".
  - **Combined suggestions** (16.0.1.60.0): 2 to 4 consecutive open milestones whose remaining amounts add up to the invoice within 2%. These are always Likely.
- **Invoice banner**: *"Looks like the payment for <milestone> (amount)"*, then the level and *"Because: …"*, with buttons **Link**, **Another milestone…** and **Not a milestone payment** (which has **Undo**).
- **Link to payment milestones** window: pick one or several milestones. *"…the invoice's amount is shared between them by due date, earliest first."*
- The milestone form has a **Suggested invoices** panel with **Link** and **Reject**. Rejections are remembered.
- **Link Invoices to Milestones** (Accounting › Customers):
  - Columns: **Suggested milestone**, **Confidence**, **Why**, **Linked to**, **Still to place**.
  - Row buttons: **Link**, **Other**, **Skip**.
  - Header button **Link suggestions** links only Likely or Certain suggestions. Its message: *"N invoice(s) linked. N left for a closer look (Possible suggestions are never linked in bulk)."*
  - Filters: **Likely**, **Possible**, **Partly allocated**.
- **Invoice Links Made**: automatic links and decisions. Default filters are **Linked automatically** and **Last 7 days**; there are also **Linked by a person** and **Rejected**.
- Nightly cron *"Payment milestones: suggest invoices"* runs at 01:30.

### One invoice, several milestones (16.0.1.59.0)
- Each link carries an amount, **From this invoice**, on a **Payment milestones** tab of the invoice.
- The tab shows **Due**, **Milestone amount**, **Still to invoice** and **Set by hand**.
- How the amount is filled:
  - Invoice lines billing a milestone's order lines go to that milestone.
  - Shared lines, and the unmatched rest for hand-picked links, fill milestones earliest due first, each up to what it still needs after earlier invoices.
  - Surplus goes to the last milestone only when every milestone on that order line is linked. That milestone then shows as over-invoiced.
- Finance can type an amount. It is kept and logged: *"Amount towards payment milestone X set by hand: a → b."*
  - The undo icon on a row puts that amount back to automatic. **Work all amounts out again** does it for all of them.
- Banner: *"Allocated 600,000.00 of 1,000,000.00 to payment milestones: 400,000.00 still to place."* It has **Link another milestone** and **Rest is not a milestone payment**.
- An over-invoiced milestone shows *"Invoiced 120% of this milestone (… of …). Check the amounts on its invoices."* There is also a board chip **Over-invoiced**.
- Worked example: invoice 1,000,000, picked for A (580,000, due Jan) and B (580,000, due Feb) → A 580,000, B 420,000.

### Milestones to Invoice (16.0.1.46.0)
- **Accounting › Customers › Milestones to Invoice**, for invoicing users.
- It lists Reached and Partly invoiced milestones, oldest first.
- Columns: **Reached**, **Days**, **Customer**, **Amount (VAT incl.)**, **Invoiced**, **Left to invoice**, **Order lines**, **Acceptance**, **Status**.
- Filters: **Waiting too long**, **Partly invoiced**.
- **Create Invoice** (or **Open Draft** when a draft exists) makes a draft customer invoice:
  - With order lines named: one invoice per order, through the order, for the quantity not yet invoiced.
  - Otherwise: one line for what is left. VAT is taken out using the tax used most on the tender's orders, or the company sales tax when there is none.
  - Worked example: 1,160,000 left at 16% → unit price 1,000,000.
- The same button is on the milestone form and in finance's My Actions.

### Payment Milestones board (client action)
- **Tiles** (clickable since 16.0.1.68.0):
  - **Cash expected in 30 days**.
  - **Reached, not invoiced** (waiting on us).
  - **Invoiced, overdue** (waiting on the client).
  - **Collected this quarter**: fully paid since the quarter began, counted by paid amount.
- **Expected cash by month**: six bars stacked **Invoiced / Reached, to invoice / Planned**. Earlier amounts count in the current month. Clicking a bar shows *"Showing: Expected cash in Mar 2026 (and earlier)"*.
- **Chips**: **All**, **Open** (the default), **Work late**, **Not invoiced**, **Payment overdue**, **Due soon**, **Over-invoiced**, **Paid**, **Closed short**. There is also **My projects**, a project picker, and the search *"Search milestone, project, customer, invoice"*.
- **Group by**:
  - **Who's waiting**. Its last group reads **Paid**, or **Paid or closed short** when it holds a closed-short milestone. Under **All**, the Paid group starts folded.
  - **Date**: "Earlier (overdue)" first, then months.
  - **Project**: largest outstanding first.
  - **Tender**: tender › project › milestones.
  - **Expand all** and **Collapse all** are available.
- **Sort menu** (16.0.1.67.0):
  - Group order: Name, Outstanding, Next due date, Overdue invoices. This is not available for Who's waiting.
  - Milestone order: Days late, Outstanding, Expected cash, Due date, Status. Either direction.
- Rows are capped at 500 (*"Showing the first …"*).
- Grouping by Project or Tender adds the line *"N delivery projects have no payment schedule yet. Show them"*.
- **Project card** on hover or click:
  - Shows customer, tender, sales order, PM, contract value, closed short, and a paid/invoiced/reached bar.
  - Links: **Show only this project**, **Open project**, **Open tender**.
- The board remembers per person the grouping, folded groups, sort, chip, My projects, project and search. **Reset filters** returns to Open, all projects, no search.
- **Payment Milestones (analysis)** is a list, pivot and graph over the same milestones.

### Milestones in context (16.0.1.55.0)
- Milestones are named "<project code> · <name>" everywhere, and searching by project code finds them. Do not reuse the code's example "[a real project code]".
- The milestone form gains:
  - A band with project · customer · **Tender** · **PM**.
  - Smart buttons **Project**, **Tender**, **Sales Orders**, **Invoices**, **Payment Schedule** (or **Milestones**) and **Acceptance**.
  - A money bar (**Paid / Invoiced / Reached, to invoice / Not reached**) and the schedule strip.

### Cash Outlook (16.0.1.47.0)
- Expected cash in and out by month for **3, 6 or 12 months**, starting from today's bank and cash balance, with **Export** to Excel.
- **Cash today**: posted balance of the bank and cash journal accounts. Payments and receipts not matched to the bank are shown beside it, not counted.
- **In**:
  - Open customer invoices by due date.
  - Milestones not yet invoiced: what is left, by expected cash date.
  - Less withholding VAT for customers who withhold it.
  - Worked example of the withholding: factor = 1 − (2% ÷ 1.16) → 1,160,000 → 1,140,000.
- **Out**:
  - Open bills by due date.
  - Unbilled purchase order lines by expected date, VAT included. Lines more than a year late are listed apart; past-date lines are flagged.
  - The project spend plan from the approved Delivery Budget, with VAT added, scaled to what is left.
  - Department budget months, scaled the same way.
- Anything dated earlier counts in this month.
- Tiles: **Cash today**, **Expected in**, **Expected out**, **Lowest month-end cash**.
- Monthly chart with net, **Cash at month end** and coverage.
- The selected month's documents.
- A table of projects, departments and "Not linked to a project or department":
  - Columns: **Spent**, **Collected**, **Position**, **Status**. Status is **Self-funding** or **Funding ahead**.
  - Flags: No payment schedule, Schedule not confirmed, N late, Dates moved (30 days).
- Who sees it:
  - The **Cash Outlook** group, which Delivery Finance, Head of Delivery and Accounting manager all include.
  - The MD named in Delivery Settings is added on save.
- Access error: *"Only finance, the Head of Delivery and the MD can open the Cash Outlook."*

### Menus (full paths)
- **Project › Delivery › Projects › Payment Milestones**: Delivery PM, Head, Delivery Finance.
- **Project › Delivery › Projects › Payment Milestones (analysis)**: Head, Delivery Finance.
- **Accounting › Customers**, for invoicing users: **Milestones to Invoice**, **Payment Milestones**, **Link Invoices to Milestones**, **Invoice Links Made**.
- **Accounting › Budgets › Cash Outlook**: no section heading. Since 16.0.1.32.0 "Project Budgets" is renamed **Budgets**; that is another agent's area.
- **Budgets › Cash Outlook**, in the Budgets app: Head and the MD only. Tests show Delivery Finance and accountants do not see the Budgets app.

### Roles
| Action | Delivery PM | Head of Delivery | Delivery Finance | Finance/AR (invoicing user; Accounting manager) | MD |
|---|---|---|---|---|---|
| Edit a draft schedule; Close the Rest (request) | own projects | yes | yes | Accounting manager only | – |
| Confirm or reopen a schedule; confirm, return or reopen a close-short | – | – | yes | Accounting manager | – |
| Recalculate the contract sum | – | yes | yes | Accounting manager | – |
| Create Invoice; Link, Reject, Skip; set allocation amounts | – | – | if also an invoicing user | invoicing user | – |
| Payment Milestones board | yes | yes | yes | invoicing user | – |
| Cash Outlook | – | yes | yes | Accounting manager | via Settings |

### My Actions
- **Payment milestones due soon**: PM, with **Mark reached**.
- **Payment milestones to invoice**: finance, with **Create invoice** or **Open draft invoice**.
- **Contract sums changed on confirmed schedules**: finance, from 16.0.1.63.0.
- **Close short to confirm**: finance.
- **Payment milestone invoices overdue**: the **Collections team** from Delivery Settings, or Delivery Finance when it is empty.
- A link **Invoices to link to payment milestones** with the button **Link Invoices**.

### Crons and settings
- *"Project Delivery: payment milestone flags"*: daily at 03:00. It runs the recurring reach first.
- *"Payment milestones: suggest invoices"*: daily at 01:30.
- New Delivery Settings fields, under **Budgets and cost accounts**:
  - **Retention due after handover (days)**
  - **Days to invoice after reaching**
  - **Flag "not invoiced" after (days)**
  - **"Due soon" within (days)**
  - **Mark recurring payments reached from**
  - **Collections team**

### Validation messages (verbatim)
- *"The payment schedule of %s is confirmed. Finance can reopen it with a reason."*
- *"Only the project manager or finance can change the payment schedule of %s."*
- *"Only finance can confirm a payment schedule."*
- *"Add the payment milestones first."*
- *"Give every payment milestone an amount: %s."*
- *"Give every payment milestone a date: %s."*
- *"Only finance can reopen a confirmed payment schedule."*
- *"Give the reason for reopening the payment schedule."*
- *"Link the project to its tender first: the sales orders come from the tender."*
- *"Only finance or the Head of Delivery recalculate the contract sum."*
- *"Tick the order lines to schedule."*
- *"Choose between 1 and 120 payments, at least a month apart."*
- *"Give the amount of each payment."*
- *"Choose the order line to split."*
- *"Add the milestones and their percentages."*
- *"The percentages add up to %.2f%%; they must add up to 100%%."*
- *"Give each milestone a name."*
- *"Only invoicing users can create customer invoices."*
- *"%s is a work milestone; it releases no payment."*
- *"%(name)s is %(status)s; only reached milestones not fully invoiced can be invoiced here."*
- *"%s has nothing left to invoice."*
- *"%s has no customer. Set the customer on the project first."*
- *"There is no sales journal for %s."*
- *"Linking invoices to payment milestones is for invoicing users."*
- *"Only invoicing users can do this."*
- *"Choose the payment milestone(s) this invoice pays."*
- *"Only invoicing users can change what an invoice pays towards a milestone."*
- *"Say why the rest of this milestone will not be delivered."*
- *"%s has nothing left to close short."*
- *"Only finance can confirm, return or reopen a milestone closed short."*
- *"%s has no close-short request to confirm."*
- *"%s has been invoiced in full since the request; nothing is left to close."*
- *"Say why the request is returned."*
- *"%s has no close-short request to return."*
- *"Say why the milestone is reopened."*
- *"%s is not closed short."*
- *"Payment Milestones is for delivery, finance and invoicing users."*
- *"This record no longer exists. Refresh My Actions."*

## 2. Classification

Ids are given without the `tritel_project_delivery:` prefix; `pmvf` = `view_ext:project.project_milestone_view_form`, `ep` = `view_ext:project.edit_project`. Everything below is **NEW**.

| Item | Ids | Existing pages affected | Action |
|---|---|---|---|
| Payment milestone fields | selection:project.milestone.payment_type, .amount_mode; field:project.milestone.payment_percent, .payment_amount, .sale_lines_label, .retention_days, .payment_due_date, .recurrence_label, .acceptance_attachment_ids, .sale_order_id, .auto_reach | set-dates-and-milestones, concepts/delivery-projects, handover-and-close-out (retention) | New concept page; fields yaml |
| Payment Schedule tab, its buttons and wizards | ep:page:payment-schedule, ep:button:start-from-sales-order, ep:button:add-recurring, ep:button:confirm-schedule, ep:button:reopen-schedule, ep:button:action-refresh-contract-value, ep:field:date, ep:field:on-its-date; field:project.project.payment_contract_value, .payment_milestone_ids, .payment_schedule_confirmed_by, .payment_schedule_confirmed_on, .payment_scheduled_amount, .payment_scheduled_pct, .payment_schedule_warning; selection:project.project.payment_schedule_state; wizard:project.payment.schedule.reopen, project.payment.from.orders, project.payment.from.orders.line, project.payment.recurring, project.payment.line.split, project.payment.line.split.row | delivery-projects, who-can-do-what | New how-tos (build; confirm or reopen); workflow; coordinate Contract sum with the contract-split agent (16.0.1.63–65) |
| Status, invoices and closing | selection:project.milestone.payment_status; field:project.milestone.invoice_ids, .invoices_label, .invoiced_amount, .paid_amount, .payment_closed_date; field:account.move.payment_milestone_ids, .payment_milestone_note | states yaml | Workflow page plus states |
| Flags and board fields | field:project.milestone.expected_cash_date, .payment_outstanding, .payment_days_late; selection:project.milestone.payment_waiting_on; cron:ir_cron_payment_milestone_flags | delivery-settings | Calculation page |
| Board and analysis | client_action:action_payment_board; menu:menu_delivery_payment_board, menu_delivery_payment_analysis, menu_acc_payment_board | projects/menus (+ matrix), roles/* | Report page |
| Milestones in context | pmvf:button:action-ctx-project, action-ctx-tender, action-ctx-orders, action-ctx-invoices, action-ctx-schedule, action-ctx-acceptance; pmvf:field:sales-orders, invoices, acceptance; field:project.milestone.project_code, .ctx_customer_id, .ctx_tender_ref, .ctx_pm_id, .ctx_panel; selection:project.milestone.ctx_stage | set-dates-and-milestones | Section in the concept page |
| Milestones to Invoice | menu:menu_acc_milestones_to_invoice; field:project.milestone.invoice_left, .reached_days, .customer_id | my-actions, roles/finance-and-accounts | New how-to |
| Nominations, review and pick | model:delivery.milestone.nomination; selection:delivery.milestone.nomination.level, .state; field:account.move.milestone_suggestion_text, .milestone_suggestion_reasons; selection:account.move.milestone_suggestion_level, account.move.milestone_top_level; wizard:delivery.milestone.pick; field:project.milestone.nomination_panel_ids; menu:menu_acc_milestone_link_review, menu_acc_milestone_links_made; cron:ir_cron_milestone_nominations | my-actions; the Gap Closure page (another agent) | New how-to plus a calculation page |
| Allocation | model:delivery.milestone.allocation; field:account.move.milestone_allocation_ids, .milestone_allocated, .milestone_unallocated, .milestone_allocation_text; field:project.milestone.over_invoiced_text | – | New how-to and calculation |
| Closed short | field:project.milestone.short_amount, .short_reason, .short_requested_by, .short_confirmed_by, .short_confirmed_on, .short_left; selection:project.milestone.short_state; field:project.project.payment_short_total; wizard:delivery.milestone.short | my-actions; the AR Collections page (another agent) | New how-tos (PM and finance); workflow |
| Cash Outlook | client_action:action_cash_outlook; menu:menu_acc_cash_outlook, menu_budgets_cash_outlook; group:group_cash_outlook; group:account.group_account_manager (implied access); route:/tritel_project_delivery/cash_outlook/xlsx | roles/md-and-board, roles/finance-and-accounts, menus, phase-the-spend (spend plan feeds "Planned project spend") | Report plus calculation |
| 16.0.1.70.0 fix hint | none of mine (a Gap Closure gap) | – | NO-OP for this area; the Gap Closure agent handles it |

**CHANGED pages:**
- `projects/menus.mdx` (and `illustrations/projects/matrix-menus`)
- `who-can-do-what.mdx`
- `how-to/delivery-pm/my-actions.mdx`: five new groups and a link; **Overdue milestones** excludes closed short
- `how-to/approvers/delivery-settings.mdx`: six fields, plus the MD gaining Cash Outlook
- `set-dates-and-milestones.mdx`
- `concepts/handover-and-close-out.mdx`: retention is due after handover
- `concepts/delivery-projects.mdx`
- `projects/index.mdx`, `faq.mdx`
- `roles/{delivery,finance-and-accounts,md-and-board}.mdx`
- `end-to-end/project-to-delivery-kpi.mdx`: optional "invoice and collect" steps
- `phase-the-spend.mdx`: the "payment schedule" keyword is misleading
- glossary, fields and states yaml; `whats-new`

**Suggested new pages:**

| Slug | Title | Type | Roles |
|---|---|---|---|
| projects/concepts/payment-milestones | Payment milestones and the payment schedule | concept | delivery-pm, head-delivery, delivery-finance, finance |
| projects/workflows/payment-milestone | Payment milestone status (including closed short and schedule Draft/Confirmed) | workflow | same |
| projects/how-to/delivery-pm/build-a-payment-schedule | Build the payment schedule | how-to | delivery-pm, head-delivery |
| projects/how-to/delivery-pm/mark-a-payment-milestone-reached | Mark a payment milestone reached | how-to | delivery-pm |
| projects/how-to/delivery-pm/close-the-rest-of-a-milestone | Close the rest of a payment milestone | how-to | delivery-pm |
| projects/how-to/approvers/confirm-a-payment-schedule | Confirm or reopen a payment schedule | how-to | delivery-finance, finance |
| projects/how-to/approvers/invoice-a-payment-milestone | Invoice a reached payment milestone | how-to | finance, delivery-finance |
| projects/how-to/approvers/link-invoices-to-milestones | Link invoices to payment milestones | how-to | finance, delivery-finance |
| projects/how-to/approvers/share-an-invoice-across-milestones | Share one invoice across several milestones | how-to | finance |
| projects/how-to/approvers/confirm-a-close-short | Confirm, return or reopen a close-short | how-to | delivery-finance, finance |
| projects/reports/payment-milestones | Payment Milestones | report | delivery-pm, head-delivery, delivery-finance, finance |
| projects/reports/cash-outlook | Cash Outlook | report | delivery-finance, head-delivery, finance, md |
| projects/calculations/payment-milestone-figures | Expected cash, flags and status thresholds | calculation | delivery-finance, finance, delivery-pm |
| projects/calculations/invoice-suggestions-and-amounts | How invoices are suggested and shared across milestones | calculation | finance |
| projects/calculations/cash-outlook | How the Cash Outlook is worked out | calculation | delivery-finance, md |

## 3. Where it belongs

**I recommend keeping it in the Projects section, under a new sidebar group "Payments and cash".**

Reasons:
1. It is all `tritel_project_delivery`, and docs-manifest maps addon → module, so ids resolve to `projects`.
2. It hangs off the project: the Payment Schedule tab, milestones and contract sum.
3. Cash Outlook also uses Delivery Budget spend plans and department budgets, which are Projects/Budgets concepts.
4. A separate Finance section would split one module across two manifest modules and duplicate the role matrix.

Finance-facing discoverability comes from:
- the `roles/finance-and-accounts` path;
- tags `[payment milestones, invoicing, cash]`;
- the Accounting › Customers entries on the menus page.

If the AR Collections and Budgets agents also land large finance areas, revisit a top-level "Finance" landing page that only links into Projects.

## 4. Questions for the product owner

1. The analysis action's **Open** filter is `[('payment_status', '!=', 'paid')]`, so it includes **Closed short**, while the board's Open excludes it. Is that intended?
2. On the invoice form, the **Payment milestones** field domain is `('payment_status', '!=', 'paid')`. The pick window also uses `payment_status != 'paid'`. So closed-short milestones can still be picked. Is that intended?
3. `payment_milestone_note` counts closed-short milestones as open: *"Paying this invoice closes: …"*.
4. `_sync_cash_outlook_md` only adds the MD to Cash Outlook. Changing the MD never removes the previous one. Should we document that?
5. A Delivery Finance user without Accounting rights cannot reach Cash Outlook. The Budgets app root's groups are department owner, company spend, head and gap owner, which excludes Delivery Finance. Confirm the intended path for them.
6. To-dos (*"Invoice: …"*, *"Close short: …"*, *"Lower sales order lines: …"*) go only to `group_delivery_finance` users. Accounting managers can confirm, but get no to-do. Is that intended?
7. The money bar, the project card percentages and the schedule strip use the full `payment_amount`, ignoring closed short. The closed part shows as **Not reached**. The statusbar shows **Paid** for Closed short.
8. The Payment Schedule tab appears for any project with a tender (`payment_schedule_allowed = bool(p.tender_id)`). Suggestions, the "no schedule" line and Cash Outlook rows cover delivery projects only. Do we document non-delivery use?
9. The **Closed short** chip uses `short_state in ('requested', 'confirmed')`, so it includes pending requests. Is that the intended wording?
10. **Collected this quarter** counts `payment_status == 'paid'` only, so closed-short milestones paid this quarter are excluded.
11. Withholding VAT uses `getattr(company, 'whvat_rate', 2.0)` and a partner flag `whvat_withholds_from_us` from another module. Which module owns it, and where is it set?
12. Is the PM notification on payment (`message_post` note with `partner_ids=project.user_id.partner_id.ids`) an email or an inbox notification? This depends on the user's preferences.
13. Menu path convention: should it be "Accounting › Budgets › Cash Outlook" or "Accounting › Accounting › Budgets …"? The Budgets menu is a child of `account_accountant.menu_accounting`. Is "Customers" the right heading to cite for `account.menu_finance_receivables`?

## 5. Real data to keep out

- Code docstrings mention project **[a real project code]** (`milestone_context.py:6,71,80`; the manifest). `tracking_refresh.py:6` ties [a real project code] to "[a real amount]" of another project's bill. Don't reuse [a real project code] or the amount; use P26-049-style dummies per the earlier decision.
- The migrations for 16.0.1.47.0, 57.0, 59.0 and 66.0 contain no names or amounts, only logic.
- Test fixtures use generic names ("Roads Authority", "Ministry", "CO …", "PS …"). Don't copy them anyway.
- The wizard placeholders (*"contract variation of 12 Nov"*, *"Site 3 withdrawn by the client (letter of 2 Dec)"*) are UI text and safe to quote.
- As before, `models/delivery_access.py` `ROLE_PLAN` holds real logins and must not be documented.
