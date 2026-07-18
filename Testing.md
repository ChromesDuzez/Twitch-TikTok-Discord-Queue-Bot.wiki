# Testing

The recommended way to test is a **separate Discord bot application/token**
running the same codebase against a **test guild** and a **test Odoo database**.
That keeps production fully isolated and lets both run at once (a single Discord
token can only hold one gateway connection).

## Why a separate bot

- Run test + production **simultaneously** (e.g. test on your desktop, which
  hosts the Cloudflare tunnel, while prod runs elsewhere).
- **Total isolation** — different token, guild, `.env`, database, and Odoo DB.
- **Same codebase** — only the `.env` differs.

## Set up the test bot

1. Create a second Discord application + bot token.
2. Give it its own `.env` with:
   - `TESTING=true`
   - `TESTING_GUILD_ID=<your test server id>`
   - `BOT_TOKEN=<test token>`, and a **test** `ODOO_DB`
3. Grant the bot **Manage Channels** permission and enable the **Server Members
   Intent** (so `/testsetup` can see who's present).

When `TESTING=true` the bot:

- loads the `testing` cog (its commands exist nowhere else),
- registers commands **guild-scoped** for *instant* sync (global commands take
  ~an hour),
- uses a separate database file `timetracker.test.v{N}.db` — a test run can never
  open the production database.

Every test command is double-guarded: `TESTING` must be true **and** the command
must run in `TESTING_GUILD_ID`.

## The workflow (clone your real data)

1. **On the production bot:** `/timecardexportdb` → download `timetracker.v{N}.db`.
2. **On the test bot:** `/testimport` (attach that file) → it's migrated and
   **sanitized** (production channel/message ids, all Odoo ids, and both sync
   queues are stripped) and swapped in as the test database.
3. `/testsetup` → creates the managed channels if missing (persists their ids)
   and **builds clock messages for every employee who is also a member of the
   test guild** (others are listed as skipped). Employees are keyed by Discord
   id, so your own account works immediately.
4. `/linkemployee` → link employees to your **test** Odoo, then exercise the sync.
5. `/testreset` wipes to a bare baseline anytime; `/testteardown` deletes the
   clocks and **only the channels the bot created**.

## Commands

| Command | Effect |
| --- | --- |
| `/testimport <snapshot>` | Import + sanitize an exported prod database |
| `/testreset` | Wipe the test database to a bare baseline |
| `/testsetup` | Create managed channels + build clocks for present employees |
| `/testteardown` | Delete clocks + bot-created channels |

Managed channels created by `/testsetup`: `bot-logs`, `timecard-logs`,
`timecard-approvals`, `timecard-reports`, `time-clocks`. Their ids are persisted
to the test `.env`; only the ones the bot created are removed on teardown
(tracked in `TESTING_MANAGED_CHANNELS`).
