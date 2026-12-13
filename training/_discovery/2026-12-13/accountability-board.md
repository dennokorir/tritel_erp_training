# Docs-sync discovery: Accountability (tritel_accountability_framework) and Board (e_board), range bba3de2..ce84633

This was read-only. I wrote scratch files only, in `/tmp/claude-1000/s/256073242876/scratchpad/acc/` (diffs and file copies). The tritel_portal_home commits were skipped. Page paths below are under `training-portal/src/content/docs/`, and illustrations are under `src/illustrations/`.

## 1. What changed, feature by feature

**16.0.1.99.1: New button on the Review Sessions board**
- Before this change the board had no **New** button, so sessions could only be started from the list view.
- Now **New** shows on the board itself and opens the full session form. Columns still have no inline "+", and cards can't be dragged.
- People without create rights still don't get **New**. That includes HR on **People › Review Sessions**.
- The board is at **Accountability › My Team › Review › Review Sessions**.
- `plan-a-review-session.mdx` step 1 still says "Switch to the list view and click **New**". This is now stale.

**16.0.1.100.0: stage scores on weighted milestone targets** (only for the **Weighted milestones (partial credit)** scoring mode)
- When a manager clicks **Confirm** on a stage, a dialog titled **Confirm and Score Stage** opens.
  - It shows the stage's **Weight (%)**, **Due**, **Completed On** and **Timing**.
  - It asks for **Score (out of 100)** (no default) and shows **Points Earned**.
  - **Reason (needed when the score is below 100)** must be filled in below 100.
  - Help text: *"Score the work from 1 to 100. The stage earns that share of its weight (weight × score ÷ 100). Lateness is shown but not deducted… If the work isn't acceptable, send the stage back instead."*
  - Binary targets still confirm in one click.
- **Formulas:**
  - Stage points = Weight × Score ÷ 100.
  - Target score = the sum of points on confirmed stages.
- **Worked example:** stages weighted 30 / 30 / 40.
  - Stage 1 is confirmed at 100 and earns 30.
  - Stage 2 is confirmed at 80 and earns 24.
  - Stage 3 is open and past its due date, so it earns 0.
  - Score = 54%. Under the old rule this would have been 60%.
- **New counting rule:** a weighted target now counts in the owner's score from the day after any stage's due date has passed, even with nothing confirmed. Unconfirmed stages count as 0. This applies to the live score and to as-at snapshots. Binary targets still count only once a stage is done.
- **Where scores show:**
  - The target form's stage list has new columns **Score**, **Points** and **Score Reason** (the last is hidden by default).
  - The Stages widget shows *Scored 80/100 · 24 of 30 points · reason*.
  - The portal target page has a **Score** column ("80/100", "24 of 30 points").
  - The worksheet step reads "points earned on confirmed stages (weight × score ÷ 100)".
- **Reopening** a stage clears its score.
- **Messages:**
  - The chatter logs *"Stage 'X' confirmed by A, scored 80/100 (24 of 30 points): reason."*, and the owner is told the same.
- **Validation messages:**
  - *Give the stage a score out of 100.*
  - *The score must be between 1 and 100. If the work isn't acceptable, send the stage back.*
  - *Say why the stage scores below 100.*
  - *Stage 'X': the score must be between 0 and 100.*
- **Migration:** stages already confirmed get 100, so existing scores don't change.

**16.0.1.101.0: stages inside review sessions; supervisor score from reviews**
- **What a stage is:** a step of a Milestone / Task target, with a due date and a weight. The owner marks it done and the manager confirms it.
- **Where the dialog is:** on a review line of a stage-based target (weighted or binary), the **Stages** button opens a dialog titled "Stages: <target>". The button appears only while the review is a draft, or for lines reopened while the review is **Being Revised**.
- **Dialog columns:** Stage, Weight, Due, Completed, Timing, Status, **Answer** (**Confirm** / **Send back**, only for stages awaiting confirmation), **Score**, **Points**, **Reason**. Below the table is **Target score with these answers (%)**.
- **Dialog help text:** *Awaiting confirmation: choose Confirm (with a score from 1 to 100 on weighted targets) or Send back (with a reason). The review can't be submitted while any are left. Confirmed: change the score if it should be different. A change needs a reason and the employee is told. Lateness is shown, not deducted. Open stages score 0 until they are confirmed.*
- **Saving:**
  - Saving the dialog marks the line as entered once no stage is still awaiting confirmation.
  - Changing the score of a confirmed stage logs *"Stage 'X' score changed from 100 to 80 by A in <session>: reason"* and tells the owner.
