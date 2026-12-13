# Docs sync 13 Dec 2026: tritel-addons bba3de2 (tenders 1a4b0b4) → ce84633

Worktree `/home/dennokorir/Projects/tritel_erp_training-wt-1213`, branch `docs-sync/2026-12-13`, ONE PR for everything.
Code: `R=/home/dennokorir/Projects/waft-16-tritel/custom/src/Tritel-Technologies/tritel-addons`; read with
`git -C $R -c gc.auto=0 show origin/16.0:<path>` (partial clone: objects download on demand; always pass `-c gc.auto=0`).
Full hash for `verified_commit`: `git -C $R rev-parse origin/16.0`; illustration header 12 chars.

**Read first:** training-portal/AUTHORING.md, training-portal/README.md, this brief, and YOUR area's discovery report in
this folder (budgets.md, cost-accounts.md, payment-milestones.md, ar-gap-schedule.md, accountability-board.md,
portal-home-and-leave.md). The reports have every label, message, menu, rule and item id; verify against the code before
writing. Earlier sync notes (vocabulary): training/_discovery/projects-sync-2026-11-19.md, projects-sync-2026-11-20.md,
account-plans-sync-2026-11-20.md, accountability-sync-2026-11-19.md.

## Product decisions (13 Dec 2026)
1. **New sidebar section "Finance and budgets"** (already in astro.config.mjs). Its pages live in NEW folders inside the
   module folders so coverage tracking keeps working:
   - `src/content/docs/projects/finance/budgets/`        (frontmatter `module: projects`)
   - `src/content/docs/projects/finance/cost-accounts/`  (`module: projects`)
   - `src/content/docs/projects/finance/payments/`       (`module: projects`)
   - `src/content/docs/projects/finance/gap-closure/`    (`module: projects`)
   - `src/content/docs/tenders/collections/`             (`module: tenders`)
   - landing page `src/content/docs/finance/index.mdx`   (`module: general`; written by the integration agent)
   URLs: /projects/finance/budgets/<slug>/ etc. Existing pages KEEP their URLs (e.g. projects/how-to/approvers/
   sort-out-cost-accounts, assign-cost-accounts, check-an-order-against-the-budget, reports/budget-commitments,
   calculations/purchase-commitments) — update them in place; the Finance landing page links to them.
   Within a finance folder use any page types (concept, how-to, report, calculation, workflow); set `sidebar: { order }`
   so each group reads concept → how-tos → reports → calculations.
2. **Controls shipped switched off are described AS LIVE** (the product owner says they are on): the cost-account check
   at posting (warn, then block — describe both stages and the dates in Delivery Settings), the weekly Leave Not Covered
   reminder, target-setting reminders, recurring payments reached automatically, the AR snapshot email, Gap Closure
   snapshots and the Monday summary, Untagged Spend learning. No "once switched on" framing for these.
3. **tritel_hr becomes its own module** (HR) — discovery is running separately; its pages come later in this same PR. For
   now only mention the People gap (Gap Closure) and link nothing under /hr/ yet.
