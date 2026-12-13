# Discovery: AR Collections, Gap Closure, schedule changes, removed items, org charts (bba3de2..ce84633)

Code: tritel-addons origin/16.0 = ce84633. Coverage: cov-1213.txt. Read-only; nothing else changed.

## A. AR Collections (moved into tritel_tender_tracker 16.0.1.31.0; delivery's payment-milestone layer 16.0.1.42.0/1.72.0)

**What happened.** Two former addons were folded in. `tritel_ar_collections` now lives in `tritel_tender_tracker` (commits 018f7ee2, 3f171bc4). Models, fields and XML ID names are unchanged, and a pre-migration hands the old XML IDs over so settings, exclusions, group memberships and the cron keep their data. The bridge `tritel_delivery_ar` now lives in `tritel_project_delivery` as `models/payment_ar.py` plus `static/src/payment_ar/` (415928d8, c9b21eec); a migration removes the bridge's module record. Users see no change from the move itself. **AR Collections was never documented in the portal:** grepping src/ and docs-manifest.json for "AR Collections", ar_collected, ar_pipeline_exclude, "Snapshot Settings" and payment_ar finds nothing.

**For users**
- **Screen "AR Collections"** (client action `tritel_ar_dashboard`). Menus: **Accounting › Customers › AR Collections** and **Tender Manager › AR Collections**, both for group_ar_user.
  - **Receivables & Ageing by Account Manager:** open posted customer invoices (not_paid/partial/in_payment), grouped by the customer's **account manager** (`partner_id.account_manager_id`, an employee) or "Unassigned". Ageing buckets by due date: **Current** (not yet due or no due date), **1–30**, **31–60**, **61–90**, **90+ days**.
  - KPI tiles: **Total Receivable / Total Outstanding**, **Total Overdue** (all overdue buckets), **90+ Days Exposure** (the 90+ bucket), **AMs Needing Follow-up** (AMs whose latest customer contact is older than 20 days or missing: "No contact in 20+ days").
  - "Last contact" is the latest comment or email in the customer's chatter.
  - Per customer: **Statement** (outstanding invoices with age and **Linked Tender**: contract, collected, outstanding, to invoice, "Invoice n of m"), **Log contact** (posts a note on the customer), **Open Tender ↗**.
  - Toggle **My Portfolio / All Account Managers**. Non-managers are always forced to "my".
- **Tender Pipeline** tab: **won** tenders with **Contract** (expected_revenue_cc), **Collected**, **Outstanding** and **To Invoice** = max(contract − total invoiced, 0).
  - Filters: AM, **Period** (invoices due in a date range; "Due in period"), **Invoicing Scope** (active, excluded only, or all).
  - Fully invoiced and fully collected tenders drop off the list. Excluded tenders stay listed but never count in the KPIs.
  - From delivery (payment_ar): each row also carries the tender's **payment milestones**, a "Next: date · amount" line under To Invoice (red when late) and the scheduled total.
  - From delivery 16.0.1.72.0: each closed-short milestone shows its amount and reason ("… closed short"), and the tender window shows the closed-short total. Next and "scheduled to invoice" count only what is still to invoice.
- **Tender form (won/prequalified)**: smart buttons **Collected %**, **Outstanding** and **To Invoice**, plus a **Collections** tab with:
  - a pipeline bar;
  - **Exclude from Collections Pipeline** with a required **Exclusion Reason** (tracked);
  - a list of posted invoices.
  - Note: these tender.initial fields (ar_collected, ar_outstanding, ar_to_invoice, ar_collection_pct, ar_pipeline_exclude, ar_pipeline_exclude_reason) and view `view_tender_form_collection_inherit` do **not** appear in cov-1213 as UNCOVERED, yet nothing in the portal documents them. The scanner seems to miss them; see the questions below.