- **The review line:** it now has a **Stages** column ("2/3 confirmed · 1 awaiting").
- **Signed-off reviews:** each signed-off review keeps a copy of the stages. The single review form has a new **Stages** tab: *"The target's stages as they stood when this review was made."* It ends with a **Total points** row.
- **Supervisor score (Supervisor assessment mode):**
  - The review line is pre-filled with the current supervisor score, limited to 0–100. Its measure reads "Supervisor assessment, out of 100", and the line score is that value.
  - When the review is signed off, the value is written to the target's **Supervisor Score (0–100)**. Sign-off happens when the employee acknowledges, automatically when the deadline passes, or when an escalation is upheld.
  - On the target form only accountability administrators can edit **Supervisor Score**. For everyone else it is read-only, with the help text "Entered on the target's review line; sign-off brings it here."
- **Messages:**
  - *Employee A: some stages are still awaiting confirmation. Open Stages on the line to confirm or send them back before submitting: • Target: Stage*
  - *The stages can only be answered while this review is being scored.*
  - *This target has no stages.*
  - *Stage 'X' changed while the dialog was open. Close it and open Stages again.*
  - *Say why the score of stage 'X' is changing.*
  - *Stage scores can only be changed from a review that is still being scored.*
  - *The supervisor score comes from the review: enter it on the target's review line.*

**16.0.1.102.0 and 16.0.1.103.0: review lines as split view, cards or table; focus mode; employee view**
- **Where:** the manager's review window (Employee Review form) → **Targets** tab.
- **Top bar:**
  - Shows "N of M done · K to go".
  - Buttons: **Reopen targets…**, **Fetch all (n)**, **Focus mode**.
  - A switch for **Split** / **Cards** / **Table**. The choice is remembered per user; the default is Split.
- **Split view:** a list of targets on the left, each with a status dot, tags (Questioned, "1 stage awaiting", Metric or Overridden) and its score. The chosen target's details are on the right.
- **Cards:** the same details, as one card per target.
- **Table:** the old editable list. It no longer has "Add a line".
- **What the details show:**
  - Objective, cadence, status, a rating chip and an "On pace · x%" chip.
  - **Measured against**, written in words, for example "120 or more scores 100%; below 80 scores 0%", "Within 80 – 120 scores 100%", "Weighted stages", "All stages done".
  - **Window**, Stages or **Stages at review**, **Actual**, a score meter, the guidance or warning text, **How the score is reached**, **Note for the employee** and **Next review**.
  - Buttons: Fetch / Override… / Undo override / Stages / Done, then **ƒx How it's calculated**, Skip, Reopen, Previous, **Done · next** / Next.
  - When there are no targets: *No targets in this review yet. Use Refresh Targets to add them.*
- **Focus mode:**
  - Shows one target at a time over the whole screen, with numbered step dots and a flag for **Summary**. **Esc** or **Close** leaves it.
  - The summary shows "Average of the targets done" (a simple average; the note says the weighted average shows on the review once it is saved) and a table of targets.
  - It also lists **Before submitting:** blockers: "still pending", "metric not fetched yet", "metric couldn't be fetched — fetch again or override", "N stage(s) awaiting confirmation".
  - **Submit Review** (or **Resubmit Review**) is disabled until the blockers are cleared, with the tooltip "Finish the targets listed above first". It uses the same confirmation text as the header button.
- **Employee view** (My Performance › My Reviews form): the same three layouts, read-only.
  - It shows the rating and on-pace chips, the stages as kept on the submitted review, **Note from your manager**, and "Calculated from <metric> for <window>" or "Entered by your manager instead of the calculated X: reason".
  - It has no Focus mode and no buttons.

