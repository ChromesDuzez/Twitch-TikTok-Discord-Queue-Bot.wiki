# Timecard System

The timecard system gives each employee a persistent Discord **time clock**
message with buttons. State always comes from the database, so the buttons stay
correct across bot restarts.

Enable it with `ENABLE_TIMETRACKING=true`.

## Concepts

### Punches (clock in / out)
An employee clicks **Clock-In** / **Clock-Out**. Each pair is a *punch*
(`punch_clock` row). If the person pressing the button doesn't hold the
`TIMECARD_TIMECLOCK_ROLE_ID` (or admin), the punch is **non-standard** and posts
an approval prompt to `TIMECARD_ADMIN_CHANNEL_ID`.

### Worktime (what you did during the shift)
While clocked in, an employee can start **worktime** in one of three categories:

- **Construction** — tied to a customer's construction job.
- **Service** — a field-service call for a customer.
- **Office** — desk work (its own category, posts to a dedicated Odoo project).

Worktime is a `work_time` row with a duration (rounded to the quarter hour). You
end it "Now" (auto-calculated) or "Custom" (enter the hours).

### Shop time (calculated, **not** a button)
**Shop** is *not* something you clock into. It's a **calculated remainder** on
the report:

```
shop = shift_hours − (service + construction + office) − lunch
```

`lunch` is 0.5h, deducted once a shift reaches 6 hours — unless a trusted
employee flagged `lunchSkipable` is *ignoring lunch* for that shift (the
**Ignoring Lunch Break** toggle). Only a few high-ranking employees should have
that ability.

> **Office vs Shop** is the easy-to-confuse pair: Office is a worktime punch you
> start; Shop is a derived report value.

## The approval flow
Non-standard punches show an **Approve** and an **Edit** button per direction in
the admin channel:

- **Approve clock-in / clock-out** — marks the punch approved (admins only).
- **Edit clock-in / clock-out** — opens a modal showing the *current* time plus
  an editable **new time** (`YYYY-MM-DD HH:MM:SS`). Updates the database (works
  with or without Odoo) and, if the punch is Odoo-linked, pushes the correction.
- **Delete shift** —
  - If the shift has **no worktime**, it opens a confirmation modal showing the shift's
    details and makes you **type `CONFIRM`** before anything is deleted.
  - If the shift **has worktime** (1–4 entries), it opens a **per-worktime review**: for
    each entry choose **delete with the shift** or **reassign to another of that
    employee's shifts**, then **Confirm**. This is how you fix an accidental double
    clock-in — reassign the second shift's worktime onto the first, delete the second,
    then correct the first shift's clock-out. (More than 4 entries falls back to the
    typed-`CONFIRM` modal; reassign any you want to keep first with `/reassignworktime`.)
  - Either way, worktime deletes cascade to Odoo safely (timesheet lines are deleted
    before the attendance — nothing orphaned; a *detached* worktime's Odoo line is kept),
    and the approval message is **kept**: its buttons are stripped and a
    `🗑️ <user> deleted this shift …` note is added.

When a shift is deleted **in Odoo**, the bot posts an **Approve deletion / Reject**
prompt (Discord is the source of truth). Approving a shift that has worktime runs the
**same per-worktime review** (so you can reassign rather than lose it); if that punch
also had its own approval message open, that message is annotated
`🗑️ this shift was deleted in Odoo …` rather than removed.

If instead a shift's **time** is edited in Odoo while its approval message is still open,
the bot appends `☁️ <@editor> updated this in Odoo — clock-in … → …`, crediting **who**
made the edit (Odoo's *last updated by*): the linked Discord account if that Odoo user
maps to one of our employees, otherwise the Odoo user's name.

## Auto-clock-out

People forget to clock out — then their next-morning **Clock-In** registers as a
clock-out for the *previous* day, leaving a giant overnight punch. Each employee can
have an **auto-clock-out time** (set with `/setautoclockout`, viewed with
`/autoclockouts`): a time of day, on the quarter hour, or **off**.

- A background check (about once a minute) clocks out anyone **still clocked in** once
  that time next passes — the **first occurrence of the time strictly after their
  clock-in**. So a day crew with a **midnight** setting gets capped at the following
  midnight; a `17:00` setting caps that same evening.
- The time is a **cap, not the real end time**, so the auto-clock-out is **pending
  approval**: it ends any open worktime at that time, posts the usual **Approve / Edit**
  prompt in the admin channel (so a manager fixes it to the real time), pushes the
  clock-out to Odoo, and **DMs the employee** that they forgot.
- **Defaults:** new employees start at the `TIMECARD_DEFAULT_AUTO_CLOCKOUT` time
  (midnight); existing employees are **off** until an admin sets them. Set **off** for
  anyone who legitimately works past their cap (e.g. night/overnight work), so they're
  never auto-clocked-out.

## Dashboard & status indicators

So an admin can see **who's on the clock** without opening each employee's channel,
there are two at-a-glance indicators, both set up with `/configuredashboard` and both
**best-effort** (a failure never affects the clock itself):

- **Status board** — a single message in a channel of your choice
  (`/configuredashboard channel:#…`) listing who's **🟢 clocked in** (each with their
  since-time), who's **🔴 clocked out**, and the **auto-clock-out counts** (this week /
  this month). It edits itself after every clock change — but only when the content
  actually changed, so restarts and background re-renders don't spam edits — and is
  re-attached automatically when the bot restarts. If the message is deleted it's
  recreated in the same channel on the next update.
