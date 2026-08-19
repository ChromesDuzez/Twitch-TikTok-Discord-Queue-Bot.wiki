# Architecture

Developer-facing overview of how the codebase is laid out and how the timecard
system's data layer works.

- **Release version:** 2.0 (`RELEASE_VERSION`)
- **DB schema version:** 2 (`TARGET_VERSION`) → file `timetracker.v2.db`
- **Env schema version:** 2 (`ENV_VERSION`) — kept in lock-step with the DB

## Module map

```
main.py                     startup, cog loading, CLI, webhook server launch
botlog.py                   unified logging (console + rotating file + Discord)
config.py                   .env bootstrap/versioning, webhook token, IP allowlist, testing helpers
services/webhook.py         inbound webhook (token auth, per-model routes, IP pre-filter)
schema.sql                  reference schema (bot auto-creates/migrates)
cogs/
  moderation.py             always-on base cog
  webhookadmin.py           /regenwebhooktoken, /webhookallowlist  (only if timetracking on)
  testing.py                /testimport /testreset /testsetup /testteardown  (only if TESTING)
  fun.py, functionality.py  optional cogs (queue bot, etc.)
  timetracking/
    __init__.py             setup(bot)
    cog.py                  slash commands, on_ready re-attach, db lifecycle, make_clock
    db.py                   async aiosqlite layer, migrations, versioned filenames
    state.py                clock-state readers (single source of truth from DB)
    views.py                Clock + ApprovePunch views (DB-driven, Edit Punch)
    modals.py               Confirm, GetTimeSpent, Customer*, EditPunchTimeModal
    perms.py                has_perms
    reports.py              weekly Excel generation (pure, run off-thread)
    odoo/
      client.py             async Odoo JSON-2 client (non-blocking, records IPs)
      sync.py               OUTBOUND: outbox drain (bot -> Odoo), tz helpers
      inbox.py              INBOUND: pull-based reconcile (Odoo -> bot)
```

## Views render from the database

The core reliability principle: a single `render_clock()` reads
[clock state](Timecard-System) from the database and rebuilds both the embed and
the buttons. On restart, `on_ready` re-attaches every clock/approval view from
the database — never from parsed Discord message text. Every button re-reads
state before acting, so the UI can't drift from the data.

## Database

Async `aiosqlite`, all queries parameterized, WAL mode. Inserts use SQLite rowid
autoincrement (no race-prone `MAX(id)+1`).

### Versioned filenames + auto-upgrade
All db files live under **`database/`** so the live file is obvious. The live file
is stamped with the schema version — `database/timetracker.v{N}.db` (+ its WAL
sidecars) — and superseded versions plus timestamped backups go in
**`database/archive/`**. On startup the bot finds a legacy `timetracker.db` (or any
older versioned file) in `database/` or the run-dir root, **backs it up** to the
archive, moves it to the current version name, and upgrades in one collapsed step;
a same-version file just being relocated into `database/` is moved without a backup
or the review pause. Any leftover old versions/backups are then swept into the
archive. This whole V2.0 refactor is **one version** — the pre-refactor database is
**v1**, the refactored schema is **v2** — kept in lock-step with the `.env`
version. The test bot uses the `timetracker.test` prefix (its own file in
`database/`) so a prod run and a test run never touch each other's db.

The v1 → v2 upgrade adds the `odooId` columns, the `odoo_outbox` / `odoo_inbox`
sync queues, `work_time` Odoo task/project links, `customer.archived`, the
`pending_action` approval queue, and rebuilds `punch_clock` / `work_time` ids to
atomic INTEGER rowids (preserving ids).

### Tables
`employee`, `employee_type`, `punch_clock`, `work_time`, `customer`,
`employee_group`, `group_member`, `schema_version`, `odoo_outbox`, `odoo_inbox`,
`pending_action`. See `schema.sql` for the authoritative definitions.

## Versioned `.env`

The `.env` is versioned the same way — see
[Configuration](Configuration#versioned-env). `config.migrate_env()` backs up,
applies rename/remove migrations, adds new keys from `.env.example`, and stamps
`ENV_VERSION`, using surgical edits so secrets are never at risk.

## Sync queues

- **`odoo_outbox`** — bot → Odoo jobs, drained by `SyncWorker`. Offline-safe.
- **`odoo_inbox`** — Odoo → bot pointers, drained by `InboxWorker`, which pulls
  the record and reconciles idempotently. See [Odoo Integration](Odoo-Integration).

## Concurrency & safety

- Odoo HTTP and Excel generation run off the event loop (`asyncio.to_thread`).
- Logging is non-blocking and thread-safe.
- The test bot's separate token, guild, `.env`, and database file mean testing
  cannot affect production.
