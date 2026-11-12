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
risk. `ENV_VERSION` is **2** for the V2.0 release, kept in lock-step with the DB
schema version — the pre-refactor `.env` is v1 and is migrated up on first run.

> Some keys are **managed by the bot** and you don't set them by hand:
> `ENV_VERSION`, `WEBHOOK_TOKEN`, `WEBHOOK_IP_ALLOWLIST`,
> `TESTING_CLOCK_CHANNEL_ID`, `TESTING_MANAGED_CHANNELS`.

## Core / Discord

| Key | Purpose |
| --- | --- |
| `BOT_TOKEN` | Discord bot token (required) |
| `BOT_CLIENT_ID` / `BOT_CLIENT_SECRET` | Discord app credentials |
| `BOT_LOG_ID` | Channel for general/infra/webhook logs — Discord logs mirror here |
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
| `TIMECARD_DEFAULT_AUTO_CLOCKOUT` | Auto-clock-out time for **new** employees (`HH:MM`, quarter-hour; blank = off). Default `00:00`. Existing employees are off until set via `/setautoclockout`. |
| `TIMECARD_CHANNEL_STATUS_EMOJI` | Prefix each clock channel's name with 🟢/🔴 for clocked in/out. Blank = off (default). Managed by `/configuredashboard channel_emoji:`; best-effort since Discord rate-limits channel renames. See [Dashboard & status indicators](Timecard-System#dashboard--status-indicators). |

## Logging

| Key | Purpose |
| --- | --- |
| `LOG_DISCORD_LEVEL` | Minimum severity mirrored to Discord: `DEBUG` < `INFO` < `WARNING` < `ERROR` (default `INFO`). **Discord only** — the console/file verbosity is a separate knob set by `DEBUGGING`. See [Log levels](Logging-and-Observability#log-levels) |
| `LOG_DISCORD_FLUSH_SECONDS` | How often batched Discord log lines are flushed (default 3) |
| `LOG_FILE_LEVEL` | Minimum severity written to the **rotating file** (default `DEBUG`). Independent of `DEBUGGING`/Discord — set `INFO` for a quieter file |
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
| `ODOO_SHIFT_PROBE_SNOOZE_UNTIL` | Managed by `/shiftprobe` — a timestamp through which frequent shift-field probing is snoozed to a daily check. Blank = normal. Don't edit by hand |

### Optional `hr.employee` field-name overrides

The employee demographic pull (name / phone / address, Odoo → bot) targets the
standard Odoo 19 `hr.employee` fields by default. If your Odoo uses different
field names, override them here **without a code change** — and add the field you
point at to the `hr.employee` automation's Watched Fields. `name` is always
`name`. These have working defaults, so they're **not** in `.env.example`; add
them to `.env` only to override.

| Key | Default (`hr.employee` field) |
| --- | --- |
| `ODOO_EMPLOYEE_PHONE_FIELD` | `private_phone` |
| `ODOO_EMPLOYEE_STREET_FIELD` | `private_street` |
| `ODOO_EMPLOYEE_STREET2_FIELD` | `private_street2` |
| `ODOO_EMPLOYEE_CITY_FIELD` | `private_city` |
| `ODOO_EMPLOYEE_STATE_FIELD` | `private_state_id` (Many2one; stored by display name) |
| `ODOO_EMPLOYEE_ZIP_FIELD` | `private_zip` |

See [Odoo Integration](Odoo-Integration).

## Testing

| Key | Purpose |
| --- | --- |
| `TESTING` | `true` only on a dedicated test bot |
| `TESTING_GUILD_ID` | Test server id (instant command sync + safety guard) |
| `PRIMARY_GUILD_ID` | (Optional) production guild id |

See [Testing](Testing).
