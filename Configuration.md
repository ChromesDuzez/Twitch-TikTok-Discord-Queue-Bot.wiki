# Configuration

All configuration lives in a `.env` file at the project root (created from
`.env.example` on first run). Values are loaded with
[python-dotenv](https://github.com/theskumar/python-dotenv).

## Versioned `.env`

The `.env` is **versioned like a database**. On startup `config.migrate_env()`:

- reads the `ENV_VERSION` marker,
- **backs up** the file (`.env.backup_<timestamp>`),
- applies ordered rename/remove migrations,
- **adds any new keys** found in `.env.example` (keeping your existing values),
- stamps the new `ENV_VERSION`.

It uses surgical key edits (never a full rewrite), so your secrets are never at
risk. `ENV_VERSION` stays at **1** for the whole V2.0 release.

> Some keys are **managed by the bot** and you don't set them by hand:
> `ENV_VERSION`, `WEBHOOK_TOKEN`, `WEBHOOK_IP_ALLOWLIST`,
> `TESTING_CLOCK_CHANNEL_ID`, `TESTING_MANAGED_CHANNELS`.

## Core / Discord

| Key | Purpose |
| --- | --- |
| `BOT_TOKEN` | Discord bot token (required) |
| `BOT_CLIENT_ID` / `BOT_CLIENT_SECRET` | Discord app credentials |
| `BOT_LOG_ID` | Channel for general bot logs |
| `ENABLE_TIMETRACKING` / `ENABLE_FUN` / `ENABLE_FUNCTIONALITY` | Toggle cogs |
| `COMPANY_NAME` | Your company (default customer + group names) |
| `DEBUGGING` | Any value = verbose (DEBUG) console/file logging + test data |
| `TIMEZONE` | IANA timezone for punch times (default `America/Chicago`) |

## Timecard channels & roles

| Key | Purpose |
| --- | --- |
| `TIMECARD_LOG_ID` | Channel for verbose timecard activity logs |
| `TIMECARD_REPORTS_CHANNEL_ID` | Channel where weekly reports are posted |
| `TIMECARD_ADMIN_CHANNEL_ID` | Channel where punch-approval prompts appear |
| `TIMECARD_TIMECLOCK_ROLE_ID` | Role allowed to clock without approval |
| `TIMECARD_ADMIN_ROLE` | Role allowed to approve/administer timecards |

## Logging

| Key | Purpose |
| --- | --- |
| `LOG_CHANNEL_ID` | General Discord log channel (falls back to `BOT_LOG_ID`) |
| `LOG_DISCORD_LEVEL` | Minimum level sent to Discord (default `INFO`) |
| `LOG_FILE` | Rotating log file path (default `logs/bot.log`) |
| `LOG_MAX_BYTES` | Max size before rotating (default 5 MB) |
| `LOG_BACKUP_COUNT` | Number of rotated files to keep (default 5) |

See [Logging & Observability](Logging-and-Observability).

## Webhook

| Key | Purpose |
| --- | --- |
| `WEBHOOK_PORT` | Local port the webhook server listens on (default 8080) |
| `WEBHOOK_TOKEN` | Shared token (auto-generated). Rotate with `/regenwebhooktoken` |
| `WEBHOOK_IP_ALLOWLIST_ENABLED` | Toggle the optional IP allowlist |
| `WEBHOOK_IP_ALLOWLIST` | Auto-populated allowed IPs (managed) |

See [Webhooks](Webhooks).

## Odoo

| Key | Purpose |
| --- | --- |
| `ODOO_URL` / `ODOO_DB` / `ODOO_USERNAME` / `ODOO_API_KEY` | Odoo connection (leave blank to run offline) |
| `ODOO_FIELD_SERVICE_PROJECT_ID` | Field Service project (scopes Service task search) |
| `ODOO_OFFICE_PROJECT_ID` | Dedicated Office project for office worktime |
| `ODOO_TASK_WINDOW_MONTHS` | ±months window for the Service open-task search (default 6) |
| `ODOO_BOT_UID` | (Optional) the bot's Odoo user id, to skip echo webhooks |
| `ODOO_SHIFT_FIELD` | Studio Many2one on `account.analytic.line` → `hr.attendance` (default `x_studio_shift`). Gates deletion support |

See [Odoo Integration](Odoo-Integration).

## Testing

| Key | Purpose |
| --- | --- |
| `TESTING` | `true` only on a dedicated test bot |
| `TESTING_GUILD_ID` | Test server id (instant command sync + safety guard) |
| `PRIMARY_GUILD_ID` | (Optional) production guild id |

See [Testing](Testing).
