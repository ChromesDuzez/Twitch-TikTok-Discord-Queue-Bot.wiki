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
