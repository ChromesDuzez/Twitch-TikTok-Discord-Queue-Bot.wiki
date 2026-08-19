# Logging & Observability

A single logging facility (`botlog.py`) is used across the whole codebase:

```python
from botlog import log, timecard_log
log.info("[Bot] started")
timecard_log.info("[Clock] %s clocked in", user)
```

## Three sinks

Every log record fans out to:

1. **Console** — `DEBUG` when `DEBUGGING` is set, otherwise `INFO`.
2. **Rotating file** — `LOG_FILE` (default `logs/bot.log`), capped at
   `LOG_MAX_BYTES` (5 MB) with `LOG_BACKUP_COUNT` (5) rollovers, so the log can't
   grow unbounded. Captures full `DEBUG` detail by default (`LOG_FILE_LEVEL`; set
   `INFO` to make the file quieter).
3. **Discord channels** — batched and non-blocking (coalesces lines under
   Discord's 2000-char limit, flushes every few seconds).

## Two Discord channels (routing)

| Logger | Goes to | Used for |
| --- | --- | --- |
| `log` | `BOT_LOG_ID` | general/infra/webhook/errors |
| `timecard_log` | `TIMECARD_LOG_ID` (falls back to general) | clock-ins, job starts, punch edits, approvals, Odoo sync/reconcile |

A filter keeps timecard records out of the general channel, so there's no
cross-posting.

## Log levels

There are **three independent verbosity knobs — one per sink**. This is the bit
that trips people up, so here it is plainly. Severities go low → high:
`DEBUG` < `INFO` < `WARNING` < `ERROR`; a sink shows the level you pick **plus
everything above it**, hiding anything below.

- **`LOG_DISCORD_LEVEL`** → the **Discord** channels. Default `INFO` (info +
  warnings + errors post; debug hidden). Set `WARNING` for a channel that stays
  silent until something goes wrong.
- **`LOG_FILE_LEVEL`** → the **rotating file**. **`DEBUG` by default**, so the
  file is your full troubleshooting record; set `INFO` to make it quieter.
- **`DEBUGGING`** → the **console** on/off switch: set (any value) → `DEBUG`,
  empty → `INFO`.

They're decoupled on purpose: the **file** keeps verbose `DEBUG` detail for
troubleshooting while the **Discord** channel stays a quiet `INFO`/`WARNING` feed
and the **console** follows whatever you're doing interactively — so turning one
up never floods another.

| Level | What it means here | Examples |
| --- | --- | --- |
| `DEBUG` | Very detailed step-by-step tracing (noisy; for diagnosing a problem) | each step of syncing a record, skipping the bot's own changes, collapsing rapid repeat webhooks |
| `INFO` | Normal operational events | clock-ins, job starts, punch edits, sync applied, webhook queued |
| `WARNING` | Unexpected but handled | retryable Odoo error, missing clock message, unlinked employee skipped |
| `ERROR` | Something failed | an exception, a sync job that gave up after retries |

This is why the timecard system also has dedicated channels for
[reports and approvals](Timecard-System) — so the log channel is a quiet,
at-a-glance feed and the noisy detail lives in the file.

## Where things get logged

- `[Bot]`, `[Config]`, `[DB]`, `[Webhook]` → general channel.
- `[Clock]`, `[Work]`, `[Approval]`, `[Punch]`, `[Sync]`, `[Inbox]` → timecard channel.

Logging never blocks the event loop, and a failed Discord send can never crash
the bot — records are queued and flushed by a background task.
