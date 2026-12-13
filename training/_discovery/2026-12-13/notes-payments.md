# Notes for W8 from W3 (Payments and cash), 13 Dec 2026

Code: tritel-addons origin/16.0 `ce84633e2abd9fcc5cd5c3e14931937960f148c0`. Every page below is `module: projects`.

## 0. What W3 wrote (for links, index pages and the Finance landing page)

New folder `training-portal/src/content/docs/projects/finance/payments/` (sidebar order in brackets):

| Slug (under /projects/finance/payments/) | Title | Type |
|---|---|---|
| payment-milestones (1) | Payment milestones and the payment schedule | concept |
| payment-milestone (2) | Payment milestone status | workflow |
| build-a-payment-schedule (3) | Build the payment schedule | how-to |
| confirm-a-payment-schedule (4) | Confirm or reopen a payment schedule | how-to |
| mark-a-payment-milestone-reached (5) | Mark a payment milestone reached | how-to |
| invoice-a-payment-milestone (6) | Invoice a reached payment milestone | how-to |
| link-invoices-to-milestones (7) | Link invoices to payment milestones | how-to |
| share-an-invoice-across-milestones (8) | Share one invoice across several milestones | how-to |
| close-the-rest-of-a-milestone (9) | Close the rest of a payment milestone | how-to |
| confirm-a-close-short (10) | Confirm, return or reopen a close-short | how-to |
| payment-milestones-board (11) | Payment Milestones | report |
| cash-outlook (12) | Cash Outlook | report |
| payment-milestone-figures (13) | Expected cash, flags and status | calculation |
| invoice-suggestions-and-amounts (14) | How invoices are suggested and shared across milestones | calculation |
| cash-outlook-figures (15) | How the Cash Outlook is worked out | calculation |

Existing pages edited: `projects/concepts/handover-and-close-out.mdx` (new section "Retention falls due after the handover"), `projects/how-to/delivery-pm/phase-the-spend.mdx` (keyword "payment schedule" replaced by "cash out"; note pointing to payment milestones and Cash Outlook).

New illustrations (all `src/illustrations/projects/`): fin-pay-build-schedule, fin-pay-split-line, fin-pay-confirm-schedule, fin-pay-reopen-schedule, fin-pay-mark-reached, fin-pay-to-invoice, fin-pay-link-invoices, fin-pay-invoice-banner, fin-pay-invoice-allocation, fin-pay-close-rest, fin-pay-confirm-close-short, fin-pay-board, fin-pay-cash-outlook, fin-pay-calc-schedule, fin-pay-calc-expected-cash, fin-pay-calc-close-short, fin-pay-calc-allocation, fin-pay-calc-invoice-amount, fin-pay-calc-whvat, fin-pay-calc-month-end, **fin-pay-matrix** (a `type: matrix` for who-can-do-what; already embedded on the concept page; please embed it in projects/who-can-do-what.mdx too, see §2).

Links to other agents' pages: `/projects/finance/cost-accounts/split-a-tender-across-projects/` (W2, exists) from payment-milestones and build-a-payment-schedule; `/tenders/collections/ar-collections/` (W5) from payment-milestones; `/projects/finance/gap-closure/gap-closure/` (W4, exists) from link-invoices-to-milestones. If W5's slug differs, fix the one link in payment-milestones.mdx ("Overdue invoices of payment milestones are followed up in [AR Collections]…").

Finance landing page (finance/index.mdx): suggested "Payments and cash" blurb:
> **Payments and cash.** Project managers set out when the client pays in each project's [payment schedule](/projects/finance/payments/payment-milestones/), finance confirms it, invoices each milestone once it is reached and links the client's invoices to it. The [Payment Milestones](/projects/finance/payments/payment-milestones-board/) board shows the cash waiting on us and on the client, and the [Cash Outlook](/projects/finance/payments/cash-outlook/) the cash in and out month by month from today's bank balance.

## 1. projects/menus.mdx (+ illustrations/projects/matrix-menus.yaml)

Add to **### Projects** table (after **Client Delays**):

| **Payment Milestones** | Delivery Project Managers, Heads of Delivery, Delivery Finance | The [Payment Milestones](/projects/finance/payments/payment-milestones-board/) board: every payment milestone, its expected cash and who it is waiting on. |
| **Payment Milestones (analysis)** | Heads of Delivery, Delivery Finance | The same milestones as a list, pivot and graph, on the **Open** filter. |

New section after "## Accounting › Project Budgets" (W1 renames that section to **Accounting › Budgets**; Cash Outlook goes inside it, no section heading):

Add row to the Accounting › Budgets table:
| **Cash Outlook** | Cash expected in and out by month from today's bank balance. Delivery Finance, Heads of Delivery, Accounting managers and the MD named in Delivery Settings. See [Cash Outlook](/projects/finance/payments/cash-outlook/). |

New section:
```
## Accounting › Customers

Invoicing users (anyone who can create customer invoices) see these items in the Accounting app's **Customers** menu.

| Item | What it opens |
|---|---|
| **Milestones to Invoice** | Payment milestones reached but not fully invoiced, oldest first, with **Create Invoice**. See [Invoice a reached payment milestone](/projects/finance/payments/invoice-a-payment-milestone/). |
| **Payment Milestones** | The same [Payment Milestones](/projects/finance/payments/payment-milestones-board/) board as under Project › Delivery. |
| **Link Invoices to Milestones** | Customer invoices with a suggested payment milestone, or only partly placed on milestones. See [Link invoices to payment milestones](/projects/finance/payments/link-invoices-to-milestones/). |
| **Invoice Links Made** | Links Odoo made automatically and decisions taken on suggestions, on **Linked automatically** and **Last 7 days**. |
```
Budgets app (W1 owns the Budgets-app section; add this row): **Budgets › Cash Outlook**: Heads of Delivery and the MD (people in the Cash Outlook access who also see the Budgets app). Delivery Finance and accountants don't see the Budgets app; they use Accounting › Budgets › Cash Outlook.

matrix-menus.yaml rows (columns as in the file; y/n):
- Project › Delivery › Projects › Payment Milestones: Delivery PM y, Head y, Delivery Finance y, Accounting manager n, MD n
- Project › Delivery › Projects › Payment Milestones (analysis): PM n, Head y, DF y, AccMgr n, MD n
- Accounting › Customers › Milestones to Invoice / Payment Milestones / Link Invoices to Milestones / Invoice Links Made: invoicing users only (AccMgr y; DF only if also an invoicing user → p)
- Accounting › Budgets › Cash Outlook: Head y (if they have Accounting), DF y, AccMgr y, MD p (named in Delivery Settings)
- Budgets › Cash Outlook: Head y, MD p, DF n, AccMgr n
Header ids to add: menu_delivery_payment_board, menu_delivery_payment_analysis, menu_acc_milestones_to_invoice, menu_acc_payment_board, menu_acc_milestone_link_review, menu_acc_milestone_links_made, menu_acc_cash_outlook, menu_budgets_cash_outlook.
Frontmatter keywords: add "payment milestones", "cash outlook", "milestones to invoice". sources: views/payment_board_views.xml, views/payment_to_invoice_views.xml, views/milestone_links_review_views.xml, views/cash_outlook_views.xml, security/cash_outlook_security.xml.

## 2. projects/who-can-do-what.mdx

