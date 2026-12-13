# Notes for W8 from W5 (AR Collections + organogram), 13 Dec 2026

Code: tritel-addons origin/16.0 = ce84633e2abd9fcc5cd5c3e14931937960f148c0 (tritel_tender_tracker 16.0.1.33.0).
All ★ changes below are exact text for W8 to apply. Nothing here was written to a ★ file.

## Pages and illustrations W5 created or changed (for links and the manifest)

New pages (frontmatter `module: tenders`, sidebar group "AR Collections" = `tenders/collections`):
- `tenders/collections/ar-collections` (concept, order 1) "AR Collections"
- `tenders/collections/chase-overdue-invoices` (how-to, order 2) "Chase overdue invoices"
- `tenders/collections/the-collections-pipeline` (how-to, order 3) "Work the collections pipeline"
- `tenders/collections/schedule-ar-snapshots` (how-to, order 4) "Schedule the AR snapshot email"
- `tenders/collections/ageing-and-collection-figures` (calculation, order 5) "Ageing buckets and collection figures"

New illustrations: `tenders/ar-dashboard`, `tenders/ar-statement`, `tenders/ar-pipeline`, `tenders/ar-tender-collections`,
`tenders/ar-snapshot-settings`, `tenders/ar-snapshot-email`, `tenders/ar-calc-ageing`, `tenders/ar-calc-collection`,
`tenders/ar-matrix` (matrix, on who-can-do-what).

Changed: `tenders/who-can-do-what` (new "## AR Collections" section, anchor `#ar-collections`, + roles-table row),
`tenders/index` (Collections bullet + menu row), `tenders/how-to/account-plans/map-the-customer-organogram`
(16.0.1.29.1 / 16.0.1.30.0), illustrations `tenders/plan-organogram-full` (Hide panel button, new hint text, "2 hidden")
and `tenders/plan-organogram-compact` (header verified_commit only).

## 1. Manifest (docs-manifest.json, module `tenders`): page mappings for every uncovered id (ar-gap-schedule.md §A)

| Item id | pages | illustrations |
|---|---|---|
| tritel_tender_tracker:client_action:action_tritel_ar_dashboard | tenders/collections/ar-collections, tenders/collections/chase-overdue-invoices, tenders/collections/the-collections-pipeline | tenders/ar-dashboard, tenders/ar-statement, tenders/ar-pipeline |
| tritel_tender_tracker:wizard:tritel.ar.collections | tenders/collections/ar-collections, tenders/collections/chase-overdue-invoices, tenders/collections/ageing-and-collection-figures | tenders/ar-dashboard, tenders/ar-calc-ageing |
| tritel_tender_tracker:menu:menu_ar_collections_accounting | tenders/collections/ar-collections, tenders/collections/chase-overdue-invoices | tenders/ar-dashboard |
| tritel_tender_tracker:menu:menu_ar_collections_tenders | tenders/collections/ar-collections, tenders/collections/the-collections-pipeline, tenders/index | tenders/ar-dashboard, tenders/ar-pipeline |
| tritel_tender_tracker:menu:menu_ar_snapshot_config_accounting | tenders/collections/schedule-ar-snapshots | tenders/ar-snapshot-settings |
| tritel_tender_tracker:model:tritel.ar.snapshot.config | tenders/collections/schedule-ar-snapshots | tenders/ar-snapshot-settings |
| tritel_tender_tracker:selection:tritel.ar.snapshot.config.frequency | tenders/collections/schedule-ar-snapshots | tenders/ar-snapshot-settings |
| tritel_tender_tracker:selection:tritel.ar.snapshot.config.day_of_week | tenders/collections/schedule-ar-snapshots | tenders/ar-snapshot-settings |
| tritel_tender_tracker:selection:tritel.ar.snapshot.config.recipients_mode | tenders/collections/schedule-ar-snapshots | tenders/ar-snapshot-settings |
| tritel_tender_tracker:cron:ir_cron_ar_snapshot | tenders/collections/schedule-ar-snapshots | tenders/ar-snapshot-settings, tenders/ar-snapshot-email |
| tritel_tender_tracker:mail_template:mail_template_ar_snapshot | tenders/collections/schedule-ar-snapshots | tenders/ar-snapshot-email |
| tritel_tender_tracker:group:group_ar_user | tenders/collections/ar-collections, tenders/who-can-do-what | tenders/ar-matrix, tenders/ar-dashboard |
| tritel_tender_tracker:group:group_ar_manager | tenders/collections/ar-collections, tenders/who-can-do-what | tenders/ar-matrix, tenders/ar-dashboard |
| tritel_tender_tracker:group:account.group_account_user | tenders/who-can-do-what, tenders/collections/ar-collections | tenders/ar-matrix |
| tritel_tender_tracker:group:account.group_account_manager | tenders/who-can-do-what, tenders/collections/ar-collections | tenders/ar-matrix |
| tritel_tender_tracker:group:tritel_tender_tracker.group_account_manager | tenders/who-can-do-what, tenders/collections/ar-collections | tenders/ar-matrix |
| tritel_tender_tracker:group:tritel_tender_tracker.group_channel_manager | tenders/who-can-do-what, tenders/collections/ar-collections | tenders/ar-matrix |
| tritel_tender_tracker:group:tritel_tender_tracker.group_hod_commercial | tenders/who-can-do-what, tenders/collections/ar-collections | tenders/ar-matrix |
| tritel_tender_tracker:group:tritel_tender_tracker.group_administrator | tenders/who-can-do-what, tenders/collections/ar-collections | tenders/ar-matrix |