- **Clock-channel emoji** — with `/configuredashboard channel_emoji:true`, each
  employee's clock channel gets a **🟢/🔴 prefix** on its name reflecting their current
  state (`channel_emoji:false` strips them). The channel is always identified by its
  **stored channel id** (`clockChannelId`), never by name. This is best-effort because
  **Discord rate-limits channel renames to ~2 per 10 minutes per channel**, so a name may
  lag a rapid in/out by a bit; the bot never renames a channel whose name is already
  correct (to not waste a rename), skips channels belonging to an **archived** employee,
  and **skips any channel that holds more than one active clock** (one 🟢/🔴 can't
  represent two people) — logging a **warning to the timecard log channel** (once per
  channel) naming the employees involved, so a pre-existing shared channel isn't a silent
  no-op. Because of that, `/createclock` **warns and asks you to confirm** before putting a
  second employee's clock in a channel that already has one — keeping it one active clock
  per channel so the emoji always applies. (Enabling the emoji re-scans and re-surfaces any
  existing shares.) Toggle the emoji
  off with `/configuredashboard channel_emoji:false`; it's off by default
  (`TIMECARD_CHANNEL_STATUS_EMOJI` blank).

The analytics behind the auto-clock-out counts live in a **separate SQLite file**
(`analytics.v1.db`), written on its own connection so an analytics write can never block
or contend with a real timecard write — see [Architecture](Architecture#analytics-store).

## Weekly reports
`/timecardreport` builds a multi-sheet Excel workbook (one sheet per employee)
for a week ending on a Saturday, for a chosen employee group, and posts it to
`TIMECARD_REPORTS_CHANNEL_ID`. Unapproved punches are flagged on the sheet.

## Typical setup

1. `/addemployee` — add each employee (name, contact, address, pay rate, type).
2. `/createclock @user` — post their time clock in a channel.
3. (Optional) `/addcustomer` — add customers for worktime tagging (or let Odoo
   provide them when connected).
4. Employees clock in/out and track worktime from their clock message.
5. `/timecardreport` weekly.

See [Commands Reference](Commands-Reference) for every command, and
[Odoo Integration](Odoo-Integration) for how this data flows to Odoo.

## Data model (tables)

`employee`, `employee_type`, `punch_clock`, `work_time`, `customer`,
`employee_group`, `group_member`, plus the sync queues `odoo_outbox` /
`odoo_inbox`. Details in [Architecture](Architecture#database).
