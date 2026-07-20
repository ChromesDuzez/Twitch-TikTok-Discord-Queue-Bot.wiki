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
| `log` | `BOT_LOG_ID` | general/infra/webhook/errors |
| `timecard_log` | `TIMECARD_LOG_ID` (falls back to general) | clock-ins, job starts, punch edits, approvals, Odoo sync/reconcile |

A filter keeps timecard records out of the general channel, so there's no
cross-posting.

## Log levels

There are **two independent verbosity knobs** — this is the bit that trips people
up, so here it is plainly:

- **`LOG_DISCORD_LEVEL`** controls the **Discord** channels only. Severities go
  low → high: `DEBUG` < `INFO` < `WARNING` < `ERROR`. The bot posts the level you
  pick **plus everything above it**, and hides anything below. Default `INFO`
  (info + warnings + errors post; debug is hidden). Set `WARNING` for a channel
  that stays silent until something actually goes wrong.
- **`DEBUGGING`** is a *separate* on/off switch for the **console + rotating
  file**. Set it (any value) and they capture full `DEBUG` detail; leave it empty
  and they sit at `INFO`. It has **no effect on Discord**.

That's what "console/file follow `DEBUGGING`" meant: the file/console verbosity is
decided by `DEBUGGING`, **not** by `LOG_DISCORD_LEVEL`. They're deliberately
decoupled so the **file** can keep verbose `DEBUG` detail for troubleshooting
while the **Discord** channel stays a quiet `INFO`/`WARNING` feed — flipping on
`DEBUGGING` for a deep dive won't flood Discord, and raising `LOG_DISCORD_LEVEL`
won't cost you file detail.

| Level | What it means here | Examples |
| --- | --- | --- |
| `DEBUG` | Fine-grained tracing (noisy; for diagnosis) | reconcile steps, echo skips, debounced webhooks |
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