**Group ids → who-can-do-what (question 5 of the report):** map all eight group items above to `tenders/who-can-do-what`
(do NOT mark them TECHNICAL). The six `implied_ids` extensions are exactly what the new "AR Collections" section and the
`tenders/ar-matrix` grid describe (who gets the user level and who the manager level). Every illustration header
already carries the matching `# docs-sync: shows` lines.

**Scanner gap (question 4):** the tender.initial fields `ar_collected`, `ar_outstanding`, `ar_to_invoice`,
`ar_collection_pct`, `ar_pipeline_exclude`, `ar_pipeline_exclude_reason` and view `view_tender_form_collection_inherit`
are not listed in cov-1213 at all. If they are added to the manifest by hand, map them to
`tenders/collections/ar-collections`, `tenders/collections/the-collections-pipeline`,
`tenders/collections/ageing-and-collection-figures` and illustration `tenders/ar-tender-collections` (and
`tenders/ar-calc-collection` for the four computed ones).

Also bump `modules.tenders.last_synced_commit` to ce84633e… (W8's call with the other tenders agents: W7 also touches tenders pages).
`tritel_project_delivery/models/payment_ar.py` and `static/src/payment_ar/*` are cited in the sources of
ar-collections, chase-overdue-invoices, the-collections-pipeline and ageing-and-collection-figures. `tenders.watch` already
lists tritel_project_delivery, so nothing to add.

## 2. Glossary: `src/data/glossary/tenders.yaml` (append)

```yaml
- term: AR Collections
  aliases: [accounts receivable, receivables]
  definition: "The screen under Accounting › Customers and Tender Manager that shows what customers still owe on posted invoices, aged by due date and grouped by account manager, and what each won tender has collected and still has to invoice."
  module: tenders
  see: [tenders/collections/ar-collections]
- term: Ageing bucket
  aliases: [ageing buckets, aging bucket]
  definition: "How far past its due date an open invoice is in AR Collections: Current (not yet due), 1–30, 31–60, 61–90 or 90+ days."
  module: tenders
  see: [tenders/collections/ageing-and-collection-figures]
- term: Tender Pipeline
  aliases: [collections pipeline]
  definition: "The AR Collections tab that lists won tenders with their contract value, what has been collected, what is invoiced but still owed and what is left to invoice."
  module: tenders
  see: [tenders/collections/the-collections-pipeline]
- term: To Invoice
  definition: "On a won tender, its Expected Revenue in KES minus everything invoiced on it so far, never below zero."
  module: tenders
  see: [tenders/collections/ageing-and-collection-figures]
- term: AR snapshot email
  aliases: [AR Collections Snapshot]
  definition: "A scheduled email of the AR Collections ageing table: each account manager gets their own customers, and finance gets every account manager."
  module: tenders
  see: [tenders/collections/schedule-ar-snapshots]
```
Check before adding: no other agent defines "To Invoice" (W3's payment pages may define payment-milestone terms; if W3
defines "To invoice" for milestones, drop mine and keep theirs with my see-link added).

## 3. Fields: `src/data/fields/tenders.yaml` (append these screens after "Tender form, closing tabs")

```yaml
  - name: Tender form, Collections tab
    where: "Tender form › Collections (Won and Prequalified tenders)"
    fields:
      - {label: "Collected (smart button)", meaning: "What has been paid on the tender's posted customer invoices, as a percentage of the Expected Revenue in KES (% Collected).", where: Smart buttons}
      - {label: "Outstanding (smart button)", meaning: "What is still owed on the tender's posted customer invoices.", where: Smart buttons}
      - {label: "To Invoice (smart button)", meaning: "Expected Revenue in KES minus everything invoiced on the tender, never below zero.", where: Smart buttons}
      - {label: Pipeline Overview, meaning: "A bar of collected, outstanding and still to invoice against the Contract Value.", where: Collections tab}
      - {label: Exclude from Collections Pipeline, meaning: "Ticked: the tender leaves the AR Collections pipeline totals (it stays under Excluded). Recorded in the chatter.", where: "Collections tab, Pipeline Settings"}
      - {label: Exclusion Reason, meaning: "Why the tender is excluded. Required when the box is ticked.", where: "Collections tab, Pipeline Settings"}
      - {label: "Invoice, Date, Due, Amount, Outstanding, Status", meaning: "The tender's posted customer invoices; overdue unpaid ones are highlighted, with totals of Amount and Outstanding.", where: Collections tab}

  - name: AR Collections
    where: "Accounting › Customers › AR Collections, or Tender Manager › AR Collections"
    fields:
      - {label: "All AMs / My Portfolio", meaning: "Everyone, or only the customers and tenders where you are the account manager. Only managers see the toggle.", where: Top}
      - {label: "Total Receivable, Total Overdue, 90+ Days Exposure", meaning: "What is still owed in total, past its due date, and more than 90 days past it.", where: "By Account Manager, tiles"}
      - {label: AMs Needing Follow-up, meaning: "Account managers whose customers have had no logged contact for more than 20 days.", where: "By Account Manager, tiles"}
      - {label: "Current, 1–30 Days, 31–60 Days, 61–90 Days, 90+ Days", meaning: "What is still owed, by days past the due date.", where: "By Account Manager, table"}
      - {label: Last Contact, meaning: "The latest message, note or email in the customer's chatter.", where: "By Account Manager, table"}
      - {label: "Statement, Log contact", meaning: "The customer's outstanding invoices; a note posted on the customer.", where: "Customer rows"}
      - {label: "Contract, Collected, Outstanding, To Invoice", meaning: "Per won tender: Expected Revenue in KES, paid, still owed, and left to invoice. Excluded tenders don't count in the tiles.", where: Tender Pipeline}
      - {label: "Active, Excluded, All", meaning: "Which tenders the pipeline lists.", where: Tender Pipeline}
      - {label: "Next: date · amount", meaning: "The next payment milestone still to invoice and what is left on it; red when late.", where: "Tender Pipeline, under To Invoice"}

  - name: AR Snapshot Settings
    where: "Accounting › Customers › AR Snapshot Settings"
    fields:
      - {label: Active, meaning: "Off stops the scheduled email.", where: Schedule}
      - {label: Frequency, meaning: "Daily, Weekly, Fortnightly or Monthly.", where: Schedule}
      - {label: Day, meaning: "Monday to Friday. Hidden for Daily.", where: Schedule}
      - {label: "Send Hour (EAT, 0–23)", meaning: "Shown, but the email goes with the daily morning run whatever it says.", where: Schedule}
      - {label: Recipients, meaning: "Each AM (own portfolio only), All AMs + Finance CC, or Finance only (all AMs).", where: Recipients}
      - {label: Finance Email(s), meaning: "Comma-separated addresses for the all-account-managers email. Required unless Each AM.", where: Recipients}
      - {label: Last Sent, meaning: "When the scheduled email was last due and sent.", where: Status}
      - {label: Send Test Now, meaning: "Sends the email now to the configured recipients with [TEST] in the subject.", where: Header}
```

Organogram screen (existing "Organogram" entry), append:
```yaml
      - {label: "− / + (zoom)", meaning: "Zooms the full-screen chart out and in, keeping the middle in view.", where: "Full screen, top"}
      - {label: "− / + (under a card)", meaning: "Hides or shows the people under that role; a hidden team reads N hidden. Remembered per user in this browser.", where: "Full screen, chart"}
      - {label: "Hide panel / Show panel", meaning: "Closes or opens the side panel. It opens when you click a card and closes when you click the selected card again.", where: "Full screen, top"}
```

## 4. States
None: AR Collections has no workflow.

## 5. Roles paths (★ roles/*.mdx)

**roles/commercial.mdx**, at the end of "## Account Managers" numbered list (after item 18), add a sub-section before "### Account plans":
```md
### Collections

1. [AR Collections](/tenders/collections/ar-collections/)
2. [Chase overdue invoices](/tenders/collections/chase-overdue-invoices/)
3. [Work the collections pipeline](/tenders/collections/the-collections-pipeline/)
4. [Ageing buckets and collection figures](/tenders/collections/ageing-and-collection-figures/)
```
And in "## Head of Commercial" add item 10: `10. [Schedule the AR snapshot email](/tenders/collections/schedule-ar-snapshots/)` (you see every account manager in AR Collections).

**roles/channel.mdx**, "## Head of Channel" list, add:
`7. [AR Collections](/tenders/collections/ar-collections/) and [Chase overdue invoices](/tenders/collections/chase-overdue-invoices/) (your own customers)`

**roles/finance-and-accounts.mdx**, new section after "## Project Delivery" (or inside the Finance-and-budgets grouping W8 builds):
```md
## AR Collections

1. [AR Collections](/tenders/collections/ar-collections/)
2. [Chase overdue invoices](/tenders/collections/chase-overdue-invoices/)
3. [Work the collections pipeline](/tenders/collections/the-collections-pipeline/)
4. [Schedule the AR snapshot email](/tenders/collections/schedule-ar-snapshots/)
5. [Ageing buckets and collection figures](/tenders/collections/ageing-and-collection-figures/)

Accountants see only their own portfolio, which is usually empty; accounting administrators see every account manager.
```

## 6. finance/index.mdx (Finance landing)
"AR Collections" group: the five pages above in that order. One-line intro: *What customers owe, aged by due date and grouped by account manager, and the collections pipeline of won tenders. Its payment-milestone lines come from Projects' payment schedules.*

## 7. What's new (whats-new.mdx), 13 December 2026 entry

```md
**AR Collections (new to the portal):**
- [AR Collections](/tenders/collections/ar-collections/) shows what customers owe, aged **Current**, **1–30**, **31–60**, **61–90** and **90+** days and grouped by account manager, and the **Tender Pipeline** of won tenders: **Collected**, **Outstanding** and **To Invoice**. Account managers see their own customers; the Head of Commercial, Tender administrators and accounting administrators see everyone.
- [Chase overdue invoices](/tenders/collections/chase-overdue-invoices/), [Work the collections pipeline](/tenders/collections/the-collections-pipeline/) (including **Exclude from Collections Pipeline**) and [Schedule the AR snapshot email](/tenders/collections/schedule-ar-snapshots/).
- Won tenders now show **Collected**, **Outstanding** and **To Invoice** buttons and a **Collections** tab. The pipeline shows each tender's next payment milestone, and closed-short amounts appear in the tender window.

**Organogram:**
- On the full-screen organogram, the **−** under a card hides that person's team (*4 hidden*) and **+** shows it again; the **−** / **+** at the top still zoom. The side panel opens when you click a card and closes when you click it again (or use **Hide panel**). Dragging a manager moves their whole team, and holding a card near the edge scrolls. Wide charts open centred. See [Map a customer's organogram](/tenders/how-to/account-plans/map-the-customer-organogram/).
```

## 8. Role ids
No new id needed: AR users fit `account-manager`, `head-channel`, `head-commercial`, `tender-admin` and `finance`.
If W8 adds an `accountant` / accounting-administrator split later, AR Collections is the first place it matters
(accountants get own-portfolio only; accounting administrators get everyone).

## 9. Corrections to ar-gap-schedule.md §A/§E (checked against code)
- **Open Tender ↗** is on the **Tender Pipeline** rows, not per customer. From a customer's statement you click **ⓘ** on an invoice for the **Linked Tender** window, which has **View Tender →**.
- The pipeline scope buttons are **Active / Excluded / All** (tags *Excluded only*, *Active + excluded*). "**Invoicing Scope**" is the label in the Linked Tender window over "Invoice n of m", not the scope filter.
- Excluded tenders are listed only under **Excluded** or **All**, not under the default **Active** (the "stay listed" comment is about the fully-collected skip).
- The payment milestones table is shown only in the Linked Tender window (from a statement). Pipeline rows show only the *Next: date · amount* line; the scheduled total and closed-short total are computed for pipeline rows but not displayed there.
- The toggle labels are **All AMs** / **My Portfolio** (report: "All Account Managers"). **All Account Managers** is the option in the pipeline's AM picker.
- The cron's first run is set to 07:00 of the server clock (`DateTime.now()` at install; normally UTC, so about 10:00 EAT), not necessarily "about 07:00" EAT. Pages say "a daily morning run".
- The organogram −/+ fold control is full-screen only; the plan's compact chart has none and always shows every team.

## 10. Behaviours for the developers (described calmly on the pages)
1. **AM-row "Log contact"** passes the account manager's *employee* id as a *partner* id (`logContact(row.am_id, …)` → `log_contact(partner_id)`), so the note lands on whichever contact has that id. Pages tell users to use the customer row's button.
2. **Send Hour unused**: `send_hour` is never read; the cron runs once a day. Pages: "goes with the daily morning run whatever Send Hour says".
3. **Last Sent advances with nobody to send to**: `config.last_sent = now` runs even if no email was sent.
4. **"as of … EAT" is UTC**: `fields.Datetime.now().isoformat()` labelled EAT in the JS (`asOf`). Pages say it is UTC.
5. **Accountants (account.group_account_user) get AR user = own portfolio only**, which is empty unless they are account managers; finance needs `group_account_manager` to see everyone. Head of Channel sees only themselves, not their team.
6. **Contract basis differs** (report question 3): statement's Linked Tender window uses `expected_revenue` (tender currency); form and pipeline use `expected_revenue_cc`. Pages describe both.
7. **To Invoice ignores closed short** (`ar_to_invoice = max(contract − invoiced, 0)`), while *Next* uses `left` (amount − short − invoiced). Pages explain.
8. **Monthly with no previous send** fires on the 1st of the month whatever the weekday (weekends included); **Daily** also sends at weekends.
9. **Pipeline AM filter vs By Account Manager**: the pipeline filters by the tender's `account_manager_id`, the AM tab by the customer's `account_manager_id`.
10. **Unverified**: the tender form's Collections tab and smart buttons have no groups; whether a user without any accounting/sales access can open a won tender without an access error on `customer_invoice_ids` was not tested. The matrix shows "any internal user: yes".
