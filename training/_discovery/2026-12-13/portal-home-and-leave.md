# Discovery 13 Dec 2026: tritel_portal_home (launcher) and tritel_hr_leave "not covered"

Range bba3de2..origin/16.0 (ce84633). Commits: portal home ae6caca8 (16.0.2.0.0), e611d3c4 (16.0.2.1.0), 16fb6478
(16.0.2.2.0), 1a9befbe (16.0.2.3.0); leave 013625a6 (16.0.1.8.0), 28846415 (16.0.1.9.0).

## A. Portal launcher (tritel_portal_home 16.0.2.x)
- /my (and /my/home) is a launcher, not a role redirect (old rule board → tender → recruitment is gone;
  controllers/main.py `_portal_home_url`). From outside the portal you go straight to a page only if you picked a
  **Start on** tile or have exactly one tile; otherwise the launcher. /my from a portal page (Home breadcrumb, any /my…
  link) and `?tiles=1` always show the launcher.
- Header (portal_launcher_templates.xml): label **Your portals**, heading *Hello, <first name>*; *You can use **N
  portals**.* (or *portal*); none: *You have no portals yet. Your documents are below.* Waiting line *N things waiting for
  you:* + links "<Tile> <count>"; else *Nothing is waiting for you.* People with >1 tile: **Start on** dropdown (**This
  page** + each tile), saves on change (POST /my/home/start).
