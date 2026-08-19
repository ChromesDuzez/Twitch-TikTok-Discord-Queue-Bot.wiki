# Getting Started

## Requirements

- Python 3.12+
- A Discord bot application + token ([Discord Developer Portal](https://discord.com/developers/applications))
- (Optional) An Odoo Enterprise instance for the timecard integration
- (Optional) A [Cloudflare Zero Trust tunnel](Webhooks#exposing-the-endpoint) if you want inbound webhooks without port-forwarding

## Install

```bash
git clone https://github.com/ChromesDuzez/Twitch-TikTok-Discord-Queue-Bot.git
cd Twitch-TikTok-Discord-Queue-Bot
python -m venv discord-bot-venv
# Windows:  discord-bot-venv\Scripts\activate
# macOS/Linux: source discord-bot-venv/bin/activate
pip install -r requirements.txt
```

Helper scripts do the above for you: run **`install-bot`** once (`.ps1` on
Windows, `.sh` on macOS/Linux) to create `discord-bot-venv` and install
`requirements.txt`, then **`start-bot`** each time to activate the venv and launch
the bot.

## First run — the bot bootstraps itself

On first startup the bot:

1. **Creates `.env` from `.env.example`** if it doesn't exist.
2. **Upgrades `.env`** to the current version (adds new keys, removes deprecated
   ones), backing it up first. See [Configuration](Configuration#versioned-env).
3. **Generates a `WEBHOOK_TOKEN`** if the timecard integration is enabled.
4. **Creates / migrates the timecard database** (`timetracker.v{N}.db`), backing
   up any older database first. Existing data is **preserved** through the
   upgrade, and a timestamped `*.db.backup_*` copy of the pre-upgrade database is
   kept next to it.

> **The bot pauses after an upgrade.** Whenever a `.env` is freshly created, new
> `.env` keys are added, or the database is migrated, the bot performs those
> changes and then **stops before connecting**, logging exactly what changed. This
> is your chance to fill in / review new settings (e.g. a new Odoo field or channel
> id). Review them, then **start the bot again** — the second run finds everything
> current and runs normally. (The database files it creates while running — the
> live `*.db`, the two temporary companion files SQLite keeps beside it (`*.db-wal`
> and `*.db-shm`), and the backup copies — are excluded from Git, so they never get
> committed.)

So the minimum to start is: fill in `BOT_TOKEN` (and `BOT_LOG_ID`) in `.env`,
then run:

```bash
python main.py
```

The bot also runs an **interactive CLI** in the terminal — type `shutdown`
(or `/shutdown` in Discord as the owner) to stop it.

## Turning features on

Features are cogs toggled by environment variables (`true`/`false`):

| Variable | Enables |
| --- | --- |
| `ENABLE_TIMETRACKING` | The timecard system + Odoo webhook server + `webhookadmin` commands |
| `ENABLE_FUN` | The "fun" cog |
| `ENABLE_FUNCTIONALITY` | The queue/functionality cog |
| `TESTING` | The [testing](Testing) helper cog (use only on a dedicated test bot) |

The `moderation` cog is always loaded. The webhook server and its admin commands
run **only** when `ENABLE_TIMETRACKING=true`.

## Next steps

- Fill in the rest of your settings → [Configuration](Configuration)
- Set up the timecards → [Timecard System](Timecard-System)
- Connect Odoo → [Odoo Integration](Odoo-Integration)
