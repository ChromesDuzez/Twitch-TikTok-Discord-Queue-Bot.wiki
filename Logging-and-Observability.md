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
   grow unbounded. The file always captures full `DEBUG` detail for
   troubleshooting.
3. **Discord channels** — batched and non-blocking (coalesces lines under
   Discord's 2000-char limit, flushes every few seconds).

## Two Discord channels (routing)

| Logger | Goes to | Used for |
| --- | --- | --- |
| `log` | `BOT_LOG_ID` (or `LOG_CHANNEL_ID`) | general/infra/webhook/errors |
| `timecard_log` | `TIMECARD_LOG_ID` (falls back to general) | clock-ins, job starts, punch edits, approvals, Odoo sync/reconcile |

A filter keeps timecard records out of the general channel, so there's no
cross-posting. `LOG_DISCORD_LEVEL` (default `INFO`) sets the minimum level sent
to Discord; console/file follow `DEBUGGING`.

This is why the timecard system also has dedicated channels for
[reports and approvals](Timecard-System) — so the log channel is a quiet,
at-a-glance feed and the noisy detail lives in the file.

## Where things get logged

- `[Bot]`, `[Config]`, `[DB]`, `[Webhook]` → general channel.
- `[Clock]`, `[Work]`, `[Approval]`, `[Punch]`, `[Sync]`, `[Inbox]` → timecard channel.

Logging never blocks the event loop, and a failed Discord send can never crash
the bot — records are queued and flushed by a background task.
