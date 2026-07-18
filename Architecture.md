# Architecture

Developer-facing overview of how the codebase is laid out and how the timecard
system's data layer works.

- **Release version:** 2.0 (`RELEASE_VERSION`)
- **DB schema version:** 4 (`TARGET_VERSION`) → file `timetracker.v4.db`
- **Env schema version:** 1 (`ENV_VERSION`)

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
The live file is stamped with the schema version: `timetracker.v{N}.db`. On
startup the bot finds a legacy `timetracker.db` (or an older versioned file),
**backs it up**, renames it to the current version, and runs migrations in order
(v1 → v2 → v3 → v4). The test bot uses the `timetracker.test` prefix so it can
never open the production file.

Migration history:

| Version | Change |
| --- | --- |
| 2 | `odooId` columns; `odoo_outbox`; convert `punch_clock`/`work_time` ids to atomic rowid |
| 3 | `work_time.odooTaskId` / `odooProjectId` (worktime → Odoo project/task) |
| 4 | `odoo_inbox` queue (pull-based inbound reconcile) |

### Tables
`employee`, `employee_type`, `punch_clock`, `work_time`, `customer`,
`employee_group`, `group_member`, `schema_version`, `odoo_outbox`, `odoo_inbox`.
See `schema.sql` for the authoritative definitions.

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