- **AR Snapshot Settings** (menu **Accounting › Customers › AR Snapshot Settings**, managers only; opens a single record per company):
  - **Active**; **Frequency**: Daily, Weekly, Fortnightly, Monthly; **Day**: Mon–Fri; **Send Hour (EAT, 0–23)**.
  - **Recipients**: "Each AM (own portfolio only)", "All AMs + Finance CC", "Finance only (all AMs)"; **Finance Email(s)** (comma-separated, required unless AM-only); **Last Sent**.
  - Button **Send Test Now**, which asks: "This will send a test snapshot email to all configured recipients (subject prefixed with [TEST]). Proceed?" Afterwards a notice says "Test snapshot sent to: …" or "No recipients configured — add AMs or a finance email."
- **Cron "AR Collections — Snapshot Email"**: runs daily, first at about 07:00. It decides whether today is due:
  - weekly: on the set Day;
  - fortnightly: on the Day and at least 14 days since the last send;
  - monthly: at least 28 days since the last send and on the Day; with no previous send, the 1st of the month.
  - Email template "AR Collections Snapshot". Subjects: "AR Collections Snapshot — {AM name}" for each AM with a work email, and "AR Collections Snapshot — All Account Managers" to finance. The table has columns Customer/AM, Current, 1–30d … 90+d, Total.
- **Groups**: **AR Collections User** ("Can view own customer AR portfolio") and **AR Collections Manager** ("Can view all account managers and configure snapshot settings"). No category; nobody is assigned them by hand. They are implied as follows:
  - Accounting user (account.group_account_user) → AR user
  - Accounting adviser/manager (account.group_account_manager) → AR manager
  - Tender **Account Manager** and **Head of Channel** (group_channel_manager) → AR user (own portfolio)
  - **Head of Commercial** and Tender **Administrator** → AR manager (everyone)

| Item | Class | Item ids | Pages/illustrations affected | Proposed action |
|---|---|---|---|---|
| AR Collections dashboard | NEW to portal | tritel_tender_tracker:client_action:action_tritel_ar_dashboard; :wizard:tritel.ar.collections; :menu:menu_ar_collections_accounting; :menu:menu_ar_collections_tenders | none | New concept `tenders/concepts/ar-collections` "AR Collections" (roles account-manager, head-commercial, head-channel, finance). New how-to `tenders/how-to/collections/chase-overdue-invoices` "Chase overdue invoices from AR Collections" (account-manager, finance). New calculation `tenders/calculations/ageing-and-collection` "Ageing buckets and collection figures". New illustrations `tenders/ar-dashboard`, `tenders/ar-pipeline`. |
| Tender Pipeline + payment milestones | NEW | (delivery payment_ar.py, owned; no item ids) | none | Section in the concept/how-to; how-to `tenders/how-to/collections/exclude-a-tender-from-collections` "Exclude a tender from the collections pipeline" (account-manager, head-commercial). |
| Snapshot settings, email, cron | NEW | :model:tritel.ar.snapshot.config; :selection:tritel.ar.snapshot.config.frequency; .day_of_week; .recipients_mode; :menu:menu_ar_snapshot_config_accounting; :cron:ir_cron_ar_snapshot; :mail_template:mail_template_ar_snapshot | none | How-to `tenders/how-to/collections/schedule-ar-snapshots` "Schedule the AR snapshot email" (finance, head-commercial). Illustration `tenders/ar-snapshot-settings`. |
| AR groups and implied roles | NEW | :group:group_ar_user; :group:group_ar_manager; :group:account.group_account_user; :group:account.group_account_manager; :group:tritel_tender_tracker.group_account_manager; :group:tritel_tender_tracker.group_channel_manager; :group:tritel_tender_tracker.group_hod_commercial; :group:tritel_tender_tracker.group_administrator | tenders/who-can-do-what, roles/finance-and-accounts, roles/commercial, roles/channel | Add rows. Map the account.* entries in the manifest to the who-can-do-what page (they are implied_ids extensions, not new groups). |
| Tender Collections tab and smart buttons | NEW (scanner gap) | fields on tender.initial ar_* (not in the report) | tender form pages; reference/fields/tenders | Document in the concept page; add the fields to src/data/fields/tenders.yaml. |
| Fold / bridge retirement | NO-OP | (module moves) | none | none |

