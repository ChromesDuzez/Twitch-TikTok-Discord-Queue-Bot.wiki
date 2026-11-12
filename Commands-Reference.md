# Commands Reference

All commands are Discord **slash commands**. Timecard **admin/management** commands
are allowed for anyone with the Discord **Administrator** permission **or** the
configured **`TIMECARD_ADMIN_ROLE`** — that role can do everything in the timecard
system without needing Administrator. Regular employees (no roles) can only use
their own clock buttons and their personal `/mytimecard` + `/refreshclock`. The
shop **timeclock** account (`TIMECARD_TIMECLOCK_ROLE_ID`) can clock anyone in/out
without approval, but is not an admin.

**Where replies show up.** Admin/management command results are posted **publicly**
when the command is run in the **timecard admin channel** (`TIMECARD_ADMIN_CHANNEL_ID`)
or the **timecard log channel** (`TIMECARD_LOG_ID`). Run in any other channel, the
reply is **ephemeral** (only you see it, to avoid clutter) and a one-line record of
the run is mirrored to the timecard log channel. **Status-type actions** that just
report an outcome — clocking in/out and running a report (`/timecardreport`,
`/timecardrange`, `/timecardexportdb`, `/mytimecard`) and `/refreshclock` — are
**always ephemeral** (or DM), and each writes a line to the timecard log channel.

## Timecard — employees & customers