**16.0.1.104.0: metric targets on review lines**
- **Getting the figure:**
  - A metric line takes its figure from the metric. It is fetched automatically on Populate / Refresh Targets.
  - **Fetch all** on the review fetches the rest. It shows a notification such as "3 fetched; 1 with nothing to measure (Not applicable); 1 couldn't be fetched — see the target".
  - A failed fetch keeps its error on the line ("Couldn't fetch: …").
- **The figure is locked:** **Actual** can't be typed on a metric line. **Override…** opens a dialog titled "Override: <target>".
  - It shows **Now**, **Fetched figure**, **Figure to use**, **Unit** and **Why**, and the button **Use this figure**.
  - Its note says the reason is shown to the employee.
  - **Undo override** fetches the figure again.
- **Line tags and status text:** **Metric** / **Overridden** tags, and status text "Fetched 3 Oct 2026 · 1 Jul 2026 – 30 Sep 2026" or "Overridden: X instead of the fetched Y".
  - A late-snapshot warning: *"<metric> reports the figure on the day it is fetched, not at the end of the window (…). Check it, or override it with the right figure."*
- **Done waits:** **Done**, **Done · next** and **Submit** wait until the line is fetched, overridden or Not applicable.
- **No double reviews:** the daily automatic metric job skips windows that an open review line already covers. Populate takes over a draft automatic review, or drops the line if the automatic review was already submitted. This is logged on the session as "Metric targets — …".
- **Messages:**
  - *'X' is calculated by its metric (M). Use Fetch, or Override with a reason to enter a different figure.*
  - *These targets are calculated by a metric: Fetch them, or Override with a reason, before marking them Done: • …*
  - *Employee A: these targets are calculated by a metric and were not fetched. Fetch them, or Override with a reason, before submitting: • …*
  - *Give the reason for overriding the calculated figure.*
  - *No metric targets are waiting to be fetched.*
  - *'X' has no metric: enter its actual directly.*

**16.0.1.105.0: reopening submitted reviews; metric figures locked everywhere**
- **Who and when:** the session's reviewer, or any accountability administrator, while the review is **Awaiting Acknowledgment** or **Scores Kept**.
- **Where:** **Reopen Targets** in the form header, **Reopen targets…** in the bar, **Reopen…** on a line, and "Submitted · Reopen…" next to the figure.
- **The dialog** ("Reopen Targets"):
  - Note: *The review goes back to Being Revised: the chosen targets can be scored again and the employee is told why. Resubmit the review when done; the employee then gets a new acknowledgment window.*
  - Fields: **Targets to reopen** (checkboxes) and **Why**. Button: **Reopen**.
- **What happens:**
  - The unsigned reviews of the chosen targets are deleted and the review goes to **Being Revised**.
  - The employee's to-do closes ("The reviewer reopened the review to revise it.").
  - The employee is emailed with the subject *"Your review is being revised: <session>"* and the body *"B reopened your review for <session> to revise: <targets>. Reason: … You'll be notified when it is resubmitted."*
  - The employee's banner reads *"Your manager reopened some targets to revise them: <reason>. You'll be notified when the review is resubmitted."*
  - The manager's banner adds *"You reopened them: <reason>"*.
- **While Being Revised:** **Reopen to revise** reopens targets the employee didn't question.
- **Resubmitting:** the notification says *"…was revised by your manager"* (or *"after your concern"*), and the employee gets a new acknowledgment window.
- **Reopen messages:**
  - *Give the reason for reopening, for the employee.*
  - *Choose the targets to reopen.*
  - *No target of this review can be reopened: every one is signed off or not applicable.*
  - *These targets can't be reopened (signed off or not applicable): …*
  - *This review isn't waiting for you to reopen it.*
  - *Only the reviewer (B) can reopen this review.*
- **Metric figures locked everywhere:**
  - **Single-target review form:** Fetch, **Override…**, **Undo override**, a status line and **Reason:**. Submitting is refused until the figure is fetched or overridden: *These reviews are of targets calculated by a metric: Fetch the figure, or Override it with a reason, before submitting: • …*
  - **Conduct Review:** *Calculated by its metric: use Fetch value below.* A **Use a different figure** tick plus **Why**.
    - *Give the reason for using a different figure from the metric's.*
    - *Fetch the value first, or tick "Use a different figure" and give the reason.*
    - *The figure differs from the fetched one: tick "Use a different figure" and give the reason, or fetch again.*
  - **Target form and the objective's target list:** Actual is read-only, with *Calculated by its metric: the actual comes from the signed-off reviews.*, and the message *'X' is calculated by its metric (M): its actual comes from its signed-off reviews.*
  - **Portal:** the **Update Actual** box is hidden for metric targets.

