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

The data is stored in a single SQLite file (via the async `aiosqlite` library).
Every query uses bound parameters (values are passed separately from the SQL, which
prevents SQL-injection). The database runs in **write-ahead logging** mode: instead
of writing changes straight into the main `.db` file, SQLite first appends them to a
companion log file and folds them in later. That's what the extra `…-wal` (the log)
and `…-shm` (a small shared-memory index) files next to the database are — normal,
temporary, and safe to ignore. New rows get their id number automatically from
SQLite (an auto-incrementing row id), rather than the old approach of calculating
"highest existing id + 1", which two people clocking in at the same moment could
collide on.

### Versioned filenames + auto-upgrade
All database files live under a **`database/`** folder so it's obvious which one is
in use. The live file is named with its schema version — `database/timetracker.v{N}.db`,
along with the two temporary companion files described above (`…-wal` and `…-shm`) —
and older versions plus timestamped backup copies go in **`database/archive/`**. On startup the bot finds a legacy `timetracker.db` (or any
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

### Analytics store
Lightweight usage analytics (currently auto-clock-out counts for the
[status dashboard](Timecard-System#dashboard--status-indicators)) live in a **separate**
SQLite file — `database/analytics.v{N}.db` (`analytics.test.v{N}.db` under test) — opened
on its **own aiosqlite connection** by `cogs/timetracking/analytics.py`. This is
deliberate: the main DB serializes every write through a single connection/worker thread,
and a second connection to the *same* file would risk `SQLITE_BUSY` contention, so a
separate WAL file gets its own worker thread and **can never block or delay a real
timecard write**. It is **not** part of the main schema/migration chain (its own tiny
`events` table, versioned independently), and every write is **best-effort** — any failure
is logged and swallowed. This keeps the timecard hot path strictly prioritized over
analytics.

## Versioned `.env`

The `.env` is versioned the same way — see
[Configuration](Configuration#versioned-env). `config.migrate_env()` backs up,
applies rename/remove migrations, adds new keys from `.env.example`, and stamps
`ENV_VERSION`, using surgical edits so secrets are never at risk.

## Sync queues

Two waiting lists let the bot and Odoo update each other without either side
having to be online at the same moment:

- **`odoo_outbox`** — changes made in Discord waiting to be pushed to Odoo, worked
  through by a background task (`SyncWorker`). If Odoo is unreachable the changes
  just wait in line and are retried later — nothing is lost.
- **`odoo_inbox`** — notifications from Odoo that a record changed, worked through
  by a background task (`InboxWorker`) that fetches the record and updates the local
  copy. Applying the same change twice does no harm — the second time it sees the
  data already matches and simply does nothing. See
  [Odoo Integration](Odoo-Integration).

## Concurrency & safety

- Odoo HTTP and Excel generation run off the event loop (`asyncio.to_thread`).
- Logging is non-blocking and thread-safe.
- The test bot's separate token, guild, `.env`, and database file mean testing
  cannot affect production.
