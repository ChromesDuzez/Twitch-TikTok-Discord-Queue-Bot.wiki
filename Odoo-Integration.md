# Odoo Integration

The timecard system syncs two ways with Odoo (Enterprise), but **SQLite is the
source of truth**. The bot works fully with Odoo offline; when Odoo is
unreachable, changes queue and drain later — nothing is lost.

Leave the `ODOO_*` connection variables blank to run entirely offline.

> **Odoo version awareness.** On connect the bot detects the Odoo **major version**
> (reads `ir.module.module`'s `base` module `latest_version`) and caches it. This is the
> foundation for supporting **Odoo 19 and 20** side by side — v20 merged Field Service
> into Planning — so links/paths and (later) model differences can branch by version.
> Note: the `/viewtimecard` project deep-link currently uses a hard-coded
> `action-578` path segment that **may be specific to our database** — if project links
> ever 404 (another instance, or the Odoo 20 upgrade), that action id is the thing to fix.

> **Every Odoo field the bot reads/filters/sorts/writes is catalogued in
> [Odoo Field Reference](Odoo-Field-Reference)** — check it (and its stored-vs-computed
> rule) before adding or changing any API call, to avoid the "not stored" 500 error.

## What maps to what

| Local | Odoo |
| --- | --- |
| Clock in / out (`punch_clock`) | `hr.attendance` (check-in / check-out) |
| Worktime (`work_time`) | `account.analytic.line` (timesheet) |
| Customer (`customer`) | `res.partner` |
| Employee (`employee.odooId`) | `hr.employee` (linked via `/linkemployee`) |

## Outbound sync (bot → Odoo)

Every local change enqueues a job in `odoo_outbox`. A background `SyncWorker`
drains it and writes the returned Odoo ids back onto the local rows. If Odoo is
down (or unconfigured), rows stay `pending` and retry later.

- Punch in → creates the attendance; punch out → sets check-out.
- Worktime syncs at **work-end** (with final hours), as a timesheet line.
- All Odoo HTTP calls are non-blocking (run off the event loop) with timeouts.

## Worktime → project/task selection

When Odoo is connected, starting worktime searches Odoo instead of the local
customer list:

- **Service** → shows **open Field Service tasks** whose customer matches your
  search and whose `date_deadline` is within ±`ODOO_TASK_WINDOW_MONTHS` of today.
  You pick a **task**; the timesheet posts to it.
- **Construction** → shows the customer's **active projects** (excluding the
  Field Service and Office projects). You pick a **project**; time posts at
  project level.
- **Office** → no search; posts to `ODOO_OFFICE_PROJECT_ID`.

If Odoo is **offline**, the classic local-customer flow is used. If Odoo is
**online but nothing matches**, you get "no open tasks/projects" and it stops.

Required config: `ODOO_FIELD_SERVICE_PROJECT_ID`, `ODOO_OFFICE_PROJECT_ID`.

## Inbound sync (Odoo → bot): pull-based reconcile

Odoo notifies the bot via a [webhook](Webhooks) that a record changed — sending
only a **pointer** (`{_id}`). The bot then **pulls that record from Odoo** and
reconciles it into SQLite. This is deliberate:

- **It ignores its own changes automatically** — when the bot itself just made a
  change in Odoo, Odoo notifies it back. Since the bot re-reads the record and
  finds it already matches, it just does nothing. No special Odoo flag to set, no
  timing window to tune, no clock-mismatch problems.
- **The notification's contents are never trusted** — the bot fetches the real,
  current data from Odoo itself.
- **It recovers on its own** — if a notification is ever missed, that record is
  simply out-of-date until the next time it's touched; a duplicate notification
  does no harm.

These notifications wait in the `odoo_inbox` list and are worked through by a
background task (`InboxWorker`). Optionally setting `ODOO_BOT_UID` (the bot's own
Odoo user id) lets it recognize and skip its own changes even sooner — before even
pulling.

## Self-healing on desync

If a Discord update is ever missed, the two sides can drift — an employee shown
clocked in on one but not the other. Two automatic corrections keep them aligned:

- **Clock-in adopts an open Odoo shift.** When someone taps **Clock In** but Odoo
  already has an open attendance for them (a missed check-in update), the bot
  **adopts that existing shift** instead of creating a second, overlapping one — no
  duplicate attendance, no error. It says "you're already clocked in (synced from
  Odoo)".
- **A check-out from Odoo ends an open jobsite worktime.** When an employee clocks
  out in Odoo's Attendance module while Discord still has them **on a job**
  (Service / Construction / Office worktime running), the inbound check-out first
  **ends that worktime** — calculating its duration from when it started to the
  Odoo check-out time, rounded to the nearest quarter-hour (minimum 0.25h), exactly
  as if they'd hit **End Work Now** — posts its timesheet line, and only then
  records the clock-out. Without this the worktime would be stranded at 0 hours.

## Linking employees

Sync needs each employee tied to their Odoo `hr.employee`:

- `/linkemployee @user <odoo employee>` — links an existing employee.
- `/addemployee ... odoo_employee:<...>` — links at creation time.

Until linked, that employee's attendance/worktime rows stay `pending`
(harmless).

## Setup checklist

1. Fill in `ODOO_URL`, `ODOO_DB`, `ODOO_USERNAME`, `ODOO_API_KEY`.
2. Set `ODOO_FIELD_SERVICE_PROJECT_ID` and `ODOO_OFFICE_PROJECT_ID`.
3. Create the [webhook automations](Webhooks#setting-it-up-in-odoo) in Odoo.
4. `/linkemployee` for each employee.
5. (Optional) `ODOO_BOT_UID` for pre-pull echo skipping.

## Known considerations

- **Construction posts at project level.** If your Odoo requires a *task* on
  timesheets, it needs to attach to a task in the project instead (one extra
  lookup) — watch the outbox for `failed` rows.
- **Service tasks with no `date_deadline`** fall outside the ±month window.
- The client also lives (in prototype form) in `test env/OdooExternalAPI.py`.