- Tiles in groups **Me** and **Work** (3 columns desktop, 2 tablet, 1 phone): icon, optional count badge ("**N**
  <label>"), title (whole tile is the link), one-line description, up to 3 quick links "·"-separated. Odoo's own document
  tiles follow under **Other** (only if non-empty).

| Group | Tile | Line | Opens | Quick links | Who | Number (label) |
|---|---|---|---|---|---|---|
| Me | My Actions | Everything waiting for you | /my/actions | — | every internal user | My Actions To do count → "to do" |
| Me | My Leave | Balance, requests and time off | /my/leave | Team Leave (managers / company-wide list), Team Presence | user with an employee record | leave requests waiting for their decision → "to approve" (adds to waiting total only if no My Actions tile) |
| Me | My Performance | Scorecard, rating and reviews | /my/performance | Team (if direct reports), Reviews | employee record | reviews to respond to + targets pending review → "waiting" (internal users only) |
| Me | My Documents | Contracts, payslips and job description | /my/documents | — | employee record | — |
| Work | Commercial | Dashboard, targets and achievements | /my/dashboard | Tenders, Pipeline, Customers | tender role and employee record | — |
| Work | Project Summaries | Write, review and read summaries | /my/summaries | — | internal users without Commercial who can read the summary library or are summary writer on a won tender | — |
| Work | Board | Board pack, payroll and profitability | /my/board | Cheques, MD Review (if review access) | board viewers and system admins | cheques awaiting their signature (viewers) + MD reviews waiting; "to sign" when all are cheques, else "waiting" |
| Work | MD Review | The managing director's quarterly review | /my/board/md-review | — | someone with a review but no board access | reviews waiting → "waiting" |
| Work | Recruitment | Jobs, candidates and rankings | /my/recruitment | My Interviews, Pipeline | cockpit reviewers, recruitment officers/managers | interviews today they sit on → "today" |

- A failing count is left off; the waiting line sums tiles flagged to count with number > 0.
- **Portal switcher**: on every portal page a **Portals** button (grid icon, tooltip *Switch portal*) at the right of the
  breadcrumb bar, for people with 2+ tiles; dropdown lists tiles under **Me** / **Work** and **All portals**
  (/my/home?tiles=1).
- Website name menu: Odoo's **My Account** → **All portals** (opens the launcher); My Performance, My Documents, My
  Leave, Team Presence entries stay. Backend name menu (16.0.2.3.0, my_portal.js): **My Portal** (sequence 55, near My
  Profile) opens /my in the same tab; shown when the user has ≥1 tile (every internal user). Describe as "in the menu
  under your name, top right, in the back office".
- Effects: board member (portal user) has one tile → still lands on /my/board (non-viewer with an MD review →
  /my/board/md-review). Tender-role staff now get My Actions, My Leave, My Performance, My Documents and Commercial and
  see the launcher, not /my/dashboard, unless they set Start on. External interview panellist: one tile → /my/recruitment.
- Removed from /my: the old My Performance panel, My Documents / My Leave / My Team's Leave / Team Presence links,
  Executive Board, Tender Dashboard, Targets & Achievements, Pipeline, Tenders, Recruitment Cockpit tiles.
- Upgrade moved existing Start on choices to the tile that now holds the page.

Pages affected: getting-started/logging-in.mdx (section "Where the portal sends you" + Mermaid → rewrite as the portal
home / launcher; new illustration `general/portal-launcher`); tenders/how-to/customers/portal-dashboard.mdx (:43, :47),
tenders/concepts/the-portal.mdx (:35, :40 Mermaid), tenders/commercial-targets/index.mdx (:63 Targets & Achievements
tile → Commercial portal tab bar); leave/how-to/everyone/on-the-portal.mdx (:3, :32, :33), leave/index.mdx (:36),
illustration leave/portal-leave.yaml (left panel → My Leave tile "2 to approve", Team Leave · Team Presence; fix
`source:`); accountability/how-to/everyone/my-performance-portal.mdx (:41 panel → tile "waiting", quick links Team,
Reviews); board/index.mdx (:32, :40), board/how-to/invite-board-members.mdx (:45), board/faq.mdx (:31) (light touch:
straight to the Board portal, its only tile); keywords "my account" → "all portals"; glossary "Portal" (optional).
Quick link label is **Team Leave** while the page is "My Team's Leave": use the tile's label for the link.

## B. Leave not covered by an allocation (tritel_hr_leave 16.0.1.8.0 fix, 16.0.1.9.0)
- Figures (leave types needing an allocation): **Requested** = only requests waiting (confirm, validate1); **Not covered**
  = approved days no allocation covers (matched as Odoo spreads a request over allocations, soonest-expiring first);
  **Balance** = Allocated − Taken − Requested − Not covered (still Odoo's figure). When Odoo caps the balance at the working
  days left before the allocation ends, screens say so.
- Shown on: My Leave balance card (red bar, link *N not covered by an allocation ›*, tooltip *Approved, but no allocation
  covers these dates, so they still come off the balance: <dates (n days)>. Click to see the requests.*, *Limited to the
  working days left (N fewer)*); My Team table (**Not covered** column only when someone has some; Balance tooltip/footer
  *Balance = Allocated − Taken − Requested − Not covered: … Not covered: approved days no allocation covers (HR can add the
  missing allocation).* / *\* Limited to the working days left before the allocation ends.*); portal /my/leave (expandable
  *N not covered by an allocation*), /my/team-leave (column); Leave Coverage cell *N not covered*; side panel **Not
  covered** row, *Left is limited to the working days before the allocation ends (N fewer).*, *Approved but not covered by
  any allocation: <dates (n)>. See the requests and cover them ›* ("and cover them" HR only).
- Dialog **Not covered by an allocation** (from every Not covered figure; needs HR rights or the right to see the person):
  *<Person> · <Type>: N days of approved leave that no allocation covers. Time Off does not count these days as taken, but
  still takes them off the balance, every year, until an allocation covers them or the request is refused.* Columns
  Dates, On request, Not covered, Open request. HR: **Cover <year> (N days)** (*Adds and approves a <Type> <year>
  allocation of N days, so these days come out of <year>'s entitlement.*), *If a request should not count at all, open it
  and refuse or cancel it instead.*, footer **Leave Not Covered list**. Others: *HR can add the missing allocation.* Done:
  *Everything is covered now.*
- **Cover it** (Time Off Officers; else *Only Time Off Officers can cover leave or see the Leave Not Covered list.*):
  creates and approves one allocation *<Type> <year> (covering)*, 1 Jan–31 Dec, regular, sized to what's uncovered that
  year; re-checks first (*Nothing left to cover for <name> in <year>.*); chatter *Added by <user> on <date> from Leave Not
  Covered, to cover approved leave no allocation covered: <dates (n days)>.*; success *N days of <Type> <year> allocated to
  <name>; their balance is corrected.* (notification title **Covered**).
- Menu **Time Off › Reporting › Leave Not Covered** (Time Off Officers): rebuilt on open, read-only; Person, Department,
  Leave type, From, To, Days on request (Total), Days not covered (Total), Why (*No allocation covers these dates* red /
  *No allocation of this type* amber), Company (multi-company). Buttons **Cover it** ("dates" rows), **Request** (tooltip
  *Open the leave request: refuse or cancel it if it should not count*), **Allocations**. Default filter **No allocation
  covers the dates**; also **No allocation of this type**; group by Person, Department, Leave type, Year. Empty: *Every
  approved leave is covered by an allocation* / *Approved leave that no allocation covers would show here. …*. "No
  allocation of this type" rows: information only (no Cover it, not counted).
- **Leave Not Covered (N)** link on the Leave Coverage toolbar and HR's My Team strip (N = "dates" rows; 0 for non-HR).
- My Actions group (Accountability and Tender Manager My Actions, portal /my/actions) for Time Off Officers: **Leave not
  covered by an allocation** (to do), hint *These days come off the balance every year. Time Off › Reporting › Leave Not
  Covered: Cover it adds the missing allocation; refuse the request if it should not count.*; item "<Person> · <Type>",
  *N day(s) not covered · <dates> · Cover it from Leave Not Covered*; counts in To do.
- Weekly cron **Time Off: Leave Not Covered reminder**, installed switched off: one To-do per Time Off Officer, summary
  *Leave not covered: N*, closed with *Every approved leave is covered by an allocation now.* when all is covered.
- Ids: tritel_hr_leave:wizard:tritel.leave.uncovered.line, tritel_hr_leave:menu:menu_leave_uncovered,
  tritel_hr_leave:cron:ir_cron_leave_uncovered_remind.
- Pages: NEW leave/how-to/hr/cover-leave-not-covered ("Cover leave that no allocation covers", hr) + illustration
  `leave/hr-leave-not-covered`; leave/menus.mdx (Reporting row), leave/index.mdx; formula updates in
  concepts/balances.mdx (:26-27 + Not covered row + capped note), calculations/busy-days-and-flags.mdx:45, faq.mdx:56,
  how-to/everyone/my-leave.mdx:35,44, line-managers/my-team.mdx:37, everyone/on-the-portal.mdx:36,
  concepts/allocations.mdx:83-84, hr/adjust-a-balance.mdx:31, hr/leave-coverage.mdx, data/fields/leave.yaml;
  calc-balance.yaml (add a Not covered line); reminders-and-escalation (one line on the weekly reminder);
  getting-started/my-actions.mdx:43 (new group).

## Questions (lead's view)
- Tile quick link "Team Leave" vs page "My Team's Leave": use the tile label for the link.
- Reminders switched off: say "once your administrator switches it on" (as before).
- Document only Me / Work groups (commit message names are superseded).
Real data: no author/emails/URLs, no test fixtures ("LU Echo", "PL Manager"), dummy dates in 2026.
