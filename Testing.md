# Testing

There are two layers:

1. **Automated test suite** (`pytest`) — fast, offline unit/behaviour checks that
   run in <1s with no Discord or Odoo. Use these while developing and before every
   deploy. See [Automated test suite](#automated-test-suite) below.
2. **Manual test bot** — a **separate Discord bot application/token** running the
   same codebase against a **test guild** and a **test Odoo database**, for
   end-to-end checks (clock in/out, approvals, live sync). Covered in the rest of
   this page.

## Automated test suite

Lives in [`tests/timetracking/`](https://github.com/ChromesDuzez/Twitch-TikTok-Discord-Queue-Bot/tree/main/tests/timetracking)
(in the repo, so it survives across machines/sessions). Each test seeds a throwaway
SQLite DB in a temp dir and drives the code with light fakes for Discord/Odoo — no
network, no real credentials, all seed data synthetic.

**Run it** from the repo root with the project venv:

```bash
tests/timetracking/run_all.sh
#   or
discord-bot-venv/bin/python -m pytest tests/timetracking
#   one file / one case
discord-bot-venv/bin/python -m pytest tests/timetracking/test_editworktime_rules.py -k task_only
```

One-time dependency (into whatever venv runs the bot):

```bash
discord-bot-venv/bin/python -m pip install -r tests/requirements-dev.txt
```

**What's covered**

| File | Area |
| --- | --- |
| `test_worktime_autoclose.py` | Odoo check-out ends a locally-open jobsite worktime (no stranded 0h line) |
| `test_worktime_finish_helpers.py` | `round_quarter_hours` + `finalize_worktime` (shared by End-Work-Now and the auto-close) |
| `test_quarter_hour_grid.py` | `sync.quarter_hour_minutes` + the inbox/views/cog wrappers all agree |
| `test_resync_queue_unpushed.py` | `/resync` sweep/target of never-synced items, parent-punch legacy skip, dedup |
| `test_editworktime_rules.py` | `/editworktime` push gate, customer-follows-work-item, task/project rules |
| `test_autocomplete_by_id.py` | worktime/punch autocomplete finds an id older than the recent window |

**Conventions** — async tests are plain functions wrapped with `@asynctest`
(`asyncio.run` under the hood), so **no `pytest-asyncio` plugin is needed**; every
test takes its DB from `db_ctx`, which closes it on exit. Shared helpers live in
`_helpers.py`; `conftest.py` sets `sys.path` + a temp `LOG_FILE`. To add one, create
`test_<feature>.py` with `test_*` functions and **never put real data** (names,
tokens, Odoo URLs, phone numbers) in it. More detail in the directory's `README.md`.

## Manual test bot

The recommended way to test end-to-end is a **separate Discord bot application/token**
running the same codebase against a **test guild** and a **test Odoo database**.
Production stays fully isolated, and both can run at once (a single Discord token
holds only one gateway connection).

## Why a separate bot

- Run test + production **simultaneously**.
- **Total isolation** — different token, guild, database, and Odoo DB.
- **Same codebase** — only configuration differs.

## Set up the test bot

1. Create a second Discord application + bot token.
2. In your `.env` set:
   - `TESTING=true`
   - `TESTING_GUILD_ID=<your test server id>`
   - `BOT_TOKEN=<test token>`, and a **test** `ODOO_DB`
3. Grant the bot **Manage Channels** (so it can create the managed channels + the
   per-employee clock channels).

When `TESTING=true` the bot:

- loads the `testing` cog (its commands exist nowhere else),
- registers commands **guild-scoped** for *instant* sync (global commands take
  ~an hour to propagate),
- uses a separate database file `timetracker.test.v{N}.db` — a test run can never
  open the production database,
- loads any `TESTING_*` channel/category ids **over** the normal keys for this
  session, so the test bot uses the test guild's channels **without overwriting
  your production ids** in the shared `.env`.

Every test command is double-guarded: `TESTING` must be true **and** the command
must run in `TESTING_GUILD_ID`, so none of it can fire against production.

## Startup: channels + first-run bootstrap

**Channel resolution (every startup).** The bot resolves four managed channels —
`log`, `timecard-log`, `timecard-admin`, `timecard-reports` — by id, then by exact
name. In **test** mode it **creates** any that are missing (under the same category
as the existing ones, e.g. *Administration*) and saves the ids to the `TESTING_*`
keys. If two channels share a name it **asks in the console** which to use. In
**production** it never creates: `log` + `timecard-log` are **required** (the bot
refuses to start if missing), and `timecard-admin` / `timecard-reports` fall back
to the `timecard-log` channel with a warning.

**First-run bootstrap (fresh test db).** When there's no test database yet, startup
posts a **Yes/No prompt** in the `timecard-admin` channel *and* the console:

- **Pull from production** — copies `database/timetracker.v{N}.db` (from the same
  machine), **sanitizes** the copy (strips channel/message ids, all Odoo ids, and
  both sync queues), swaps it in as the test db, then creates a **`timecards`**
  category with **one channel per active employee** (an employee who had a clock in
  prod and isn't archived). Channels are named after the employee (`al-mason`);
  duplicate names get the employee's last-4 id (`al-mason-3096`).
- **Start from scratch** — an empty baseline db (load data later with `/testimport`).
- **No answer in 5 minutes → scratch.** Answering in the console or via the buttons
  — whichever comes first — wins, and the prompt message resolves either way.

## Commands

| Command | Effect |
| --- | --- |
| `/testimport <snapshot>` | Import + sanitize an exported prod database (from `/timecardexportdb`), then build a clock channel for every employee that had one in prod |
| `/testreset` | Wipe the test database to a bare baseline |
| `/testsetup` | (Re)build the `timecards` category + a clock channel for every employee that doesn't already have one |
| `/testteardown` | Delete the per-employee clock channels + the `timecards` category and clear the clock pointers |

All four are gated by the **timecard-admin** role (or Administrator).

## A typical session

1. Point the test bot at a fresh test db → on start, choose **Pull from production**
   (or run `/testimport` with an exported `timetracker.v{N}.db`).
2. `/linkemployee` employees to your **test** Odoo, then exercise clock-in/out,
   Start/End work, approvals, and watch the Odoo sync.
3. `/testsetup` to fill in any missing clocks; `/testteardown` to remove them;
   `/testreset` to start clean.

## Relevant `.env` keys

```
TESTING = true
TESTING_GUILD_ID = <test server id>
# Auto-filled by the test bot (don't set by hand unless you want to pin them):
TESTING_BOT_LOG_ID =
TESTING_TIMECARD_LOG_ID =
TESTING_TIMECARD_ADMIN_CHANNEL_ID =
TESTING_TIMECARD_REPORTS_CHANNEL_ID =
TESTING_TIMECARD_CATEGORY_ID =
```

Production channel ids (`BOT_LOG_ID`, `TIMECARD_LOG_ID`, `TIMECARD_ADMIN_CHANNEL_ID`,
`TIMECARD_REPORTS_CHANNEL_ID`) are **never** touched by a test run.