New section after "## Handover, close, tracking and set-up":
```
## Payment milestones and cash

<Illustration name="projects/fin-pay-matrix" caption="Who can build, confirm and invoice payment schedules, close milestones short, and open the reports." />

- The project manager builds the payment schedule of the projects they manage; the Head of Delivery, project administrators and finance can edit any draft schedule. Only Delivery Finance and Accounting managers confirm or reopen it.
- Anyone who can edit the schedule can ask to **Close the Rest**; Delivery Finance and Accounting managers confirm, return or reopen it.
- **Create Invoice**, linking invoices and changing what an invoice pays towards a milestone need invoicing rights in Accounting.
- The Cash Outlook is for Delivery Finance, Heads of Delivery, Accounting managers and the MD named in Delivery Settings.
```
Add to the roles table (## The roles) an **Invoicing user** line if there is a table of Accounting roles: "Anyone with the Accounting right to create customer invoices. Invoices payment milestones and links invoices to them."

## 3. projects/how-to/delivery-pm/my-actions.mdx and getting-started/my-actions.mdx

Rows for the "## What you may see" table (code: models/payment_actions.py, payment_to_invoice.py, milestone_links_review.py, my_actions.py):

| **Payment milestones due soon** | Project managers, for payment milestones on their projects due within the "Due soon" days (14) | **Mark reached** |
| **Payment milestones to invoice** | Delivery Finance and Accounting managers (reached and partly invoiced); other invoicing users (partly invoiced only) | **Create invoice**, or **Open draft invoice** when a draft exists |
| **Contract sums changed on confirmed schedules** | Delivery Finance and Accounting managers | (open it) |
| **Close short to confirm** | Delivery Finance and Accounting managers | (open it: confirm or return on the milestone) |
| **Payment milestone invoices overdue** | The **Collections team** in Delivery Settings; Delivery Finance when it is empty | (open it) |

Link card (top of the screen, like "Projects to link"): **Invoices to link to payment milestones** with the count and **Link Invoices**, for Delivery Finance and Accounting managers.

Change the **Overdue milestones** row: "Whoever manages the project; milestones closed short are left out" | **Mark reached**.
Links: [Mark a payment milestone reached](/projects/finance/payments/mark-a-payment-milestone-reached/), [Invoice a reached payment milestone](/projects/finance/payments/invoice-a-payment-milestone/), [Confirm, return or reopen a close-short](/projects/finance/payments/confirm-a-close-short/), [Confirm or reopen a payment schedule](/projects/finance/payments/confirm-a-payment-schedule/), [Link invoices to payment milestones](/projects/finance/payments/link-invoices-to-milestones/).
Illustration pm-my-actions.yaml/appr-md-my-actions are unaffected; optional.

## 4. projects/how-to/approvers/delivery-settings.mdx (+ appr-delivery-settings.yaml)

Six new fields in the **Budgets and cost accounts** group, in this order after **Budget runs past completion (days)** (view: views/delivery_settings_views.xml lines 26–31; models: delivery_settings.py, payment_board.py, recurring_reach.py, payment_actions.py):

| Field | What it does | Default |
|---|---|---|
| **Retention due after handover (days)** | A new retention payment milestone is due this many days after the confirmed handover (defects liability period). | 365 |
| **Days to invoice after reaching** | Added to a milestone's due date to work out its expected cash date before it is invoiced. | 7 |
| **Flag "not invoiced" after (days)** | A reached payment milestone not invoiced after this many days is flagged **Not invoiced**. | 5 |
| **"Due soon" within (days)** | Planned payment milestones due within this many days are flagged **Due soon** and shown to the project manager in My Actions. | 14 |
| **Mark recurring payments reached from** | Each night, recurring payment milestones dated from this day on (schedule confirmed, project open, **Mark reached on its date** ticked) are marked reached on their date. Clearing it turns this off. | the upgrade date |
| **Collections team** | People who see overdue payment milestone invoices in My Actions (**Payment milestone invoices overdue**). When empty, Delivery Finance sees them. | empty |

Add to the **MD** field description: "The MD named here also gets access to the [Cash Outlook](/projects/finance/payments/cash-outlook/)." plus Good to know: "Naming a different MD adds the new one to the Cash Outlook but doesn't remove the previous one; ask a system administrator."
appr-delivery-settings.yaml: add the six fields to the Budgets and cost accounts block with values 365 / 7 / 5 / 14 / 01/12/2026 / Employee C.
Manifest: the six settings fields are not in pm-ids (field ids of delivery.settings), so no manifest entries needed from me unless coverage lists them.

## 5. Glossary (src/data/glossary/projects.yaml)

```yaml
- term: Payment milestone
  aliases: [payment schedule milestone, billing milestone]
  definition: A project milestone that releases a payment from the client - an advance, a work payment, a retention or a recurring fee - with an amount including VAT. Finance invoices it once the project manager marks it reached.
  module: projects
  see: [projects/finance/payments/payment-milestones, projects/finance/payments/payment-milestone]
- term: Payment schedule
  definition: A project's payment milestones together, on its Payment Schedule tab. The project manager builds it in Draft; finance confirms it, which locks the amounts and types, and can reopen it with a reason.
  module: projects
  see: [projects/finance/payments/payment-milestones, projects/finance/payments/build-a-payment-schedule, projects/finance/payments/confirm-a-payment-schedule]
- term: Contract sum
  definition: What the client pays for a project, VAT included, from the tender's confirmed sales order lines assigned to it (or its planned share of the tender until orders are assigned). Percent payment milestones are worked out from it.
  module: projects
  see: [projects/finance/payments/payment-milestones, projects/finance/cost-accounts/split-a-tender-across-projects]
- term: Retention milestone
  aliases: [retention payment]
  definition: A payment milestone of type Retention. It is due a set number of days after the confirmed handover (365 unless changed), not on a fixed date.
  module: projects
  see: [projects/finance/payments/payment-milestones, projects/concepts/handover-and-close-out]
- term: Closed short
  aliases: [close short, Close the Rest]
  definition: The part of a payment milestone that will never be delivered or invoiced. The project manager asks with Close the Rest and finance confirms it; the milestone keeps its amount and the closed part is no longer expected.
  module: projects
  see: [projects/finance/payments/close-the-rest-of-a-milestone, projects/finance/payments/confirm-a-close-short]
- term: Expected cash date
  definition: When a payment milestone's money should arrive - the latest due date of its open invoices once invoiced, otherwise its due date (or today) plus the days to invoice and the client's payment terms.
  module: projects
  see: [projects/finance/payments/payment-milestone-figures]
- term: Milestone suggestion
  aliases: [Certain, Likely, Possible, invoice suggestion, nomination]
  definition: The payment milestone Odoo thinks a customer invoice pays, with a confidence of Certain (linked automatically), Likely or Possible (waiting for finance to Link or reject).
  module: projects
  see: [projects/finance/payments/link-invoices-to-milestones, projects/finance/payments/invoice-suggestions-and-amounts]
- term: Cash Outlook
  definition: The screen of expected cash in and out by month for the next 3, 6 or 12 months, starting from today's bank and cash balance, for finance, the Head of Delivery and the MD.
  module: projects
  see: [projects/finance/payments/cash-outlook, projects/finance/payments/cash-outlook-figures]
```
(Check none of these terms is defined elsewhere; "Retention milestone" chosen to avoid linking the generic word "retention".)

## 6. Fields (src/data/fields/projects.yaml), new screens

```yaml
  - name: Project, Payment Schedule tab
    where: Project › Delivery › Projects › My Delivery Projects or Delivery Projects (open a project), Payment Schedule tab
    fields:
      - {label: Contract sum, meaning: "What the client pays for this project, VAT included, in company currency: the tender's confirmed order lines assigned to it, or its planned share of the tender. Finance recalculates it with the refresh icon.", where: Tab header}
      - {label: Closed short, meaning: "Payment milestone amounts closed short, shown only when there are any. The contract sum stays as ordered.", where: Tab header}
      - {label: Scheduled, meaning: "The payment milestones' amounts added up.", where: Tab header}
      - {label: "Scheduled (%)", meaning: "Scheduled as a share of the contract sum. A warning shows when it is more than 0.5 points from 100%.", where: Tab header}
      - {label: Payment schedule, meaning: "Draft while being built; Confirmed once finance has confirmed it (amounts and types locked).", where: Tab header}
      - {label: Confirmed by, meaning: "Who confirmed the schedule.", where: Tab header}
      - {label: Confirmed on, meaning: "When it was confirmed.", where: Tab header}
      - {label: Payment, meaning: "Advance, Work payment, Retention or Recurring; Work (no payment) is an ordinary milestone.", where: Milestone list}
      - {label: Amount as, meaning: "% of contract or Fixed amount.", where: Milestone list}
      - {label: "% of contract", meaning: "For % milestones: Amount = Contract sum × % ÷ 100.", where: Milestone list}
      - {label: Amount, meaning: "VAT included, in company currency.", where: Milestone list}
      - {label: Date, meaning: "When the payment falls due. Not needed for a retention.", where: Milestone list}
      - {label: Due days after handover, meaning: "Retention only: days after the confirmed handover (planned completion until then).", where: Milestone list}
      - {label: Payment due, meaning: "The Date, or for a retention the handover date plus the retention days.", where: Milestone list}
      - {label: Order lines, meaning: "The sales order lines the milestone bills.", where: Milestone list}
      - {label: Series, meaning: "Recurring milestones: for example Maintenance · every 3 month(s).", where: Milestone list}
      - {label: On its date, meaning: "Recurring milestones: marked reached overnight on their date (Mark reached on its date).", where: Milestone list}
      - {label: Reached, meaning: "Ticked by the project manager when the work is done.", where: Milestone list}
      - {label: Status, meaning: "Planned, Reached, Partly invoiced, Invoiced, Payment received, Paid or Closed short.", where: Milestone list}
      - {label: Invoiced, meaning: "What the linked invoices pay towards it.", where: Milestone list}
      - {label: Paid, meaning: "The paid part of those amounts.", where: Milestone list}
  - name: Payment milestone
    where: Project › Delivery › Projects › Payment Milestones (click a row)
    fields:
      - {label: Order, meaning: "The sales order the milestone bills against: its order lines' order, else the tender's only confirmed order.", where: Payment}
      - {label: Acceptance, meaning: "Acceptance certificate, delivery note or client sign-off.", where: Payment}
      - {label: Mark reached on its date, meaning: "Recurring only: marked reached overnight on its date, for finance to invoice.", where: Payment}
      - {label: Paid on, meaning: "When the milestone was paid in full.", where: Invoices and payment}
      - {label: Invoices, meaning: "Linked customer invoices and their payment state.", where: Invoices and payment}
      - {label: Suggested invoices, meaning: "Invoices Odoo thinks pay this milestone, with Link and Reject (invoicing users).", where: Form}
      - {label: Closed short, meaning: "The amount closed short, with Why it is closed short, Requested by, Confirmed by and Confirmed on.", where: Closed short}
  - name: Milestones to Invoice
    where: Accounting › Customers › Milestones to Invoice
    fields:
      - {label: Reached, meaning: "When the milestone was marked reached.", where: List}
      - {label: Days, meaning: "Days since it was reached.", where: List}
      - {label: Amount (VAT incl.), meaning: "The milestone amount.", where: List}
      - {label: Left to invoice, meaning: "Amount less closed short less invoiced.", where: List}
  - name: Customer invoice, payment milestones
    where: Accounting › Customers › Invoices (open a posted invoice)
    fields:
      - {label: Payment milestones, meaning: "The payment milestones the invoice pays.", where: Header}
      - {label: From this invoice, meaning: "The amount of the invoice that pays this milestone; type to set it by hand.", where: Payment milestones tab}
      - {label: Still to invoice, meaning: "The milestone amount less what other invoices already pay.", where: Payment milestones tab}
      - {label: Set by hand, meaning: "Changed by finance; kept as it is.", where: Payment milestones tab}
      - {label: Allocated to milestones, meaning: "The shares added up.", where: Payment milestones tab}
      - {label: Still to place, meaning: "The invoice total less what is allocated.", where: Payment milestones tab}
  - name: Link Invoices to Milestones
    where: Accounting › Customers › Link Invoices to Milestones
    fields:
      - {label: Suggested milestone, meaning: "The milestone Odoo thinks the invoice pays, with its amount.", where: List}
      - {label: Confidence, meaning: "Certain, Likely or Possible.", where: List}
      - {label: Why, meaning: "The reasons for the suggestion.", where: List}
      - {label: Linked to, meaning: "Milestones already linked.", where: List}
      - {label: Still to place, meaning: "For a partly allocated invoice, what is not yet on a milestone.", where: List}
```
Plus the six Delivery Settings fields (§4) in the existing Delivery Settings screen.

## 7. States (src/data/states/projects.yaml)

```yaml
# ── Payment milestone ──────────────────────────────────────────────────
- {module: projects, workflow: "Payment milestone", link: "/projects/finance/payments/payment-milestone/", state: "Planned", meaning: "Not reached and nothing invoiced.", next: "Reached (Reached ticked); Partly invoiced or Invoiced (invoice linked)", who: "Delivery project manager; the nightly job for recurring milestones"}
- {module: projects, workflow: "Payment milestone", link: "/projects/finance/payments/payment-milestone/", state: "Reached", meaning: "Work done, nothing invoiced. Finance has an Invoice: to-do and sees it in Milestones to Invoice.", next: "Partly invoiced; Invoiced", who: "Finance (invoicing users)"}
- {module: projects, workflow: "Payment milestone", link: "/projects/finance/payments/payment-milestone/", state: "Partly invoiced", meaning: "Some of the amount invoiced, not all.", next: "Invoiced (rest invoiced)", who: "Finance"}
- {module: projects, workflow: "Payment milestone", link: "/projects/finance/payments/payment-milestone/", state: "Invoiced", meaning: "Invoiced in full (within 0.5% or 1) and not paid.", next: "Payment received; Paid; Closed short", who: "Finance; the client"}
- {module: projects, workflow: "Payment milestone", link: "/projects/finance/payments/payment-milestone/", state: "Payment received", meaning: "Every invoice paid or registered as paid, at least one payment not yet matched to the bank.", next: "Paid (bank matched)", who: "Finance"}
- {module: projects, workflow: "Payment milestone", link: "/projects/finance/payments/payment-milestone/", state: "Paid", meaning: "Invoiced in full and every invoice paid. Marked reached, Paid on set, project manager notified.", next: "Invoiced or earlier (invoice reversed or reset)", who: "The system"}
- {module: projects, workflow: "Payment milestone", link: "/projects/finance/payments/payment-milestone/", state: "Closed short", meaning: "Part will never be delivered; finance confirmed it and what was invoiced is paid.", next: "Its earlier status (Reopen)", who: "Delivery Finance, Accounting manager"}
# ── Payment schedule ───────────────────────────────────────────────────
- {module: projects, workflow: "Payment schedule", link: "/projects/finance/payments/payment-milestone/", state: "Draft", meaning: "Being built; payment milestones can be added, changed and deleted; % amounts follow the contract sum.", next: "Confirmed (Confirm Schedule)", who: "Delivery Finance, Accounting manager"}
- {module: projects, workflow: "Payment schedule", link: "/projects/finance/payments/payment-milestone/", state: "Confirmed", meaning: "Types, amounts, percentages, order lines and retention days locked.", next: "Draft (Reopen Schedule, with a reason)", who: "Delivery Finance, Accounting manager"}
# ── Close short ────────────────────────────────────────────────────────
- {module: projects, workflow: "Close short", link: "/projects/finance/payments/payment-milestone/", state: "Not closed short", meaning: "The whole amount is still expected.", next: "Close short requested (Close the Rest); Closed short (Close the Rest by finance)", who: "Project manager, Head of Delivery, project administrators, finance"}
- {module: projects, workflow: "Close short", link: "/projects/finance/payments/payment-milestone/", state: "Close short requested", meaning: "Waiting for finance; Close short: to-do and My Actions item.", next: "Closed short (Confirm Close Short); Not closed short (Return the Request)", who: "Delivery Finance, Accounting manager"}
- {module: projects, workflow: "Close short", link: "/projects/finance/payments/payment-milestone/", state: "Closed short", meaning: "The part not invoiced at confirmation is closed short and no longer expected.", next: "Not closed short (Reopen, with a reason)", who: "Delivery Finance, Accounting manager"}
# ── Invoice suggestion ─────────────────────────────────────────────────
- {module: projects, workflow: "Invoice suggestion", link: "/projects/finance/payments/link-invoices-to-milestones/", state: "Suggested", meaning: "Waiting for finance (Likely or Possible).", next: "Linked (Link); Rejected (Reject, Skip, Not a milestone payment)", who: "Invoicing users"}
- {module: projects, workflow: "Invoice suggestion", link: "/projects/finance/payments/link-invoices-to-milestones/", state: "Linked automatically", meaning: "A Certain suggestion Odoo linked itself.", next: "—", who: "The system"}
- {module: projects, workflow: "Invoice suggestion", link: "/projects/finance/payments/link-invoices-to-milestones/", state: "Linked", meaning: "Linked by a person.", next: "—", who: "Invoicing users"}
- {module: projects, workflow: "Invoice suggestion", link: "/projects/finance/payments/link-invoices-to-milestones/", state: "Rejected", meaning: "Never suggested again (undone with Undo when it came from Not a milestone payment).", next: "—", who: "Invoicing users"}
```
Nomination levels (Certain / Likely / Possible) are in the glossary term "Milestone suggestion" (§5) rather than states.

## 8. Roles pages

- **roles/delivery.mdx**, Delivery project managers path: add after the handover step: "Build the [payment schedule](/projects/finance/payments/build-a-payment-schedule/) and [mark each payment milestone reached](/projects/finance/payments/mark-a-payment-milestone-reached/) as the work is done; if part will never be delivered, [close the rest](/projects/finance/payments/close-the-rest-of-a-milestone/). Follow your milestones on [Payment Milestones](/projects/finance/payments/payment-milestones-board/) (tick My projects)."
- **roles/delivery.mdx**, Head of Delivery: "See every project's payment milestones on [Payment Milestones](/projects/finance/payments/payment-milestones-board/) and Payment Milestones (analysis), and the cash position on the [Cash Outlook](/projects/finance/payments/cash-outlook/)."
- **roles/finance-and-accounts.mdx**, Project Delivery: new bullets "Payments and cash: [confirm payment schedules](/projects/finance/payments/confirm-a-payment-schedule/), [invoice reached milestones](/projects/finance/payments/invoice-a-payment-milestone/) from Accounting › Customers › Milestones to Invoice, [link invoices to milestones](/projects/finance/payments/link-invoices-to-milestones/) and [share an invoice across milestones](/projects/finance/payments/share-an-invoice-across-milestones/), [confirm close-shorts](/projects/finance/payments/confirm-a-close-short/), and watch the [Payment Milestones](/projects/finance/payments/payment-milestones-board/) board and the [Cash Outlook](/projects/finance/payments/cash-outlook/) ([how it is worked out](/projects/finance/payments/cash-outlook-figures/))."
- **roles/md-and-board.mdx**, The Managing Director: "As the MD named in Delivery Settings you can open the [Cash Outlook](/projects/finance/payments/cash-outlook/) from **Budgets › Cash Outlook**: cash today, the cash expected in and out month by month, the lowest month-end cash, and which projects fund themselves."
- Roles data (src/data/roles.yaml learning paths, if paths list slugs): add payment-milestones (concept) to delivery-pm, head-delivery, delivery-finance, finance; cash-outlook to md, head-delivery, delivery-finance, finance.
- Role ids: pages use delivery-pm, head-delivery, delivery-finance, finance, md. "Invoicing users" and Accounting managers are mapped to `finance`. If W8 adds an `ar-user`/`invoicing-user` id, the how-tos invoice-a-payment-milestone, link-invoices-to-milestones, share-an-invoice-across-milestones should get it.

## 9. projects/index.mdx, projects/faq.mdx, end-to-end

- projects/index.mdx: a line under the section list: "**Payments and cash** (in Finance and budgets): payment schedules, invoicing reached milestones, the Payment Milestones board and the Cash Outlook. Start with [Payment milestones and the payment schedule](/projects/finance/payments/payment-milestones/)."
- projects/faq.mdx, suggested Q&As:
  - "## How do I tell finance a payment is due?" → Mark the payment milestone **Reached** and attach the acceptance; finance gets an *Invoice:* to-do. [Mark a payment milestone reached](/projects/finance/payments/mark-a-payment-milestone-reached/).
  - "## Why can't I change the amounts in my payment schedule?" → Finance has confirmed it; ask them to reopen it. [Confirm or reopen a payment schedule](/projects/finance/payments/confirm-a-payment-schedule/).
  - "## Part of a milestone will never be delivered. What do I do?" → [Close the rest of a payment milestone](/projects/finance/payments/close-the-rest-of-a-milestone/).
  - "## When is the retention due?" → Due days after handover (365 by default) after the confirmed handover. [Payment milestones and the payment schedule](/projects/finance/payments/payment-milestones/).
- end-to-end/project-to-delivery-kpi.mdx (W4 owns it): optional step "Invoice and collect: build the payment schedule, mark milestones reached, finance invoices from Milestones to Invoice" linking to payment-milestones.

## 10. What's new (whats-new.mdx), for the 13 Dec 2026 entry

**Payments and cash (new):**
- Each project linked to a tender has a **Payment Schedule** tab: advances, work payments, retentions and recurring fees, from the sales order, a split lump-sum line or by hand. Finance confirms it. [Payment milestones and the payment schedule](/projects/finance/payments/payment-milestones/), [Build the payment schedule](/projects/finance/payments/build-a-payment-schedule/).
- Project managers mark payment milestones **Reached**; finance invoices them from **Accounting › Customers › Milestones to Invoice** with **Create Invoice**. Recurring payments are reached automatically on their date. [Mark a payment milestone reached](/projects/finance/payments/mark-a-payment-milestone-reached/), [Invoice a reached payment milestone](/projects/finance/payments/invoice-a-payment-milestone/).
- Odoo suggests the milestone each customer invoice pays and shares an invoice across several milestones. [Link invoices to payment milestones](/projects/finance/payments/link-invoices-to-milestones/), [Share one invoice across several milestones](/projects/finance/payments/share-an-invoice-across-milestones/).
- When part of a milestone will never be delivered, the project manager asks to **Close the Rest** and finance confirms it. [Close the rest of a payment milestone](/projects/finance/payments/close-the-rest-of-a-milestone/).
- The **Payment Milestones** board shows cash waiting on us and on the client, and the **Cash Outlook** (Accounting › Budgets, or the Budgets app for the Head of Delivery and the MD) shows cash in and out month by month from today's bank balance. [Payment Milestones](/projects/finance/payments/payment-milestones-board/), [Cash Outlook](/projects/finance/payments/cash-outlook/).
- Retention now falls due a set number of days after the confirmed handover: [Handover and close-out](/projects/concepts/handover-and-close-out/).

## 11. Manifest (docs-manifest.json, module projects) — every id in pm-ids.txt

All 102 ids. `pages` are slugs; `illustrations` are YAML names or `page#mermaid-N`. Label/kind/file as the coverage report gives them (`node scripts/coverage-report.mjs --module projects --suggest`).

```json
"tritel_project_delivery:cron:ir_cron_payment_milestone_flags": {"pages": ["projects/finance/payments/payment-milestone", "projects/finance/payments/payment-milestone-figures", "projects/finance/payments/payment-milestones-board"], "illustrations": ["projects/fin-pay-calc-expected-cash", "projects/finance/payments/payment-milestone#mermaid-1"]},
"tritel_project_delivery:group:group_cash_outlook": {"pages": ["projects/finance/payments/cash-outlook", "projects/finance/payments/cash-outlook-figures", "projects/finance/payments/payment-milestones"], "illustrations": ["projects/fin-pay-cash-outlook", "projects/fin-pay-matrix"]},
"tritel_project_delivery:group:account.group_account_manager": {"pages": ["projects/finance/payments/cash-outlook", "projects/finance/payments/cash-outlook-figures", "projects/finance/payments/confirm-a-close-short", "projects/finance/payments/confirm-a-payment-schedule", "projects/finance/payments/payment-milestones"], "illustrations": ["projects/fin-pay-matrix"]},
"tritel_project_delivery:menu:menu_acc_cash_outlook": {"pages": ["projects/finance/payments/cash-outlook", "projects/finance/payments/cash-outlook-figures"], "illustrations": ["projects/fin-pay-cash-outlook"]},
"tritel_project_delivery:menu:menu_budgets_cash_outlook": {"pages": ["projects/finance/payments/cash-outlook", "projects/finance/payments/cash-outlook-figures"], "illustrations": ["projects/fin-pay-cash-outlook"]},
"tritel_project_delivery:client_action:action_cash_outlook": {"pages": ["projects/finance/payments/cash-outlook", "projects/finance/payments/cash-outlook-figures", "projects/how-to/delivery-pm/phase-the-spend"], "illustrations": ["projects/fin-pay-calc-month-end", "projects/fin-pay-calc-whvat", "projects/fin-pay-cash-outlook", "projects/fin-pay-matrix"]},
"tritel_project_delivery:view_ext:project.project_milestone_view_form:button:action-ctx-project": {"pages": ["projects/finance/payments/mark-a-payment-milestone-reached", "projects/finance/payments/payment-milestones"], "illustrations": ["projects/fin-pay-mark-reached"]},
"tritel_project_delivery:view_ext:project.project_milestone_view_form:button:action-ctx-tender": {"pages": ["projects/finance/payments/mark-a-payment-milestone-reached", "projects/finance/payments/payment-milestones"], "illustrations": ["projects/fin-pay-mark-reached"]},
"tritel_project_delivery:view_ext:project.project_milestone_view_form:button:action-ctx-orders": {"pages": ["projects/finance/payments/mark-a-payment-milestone-reached", "projects/finance/payments/payment-milestones"], "illustrations": ["projects/fin-pay-mark-reached"]},
"tritel_project_delivery:view_ext:project.project_milestone_view_form:field:sales-orders": {"pages": ["projects/finance/payments/mark-a-payment-milestone-reached", "projects/finance/payments/payment-milestones"], "illustrations": ["projects/fin-pay-mark-reached"]},
"tritel_project_delivery:view_ext:project.project_milestone_view_form:button:action-ctx-invoices": {"pages": ["projects/finance/payments/mark-a-payment-milestone-reached", "projects/finance/payments/payment-milestones"], "illustrations": []},
"tritel_project_delivery:view_ext:project.project_milestone_view_form:field:invoices": {"pages": ["projects/finance/payments/mark-a-payment-milestone-reached", "projects/finance/payments/payment-milestones"], "illustrations": []},
"tritel_project_delivery:view_ext:project.project_milestone_view_form:button:action-ctx-schedule": {"pages": ["projects/finance/payments/mark-a-payment-milestone-reached", "projects/finance/payments/payment-milestones"], "illustrations": ["projects/fin-pay-mark-reached"]},
"tritel_project_delivery:view_ext:project.project_milestone_view_form:button:action-ctx-acceptance": {"pages": ["projects/finance/payments/mark-a-payment-milestone-reached", "projects/finance/payments/payment-milestones"], "illustrations": ["projects/fin-pay-mark-reached"]},
"tritel_project_delivery:view_ext:project.project_milestone_view_form:field:acceptance": {"pages": ["projects/finance/payments/mark-a-payment-milestone-reached", "projects/finance/payments/payment-milestones"], "illustrations": ["projects/fin-pay-mark-reached"]},
"tritel_project_delivery:menu:menu_acc_milestone_link_review": {"pages": ["projects/finance/payments/invoice-suggestions-and-amounts", "projects/finance/payments/link-invoices-to-milestones"], "illustrations": ["projects/fin-pay-link-invoices", "projects/finance/payments/payment-milestone#mermaid-4"]},
"tritel_project_delivery:menu:menu_acc_milestone_links_made": {"pages": ["projects/finance/payments/invoice-suggestions-and-amounts", "projects/finance/payments/link-invoices-to-milestones"], "illustrations": []},
"tritel_project_delivery:cron:ir_cron_milestone_nominations": {"pages": ["projects/finance/payments/invoice-suggestions-and-amounts", "projects/finance/payments/link-invoices-to-milestones"], "illustrations": []},
"tritel_project_delivery:menu:menu_delivery_payment_board": {"pages": ["projects/finance/payments/close-the-rest-of-a-milestone", "projects/finance/payments/mark-a-payment-milestone-reached", "projects/finance/payments/payment-milestone-figures", "projects/finance/payments/payment-milestones-board"], "illustrations": ["projects/fin-pay-board", "projects/fin-pay-mark-reached"]},
"tritel_project_delivery:menu:menu_delivery_payment_analysis": {"pages": ["projects/finance/payments/payment-milestone-figures", "projects/finance/payments/payment-milestones-board"], "illustrations": ["projects/fin-pay-matrix"]},
"tritel_project_delivery:menu:menu_acc_payment_board": {"pages": ["projects/finance/payments/payment-milestone-figures", "projects/finance/payments/payment-milestones-board"], "illustrations": ["projects/fin-pay-board"]},
"tritel_project_delivery:client_action:action_payment_board": {"pages": ["projects/finance/payments/mark-a-payment-milestone-reached", "projects/finance/payments/payment-milestone-figures", "projects/finance/payments/payment-milestones", "projects/finance/payments/payment-milestones-board"], "illustrations": ["projects/fin-pay-board", "projects/fin-pay-matrix"]},
"tritel_project_delivery:view_ext:project.edit_project:page:payment-schedule": {"pages": ["projects/finance/payments/build-a-payment-schedule", "projects/finance/payments/payment-milestones"], "illustrations": ["projects/fin-pay-build-schedule", "projects/fin-pay-confirm-schedule", "projects/fin-pay-split-line", "projects/finance/payments/payment-milestone#mermaid-4", "projects/finance/payments/payment-milestones#mermaid-1"]},
"tritel_project_delivery:view_ext:project.edit_project:button:start-from-sales-order": {"pages": ["projects/finance/payments/build-a-payment-schedule", "projects/finance/payments/payment-milestones"], "illustrations": ["projects/fin-pay-build-schedule"]},
"tritel_project_delivery:view_ext:project.edit_project:button:add-recurring": {"pages": ["projects/finance/payments/build-a-payment-schedule", "projects/finance/payments/payment-milestones"], "illustrations": ["projects/fin-pay-build-schedule"]},
"tritel_project_delivery:view_ext:project.edit_project:button:confirm-schedule": {"pages": ["projects/finance/payments/confirm-a-payment-schedule", "projects/finance/payments/payment-milestone", "projects/finance/payments/payment-milestones"], "illustrations": ["projects/fin-pay-confirm-schedule", "projects/fin-pay-matrix", "projects/finance/payments/payment-milestone#mermaid-2"]},
"tritel_project_delivery:view_ext:project.edit_project:button:reopen-schedule": {"pages": ["projects/finance/payments/confirm-a-payment-schedule", "projects/finance/payments/payment-milestone", "projects/finance/payments/payment-milestones"], "illustrations": ["projects/fin-pay-reopen-schedule", "projects/finance/payments/payment-milestone#mermaid-2"]},
"tritel_project_delivery:view_ext:project.edit_project:button:action-refresh-contract-value": {"pages": ["projects/finance/payments/confirm-a-payment-schedule", "projects/finance/payments/payment-milestone", "projects/finance/payments/payment-milestones"], "illustrations": ["projects/fin-pay-confirm-schedule"]},
"tritel_project_delivery:view_ext:project.edit_project:field:date": {"pages": ["projects/finance/payments/build-a-payment-schedule", "projects/finance/payments/payment-milestones"], "illustrations": ["projects/fin-pay-build-schedule"]},
"tritel_project_delivery:view_ext:project.edit_project:field:on-its-date": {"pages": ["projects/finance/payments/build-a-payment-schedule", "projects/finance/payments/payment-milestones"], "illustrations": ["projects/fin-pay-build-schedule"]},
"tritel_project_delivery:menu:menu_acc_milestones_to_invoice": {"pages": ["projects/finance/payments/invoice-a-payment-milestone"], "illustrations": ["projects/fin-pay-calc-invoice-amount", "projects/fin-pay-to-invoice", "projects/finance/payments/payment-milestone#mermaid-4", "projects/finance/payments/payment-milestones#mermaid-1"]},
"tritel_project_delivery:route:/tritel_project_delivery/cash_outlook/xlsx": {"pages": ["projects/finance/payments/cash-outlook", "projects/finance/payments/cash-outlook-figures"], "illustrations": ["projects/fin-pay-cash-outlook"]},
"tritel_project_delivery:model:delivery.milestone.allocation": {"pages": ["projects/finance/payments/invoice-suggestions-and-amounts", "projects/finance/payments/share-an-invoice-across-milestones"], "illustrations": ["projects/fin-pay-calc-allocation", "projects/fin-pay-invoice-allocation"]},
"tritel_project_delivery:field:account.move.milestone_allocation_ids": {"pages": ["projects/finance/payments/invoice-suggestions-and-amounts", "projects/finance/payments/share-an-invoice-across-milestones"], "illustrations": ["projects/fin-pay-invoice-allocation"]},
"tritel_project_delivery:field:account.move.milestone_allocated": {"pages": ["projects/finance/payments/invoice-suggestions-and-amounts", "projects/finance/payments/share-an-invoice-across-milestones"], "illustrations": ["projects/fin-pay-calc-allocation", "projects/fin-pay-invoice-allocation"]},
"tritel_project_delivery:field:account.move.milestone_unallocated": {"pages": ["projects/finance/payments/invoice-suggestions-and-amounts", "projects/finance/payments/share-an-invoice-across-milestones"], "illustrations": ["projects/fin-pay-calc-allocation", "projects/fin-pay-invoice-allocation", "projects/fin-pay-link-invoices"]},
"tritel_project_delivery:field:account.move.milestone_allocation_text": {"pages": ["projects/finance/payments/invoice-suggestions-and-amounts", "projects/finance/payments/share-an-invoice-across-milestones"], "illustrations": ["projects/fin-pay-invoice-allocation"]},
"tritel_project_delivery:field:project.milestone.over_invoiced_text": {"pages": ["projects/finance/payments/invoice-suggestions-and-amounts", "projects/finance/payments/payment-milestones-board", "projects/finance/payments/share-an-invoice-across-milestones"], "illustrations": []},
"tritel_project_delivery:field:project.milestone.project_code": {"pages": ["projects/finance/payments/mark-a-payment-milestone-reached", "projects/finance/payments/payment-milestones"], "illustrations": ["projects/fin-pay-mark-reached"]},
"tritel_project_delivery:field:project.milestone.ctx_customer_id": {"pages": ["projects/finance/payments/mark-a-payment-milestone-reached", "projects/finance/payments/payment-milestones"], "illustrations": ["projects/fin-pay-mark-reached"]},
"tritel_project_delivery:field:project.milestone.ctx_tender_ref": {"pages": ["projects/finance/payments/mark-a-payment-milestone-reached", "projects/finance/payments/payment-milestones"], "illustrations": ["projects/fin-pay-mark-reached"]},
"tritel_project_delivery:field:project.milestone.ctx_pm_id": {"pages": ["projects/finance/payments/mark-a-payment-milestone-reached", "projects/finance/payments/payment-milestones"], "illustrations": ["projects/fin-pay-mark-reached"]},
"tritel_project_delivery:field:project.milestone.ctx_panel": {"pages": ["projects/finance/payments/mark-a-payment-milestone-reached", "projects/finance/payments/payment-milestones"], "illustrations": []},
"tritel_project_delivery:selection:project.milestone.ctx_stage": {"pages": ["projects/finance/payments/mark-a-payment-milestone-reached", "projects/finance/payments/payment-milestones"], "illustrations": ["projects/fin-pay-mark-reached"]},
"tritel_project_delivery:selection:account.move.milestone_top_level": {"pages": ["projects/finance/payments/invoice-suggestions-and-amounts", "projects/finance/payments/link-invoices-to-milestones"], "illustrations": ["projects/fin-pay-link-invoices"]},
"tritel_project_delivery:wizard:project.payment.line.split": {"pages": ["projects/finance/payments/build-a-payment-schedule", "projects/finance/payments/payment-milestones"], "illustrations": ["projects/fin-pay-build-schedule", "projects/fin-pay-split-line"]},
"tritel_project_delivery:wizard:project.payment.line.split.row": {"pages": ["projects/finance/payments/build-a-payment-schedule", "projects/finance/payments/payment-milestones"], "illustrations": ["projects/fin-pay-split-line"]},
"tritel_project_delivery:model:delivery.milestone.nomination": {"pages": ["projects/finance/payments/invoice-suggestions-and-amounts", "projects/finance/payments/link-invoices-to-milestones"], "illustrations": ["projects/fin-pay-link-invoices"]},
"tritel_project_delivery:selection:delivery.milestone.nomination.level": {"pages": ["projects/finance/payments/invoice-suggestions-and-amounts", "projects/finance/payments/link-invoices-to-milestones"], "illustrations": ["projects/fin-pay-link-invoices"]},
"tritel_project_delivery:selection:delivery.milestone.nomination.state": {"pages": ["projects/finance/payments/invoice-suggestions-and-amounts", "projects/finance/payments/link-invoices-to-milestones"], "illustrations": []},
"tritel_project_delivery:field:account.move.milestone_suggestion_text": {"pages": ["projects/finance/payments/invoice-suggestions-and-amounts", "projects/finance/payments/link-invoices-to-milestones"], "illustrations": ["projects/fin-pay-invoice-banner", "projects/fin-pay-link-invoices"]},
"tritel_project_delivery:field:account.move.milestone_suggestion_reasons": {"pages": ["projects/finance/payments/invoice-suggestions-and-amounts", "projects/finance/payments/link-invoices-to-milestones"], "illustrations": ["projects/fin-pay-invoice-banner", "projects/fin-pay-link-invoices"]},
"tritel_project_delivery:selection:account.move.milestone_suggestion_level": {"pages": ["projects/finance/payments/invoice-suggestions-and-amounts", "projects/finance/payments/link-invoices-to-milestones"], "illustrations": ["projects/fin-pay-invoice-banner"]},
"tritel_project_delivery:wizard:delivery.milestone.pick": {"pages": ["projects/finance/payments/invoice-suggestions-and-amounts", "projects/finance/payments/link-invoices-to-milestones"], "illustrations": ["projects/fin-pay-invoice-banner", "projects/fin-pay-link-invoices"]},
"tritel_project_delivery:field:project.milestone.sale_order_id": {"pages": ["projects/finance/payments/build-a-payment-schedule", "projects/finance/payments/payment-milestones"], "illustrations": ["projects/fin-pay-mark-reached"]},
"tritel_project_delivery:field:project.milestone.nomination_panel_ids": {"pages": ["projects/finance/payments/invoice-suggestions-and-amounts", "projects/finance/payments/link-invoices-to-milestones"], "illustrations": []},
"tritel_project_delivery:field:project.milestone.short_amount": {"pages": ["projects/finance/payments/close-the-rest-of-a-milestone", "projects/finance/payments/confirm-a-close-short", "projects/finance/payments/payment-milestone", "projects/finance/payments/payment-milestone-figures"], "illustrations": ["projects/fin-pay-calc-close-short", "projects/fin-pay-confirm-close-short", "projects/finance/payments/payment-milestone#mermaid-3"]},
"tritel_project_delivery:field:project.milestone.short_reason": {"pages": ["projects/finance/payments/close-the-rest-of-a-milestone", "projects/finance/payments/confirm-a-close-short", "projects/finance/payments/payment-milestone", "projects/finance/payments/payment-milestone-figures"], "illustrations": ["projects/fin-pay-close-rest", "projects/fin-pay-confirm-close-short", "projects/finance/payments/payment-milestone#mermaid-3"]},
"tritel_project_delivery:field:project.milestone.short_requested_by": {"pages": ["projects/finance/payments/close-the-rest-of-a-milestone", "projects/finance/payments/confirm-a-close-short", "projects/finance/payments/payment-milestone", "projects/finance/payments/payment-milestone-figures"], "illustrations": ["projects/fin-pay-confirm-close-short", "projects/finance/payments/payment-milestone#mermaid-3"]},
"tritel_project_delivery:field:project.milestone.short_confirmed_by": {"pages": ["projects/finance/payments/close-the-rest-of-a-milestone", "projects/finance/payments/confirm-a-close-short", "projects/finance/payments/payment-milestone", "projects/finance/payments/payment-milestone-figures"], "illustrations": ["projects/fin-pay-confirm-close-short", "projects/finance/payments/payment-milestone#mermaid-3"]},
"tritel_project_delivery:field:project.milestone.short_confirmed_on": {"pages": ["projects/finance/payments/close-the-rest-of-a-milestone", "projects/finance/payments/confirm-a-close-short", "projects/finance/payments/payment-milestone", "projects/finance/payments/payment-milestone-figures"], "illustrations": ["projects/fin-pay-confirm-close-short", "projects/finance/payments/payment-milestone#mermaid-3"]},
"tritel_project_delivery:field:project.milestone.short_left": {"pages": ["projects/finance/payments/close-the-rest-of-a-milestone", "projects/finance/payments/confirm-a-close-short", "projects/finance/payments/payment-milestone", "projects/finance/payments/payment-milestone-figures"], "illustrations": ["projects/fin-pay-calc-close-short", "projects/fin-pay-close-rest", "projects/fin-pay-confirm-close-short"]},
"tritel_project_delivery:selection:project.milestone.short_state": {"pages": ["projects/finance/payments/close-the-rest-of-a-milestone", "projects/finance/payments/confirm-a-close-short", "projects/finance/payments/payment-milestone", "projects/finance/payments/payment-milestone-figures"], "illustrations": ["projects/fin-pay-close-rest", "projects/fin-pay-confirm-close-short", "projects/finance/payments/payment-milestone#mermaid-3"]},
"tritel_project_delivery:field:project.project.payment_short_total": {"pages": ["projects/finance/payments/close-the-rest-of-a-milestone", "projects/finance/payments/confirm-a-close-short", "projects/finance/payments/payment-milestone", "projects/finance/payments/payment-milestone-figures"], "illustrations": ["projects/fin-pay-calc-close-short", "projects/finance/payments/payment-milestone#mermaid-3"]},
"tritel_project_delivery:wizard:delivery.milestone.short": {"pages": ["projects/finance/payments/close-the-rest-of-a-milestone", "projects/finance/payments/confirm-a-close-short", "projects/finance/payments/payment-milestone", "projects/finance/payments/payment-milestone-figures"], "illustrations": ["projects/fin-pay-close-rest", "projects/fin-pay-confirm-close-short", "projects/finance/payments/payment-milestone#mermaid-3"]},
"tritel_project_delivery:field:project.milestone.expected_cash_date": {"pages": ["projects/finance/payments/payment-milestone", "projects/finance/payments/payment-milestone-figures", "projects/finance/payments/payment-milestones-board"], "illustrations": ["projects/fin-pay-board", "projects/fin-pay-calc-expected-cash"]},
"tritel_project_delivery:field:project.milestone.payment_outstanding": {"pages": ["projects/finance/payments/payment-milestone-figures", "projects/finance/payments/payment-milestones-board"], "illustrations": ["projects/fin-pay-board", "projects/fin-pay-calc-close-short"]},
"tritel_project_delivery:field:project.milestone.payment_days_late": {"pages": ["projects/finance/payments/payment-milestone-figures", "projects/finance/payments/payment-milestones-board"], "illustrations": ["projects/fin-pay-board"]},
"tritel_project_delivery:selection:project.milestone.payment_waiting_on": {"pages": ["projects/finance/payments/payment-milestone-figures", "projects/finance/payments/payment-milestones-board"], "illustrations": ["projects/fin-pay-board"]},
"tritel_project_delivery:field:project.milestone.invoice_ids": {"pages": ["projects/finance/payments/invoice-a-payment-milestone", "projects/finance/payments/link-invoices-to-milestones", "projects/finance/payments/payment-milestone"], "illustrations": ["projects/finance/payments/payment-milestone#mermaid-1"]},
"tritel_project_delivery:field:project.milestone.invoices_label": {"pages": ["projects/finance/payments/invoice-a-payment-milestone", "projects/finance/payments/link-invoices-to-milestones", "projects/finance/payments/payment-milestone"], "illustrations": ["projects/fin-pay-board", "projects/finance/payments/payment-milestone#mermaid-1"]},
"tritel_project_delivery:field:project.milestone.invoiced_amount": {"pages": ["projects/finance/payments/invoice-a-payment-milestone", "projects/finance/payments/link-invoices-to-milestones", "projects/finance/payments/payment-milestone"], "illustrations": ["projects/fin-pay-close-rest", "projects/fin-pay-to-invoice", "projects/finance/payments/payment-milestone#mermaid-1"]},
"tritel_project_delivery:field:project.milestone.paid_amount": {"pages": ["projects/finance/payments/invoice-a-payment-milestone", "projects/finance/payments/link-invoices-to-milestones", "projects/finance/payments/payment-milestone"], "illustrations": ["projects/finance/payments/payment-milestone#mermaid-1"]},
"tritel_project_delivery:field:project.milestone.payment_closed_date": {"pages": ["projects/finance/payments/invoice-a-payment-milestone", "projects/finance/payments/link-invoices-to-milestones", "projects/finance/payments/payment-milestone"], "illustrations": ["projects/finance/payments/payment-milestone#mermaid-1"]},
"tritel_project_delivery:selection:project.milestone.payment_status": {"pages": ["projects/finance/payments/invoice-a-payment-milestone", "projects/finance/payments/link-invoices-to-milestones", "projects/finance/payments/mark-a-payment-milestone-reached", "projects/finance/payments/payment-milestone", "projects/finance/payments/payment-milestone-figures", "projects/finance/payments/payment-milestones", "projects/finance/payments/payment-milestones-board"], "illustrations": ["projects/fin-pay-board", "projects/fin-pay-build-schedule", "projects/fin-pay-calc-close-short", "projects/fin-pay-close-rest", "projects/fin-pay-mark-reached", "projects/fin-pay-to-invoice", "projects/finance/payments/payment-milestone#mermaid-1", "projects/finance/payments/payment-milestone#mermaid-4", "projects/finance/payments/payment-milestones#mermaid-1"]},
"tritel_project_delivery:field:account.move.payment_milestone_ids": {"pages": ["projects/finance/payments/invoice-a-payment-milestone", "projects/finance/payments/link-invoices-to-milestones", "projects/finance/payments/payment-milestone", "projects/finance/payments/share-an-invoice-across-milestones"], "illustrations": ["projects/fin-pay-invoice-allocation", "projects/fin-pay-invoice-banner", "projects/fin-pay-link-invoices", "projects/finance/payments/payment-milestones#mermaid-1"]},
"tritel_project_delivery:field:account.move.payment_milestone_note": {"pages": ["projects/finance/payments/invoice-a-payment-milestone", "projects/finance/payments/link-invoices-to-milestones", "projects/finance/payments/payment-milestone"], "illustrations": ["projects/fin-pay-invoice-allocation"]},
"tritel_project_delivery:field:project.milestone.payment_percent": {"pages": ["projects/finance/payments/build-a-payment-schedule", "projects/finance/payments/payment-milestone-figures", "projects/finance/payments/payment-milestones"], "illustrations": ["projects/fin-pay-build-schedule", "projects/fin-pay-calc-schedule"]},
"tritel_project_delivery:field:project.milestone.payment_amount": {"pages": ["projects/finance/payments/build-a-payment-schedule", "projects/finance/payments/payment-milestone-figures", "projects/finance/payments/payment-milestones"], "illustrations": ["projects/fin-pay-build-schedule", "projects/fin-pay-calc-schedule", "projects/fin-pay-mark-reached"]},
"tritel_project_delivery:field:project.milestone.sale_lines_label": {"pages": ["projects/finance/payments/build-a-payment-schedule", "projects/finance/payments/payment-milestones"], "illustrations": ["projects/fin-pay-build-schedule", "projects/fin-pay-mark-reached", "projects/fin-pay-to-invoice"]},
"tritel_project_delivery:field:project.milestone.retention_days": {"pages": ["projects/concepts/handover-and-close-out", "projects/finance/payments/build-a-payment-schedule", "projects/finance/payments/payment-milestone-figures", "projects/finance/payments/payment-milestones"], "illustrations": []},
"tritel_project_delivery:field:project.milestone.payment_due_date": {"pages": ["projects/concepts/handover-and-close-out", "projects/finance/payments/build-a-payment-schedule", "projects/finance/payments/confirm-a-payment-schedule", "projects/finance/payments/payment-milestone-figures", "projects/finance/payments/payment-milestones"], "illustrations": ["projects/fin-pay-build-schedule", "projects/fin-pay-calc-expected-cash", "projects/fin-pay-confirm-schedule", "projects/fin-pay-mark-reached"]},
"tritel_project_delivery:field:project.milestone.recurrence_label": {"pages": ["projects/finance/payments/build-a-payment-schedule", "projects/finance/payments/payment-milestones"], "illustrations": []},
"tritel_project_delivery:field:project.milestone.acceptance_attachment_ids": {"pages": ["projects/finance/payments/build-a-payment-schedule", "projects/finance/payments/payment-milestones"], "illustrations": ["projects/fin-pay-mark-reached", "projects/fin-pay-to-invoice"]},
"tritel_project_delivery:selection:project.milestone.payment_type": {"pages": ["projects/finance/payments/build-a-payment-schedule", "projects/finance/payments/payment-milestones"], "illustrations": ["projects/fin-pay-build-schedule", "projects/fin-pay-mark-reached"]},
"tritel_project_delivery:selection:project.milestone.amount_mode": {"pages": ["projects/finance/payments/build-a-payment-schedule", "projects/finance/payments/payment-milestones"], "illustrations": ["projects/fin-pay-build-schedule"]},
"tritel_project_delivery:field:project.project.payment_contract_value": {"pages": ["projects/finance/payments/build-a-payment-schedule", "projects/finance/payments/confirm-a-payment-schedule", "projects/finance/payments/payment-milestones"], "illustrations": ["projects/fin-pay-build-schedule", "projects/fin-pay-calc-schedule", "projects/fin-pay-confirm-schedule", "projects/finance/payments/payment-milestones#mermaid-1"]},
"tritel_project_delivery:field:project.project.payment_milestone_ids": {"pages": ["projects/finance/payments/build-a-payment-schedule", "projects/finance/payments/payment-milestones"], "illustrations": ["projects/fin-pay-build-schedule"]},
"tritel_project_delivery:field:project.project.payment_schedule_confirmed_by": {"pages": ["projects/finance/payments/confirm-a-payment-schedule", "projects/finance/payments/payment-milestone", "projects/finance/payments/payment-milestones"], "illustrations": ["projects/fin-pay-reopen-schedule", "projects/finance/payments/payment-milestone#mermaid-2"]},
"tritel_project_delivery:field:project.project.payment_schedule_confirmed_on": {"pages": ["projects/finance/payments/confirm-a-payment-schedule", "projects/finance/payments/payment-milestone", "projects/finance/payments/payment-milestones"], "illustrations": ["projects/fin-pay-reopen-schedule", "projects/finance/payments/payment-milestone#mermaid-2"]},
"tritel_project_delivery:field:project.project.payment_scheduled_amount": {"pages": ["projects/finance/payments/build-a-payment-schedule", "projects/finance/payments/payment-milestones"], "illustrations": ["projects/fin-pay-build-schedule", "projects/fin-pay-calc-schedule", "projects/fin-pay-confirm-schedule"]},
"tritel_project_delivery:field:project.project.payment_scheduled_pct": {"pages": ["projects/finance/payments/build-a-payment-schedule", "projects/finance/payments/confirm-a-payment-schedule", "projects/finance/payments/payment-milestone-figures", "projects/finance/payments/payment-milestones"], "illustrations": ["projects/fin-pay-build-schedule", "projects/fin-pay-calc-schedule", "projects/fin-pay-confirm-schedule"]},
"tritel_project_delivery:field:project.project.payment_schedule_warning": {"pages": ["projects/finance/payments/build-a-payment-schedule", "projects/finance/payments/confirm-a-payment-schedule", "projects/finance/payments/payment-milestone-figures", "projects/finance/payments/payment-milestones"], "illustrations": ["projects/fin-pay-build-schedule", "projects/fin-pay-calc-schedule", "projects/fin-pay-confirm-schedule"]},
"tritel_project_delivery:selection:project.project.payment_schedule_state": {"pages": ["projects/finance/payments/confirm-a-payment-schedule", "projects/finance/payments/payment-milestone", "projects/finance/payments/payment-milestones"], "illustrations": ["projects/fin-pay-build-schedule", "projects/fin-pay-confirm-schedule", "projects/fin-pay-reopen-schedule", "projects/finance/payments/payment-milestone#mermaid-2", "projects/finance/payments/payment-milestones#mermaid-1"]},
"tritel_project_delivery:wizard:project.payment.schedule.reopen": {"pages": ["projects/finance/payments/confirm-a-payment-schedule", "projects/finance/payments/payment-milestone", "projects/finance/payments/payment-milestones"], "illustrations": ["projects/fin-pay-reopen-schedule", "projects/finance/payments/payment-milestone#mermaid-2"]},
"tritel_project_delivery:wizard:project.payment.from.orders": {"pages": ["projects/finance/payments/build-a-payment-schedule", "projects/finance/payments/payment-milestones"], "illustrations": ["projects/fin-pay-build-schedule"]},
"tritel_project_delivery:wizard:project.payment.from.orders.line": {"pages": ["projects/finance/payments/build-a-payment-schedule", "projects/finance/payments/payment-milestones"], "illustrations": []},
"tritel_project_delivery:wizard:project.payment.recurring": {"pages": ["projects/finance/payments/build-a-payment-schedule", "projects/finance/payments/payment-milestones"], "illustrations": ["projects/fin-pay-build-schedule"]},
"tritel_project_delivery:field:project.milestone.invoice_left": {"pages": ["projects/finance/payments/invoice-a-payment-milestone", "projects/finance/payments/invoice-suggestions-and-amounts", "projects/finance/payments/payment-milestone-figures"], "illustrations": ["projects/fin-pay-calc-invoice-amount", "projects/fin-pay-to-invoice"]},
"tritel_project_delivery:field:project.milestone.reached_days": {"pages": ["projects/finance/payments/invoice-a-payment-milestone"], "illustrations": ["projects/fin-pay-to-invoice"]},
"tritel_project_delivery:field:project.milestone.customer_id": {"pages": ["projects/finance/payments/invoice-a-payment-milestone"], "illustrations": ["projects/fin-pay-to-invoice"]},
"tritel_project_delivery:field:project.milestone.auto_reach": {"pages": ["projects/finance/payments/build-a-payment-schedule", "projects/finance/payments/mark-a-payment-milestone-reached", "projects/finance/payments/payment-milestone", "projects/finance/payments/payment-milestones"], "illustrations": ["projects/finance/payments/payment-milestone#mermaid-1"]}
```

Also add to existing manifest items (pages): `projects/concepts/handover-and-close-out` is in the lists above for retention_days and payment_due_date; `projects/how-to/delivery-pm/phase-the-spend` for action_cash_outlook. The `verified_commit` of both edited pages is now ce84633.

## 12. The report against the code (corrections)

- The milestone form's statusbar field is **Stage** (Planned / Due / Reached / Invoiced / Paid); "Due" is shown when the payment due date (or deadline) is today or earlier. Report is right; just note "Due" is computed, not a status.
- "Recalculate the contract sum": the code (`can_split`) allows the Head of Delivery, but the refresh icon on the tab is shown only to Delivery Finance and Accounting managers (`groups=` on the button). The report's roles table says Head = yes; in the UI the Head can't reach it from the tab. Pages say finance.
- The report says the Reopen wizard is for "finance can reopen with a reason"; correct. The **Split an Order Line** line picker lists all confirmed orders of the tender (not only the project's own lines), while the default line uses the project's own lines.
- The report lists "Payment milestones to invoice" as finance only. In code, `payment_to_invoice.py` also shows partly invoiced milestones in that group to any invoicing user.
- The **Mark reached** button in My Actions exists only on "Payment milestones due soon" (planned, due within the window) and on "Overdue milestones"; past-due payment milestones are only in "Overdue milestones".
- Everything else in the report matched the code.

## 13. Behaviours for the developers (described calmly on the pages)

1. Payment Milestones (analysis) **Open** filter is `payment_status != 'paid'`, so it includes Closed short (board's Open excludes it). — payment-milestones-board Good to know.
2. Invoice **Payment milestones** field domain and the pick window use `payment_status != 'paid'`, so closed-short milestones can still be picked; `payment_milestone_note` ("Paying this invoice closes: …") counts closed-short milestones as open. — link-invoices-to-milestones Good to know.
3. `_sync_cash_outlook_md` only adds the MD to the Cash Outlook group; a previous MD keeps access. — cash-outlook Good to know.
4. A Delivery Finance user without Accounting access can't reach the Cash Outlook (Budgets app root excludes Delivery Finance). — cash-outlook Good to know.
5. *Invoice:*, *Close short:* and *Lower sales order lines:* to-dos go only to Delivery Finance users; Accounting managers can act but get no to-do. — payment-milestone Good to know.
6. Money bar, project card percentages and schedule strip use the full amount, ignoring closed short (shows as Not reached); statusbar shows Paid for Closed short. — concept + figures pages.
7. Payment Schedule tab shows on any project with a tender; suggestions, the "no schedule" line and Cash Outlook rows are delivery projects only. — concept Good to know.
8. **Closed short** chip includes pending requests. — board page.
9. **Collected this quarter** counts only `paid`, not closed-short milestones paid this quarter. — board and confirm-a-close-short pages.
10. Withholding VAT uses `getattr(company, 'whvat_rate', 2.0)` and partner flag `whvat_withholds_from_us` from another module; pages say "customers who withhold VAT … 2% unless set otherwise".
11. Unticking **Reached** on a milestone doesn't remove finance's *Invoice:* to-do (it is cleared only once invoiced or closed short). — mark-reached Good to know.
12. Cash Outlook **Position** compares collected (VAT incl.) with Spent (before VAT, from tracking). Stated on cash-outlook-figures without judgement.
13. The Head of Delivery may recalculate the contract sum in code but has no button on the tab (see §12).

## 14. Open questions (not written on pages)

- Is the PM's "payment paid" notice an email or an inbox notification? Pages say "notified".
- Menu heading convention: pages use **Accounting › Customers › …** (account.menu_finance_receivables) and **Accounting › Budgets › Cash Outlook** (Budgets is a top-level item of the Accounting app, parent account_accountant.menu_accounting).
