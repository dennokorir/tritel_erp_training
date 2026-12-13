# Notes from W6 (Accountability and Board) for the integration agent W8

Code: tritel-addons `ce84633e2abd9fcc5cd5c3e14931937960f148c0` (all my pages carry this `verified_commit`).

## 1. ★ roles/line-managers.mdx

In the Accountability list, after item 14 (*Propose next year's targets*), add the new how-to and renumber the rest:

```
15. [Track target setting](/accountability/how-to/line-managers/track-target-setting/)
16. [Company Overview](/accountability/reports/performance-overview/)
```

Why: the new page is the line manager's view of who in their branch has agreed targets for the new period.

## 2. ★ roles/hr.mdx

After item 3 (*Open and close a period*), insert the following and renumber the rest:

```
4. [Track target setting](/accountability/how-to/line-managers/track-target-setting/)
```

Why: HR sees everyone on **Organisation › Target Setting** and gets the HR summary email on the last reminder day. The period's target-setting rule is a new section in *Open and close a period* (`#set-the-target-setting-rule`).

## 3. ★ roles/md-and-board.mdx (optional)

No new page is needed. The board side of target setting is covered in board/how-to/read-performance and board/faq.

## 4. ★ getting-started/my-actions.mdx

Add this paragraph after the **Time off to approve** paragraph:

```
**Target setting** appears in **Accountability › My Actions** for line managers while HR is chasing a new period's targets: **Set FY 2027 targets for your team**, with an **Open targets** button for each person who doesn't have enough agreed targets yet, and, for managers of managers, **Teams behind on FY 2027 target setting**, with **Open team**. Both clear themselves once everyone is covered. See [Track target setting](/accountability/how-to/line-managers/track-target-setting/).
```

Source: `tritel_accountability_framework/models/accountability_target_setting.py` (`_ts_my_actions_groups`) and `static/src/my_actions/accountability_my_actions.js` (`ts_team`, `ts_escalated` buttons). Add both to that page's `sources`.

## 5. ★ whats-new.mdx

Suggested section, for the integration agent to merge with the other areas' entries:

```
### Accountability: scoring reviews, stage scores and target setting

**For line managers:**
- [Conduct a review](/accountability/how-to/line-managers/conduct-a-review/) has been rewritten. The **Targets** tab now has three layouts: **Split**, **Cards** and **Table**. There is a **Focus mode** that shows one target at a time and ends with a summary to submit from. Metric targets are fetched for you: use **Fetch all** or **Fetch**, or **Override…** with a reason the employee sees. You can confirm or send back milestone stages from the review with **Stages**, and you can **Reopen Targets** of a submitted review before the employee responds.
- On weighted milestone targets, **Confirm** now opens **Confirm and Score Stage**: you score the work out of 100, and the stage earns that share of its weight. A weighted target counts from the day after its first stage was due. See [How a milestone target is scored](/accountability/calculations/milestone-scores/).
- New screen **Organisation › Target Setting** shows who has agreed targets for the new period, with reminders and escalations to managers who are behind. See [Track target setting](/accountability/how-to/line-managers/track-target-setting/).
- **Review Sessions** now has a **New** button on the board.

**For everyone:**
- Your review shows each target with where its figure came from, and the stages as they stood when the review was made: [Respond to my review](/accountability/how-to/everyone/respond-to-my-review/). Metric targets can't be updated by hand any more, including on the portal.

**For HR and administrators:**
- Each period has a target-setting rule (minimum agreed targets, joiners, reminder days, chasing and escalation): [Open and close a period](/accountability/how-to/hr-admin/open-and-close-periods/#set-the-target-setting-rule). There is also a new metric, **Target-setting compliance (direct reports)**.

**For the board:**
- While target setting for a new period is under way, a target-setting card on the **Performance** tab shows coverage by department: [Read the Performance tab](/board/how-to/read-performance/).
```

## 6. ★ docs-manifest.json: the 13 uncovered accountability ids

| Item id | Label | Pages | Illustrations |
|---|---|---|---|
| `tritel_accountability_framework:cron:cron_target_setting` | Accountability: Target-Setting Reminders | accountability/how-to/line-managers/track-target-setting, accountability/how-to/hr-admin/open-and-close-periods | accountability/mgr-target-setting.yaml |
| `tritel_accountability_framework:menu:menu_accountability_target_setting` | Target Setting | accountability/how-to/line-managers/track-target-setting, accountability/menus, accountability/who-can-do-what | accountability/mgr-target-setting.yaml, accountability/matrix-menus.yaml, accountability/matrix-organisation.yaml |
| `tritel_accountability_framework:client_action:accountability_target_setting_action` | Target Setting | accountability/how-to/line-managers/track-target-setting, accountability/reports/performance-overview | accountability/mgr-target-setting.yaml |
| `tritel_accountability_framework:selection:accountability.review.metric_source` | Figure From (single review) | accountability/how-to/line-managers/conduct-a-review (Good to know), accountability/concepts/metrics | accountability/mgr-review-pack.yaml |
| `tritel_accountability_framework:selection:res.users.review_lines_layout` | Review Targets Layout | accountability/how-to/line-managers/conduct-a-review, accountability/how-to/everyone/respond-to-my-review | accountability/mgr-review-pack.yaml |
| `tritel_accountability_framework:selection:accountability.review.session.employee.lines_layout` | Targets Layout | accountability/how-to/line-managers/conduct-a-review, accountability/how-to/everyone/respond-to-my-review | accountability/mgr-review-pack.yaml, accountability/review-pack-form.yaml |
| `tritel_accountability_framework:selection:accountability.review.session.line.metric_source` | Figure From (review line) | accountability/how-to/line-managers/conduct-a-review, accountability/concepts/reviews, accountability/workflows/review-pack | accountability/mgr-review-pack.yaml |
| `tritel_accountability_framework:model:accountability.target.setting.reminder` | Target-setting reminder | accountability/how-to/line-managers/track-target-setting | accountability/mgr-target-setting.yaml |
| `tritel_accountability_framework:selection:accountability.target.setting.reminder.kind` | kind | accountability/how-to/line-managers/track-target-setting | accountability/mgr-target-setting.yaml |
| `tritel_accountability_framework:wizard:accountability.metric.override.wizard` | Override a Calculated Figure | accountability/how-to/line-managers/conduct-a-review, accountability/concepts/metrics | accountability/mgr-review-pack.yaml |
| `tritel_accountability_framework:wizard:accountability.review.reopen.wizard` | Reopen Targets of a Submitted Review | accountability/how-to/line-managers/conduct-a-review, accountability/workflows/review-pack, accountability/who-can-do-what | accountability/mgr-review-pack.yaml, accountability/matrix-reviews.yaml, accountability/workflows/review-pack#mermaid-1 |
| `tritel_accountability_framework:wizard:accountability.review.stages.wizard` | Review Line Stages | accountability/how-to/line-managers/conduct-a-review, accountability/how-to/line-managers/milestone-dates-and-confirmations, accountability/workflows/milestone-stage | accountability/mgr-review-pack.yaml |
| `tritel_accountability_framework:wizard:accountability.review.stages.wizard.row` | Review Line Stage | accountability/how-to/line-managers/conduct-a-review | accountability/mgr-review-pack.yaml |

Also:
- New page `accountability/how-to/line-managers/track-target-setting` and new illustration `accountability/mgr-target-setting.yaml`.
- `last_synced_commit` for accountability and board: `ce84633e2abd9fcc5cd5c3e14931937960f148c0`.
- Existing manifest entries for `wizard:accountability.milestone.action.wizard` can add illustration `accountability/mgr-milestones.yaml` (it now shows the Confirm and Score Stage window). This is probably already mapped.
- e_board 16.0.1.8.0/8.1: no new ids. The board card is a template block on `e_board:route:/my/board`, which is now also shown on board/how-to/read-performance and board/concepts/the-board-portal.

## 7. Role ids

No new role ids are needed. Target Setting uses `line-manager`, `hr` and `accountability-admin`.

## 8. Things W1 may want to check

- I drew a generic **Spend against budget** card in `src/illustrations/board/b1-board-performance.yaml` and `b2-performance.yaml`, because `notes-budgets.md` did not exist when I worked:
  - the heading reads "Spend against budget · This period: KES 40.0M";
  - it has bars for Projects, Departments, Other cost accounts and Untagged;
  - the footer reads "Department budgets 2026: KES 12.0M spent of 30.0M (expected by today 22.5M)."

  If W1 wants different wording, edit only those blocks.
- I added a **Spend against budget** row to `src/data/fields/board.yaml` (Performance tab). W1 can change its wording.
- In board/how-to/read-performance and board/concepts/the-board-portal I touched only the target-setting sentences, the "no department figures" sentence and one Good to know bullet. I did not touch the step-7 / Expenses text.
