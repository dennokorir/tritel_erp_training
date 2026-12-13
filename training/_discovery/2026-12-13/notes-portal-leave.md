# Notes from W7 (portal launcher + Time Off "not covered") for W8 — 13 Dec 2026

Code: tritel-addons origin/16.0 = ce84633e2abd9fcc5cd5c3e14931937960f148c0.

## 1. getting-started/my-actions.mdx ★ (new group)

Insert after the **Time off to approve** paragraph (currently line 43), before "When you act on an item…":

```
**Leave not covered by an allocation** appears for Time Off officers in **Accountability › My Actions**, **Tender Manager › My Actions** and on **/my/actions**: one item per approved leave request that no allocation covers, for example *Employee B · Annual Leave* — *2 days not covered · 4 Jan – 5 Jan 2027 · Cover it from Leave Not Covered*. It counts in **To do**. The group's hint: *These days come off the balance every year. Time Off › Reporting › Leave Not Covered: Cover it adds the missing allocation; refuse the request if it should not count.* The item leaves the list once an allocation covers the dates or the request is refused. See [Cover leave that no allocation covers](/leave/how-to/hr/cover-leave-not-covered/).
```

Also in that page's table, the portal row (line 31) says "The Tenders and Projects items"; /my/actions uses the Tender Manager list, which now also carries the two leave groups. Suggested: `| The portal | **/my/actions** | The Tenders, Projects and time off items, for use on a phone. Open it from the **My Actions** tile on the portal home. |`
Add `tritel_hr_leave/models/leave_approval_lists.py` to its `sources` (if not there) and bump `verified_commit`.

## 2. roles/*.mdx ★

- roles/hr.mdx, Time Off list (after "3. [Adjust a leave balance](/leave/how-to/hr/adjust-a-balance/)"): add
  `4. [Cover leave that no allocation covers](/leave/how-to/hr/cover-leave-not-covered/)` and renumber the rest.
- roles/everyone.mdx: link text "Balances: allocated, taken, requested" is unchanged (title kept). No change needed.
  Optional: add `[Logging in and the portal home](/getting-started/logging-in/)` near the portal items (14 and 7) if the
  everyone path doesn't already start with getting-started.

## 3. whats-new.mdx ★ (suggested lines for the 13 Dec 2026 entry)

```
**For everyone:**
- **The portal home (/my) is now a launcher**: one tile per portal you may open, in **Me** (My Actions, My Leave, My Performance, My Documents) and **Work** (Commercial, Project Summaries, Board, MD Review, Recruitment), with numbers for what is waiting and quick links. Pick **Start on** to open one portal every time; switch portals with the **Portals** button on any portal page; **All portals** replaces **My Account** in the menu under your name, and **My Portal** in the back office's name menu opens the portal. Board members and anyone with a single portal still land straight on it. See [The portal home](/getting-started/logging-in/#the-portal-home).
- **Leave balances now show "Not covered"**: approved days that no allocation covers. **Requested** now counts only requests waiting for approval, and Balance = Allocated − Taken − Requested − Not covered; a balance limited to the working days left before the allocation ends says so. See [Balances](/leave/concepts/balances/#not-covered-by-an-allocation).

**For HR (Time Off officers):**
- New **Time Off › Reporting › Leave Not Covered**, with **Cover it** to add the missing allocation in one click, a **Leave not covered by an allocation** group in My Actions and a weekly To-do. See [Cover leave that no allocation covers](/leave/how-to/hr/cover-leave-not-covered/).
```

## 4. docs-manifest.json ★ (leave module: the 3 uncovered ids)

```json
"tritel_hr_leave:menu:menu_leave_uncovered": {
  "kind": "menu", "label": "Leave Not Covered", "file": "tritel_hr_leave/views/leave_uncovered_views.xml",
  "pages": ["leave/how-to/hr/cover-leave-not-covered", "leave/menus", "leave/index", "leave/who-can-do-what"],
  "illustrations": ["leave/hr-leave-not-covered", "leave/matrix-menus", "leave/matrix-time-off", "leave/index#mermaid-1"]
},
"tritel_hr_leave:wizard:tritel.leave.uncovered.line": {
  "kind": "wizard", "label": "Leave not covered by an allocation (list)", "file": "tritel_hr_leave/models/leave_uncovered.py",
  "pages": ["leave/how-to/hr/cover-leave-not-covered", "leave/concepts/balances"],
  "illustrations": ["leave/hr-leave-not-covered"]
},
"tritel_hr_leave:cron:ir_cron_leave_uncovered_remind": {
  "kind": "cron", "label": "Time Off: Leave Not Covered reminder", "file": "tritel_hr_leave/data/leave_uncovered_cron.xml",
  "pages": ["leave/how-to/hr/cover-leave-not-covered", "leave/calculations/reminders-and-escalation"],
  "illustrations": []
}
```
Also add to the existing leave route items `tritel_hr_leave:route:/my/leave`, `/my/team-leave`, `/my/presence`:
illustration `leave/portal-leave` already listed (unchanged id). tritel_portal_home is only *watched* (tenders/board):
nothing to inventory; the new picture `general/portal-launcher` has a "no tracked code element" header.
Leave `last_synced_commit` → ce84633…

## 5. Things outside my carve-outs (for W6, or W8 if W6 is done)

- accountability/how-to/everyone/my-performance-portal.mdx (W6): keywords contain `my account` → suggest
  `all portals` (the website name menu item was renamed). Its Good to know line "If you land somewhere else when you
  sign in (for example a tender or board page), use your name menu › My Performance to get here." is now about the
  launcher: suggest "If you picked another portal under **Start on**, or you land on the portal home, click the **My
  Performance** tile or use your name menu › **My Performance**." I edited only step 1 (panel → tile).
- board/index.mdx, board/how-to/invite-board-members.mdx, board/faq.mdx: I edited only the landing lines (:32, :40
  Mermaid node, :45, :31) and did NOT bump their `verified_commit` (W6 owns them). W6: please add
  `tritel_portal_home/models/res_users.py` and `e_board/models/res_users.py` to `sources` if not there.

## 6. States

src/data/states/leave.yaml: no change. Leave Not Covered is a read-only list with a **Why** column, not a workflow;
the covering allocation is approved at once (Odoo's own allocation statuses, not documented here).