| Command | Description |
| --- | --- |
| `/addemployee name phonenumber addressline1 city state zip [addressline2] [user] [payrate] [pay_type] [employeetype] [odoo_employee]` | Add an employee. `user` attaches a different Discord user; `odoo_employee` links to Odoo (autocomplete lists **unlinked** Odoo employees by name). `pay_type` is **Hourly / Salaried / Hybrid** (default Hourly); `payrate` is the **$/hr** for Hourly/Hybrid or the **bi-weekly gross** for Salaried. Adding an employee seeds their first effective-dated pay record (visible in `/payhistory`). `employeetype` is the separate **work-capability** type (construction/service/office). |
| `/linkemployee user odoo_employee` | Link an existing employee to their Odoo `hr.employee`. `user` autocompletes with local employees **not yet linked**; `odoo_employee` autocompletes with **unlinked** Odoo employees (archived ones included, labeled `(archived)`). Linking is **one-to-one**; a taken Odoo employee is refused. **If the Odoo employee is archived, the local employee is archived too** (history kept, hidden from active lists). |
| `/unlinkemployee user` | Remove an employee's Odoo link (frees that Odoo employee to be linked again). `user` autocompletes with the **currently-linked** local employees (shown as "Name (Odoo #id)"). New punches won't sync until re-linked; existing synced data is untouched. |
| `/archiveemployee user` | Archive an employee: clears their clock message and **hides them from active lists/pickers**, but keeps their row and all punches/worktime for history. Their **clock channel is moved to the Disabled Timecards category** (set with `/configurecategories`) with the channel + its history kept. **Only usable when Odoo is *not* configured** — when Odoo is set up, archive the employee **in Odoo** (it syncs here via the `hr.employee` webhook; the employee must be linked with `/linkemployee`). |
| `/unarchiveemployee user` | Reactivate an archived employee (Odoo-off only; with Odoo, unarchive in Odoo). Their clock channel is **moved back to the active Timecards category and the clock rebuilt** in it automatically. |
| `/synccustomers` | One-time go-live helper: auto-links local customers to Odoo partners by **exact name** (one Odoo fetch, matched in memory). For any that don't match a current name, it then tries the partner's **former names from the Odoo chatter** (renamed since), so a customer renamed on one side still links. Reports linked / linked-by-rename / still-unlinked. **Ambiguous** = the name matches **more than one** Odoo partner (can't safely pick); **no match** = no partner has that name. The reply **lists each ambiguous customer and the partners it matched** (also written to the log channel) so you can resolve them with `/linkcustomer`. One-to-one; skips archived + already-linked. |
| `/linkcustomer customer odoo_partner` | Manually link a local customer to an Odoo partner. Both autocomplete (**unlinked** local customers ↔ **unlinked** Odoo customers). One-to-one; a taken partner is refused. |
| `/unlinkcustomer customer` | Remove a customer's Odoo link (autocompletes **linked** customers). |
| `/unlinkedcustomers` | List local customers not yet linked to an Odoo partner. |
| `/mytimecard [week_end_date]` | **(any employee, self)** DMs you your own timecard for a week (defaults to the most recent Saturday). Ephemeral fallback if your DMs are closed. |
| `/timecardrange start_date end_date [employee_group]` | Report over a custom date range (up to 1 year) as one workbook — each employee's sheet stacks every day in the range. Defaults to all employees; posts to the reports channel. |
| `/configureroles [admin_role] [timeclock_role]` | Set which Discord roles are the **timecard-admin** role (can run every timecard admin command) and the shop **timeclock** role (clock anyone in/out without approval), using Discord's role picker. Writes the role ids to `.env` (`TIMECARD_ADMIN_ROLE` / `TIMECARD_TIMECLOCK_ROLE_ID`) and applies them **immediately, no restart**. No options = view current. Guild Administrators always have admin access regardless. |
| `/configureprojects [field_service] [office]` | Set the Odoo **projects** used to categorize worktime — Field Service (→ "Service") and Office (→ "Office") — by picking from an Odoo project autocomplete. Writes the value to `.env` (`ODOO_FIELD_SERVICE_PROJECT_ID` / `ODOO_OFFICE_PROJECT_ID`) and applies it **immediately, no restart**. Run with no options to just **view** the current config. Required before starting **Service** work. |
| `/configurecategories [timecards] [disabled]` | Set the two **Discord categories** the per-employee clock channels live under — the **active** one (`timecards`, where live clocks sit) and the **disabled** one (where an archived employee's clock channel is parked). Pick from Discord's category picker; writes the ids to `.env` (`TIMECARD_CATEGORY_ID` / `TIMECARD_DISABLED_CATEGORY_ID`) and applies them **immediately, no restart**. Configured by **id** (not name) so two categories can share a name. No options = view current. If the disabled category is unset, archiving still works — the channel just isn't moved. |
| `/addcustomer name` | Add a customer (also queued to Odoo as a partner when connected). |
| `/editcustomer newname [id] [name]` | Rename a customer by id or name. |
| `/mergecustomers keep remove` | Merge two duplicate customers into one. Both pickers show the local id + Odoo id (so two same-named "Carol Goodbred"s are distinguishable). After a confirmation, all worktime for **remove** moves to **keep**, **keep** adopts any field it lacks that **remove** has (currently the Odoo link), and **remove** is deleted. Won't touch the default/company customer. |
| `/deletecustomer customer` | Delete a customer (confirmation). If it has **worktime**, deleting would lose history, so it offers to **archive** instead. No-worktime deletes are logged (name + Odoo id) for re-adding. Won't touch the company customer. |
| `/archivecustomer customer` | Soft-delete: hide a customer from active lists/pickers but keep all history. |
| `/unarchivecustomer customer` | Restore an archived customer (autocompletes archived ones). |
| `/resync [worktime] [punch]` | 🔒 **Force-push to Odoo now.** Requeues any items that had **failed** (given up after retries), **also queues local-only punches/worktimes that were never sent to Odoo** (e.g. a worktime created while offline, or one edited before this fix), and drains the outbox immediately — then reports how many were requeued/queued/sent and how many are still pending/failed. Pass `worktime:` or `punch:` to force-push **one specific** item (a targeted worktime also queues its parent shift if that's unsynced). Legacy punches (and their worktimes) are never pushed. Use it after fixing an Odoo issue or when a change hasn't synced. Odoo-only; pay-channel gated. |
| `/shiftprobe [action] [days]` | Control how often the bot checks Odoo for the **Studio shift field** (`x_studio_shift`, which gates worktime deletion/reassignment sync). The bot checks every ~5 min **until the field is found**, then just at startup + once a day. `action:snooze` drops the frequent check to **daily for `days`** (default 7, then auto-resumes) — handy if you're not planning to add the field and want to cut Odoo traffic; `action:resume` restores it; `action:status` (default) reports whether the field is found and the current cadence. Admin-only. |
| `/reconcileattendance [since]` | 🔒 Find & clean up **duplicate/orphaned Odoo attendances** left by failed syncs (the 422 create-retry bug). Reports **duplicates** — an `hr.attendance` with the same employee + check-in as a synced punch but a *different* Odoo id (a create-retry leftover) — and **orphans** — attendances with no local punch (could be Odoo-native or from a locally-deleted punch). Shows the list, then on confirm **deletes the duplicates** in Odoo (each logged); orphans are only reported for manual review. `since` limits the scan to a date. Odoo-only; pay-channel gated. |
| `/purgeimportedcontacts` | Clean up Odoo contacts that were wrongly imported as customers (employee contacts / `customer_rank ≤ 0`). One Odoo call to get the real-customer set, then for each mis-imported one: **delete** if it has no worktime, **archive** if it does. Shows the full list for confirmation first, and **logs every removal** (name + Odoo id) to the log channel so any can be brought back. Real + unlinked customers are never touched. |

## Timecard — pay & banked hours

Pay is stored as **effective-dated** records so a raise never rewrites the cost of past work — reports use whichever rate was in effect on each work day. Pay is **Discord-local** (not synced to/from Odoo). Cost-of-work reports are a later addition; these commands set up and inspect the data they'll use.

> 🔒 **Access:** all pay commands require the **timecard-admin** role **and** must be run in the **log**, **timecard-log**, **timecard-admin**, or **timecard-reports** channel — run anywhere else they're refused (ephemerally, so nothing is shown to the channel). Because Discord autocomplete can't verify who's typing, the employee picker only ever shows **names**, never pay figures.

| Command | Description |
| --- | --- |
| `/setpay employee pay_type amount [effective_date] [note]` | Record a new effective-dated pay rate — the one mechanism for **raises, pay cuts, and pay-type changes**. `amount` is **$/hr** for Hourly/Hybrid or the **bi-weekly gross** for Salaried. `effective_date` (YYYY-MM-DD) defaults to today; **backdating and future-dating are allowed**. A future-dated change is stored now but doesn't affect the employee's current rate until it takes effect. |
| `/payhistory employee` | Show an employee's full pay-rate history, newest first (effective date, pay type, amount, note) so raises over time are visible. |
| `/bankadjust employee hours [reason] [entry_date]` | Adjust a **Hybrid** employee's banked hours — positive to **accrue** (bank off-season hours), negative to **draw down** (e.g. a season payout). Shows the new running balance. `entry_date` (YYYY-MM-DD) defaults to today. |
| `/bankbalance [employee]` | With an employee: their current banked balance + recent ledger entries. With no employee: everyone who currently has a non-zero balance. |
| `/setrateround employee [standard] [overtime]` | 🔒 Set how an employee's **Hipp billed rates** reduce to the cent — **on = round normally** (nearest cent), **off = truncate** (default). Separate flags for the **standard** rate and the **OT** rate; set either or both, or run with neither to view the current setting. Only affects the Hipp invoice. Pay-channel gated. |

## Timecard — employee groups & reports

Groups scope reports (e.g. the Hipp invoice) to a set of employees. Cost/billing reports are **pay-sensitive** — 🔒 gated to the log / timecard-log / timecard-admin / timecard-reports channels, like the pay commands.

| Command | Description |
| --- | --- |
| `/creategroup name` | Create an employee group. |
| `/addtogroup employee_group employee` | Add an employee to a group (both autocomplete). |
| `/removefromgroup employee_group employee` | Remove an employee from a group. |
| `/groupmembers employee_group` | List a group's members. |
| `/setcatchall employee category` | 🔒 Set the canonical category (Shop / Office / Construction / Service) that absorbs an employee's **distribution remainder** — used by the Hipp department sheet and the payroll-distribution reports. Default **Shop**. |
| `/genpaycalendar anchor_period_end [count] [check_offset_days] [cadence_days]` | 🔒 Generate the **payroll calendar**: bi-weekly pay periods from an anchor period-end (a Saturday). Defaults: 26 periods, check dated **+7 days** after the period end, **14-day** cadence — all configurable. Idempotent (skips periods that already exist). |
| `/addpayperiod period_end check_date [kind] [label]` | 🔒 Add or edit a single pay period. `kind` is **Regular** payroll or a **Bonus** check-run (a bonus run uses a marker `period_end` like `12/31` and the real paid date; it puts each employee's logged bonus into the Bonus column). |
| `/paycalendar [year]` | 🔒 List the pay periods for a year (period-end → check date; Bonus runs marked). |
| `/addleave employee kind hours [date] [note]` | 🔒 Log **paid leave hours** — Vacation / Holiday / Sick — for an employee. Leave hours are valued at the employee's rate and land in the Bonus/Hol/Vac/Sick category on payroll reports. |
| `/addbonus employee amount [check_date] [note]` | 🔒 Log a **bonus check** (lump sum $) dated on a check date (e.g. the year-end bonus). Appears in the Bonus category. |
| `/leavehistory employee` | 🔒 Show an employee's recent leave & bonus entries. |
| `/payrollweekly week_ending [employee_group]` | 🔒 **Payroll distribution for one pay run** (a week-ending / check-run) as an Excel workbook → reports channel. Per employee, the pay is split across **Officer / Pool / Service / Shop / Office / Bonus** by hours (salaried = the cycle gross across all hours; hourly = worked pay by worked hours + PTO at the standard rate in Bonus), the per-employee catch-all absorbing the remainder. A **Bonus** run shows just the bonuses. Defaults to all active employees. |
| `/payrollmonthly month year [employee_group]` | 🔒 Same distribution **summed over a month** — every pay run whose **check (paid) date** falls in that month, so bonus runs appear alongside the regular ones. |
| `/hippinvoice employee_group [week_ending] [through_week] [invoice_number]` | 🔒 Generate the **Hipp staffing invoice** for a group as an Excel workbook, posted to the reports channel. **Sheet 1 (Hipp Invoice):** per employee, their current **Pay Rate** (standard hourly rate), Std + OT hours (OT = hours over **40/week**) at the billed rate — `payrate × employee_type markup` (Clerical ×1.5, Construction ×1.7), OT at that ×1.5, each truncated to the cent unless that employee's `/setrateround` flag is on (then rounded normally). The rate used is the employee's **current** rate (what `/setpay` has set now), so re-running reflects any rate change. **Sheet 2 (Payroll by Department):** each employee's total distributed across **Pool** (Construction) / Service / Office by hours, with **Shop** absorbing the remainder. Defaults to the most recent Saturday week; set `through_week` (a later Saturday) to span multiple weeks. |

## Timecard — clocks

| Command | Description |
| --- | --- |
| `/createclock user [channel]` | Post a persistent time-clock message for a user (defaults to the current channel). If the target channel already holds **another employee's** active clock, it **warns and asks you to confirm** — two clocks in one channel disable that channel's 🟢/🔴 [status emoji](Timecard-System#dashboard--status-indicators) for both, so the norm is one clock per channel. |
| `/setautoclockout employee [time]` | Set an employee's **auto-clock-out** time — a 24-hour `HH:MM` on the quarter hour, or `off` to disable. Leave `time` blank to just view the current setting. If the employee is still clocked in when that time next passes, the bot clocks them out (capping forgotten overnight punches). The time is a cap/guess, so the clock-out posts a normal **Approve/Edit** prompt so a manager can correct it, and the employee is DM'd. New employees default to the `TIMECARD_DEFAULT_AUTO_CLOCKOUT` time (midnight); existing employees start **off** until set. |
| `/autoclockouts` | List every (non-archived) employee's auto-clock-out time — the ones with a time, plus which are `off`. |
| `/configuredashboard [channel] [channel_emoji]` | Set up the at-a-glance [status indicators](Timecard-System#dashboard--status-indicators). `channel:` posts (or moves) the **live status board** there — a single message listing who's **🟢 clocked in** (with since-time), who's **🔴 clocked out**, and the auto-clock-out counts (this week / this month); it edits itself on every clock change (only when the text actually changed) and is re-attached on restart. `channel_emoji:` **true/false** toggles the **🟢/🔴 prefix on each clock channel's name** (turning it off strips the prefixes); it's best-effort because Discord rate-limits channel renames (~2 per 10 min), so a name can lag a punch briefly. Run with **no options** to report the current board location, whether channel emoji is on, and the auto-clock-out counts. |
| `/deleteclock user` | Delete a user's time-clock message. |
| `/viewtimecard employee [week_end_date]` | Read-only in-Discord view of an employee's week: a **weekly header** (total hours **clocked** and **after lunch** — the lunch-adjusted/payable hours, figured as in the reports; hours only, no pay), then each punch (its **#id**, day, in→out, **shift duration** rounded to the quarter-hour, approval + Odoo/legacy status) with its worktime entries nested (**#id**, type, hours, customer, synced/local/detached). When Odoo is connected the worktime (**#id type Xh**) is a **link** to its Odoo **Field Service task** (Service) or **project timesheets** (Construction/Office), and the **customer name** links to the Odoo contact. Shows the ids the edit commands use, and surfaces **detached** worktime the reports hide. ◀ Prev / Next ▶ / 🔄 / ✖ Close buttons page weeks; a **busy week that overflows one message is split into pages** with a second row of ▲ Page / ▼ Page buttons (up/down, to read distinctly from the left/right week arrows; the title/footer show `page X/Y`), so every entry stays viewable and nothing is cut off mid-link. Each **punch and all its worktime stay together on one page**; only a single punch with more worktime than one page holds is split, and then the continuation page re-states the punch header tagged `(con't)`. Non-Saturday dates snap to that week's Saturday. When run in an admin/log channel the message is **persistent** (its buttons survive a bot restart and keep working); elsewhere it's ephemeral and its buttons drop after 14 min (just before Discord's 15-min ephemeral-token limit) or on shutdown. **Close** removes it; persistent ones also auto-expire (buttons removed) after 24h. |
| `/abandonedworktime [employee] [since] [show] [push]` | **List — or push — worktimes stranded at 0 hours on a finished shift** (a jobsite worktime never ended before clock-out; common before the auto-close fix). **List:** shows `#id · employee · type · date · customer · in-Odoo?` across everyone, newest first, with optional `employee:`/`since:` (YYYY-MM-DD) filters; open shifts (legit in-progress) and legacy punches are excluded. By default it shows only the **unsynced** ones — a 0h worktime already pushed to Odoo isn't really abandoned anymore — use `show:synced` to see only the ones already in Odoo, or `show:all` for both. **Two ways to resolve one:** (1) `/editworktime <id> hours:<n>` to set real hours (pushes a normal line), or (2) `push:<id>` here to send it to Odoo **as-is — a 0-hour placeholder** whose description is flagged *"abandoned worktime (never ended…)"*, so it's visible in Odoo without being fully logged (good for historical ones you won't fix but don't want to delete). `push` is **one id at a time** (deliberate — never a mass sweep); it refuses anything not genuinely abandoned (already synced, open shift, legacy, has hours, or no Odoo project). |
| `/refreshclock` | **(any employee, self)** Re-render your own clock from DB state if the display looks stuck; re-creates the message if it went missing. There's also a **🔄 Refresh button** on every clock for one-click fixes. |
| `/addpunch employee clock_in [clock_out] [approved]` | Manually add a punch (e.g. a missed clock-in). Times are `YYYY-MM-DD HH:MM`; leave `clock_out` blank for an open punch. Works with or without Odoo. |
| `/editpunch punch [clock_in] [clock_out] [approved] [ignore_lunch]` | Fix an existing punch's clock-in/out time, approval, or **lunch**. `punch` autocompletes recent punches ("Name · MM-DD HH:MM→out (#id)"). `ignore_lunch` is admin-only (employees can't set it): **True** stops the 30-minute lunch from being deducted on that punch (i.e. pays it back), **False** deducts it normally; leave blank to keep as-is. It's a reporting/costing setting and doesn't change the clock times. **Only a real clock-in/out time change is pushed to Odoo** — approval- or lunch-only edits stay Discord-side (no redundant Odoo write). |
| `/deletepunch punch` | Delete a punch. If it has worktime, an interactive review lets you decide **per entry**: delete it with the punch or **reassign it to another of the employee's shifts** (which repoints Odoo's `x_studio_shift` link), then Confirm/Cancel. Deletes cascade to Odoo (attendance + timesheet lines unlinked). Punches with 5+ worktime entries fall back to a delete-all / cancel confirm — move any keepers first with `/reassignworktime`. |
| `/reassignworktime worktime punch` | Move one worktime onto a different punch/shift. When Odoo is connected, its timesheet line's shift link (`x_studio_shift`) is repointed at the new attendance (or the line is created there if it wasn't synced yet). |
| `/addworktime punch worktype hours [customer] [task]` | Add a worktime entry to a punch. `customer` required for Construction/Service, ignored for Office. `task` autocompletes the customer's Odoo tasks (nearest **planned start** to the punch time first); picking one links + **pushes** the entry to Odoo. Without a task it stays local-only. |
| `/editworktime worktime [worktype] [hours] [customer] [task] [project] [punch]` | Edit a worktime's type, hours, Odoo **task** (service) or **project** (construction) — and/or **move it to another shift** with `punch` (same as `/reassignworktime`, keeping Odoo's shift link correct and refreshing both employees' clocks). Any combination works. **Odoo linking:** `project:` alone = project-level time (clears the task); `task:` must belong to its project (the task picker is scoped to the chosen/current project); setting both must agree. **The customer follows the work item** — when Odoo is connected you can't set `customer:` directly (it would desync); linking a task/project auto-sets the local customer from that work item instead. When Odoo is connected, changes are **pushed** to the linked timesheet line, **creating it if the worktime wasn't in Odoo yet** (unless its punch is legacy). |
| `/deleteworktime worktime` | Delete a single worktime entry (cascades an Odoo delete if it was synced). |

Clock message **buttons** (not slash commands): Clock-In, Clock-Out, Start
Construction/Service/Office, End Work (Now/Custom), and the Ignoring-Lunch-Break
toggle. Approval messages add **Approve** and **Edit** buttons per direction.

## Timecard — reports & data

| Command | Description |
| --- | --- |
| `/timecardreport week_end_date employee_group` | Generate + post the weekly Excel report (week ending on a Saturday). |
| `/timecardexportdb` | Send the timecard database file in chat (admin role required). Used to snapshot prod for [testing](Testing). |

## Webhook admin (only when timetracking is enabled)

| Command | Description |
| --- | --- |
| `/regenwebhooktoken` | Rotate the webhook token (timecard-admin or Administrator). The new value is **not** shown — read it from the server `.env` and update your Odoo URLs. |
| `/webhookallowlist enable\|disable\|status` | Toggle or inspect the optional [IP allowlist](Webhooks#ip-allowlist-optional-off-by-default). |

## Testing (only when `TESTING=true`, in the test guild)

On a **fresh test bot** (no test DB), startup prompts — in the timecard-admin
channel **and** the console — to **pull from production** (copy + sanitize the prod
DB, then build a `timecards` category with one clock channel per active employee)
or **start from scratch** (empty DB). No answer in 5 minutes → scratch. The managed
`log` / `timecard-log` / `timecard-admin` / `timecard-reports` channels are
resolved by id or name, and created if missing (test mode only).

| Command | Description |
| --- | --- |
| `/testimport snapshot` | Import + sanitize an exported prod database, then build a clock channel for every employee that had one in prod. |
| `/testreset` | Wipe the test database to a bare baseline. |
| `/testsetup` | (Re)build the `timecards` category + a clock channel for every employee that doesn't already have one. |
| `/testteardown` | Delete the per-employee clock channels + the `timecards` category, and clear the clock pointers. |

## Bot

| Command | Description |
| --- | --- |
| `/ping` | Latency check. |
| `/shutdown` | Stop the bot (owner only). |

There is also an interactive terminal CLI (`shutdown`, `status`).