4. Behaviour that looks unintended (the reports' questions): describe what the code does in a calm `:::note[Good to know]`;
   never call it a bug; the lead lists them for the developers.
5. Menu paths include section headings (AUTHORING.md). **Accounting › Project Budgets is now Accounting › Budgets**
   (Tracking section → Projects; Configuration › Project Budgets → Configuration › Budgets); there is also a separate
   **Budgets** app (heads of department, the MD, the Head of Delivery, spend taggers, gap owners; not Delivery Finance).
6. Dummy data only: Employee A/B/C, Customer A/B, Vendor A, Department A/B, projects "P26-049 · Data Centre Upgrade",
   "P26-051 · Branch Wi-Fi Rollout", round KES figures, FY 2027 / 2026 dates. NEVER: [a real project code], [a real amount], [a real order], [a real bill],
   account codes ([account code], [account code], [account code], [account code]), "[a real department account]", "[a real department account]", customer names from code
   placeholders ([a real customer], [a real place], [a real customer], [a real customer], [a real vendor]), payroll codes, real departments,
   people, logins or emails, test-fixture names.
7. Removed items: (a) the PO **Budget Available** button → the **Project** button (16.0.1.21.1); (b) budget milestones
   (project.delivery.baseline.milestone) → the project's **Schedule** tab and schedule changes (16.0.1.44–45). RETIRE
   `projects/how-to/delivery-pm/set-dates-and-milestones` → redirect to the new schedule how-to, and
   `projects/how-to/approvers/approve-dates` → redirect to approve-a-schedule-change (netlify.toml, owned by agent W4).
8. Role ids: use those in src/data/site.ts. New readers (heads of department, spend taggers, gap owners, AR users,
   purchasing) — if no fitting id exists, use the closest existing one and note in your notes file what id you'd want;
   the integration agent adds new ids to site.ts and the roles data.

## Ownership (ONE writer per file; agents run at the same time in this worktree)
Do NOT run `npm run build` or `npm run generate` (others are writing). You may check illustrations with
`node training-portal/scripts/render-illustrations.mjs <yaml>` (check-only) and parse YAML with node.
**Shared files** (marked ★) are owned by the integration agent W8 only. If your area needs a change in a ★ file, write it
in your notes file `training/_discovery/2026-12-13/notes-<area>.md` (exact text to add or replace, which file, why),
and W8 applies it.

★ Shared (W8 only): projects/index.mdx, projects/faq.mdx, projects/menus.mdx, projects/who-can-do-what.mdx,
projects/how-to/delivery-pm/my-actions.mdx, projects/how-to/approvers/delivery-settings.mdx, roles/*.mdx,
getting-started/my-actions.mdx, src/data/{glossary,fields,states}/projects.yaml, src/data/{glossary,fields,states}/tenders.yaml,
src/data/site.ts, src/illustrations/projects/matrix-menus.yaml, matrix-closeout-setup.yaml, appr-delivery-settings.yaml,
whats-new.mdx, finance/index.mdx, docs-manifest.json, end-to-end/index.mdx.

| Agent | Area (report) | Owns |
|---|---|---|
| W1 | Budgets (budgets.md) | NEW projects/finance/budgets/*; EXISTING budget pages: projects/concepts/budget-tracking, workflows/budget-status, how-to/delivery-pm/track-the-budget, reports/projects-over-budget, reports/project-at-a-glance, calculations/tracking-figures, calculations/purchase-commitments, reports/budget-commitments, how-to/approvers/check-an-order-against-the-budget (Project button replaces Budget Available; "month by month" note now wrong), how-to/approvers/approve-budget, review-costs-after-close, board pages for Company Spend (board/how-to/read-performance, board/concepts/the-board-portal — coordinate: W6 owns the board TARGET-SETTING card; W1 writes the Spend-against-budget card text in those two pages; W6 must not touch those paragraphs); their illustrations |
| W2 | Cost accounts (cost-accounts.md) | NEW projects/finance/cost-accounts/*; EXISTING projects/how-to/approvers/sort-out-cost-accounts, assign-cost-accounts, link-projects-to-tenders, tag-orders-to-a-project, how-to/delivery-pm/link-an-existing-project, open-a-delivery-project, concepts/odoo-budget-and-cost-account, concepts/project-codes, concepts/delivery-projects; their illustrations |
| W3 | Payments and cash (payment-milestones.md) | NEW projects/finance/payments/*; EXISTING projects/concepts/handover-and-close-out, how-to/delivery-pm/phase-the-spend (keyword only); their illustrations. Contract sum / Split across Projects: W2 writes the how-to; W3 explains contract sum on payment pages and links it |
| W4 | Gap Closure, schedule changes, budget milestones removed (ar-gap-schedule.md B–D) | NEW projects/finance/gap-closure/*; NEW projects/concepts/project-schedule, projects/workflows/schedule-change, projects/how-to/delivery-pm/set-the-first-schedule, request-a-schedule-change, projects/how-to/approvers/approve-a-schedule-change; RETIRE set-dates-and-milestones and approve-dates (delete + netlify.toml redirects + fix links in your pages); EXISTING Delivery Budget pages: concepts/baselines, concepts/approvals, workflows/baseline, how-to/delivery-pm/build-a-baseline, request-a-revision, fix-a-returned-baseline, send-for-approval, how-to/approvers/approve-a-large-revision, calculations/revisions-and-approvals, calculations/baseline-due, concepts/delivery-kpi, calculations/close-and-kpi, concepts/client-delays, end-to-end/project-to-delivery-kpi, end-to-end/opportunity-to-accountability (projects bits); netlify.toml; their illustrations (drop pm-baseline-milestones, appr-approve-dates) |
| W5 | AR Collections + organogram (ar-gap-schedule.md A, E) | NEW tenders/collections/*; EXISTING tenders/how-to/account-plans/map-the-customer-organogram (+ plan-organogram-* illustrations), tenders/who-can-do-what (+ its matrices), tenders/index (Collections mention); NEW illustrations tenders/ar-* |
| W6 | Accountability + Board (accountability-board.md) | every page under accountability/**, board/** EXCEPT the Spend-against-budget card text (W1); src/data/{glossary,fields,states}/{accountability,board}.yaml; accountability and board illustrations |
| W7 | Portal launcher + Time Off (portal-home-and-leave.md) | getting-started/logging-in (+ new illustration general/portal-launcher), tenders/how-to/customers/portal-dashboard, tenders/concepts/the-portal, tenders/commercial-targets/index (tile line), leave/** (incl. NEW leave/how-to/hr/cover-leave-not-covered), src/data/*/leave.yaml, leave illustrations, accountability/how-to/everyone/my-performance-portal (the launcher paragraph only — W6 owns the rest of that page: W7 writes its change into notes-portal.md for W6? NO: W7 edits ONLY lines about the /my panel → tile; W6 must not touch that paragraph), board landing lines (board/index :32/:40, invite-board-members :45, faq :31 — W7 edits only those lines) |
| W8 | Integration (after W1–W7) | every ★ file; manifest; coverage; build |

Every page you touch: `verified_commit` = full hash of origin/16.0; add code files used to `sources`; quote frontmatter
values and list items containing ": "; at least one illustration per how-to with callouts = steps; old names in
`keywords` when something is renamed. Report back: files changed/created/deleted, illustration ids shown, notes file
path, anything in the report wrong against the code, behaviours for the developers.