## B. Gap Closure (tritel_project_delivery 16.0.1.50.0 → 1.73.0)

**What "a gap" is.** A gap (`delivery.gap`, "Gap to close") is a kind of record that needs fixing. It has a rule in code ("the same one its screen uses"), an **area**, an **owner**, a **rhythm** and a **target date**, and a **state**: Active, Paused or Closed. There are 21 seeded gaps (noupdate, so finance's edits stick). They are grouped in five areas:
- **Cost accounts on purchasing** (5):
  - Orders without a cost account, to bill
  - Orders without a cost account, fully billed
  - RFQs without a cost account (daily)
  - Cost accounts to sort out (monthly)
  - Posted without a cost account (finance override)
- **Bills and spend** (3):
  - Bills without a cost account
  - Bills from a tender order without the tender (monthly)
  - Untagged bank and petty cash spend
- **Cash and bank** (3):
  - Payments and receipts not matched to the bank
  - Open orders past their expected date
  - Open orders over a year late (monthly)
- **Delivery projects** (9):
  - Projects without an approved first schedule
  - Projects without an approved budget
  - Projects without a payment schedule
  - Orders not assigned to a project
  - Contract sums kept from before the split
  - Payment milestones reached, not invoiced (daily)
  - Projects not linked to a won tender (monthly)
  - Invoices not linked to a payment milestone
  - Payment milestones invoiced above their amount
- **People** (1, 16.0.1.52.0): Running contracts without a signed copy ("Running employee contracts that have not been signed through Sign or uploaded as signed on paper (including those sent and still awaiting signature)"). It is fixed at tritel_hr.action_contracts_unsigned.

Gaps with no rhythm listed above are weekly on Monday. Each gap shows "What counts", "Where it is fixed" and the **Open Where It Is Fixed** button.

**How it is computed**
- **Snapshots** (`delivery.gap.snapshot`) record the count (Open), the amount, Closed and New since the previous snapshot, and every record (`delivery.gap.item`). The first snapshot is the **Starting point**.
- The **record ledger** (`delivery.gap.record`) keeps First seen, Last seen, Closed on, "Came back" (times reopened) and Days open. From it the gap gets:
  - **Closed since the start**;
  - **New since the start** (open records not in the starting point);
  - **Oldest open (days)**;
  - trend now against the start (Falling/Flat/Growing).
- **Cron "Gap Closure: take due snapshots"** runs daily at 02:00 UTC (05:00 EAT) and takes the active gaps that are due, then sets the next date:
  - daily: tomorrow;
  - weekly: the next chosen weekday;
  - monthly: the set day, capped at month end.
  - Daily gaps keep their snapshot items for 90 days; after that only the counts stay.
- **Auto-pause:** after 4 snapshots in a row at zero (at most one zero counts per day, from 1.73), the gap pauses and posts "4 snapshots in a row at zero: snapshots are paused. Resume the gap if it comes back." to the owner, or to Delivery Finance users when there is no owner.
- **Form buttons:**
  - **Take Snapshot Now**: a manual snapshot counts as the scheduled one when the gap was due today or earlier.
  - **Pause** and **Resume**.
  - **Close**, which asks "Close this gap? Its snapshots stop; the history stays and it can be resumed."
  - **Reset Starting Point**, which asks "Use the last snapshot as the new starting point?" and posts "Starting point reset to the snapshot of %s (%s records)."
- **Form tabs:** Still open, Closed since the start, New since the start, Snapshots.
- **Errors:**
  - "%s is closed. Resume it first."
  - "%s has no snapshot yet."
  - "No screen is set for %s."
  - "This gap no longer exists. Refresh the board."

**Board** (client action `tritel_gap_board`; 1.51, 1.69, 1.73). Menus: **Accounting › Budgets › Gap Closure** (parent menu_acc_project_budgets, renamed "Budgets" in 1.32; the portal still says "Project Budgets") and **Budgets › Gap Closure** (the Budgets app). Both need Cash Outlook or Gap owner. The board's **List** link opens the list view.
- **Each card shows:**
  - Now against the start;
  - a sparkline of the last 12 snapshots;
  - closed and new since the start;
  - oldest open;
  - target, red when passed with records still open;
  - rhythm ("Weekly · Monday", "Monthly · day 1");
  - owner and "Fixed in: …";
  - a pause/resume switch.
- **Filters:**
  - state and area;
  - **Owner**: All owners, No owner, Me, or each owner with counts (1.73, replacing "My gaps", for those who see every gap);
  - **trend chips**: All, Rising, Dropping, Constant, Not measured yet;
  - **Compared with**: the last snapshot (the default, now against the one before) or the start.
  - Badges read "Rising +3", "Dropping -2", "Constant" or "Not measured yet".
  - The chip and comparison are remembered per user (res.users.gap_board_prefs).
- **Snapshot now** (1.73) works on the active gaps shown. Its confirmation reads: "Take a snapshot of these N gaps now? Each one counts as its scheduled snapshot when it was due today or earlier. The first snapshot of a gap can take a few seconds." Then a notice says "N snapshots taken[, M skipped (no longer active or not yours to change)]", with "Failed: …" when a gap fails.
- **Empty board:** "No gaps here. Gaps you own, or all gaps for finance, the MD and the Head of Delivery, appear on this board."

**Who sees what.**
- Every gap: the **Cash Outlook** group, which Delivery Finance, Head of Delivery and the accounting manager imply. The MD gets it through Delivery Settings (per the comment).
- Own gaps only: **Gap owner** (group_gap_owner, "Owns at least one gap… Set by the gaps' Owner"; kept in sync automatically from the Owner field).

**Monday summary** (cron "Gap Closure: Monday summary to owners", weekly at 02:30 UTC, 05:30 EAT):
- one message per owner, or to each Delivery Finance user for gaps with no owner;
- subject "Gap Closure: your gaps this week";
- intro "Your gaps this week. Green means fewer than a week ago, red means more.";
- columns Gap, Now, A week ago, At the start, Closed / new this week, Oldest open (with days), plus "target … passed";
- a link "Open the Gap Closure board";
- paused gaps and gaps with no snapshot are left out.

| Item | Class | Item ids | Pages affected | Proposed action |
|---|---|---|---|---|
| Gap model and snapshots | NEW | tritel_project_delivery:model:delivery.gap; :selection:delivery.gap.area; .rhythm; .weekday; .state; .trend; :model:delivery.gap.snapshot; :model:delivery.gap.item; :model:delivery.gap.record; :selection:delivery.gap.record.state | none | Concept `projects/concepts/gap-closure` "Gap Closure" (delivery-finance, finance, head-delivery, md). Calculation `projects/calculations/gap-snapshots` "How gap snapshots count closed, new and still open". Reference table of the 21 gaps. |
| Board and menus | NEW | :client_action:action_gap_board; :menu:menu_acc_gap_closure; :menu:menu_budgets_gap_closure | projects/menus, matrix-menus illustration | Report `projects/reports/gap-closure-board` "Read the Gap Closure board". How-to `projects/how-to/approvers/run-a-gap` "Own a gap: snapshot, pause, reset the starting point" (delivery-finance, plus gap owners). Illustration `projects/gap-board`. |
| Crons | NEW | :cron:ir_cron_gap_snapshots; :cron:ir_cron_gap_weekly_summary | none | "What happens next" sections and the concept page. |
| Gap owner group | NEW | :group:group_gap_owner | projects/who-can-do-what | Add row. Its role id probably maps to delivery-finance or "everyone"; see the questions. |
| People gap / tritel_hr | NEW (cross-addon) | (gap_contracts_unsigned record, no id) | none | List it in the gaps reference. Link to HR docs if they ever exist. |

## C. Project schedule changes (16.0.1.44.0; first schedule 16.0.1.45.0)

**Summary.** The approved completion date now belongs to the project, no longer to the budget.
- **First schedule** (schedule change #1, kind "First schedule"): the PM clicks **Set First Schedule** on the project's new **Schedule** tab, or on a draft budget whose banner reads "The project has no approved completion date yet. Set its first schedule and have it approved by the Head of Delivery before submitting this budget.". The Head of Delivery approves; no reason and no MD are needed. A first budget can only be submitted once this is approved.
- **Later changes** (kind "Change"): **Request Schedule Change** with **New completion date** and **Reason**, then **Submit for Approval**. The Head of Delivery approves; the **MD** also approves when **Days after the first approved date** (slip) is more than Delivery Settings `md_days`. This rule moved here from budgets.
- **Other buttons:** **Return**, which needs a "Note for the project manager" and creates the to-do "Schedule change returned", and **Withdraw** ("Withdraw this schedule change?").
- States: Draft, Waiting for approval, Approved, Withdrawn. To-dos: "Approve schedule change" and "Approve schedule change (MD)".
- **On approval**, the change moves:
  - the project end date;
  - the "Runs to" of open budgets;
  - the accounting budget's end date (completion + budget tail days).
  - It also posts "Schedule change approved / Completion: old → new (+n days) / +n days after the first approved date / Reason: …".
- **Schedule tab** contents:
  - **Approved completion date**, **First approved completion** and **Days after the first approved date**;
  - the change in progress, with the button **Open Change in Progress**;
  - an editable **Milestones** list (name, Date, payment type, amount, reached). Every date change is logged on the project as "Milestone date changed / name: old → new";
  - **History** of all changes.
- **Rule:** no open milestone may fall after the approved completion date. Retention and recurring payments are excepted, and closed-short milestones are ignored on submit.
- **Menus:**
  - **Project › Delivery › To approve › Schedule Changes** (Head of Delivery; default filter "Waiting for Me"; empty: "Nothing waiting for you").
  - **Project › Delivery › Projects › Schedule Changes** (everyone in Delivery).
  - Filters: Waiting for Me, My Projects, Open, Waiting for Approval, Approved, Changes.
- **My Actions** groups: "Schedule changes sent back to you", "Schedule changes in progress", "Schedule changes to approve", "Schedule changes to approve (MD)". The milestone hint now reads "…or change their date on the project's Schedule tab."
- **Messages (verbatim):**
  - "Only a draft schedule change can be submitted."
  - "Only the project manager or the Head of Delivery can submit a schedule change."
  - "%s already has an approved first schedule. Request a schedule change instead."
  - "%s has no approved completion date yet. Set its first schedule first."
  - "Set the completion date." / "Set the new completion date."
  - "The new completion date is the same as the approved one (%s)."
  - "Explain the reason for the change."
  - "These milestones are after the completion date (%(date)s):\n• name: date (n days after)\n\nPick %(last)s or later, or move these milestones on or before %(date)s on the project's Schedule tab."
  - "%s is already waiting for approval. Withdraw it or wait for it first."
  - "This change needs the MD, but no MD is set in Delivery Settings."
  - "Write a note for the project manager before returning the change."
  - "Only a draft or withdrawn schedule change can be deleted. Withdraw it first."
  - "This schedule change is %s; it can no longer be edited."
  - "You can only write a return note on a schedule change."
  - "Link this project to its won tender first."
  - "Only the project manager or the Head of Delivery can request a schedule change."
  - The milestone guard: "%(name)s (%(date)s) is after the approved completion date of %(project)s (%(completion)s). Pick a date on or before it, or request a schedule change on the project first."
- **payment_schedule_warning** (payment_milestone.py:171) belongs to Payment Milestones (16.0.1.38–41), not to schedule changes. It is a computed banner on the Payment Schedule tab with two messages: "No contract sum: assign the tender's orders or set a planned share (Split across Projects on the tender), or use fixed amounts." and "The schedule covers %.1f%% of the contract value, not 100%." It is appended to the chatter on confirmation. Document it on the payment-schedule pages (the payment-milestones owner).

| Item | Class | Item ids | Pages affected | Proposed action |
|---|---|---|---|---|
| Schedule change model and flow | NEW | tritel_project_delivery:model:project.schedule.change; :selection:project.schedule.change.kind; :selection:project.schedule.change.state; :field:project.project.schedule_change_ids; :field:project.project.first_completion_date; :field:project.project.schedule_slip_days; :field:project.project.schedule_open_id | see D (all date pages) | New how-to `projects/how-to/delivery-pm/set-the-first-schedule` "Set the project's first schedule". New how-to `projects/how-to/delivery-pm/request-a-schedule-change` "Request a schedule change". New how-to `projects/how-to/approvers/approve-a-schedule-change` (head-delivery, md). New workflow `projects/workflows/schedule-change` (states). New concept `projects/concepts/project-schedule` "The project schedule". Illustrations `projects/pm-schedule-tab`, `projects/schedule-change-form`. |
| Menus | NEW | :menu:menu_delivery_schedule_changes_mine; :menu:menu_delivery_schedule_changes | projects/menus, matrix-menus | Add. |
| payment_schedule_warning | NEW (other area) | :field:project.project.payment_schedule_warning | payment schedule pages | Hand to the payment-milestones discovery. Quote the two messages. |

## D. REMOVED items

1. **`project.delivery.baseline.milestone`** was removed in 16.0.1.45.0 "budgets carry money only".
   - The budget's **Milestones** tab is gone. **Completion date** became a read-only "Runs to" that follows the project. "Days vs previous" and "Days vs original" are gone. Budget Compare has no Dates tab, summary date or Excel sheet.
   - The MD rule for budget revisions is now money only. The approvals note reads "Head of Delivery approves every budget… Dates are approved separately, as schedule changes on the project."
   - The to-do summary is now "Approve delivery budget: Head of Delivery" (was "…: dates"). The button reads "Approve (Head of Delivery)".
   - **Replaced by:** the project's Schedule tab and project.schedule.change (C).
2. **Budget Available button** (`view_ext:purchase.purchase_order_form:button:budget-available`) was removed in 16.0.1.21.1.
   - **Replaced by:** one **Project** smart button (view `purchase_order_form_projects`). It shows the project code with budget left or over for delivery projects, in red when over or when the order goes over plan, and "N Projects" when there are several. Its help text: "Left = the approved budget minus what is committed on open orders and already spent, before VAT".

| Item | Class | Item ids | Pages/illustrations affected | Proposed action |
|---|---|---|---|---|
| Budget milestones | REMOVED | tritel_project_delivery:model:project.delivery.baseline.milestone | Manifest: end-to-end/project-to-delivery-kpi, projects/concepts/approvals, projects/concepts/baselines, projects/faq, projects/how-to/approvers/approve-dates, projects/how-to/approvers/cost-types-and-categories, projects/how-to/delivery-pm/fix-a-returned-baseline, projects/how-to/delivery-pm/my-actions, projects/how-to/delivery-pm/send-for-approval, projects/how-to/delivery-pm/set-dates-and-milestones, projects/index, projects/workflows/baseline. Also from grep: projects/how-to/delivery-pm/request-a-revision ("Days vs previous", milestones), projects/how-to/delivery-pm/build-a-baseline, projects/how-to/approvers/approve-a-large-revision (MD days rule), projects/calculations/revisions-and-approvals, projects/concepts/delivery-kpi and calculations/close-and-kpi ("Approved completion date (of the latest approved Delivery Budget)"), projects/concepts/client-delays ("request a revision instead"), faq "Why can't I edit the completion date?" (old message). Illustrations: projects/pm-baseline-milestones, projects/appr-approve-dates, projects/concept-baseline-form, projects/pm-revision-form, projects/calc-revision-approvals, projects/appr-md-approve, projects/matrix-closeout-setup. | **Retire** `projects/how-to/delivery-pm/set-dates-and-milestones` and redirect to the new `set-the-first-schedule`. **Retire** `projects/how-to/approvers/approve-dates` and redirect to `approve-a-schedule-change`. Rewrite the rest: Head approves every budget (not "dates"); MD on revisions = budget % only; deadline = project's approved completion date. Drop pm-baseline-milestones and appr-approve-dates and redraw the rest without the Milestones tab and day deltas. Remove the item from the manifest. |
| Budget Available | REMOVED | tritel_project_delivery:view_ext:purchase.purchase_order_form:button:budget-available | Manifest: projects/concepts/budget-tracking, projects/how-to/approvers/check-an-order-against-the-budget, projects/reports/project-at-a-glance, projects/workflows/budget-status. Grep also finds projects/faq ("Why do 'Budget status' and 'Budget Available'… disagree?"), projects/calculations/tracking-figures, whats-new.mdx (historical; keep), src/data/glossary/projects.yaml "Budget Available", src/data/fields/projects.yaml:188. Illustration: projects/appr-order-budget (smart label "Budget Available"). | Rename to the **Project** button with new wording (project code / Left / Over / N Projects). Update the glossary term (rename or retire with "formerly"), the fields yaml and the FAQ heading. Redraw appr-order-budget. Map the new item (Project button / purchase_order_form_projects view) in the manifest if the scanner lists it. |

## E. Org charts (tritel_tender_tracker 16.0.1.29.1, 16.0.1.30.0)

These changes affect layout and behaviour only; no new fields, menus or messages.
- Wide charts scroll fully left, open scrolled to the middle and keep the middle in view when zooming (CSS zoom).
- Hierarchies sit centred side by side with the biggest in the middle. People with no manager and no team go on either side.
- The full screen opens as wide as the chart plus a margin.
- Dragging near an edge scrolls. Dragging a head brings their team, dimmed and labelled "<name> + N people".
- **New "−" / "+" under each head** collapses the team ("N hidden"; tooltip "Hide the people under this role" / "Show the people under this role"). It is remembered per user in the browser.
- **The side panel is closed until a card is clicked; clicking the selected card again closes it** (toggle "Hide panel" / "Show panel").
- The compact chart on Key people gets the centred layout. Parking is HR-only; on the organogram a drop on empty space still means "reports to nobody".

| Item | Class | Item ids | Pages affected | Proposed action |
|---|---|---|---|---|
| Organogram layout | CHANGED (behaviour) | none (static files only) | tenders/how-to/account-plans/map-the-customer-organogram (verified 1a4b0b4). Step 5 says "**−** and **+** zoom", which now clashes with the new per-head −/+. Step 9 says "Click a card to see the person in the panel" (still true; add "click it again to close"). Illustrations tenders/plan-organogram-full and plan-organogram-compact draw the panel open; fine as long as a card is selected. | Small edit: distinguish the zoom −/+ from the per-head **−/+** that hides a team ("N hidden"), mention edge-scroll and team drag in step 8, add a Good-to-know on wide charts. Optionally add the fold control to plan-organogram-full. Bump verified_commit. |

## Where AR Collections and Gap Closure belong

- **AR Collections → Tenders (module `tenders`)**, in a new sidebar group "Collections" (`tenders/concepts/ar-collections`, `tenders/how-to/collections/*`). Reasons:
  - its code, groups and manifest addon are tritel_tender_tracker, already in the `tenders` module's addons, so coverage maps there with no manifest restructuring;
  - it is organised by account manager and tender;
  - it has a Tender Manager menu.
  - Add cross-links from roles/finance-and-accounts and from the Projects payment-milestone pages, since the payment-milestone columns come from delivery. A separate Finance section isn't justified yet: the coverage tool assigns items by addon, and a Finance module would need its own addons/watch, duplicating tritel_tender_tracker ownership.
- **Gap Closure → Projects (module `projects`)**, near Cash Outlook and Cost Account Gaps in the Accounting › Budgets area. Its addon is tritel_project_delivery and most gaps are delivery/cost-account checks. Write the concept page with roles finance/delivery-finance/md, and link from roles/finance-and-accounts and roles/md-and-board.
- **Revisit later:** if a "Finance" role-path grows (Cash Outlook, Budgets app, Gap Closure, AR Collections), a `roles/finance-and-accounts` journey page can stitch them together without moving pages.

## tritel_hr

- It is in no module's `addons` or `watch` in docs-manifest.json; only tritel_hr_leave, under `leave`, is.
- tritel_project_delivery now **depends** on tritel_hr (63c52a26) for the People gap. By the manifest's own convention ("X depends on it"), add `{addon: tritel_hr, reason: "tritel_project_delivery depends on it: the People gap in Gap Closure"}` to `projects.watch`.
- tritel_hr is large (42 commits in range): contracts through Sign, job descriptions, the Structure Editor, employee Documents / My Documents, signed for the Board. It deserves its **own HR module** later. Do not fold it into Projects or Tenders, and leave it out of this sync's scope.

## Ambiguities / questions (quoting code)

1. **AR send hour unused.** `send_hour = fields.Integer(default=7, string='Send Hour (EAT, 0–23)')`, but `_cron_send_snapshot` never reads it and the cron runs once a day from about 07:00. Document as "sent with the daily run (around 07:00)"? Or report it as a bug?
2. **Monthly with a previous send:** `should_send = (days_since >= 28 and dow == config.day_of_week)`. So the send is "the first chosen weekday at least 28 days after the last", not a calendar date. Confirm the wording.
3. **Contract basis differs.** The tender form and pipeline use `expected_revenue_cc`, but the customer statement's tender window uses `t.expected_revenue` (`to_invoice = max(t.expected_revenue - total_invoiced, 0)`). Figures can differ for foreign-currency tenders.
4. **Scanner gap.** The tender.initial ar_* fields and the Collections tab view are not listed in cov-1213 (neither COVERED nor UNCOVERED). Should they be added to the manifest by hand?
5. **Group items in the manifest.** The AR items `account.group_account_user` and friends are implied_ids extensions of existing groups. Should they map to who-can-do-what, or be marked TECHNICAL?
6. **Gap snapshot timing.** The comment says "Nightly job (05:00)" while the cron nextcall is 02:00 (server UTC). Use "05:00 East Africa time" for the snapshots and "Monday 05:30" for the summary?
7. **Who sees the MD's gaps.** The cash outlook comment says "the Head of Delivery and the MD (from Delivery Settings)", but group_cash_outlook in XML is implied only by delivery_finance, delivery_head and account.group_account_manager. How does the MD get it? (Check cash_outlook.py / settings; not verified here.)
8. **Leftover "Dates approved".** Budget approval by the Head still posts `{'head': _('Dates approved'), …}` (baseline.py:384) although budgets no longer carry dates. Use the screen wording, and flag it to the developer?
9. **Menu name.** The Gap Closure parent `menu_acc_project_budgets` is renamed "Budgets" (budget_menus.xml), but the portal still uses "Accounting, Project Budgets". The other sync agent owning 1.32 should align.
10. **Gap owner role.** group_gap_owner is assigned automatically from the Owner field. Which portal role id fits (any user)?

## Real data not to document

- The AR dashboard, emails and pipeline show real customers, account managers' names and work emails, invoice numbers and amounts. Use "Customer A", "Account manager A", "KES 120,000"-style dummies, as the existing pages do.
- The Finance Email(s) setting holds real addresses.
- Gap records list real order/bill/project/contract names and the employee contracts (People gap). Never screenshot them.
- Gap owners are real users. The Monday summary goes to named people.
- The tritel_hr commits mention signatories and the Board; contracts hold salaries and ID numbers. Do not document any of that.
- No real names were copied into this report.
