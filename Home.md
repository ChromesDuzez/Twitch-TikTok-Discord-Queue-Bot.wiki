# Twitch · TikTok · Discord Bot

A modular Python Discord bot (built on [py-cord](https://guide.pycord.dev/))
that started as a cross-platform **queue bot** and has grown a full
**employee timecard system with two-way Odoo integration**.

Everything is organized into **cogs** you turn on or off independently, so you
can run only the parts you need.

## What it does

- **Queue bot** — users join a queue from Discord, and (planned) from Twitch and
  TikTok chat via custom commands relayed into Discord.
- **Timecard system** — per-employee Discord "time clocks": clock in/out, track
  jobsite worktime (Construction / Service / Office), approve non-standard
  punches, and generate weekly Excel timecards.
- **Odoo integration** — the timecard system syncs two ways with Odoo
  (Enterprise): attendance, timesheets, and customers. **SQLite stays the source
  of truth**, so the bot works fully even when Odoo is offline.

## Start here

- **New to the bot?** → [Getting Started](Getting-Started)
- **Setting values in `.env`?** → [Configuration](Configuration)
- **Using the timecards?** → [Timecard System](Timecard-System)
- **Wiring up Odoo?** → [Odoo Integration](Odoo-Integration) and [Webhooks](Webhooks)
- **Want the full command list?** → [Commands Reference](Commands-Reference)

## Design principles (the timecard system)

- **SQLite is authoritative** — works with or without Odoo.
- **Views render from database truth**, never from Discord message text.
- **Best-effort, offline-safe sync** — nothing is lost when Odoo is unreachable.
- **Auto-versioned database and `.env`** — the bot upgrades both on startup and
  backs them up first.

See the sidebar for every page. The [V2.0 Development Log](V2.0-Development-Log)
records the full history, rationale, and open items.