**16.0.1.108.0 + e_board 16.0.1.8.0: target-setting coverage**
- **What it measures:** a person is **Covered** once they have at least the period's **Minimum Agreed Targets** (default 3) that are Active or later and not withdrawn. Drafts don't count.
  - Exempt staff are left out, and so are service accounts.
  - Joiners who start after the period opens are due **Joiners Due After (days)** (default 30) after their start date, or on the deadline if that is later.
- **Statuses:** Covered · Agreed, under minimum · Drafted, not agreed · No targets · Joiner: due <date> · Exempt.
- **New screen: Accountability › Organisation › Target Setting.**
  - Who sees it: line managers, HR and administrators. It sits between Objectives and Review Coverage.
  - Line managers see their own branch (everyone below them). HR and administrators see everyone.
  - Title: "<Period>: N of M people have agreed targets". Subtitle: "Deadline … · N days left · covered = agreed with at least 3 targets", plus "· reminders are off for this period" when chasing is off.
  - Controls: a period picker, Group by manager / department / status, and **Remind all managers behind (n)**.
  - Tiles: Covered, Agreed under minimum, Drafted only, No targets, Joiners in grace, Can't take part (no Odoo user). Below them is a status bar.
  - Filters: search, **Not covered only**, **Can't take part**, **Show exempt staff**.
  - Group header: "x of y covered", "Reminded N days ago" or "Not reminded yet", **Remind <first name>**, **Propose targets for N** (opens Next Year's Targets with *"Showing the N people sent from Target Setting."* and **Show everyone**).
  - Table columns: Person, Job position, Manager, Status, Targets, Due, Needs attention (No Odoo user / No job position / No manager / Started… / Proposed from… / No <prev> targets either), **Open**.
  - Footer: "HR and accountability administrators see everyone / You see your own branch…".
- **Period rule** (Configuration › Periods form, new **Target setting** group):
  - **Minimum Agreed Targets**, **Joiners Due After (days)**, **Remind Managers (days before)** ("14, 7, 1"), **Chase Target Setting**, **Escalate to the Next Manager Up**.
  - Messages:
    - *The minimum number of agreed targets must be at least 1.*
    - *Joiners cannot be due before they start.*
    - *Reminders need a target-setting deadline.*
    - *Reminder days are whole numbers of days before the due date, e.g. "14, 7, 1".*
  - The last item is also used as a note under the form.
- **Daily reminders** (cron *Accountability: Target-Setting Reminders*):
  - Managers get a digest at each reminder day, with the subject *"Set FY 2027 targets for your team (3 not covered)"*.
  - The day after the due date they get an overdue reminder, then one each week after that.
  - With escalation on, the manager's manager is told *"<Manager>'s team is behind on FY 2027 target setting"*.
  - HR managers get a summary on the last reminder day: *"FY 2027 target setting: N manager(s) behind"*.
  - Employees are never chased. Each send is logged so it goes out only once. A migration switched chasing off for periods that are closed, have no deadline, or whose deadline has passed.
- **My Actions:**
  - "Set <period> targets for your team", with an **Open targets** button per person.
  - "Teams behind on <period> target setting", with **Open team**.
- **My Targets note** for the employee, for example "2 target(s) drafted for you, waiting for your manager to agree them. They are due by 15 Jan."
- **Coded metric:** **Target-setting compliance (direct reports)** = direct reports covered by their due date ÷ direct reports due × 100. It is auto-created and meant for an SLA target with a floor of 100.
- **Company Overview line:** "<Period> target setting N% · x of y covered · N days to deadline", department chips, and **Open Target Setting →**. Shown only to administrators and HR.
- **Board card** on /my/board, between Accountability and Commercial Performance:
  - Title "<Period> target setting", showing "N%" and "x of y staff have agreed targets · deadline …", plus one chip per department ("Sales 80%").
  - It shows only while a period is being chased. The e_board 16.0.1.8.1 fix makes the page load while the card is shown, so there is nothing to document for it.

**e_board 16.0.1.5.3: board side of Company Spend**
- A **Spend against budget** card on the Performance tab, after Revenue/Procurement and before Expenses by Account.
- It shows "This period: KES x" and bars for **Projects**, **Departments**, **Other cost accounts** and **Untagged**, for the selected year or quarter.
- Footer: "Department budgets 2026: KES x spent of y (expected by today z); over: …" or "No approved department budgets for 2026 yet.", plus "N% of spend has no cost account yet." when untagged spend is above 10%.
- It shows only when Project Delivery is installed.

## 2. Classification

| Item | Class | Item ids | Pages / illustrations affected | Action |
|---|---|---|---|---|
| New on the session board | CHANGED | (kanban view; no id) | how-to/line-managers/plan-a-review-session (step 1) | Update the text |
| Stage scores | CHANGED | milestone fields; milestone.action.wizard mode `confirm` | calculations/milestone-scores (rule, edge cases "No confirmed stage yet", "Reopened… drops by weight"), how-to/line-managers/milestone-dates-and-confirmations, concepts/targets, concepts/snapshots-and-as-at, calculations/review-averages, calculations/target-scores, how-to/everyone/update-a-milestone, how-to/everyone/my-performance-portal, workflows/milestone-stage, glossary (weighted milestones), fields/accountability.yaml; calc-milestone.yaml, mgr-milestones.yaml, howto-portal-target.yaml | Update the text; regenerate calc-milestone (30/30/40 → 100, 80, open past due = 54%) and mgr-milestones (Confirm and Score dialog) |
| Stages in review sessions | NEW | **wizard:accountability.review.stages.wizard**, **wizard:accountability.review.stages.wizard.row** | how-to/line-managers/conduct-a-review, concepts/reviews | New section "Confirm stages from a review" on conduct-a-review, plus a Common mistakes row |
| Supervisor score from reviews | CHANGED | — | calculations/milestone-scores (table row and Good to know), concepts/targets, conduct-a-review | Update the text |
| Split / cards / table | NEW | **selection:res.users.review_lines_layout**, **selection:accountability.review.session.employee.lines_layout** | conduct-a-review (steps 1–4 rewrite); mgr-review-pack.yaml | Update the text; regenerate mgr-review-pack (split view) |
| Focus mode | NEW | — | conduct-a-review | New section "Score in focus mode" |
| Employee view | CHANGED | — | how-to/everyone/respond-to-my-review (step 4); review-pack-form.yaml | Update the text; regenerate review-pack-form |
| Metric targets on review lines | NEW | **selection:accountability.review.session.line.metric_source**, **wizard:accountability.metric.override.wizard** | conduct-a-review, concepts/metrics, concepts/reviews, calculations/review-averages, workflows/review-pack | New section "Metric targets: Fetch, Fetch all, Override" plus Common mistakes rows |
| Metric figures locked everywhere | CHANGED | **selection:accountability.review.metric_source** | conduct-a-review ("Review a single target" and Good to know), how-to/everyone/my-performance-portal (**Update Actual** lines 55/61/73), concepts/metrics, hr-admin/metrics | Update the text |
| Reopen submitted reviews | NEW | **wizard:accountability.review.reopen.wizard** | conduct-a-review, workflows/review-pack (stateDiagram: add submitted→revising and upheld→revising "Reopen Targets (reviewer)"), data/states/accountability.yaml, respond-to-my-review (What happens next), team-reviews-board | New section "Reopen a submitted review"; update the workflow and states |
| Target Setting screen | NEW | **menu:menu_accountability_target_setting**, **client_action:accountability_target_setting_action** | — | New page `accountability/how-to/line-managers/track-target-setting`, "Track target setting", how-to, roles [line-manager, hr, accountability-admin], where [Accountability, Organisation, Target Setting], new illustration `mgr-target-setting.yaml` |
| Reminders and escalations | NEW | **cron:cron_target_setting**, **model:accountability.target.setting.reminder**, **selection:accountability.target.setting.reminder.kind** | new page above | Cover in its "What happens next" section. Add a docs-sync `shows` comment for the reminder log and kinds (the log has no screen; only "Reminded N days ago" shows) |
| Period rule | NEW | period ts_* fields | hr-admin/open-and-close-periods, concepts/periods-and-objectives; howto-period-form.yaml | New section "Set the target-setting rule"; regenerate the illustration |
| Coverage concept | NEW | — | — | Optional new concept page `accountability/concepts/target-setting-coverage` ("Target-setting coverage", concept, roles [line-manager, hr, accountability-admin, everyone]), or fold it into the how-to |
| My Actions items, My Targets note | CHANGED | — | how-to/everyone/my-targets, propose-next-years-targets | Update the text |
| Compliance metric | NEW | metric hook | hr-admin/metrics (coded list, line 82 pattern) | Update the text; optionally add a calculation section |
| Menus | CHANGED | menu id above | accountability/menus.mdx (lines 29–31, Organisation section), matrix-menus.yaml, who-can-do-what, matrix-organisation.yaml, roles/line-managers | Update the text and regenerate the matrices (Target Setting: n, y, y, y) |
| Company Overview line | CHANGED | — | reports/performance-overview; report-performance-overview.yaml | Update the text |
| Board target-setting card | NEW | — | board/how-to/read-performance, board/concepts/the-board-portal (line 31 says "no… department figures", which this card now contradicts), board/faq; b1-board-performance.yaml, b2-performance.yaml | Update the text; regenerate b1 (and b2 if it is still used) |
| e_board 16.0.1.8.1 | NO-OP | — | — | Excluded: a crash fix |
| Spend against budget card | NEW | — | board/how-to/read-performance step 7, the-board-portal line 39 | Update the text (board side only) |
| Migrations | NO-OP | — | — | Excluded: technical |

All 13 uncovered ids appear above.

## 3. Questions for the product owner

1. **Department chips on the board.** The board docs promise "organisation totals only, no… department figures". The new card shows `d['name']` with `d['pct']` per department. Is that intended? A one-person department shows that person's status.
2. **Company Overview line.** It is shown only when `res.get('user_role') == 'admin'`, which means administrators and HR. Line managers don't see it. Is that intended?
3. **Board card and dates.** The card ignores the board's year/quarter/as-at selection. It always shows `_ts_chased_periods()[:1]`, the latest chased period. Should the docs say so?
4. **Reopening from Scores Kept.** Reopening is allowed when `ACKNOWLEDGE_STATES = ('submitted', 'upheld')`. From **Scores Kept** there is an open concern, and `_reopen_by_reviewer` doesn't touch it. What happens to that concern?
5. **Administrators reopening any review.** Any accountability administrator can reopen any review (`_is_pack_reviewer`), and the header **Reopen Targets** button has no `groups`. Is that intended?
6. **Weighted targets counting at 0.** `_stage_due_by` makes a weighted target count at 0 from the day after its first stage is due, which can lower employees' scores right away. Should this be called out to staff?
7. **Two minimum scores.** The confirm entry requires 1–100, but the constraint allows 0–100. The confirm dialog takes whole numbers (`score = fields.Integer`), while the review Stages dialog allows decimals (`Float`). Which should the docs state?
8. **Status labels.** The tile says "Drafted only" and "Joiners in grace", but the row chip says "Drafted, not agreed" and "Joiner: due …". Is either label going to change?
9. **Cron time.** The comment says "08:00 EAT", but `nextcall` is 05:15 UTC (08:15). I propose writing "each morning". Is that OK?
10. **Chasing switched off by the migration.** The migration turned off **Chase Target Setting** on periods whose deadline has passed. Should administrators be told to check it on the next period?

## 4. Real data not to document

- Code placeholders (they look like real cases): "The September invoices were reposted after the review" and "Two invoices were posted to the wrong customer…". Use dummy reasons instead.
- Migration override reasons on existing lines: "Changed by hand after fetching (before metric checks)" and "Entered by hand before metric checks". These are system texts, so mention them only generically.
- Live department names, period names, people, KES amounts and budget years on the board cards. Use FY 2027, Department A / B and round numbers.
- The company website in the e_board manifest and any names in test files (I didn't read the tests).
