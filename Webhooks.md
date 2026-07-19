# Webhooks

The bot exposes HTTP endpoints that let **Odoo notify it that a record changed**.
Odoo POSTs a tiny pointer (just the record `_id`); the bot then **pulls that
record from Odoo** and reconciles it into its authoritative SQLite store,
refreshing any affected Discord message.

The webhook server runs only when `ENABLE_TIMETRACKING=true`.

> This page mirrors `WEBHOOK_GUIDE.md` in the repo.

## Why there's no HMAC signing

The payload never carries data the bot trusts — it's a pointer the bot
re-fetches authoritatively. So:

- **The model comes from the URL, not the body.** There's one endpoint per
  model; the only thing read from the payload is an integer `_id`. A malicious
  or garbage `_model` value can't do anything because it's never used.
- **A forged request can't inject data** — worst case it makes the bot do a
  redundant Odoo read that reconciles to truth (a no-op). Replay is harmless for
  the same reason.
- The residual risk is just abuse/DoS, which a shared **token** handles. Odoo-side
  signing code (which you'd have to maintain) is unnecessary.

## Authentication

### Token (required)
Checked in constant time. Provide it either way:

- URL query: `...?token=<WEBHOOK_TOKEN>` ← works with Odoo's no-code webhook
- Header: `X-Webhook-Token: <WEBHOOK_TOKEN>`

`WEBHOOK_TOKEN` is **auto-generated on first startup** and written to `.env`.
Rotate it anytime with **`/regenwebhooktoken`** — the new value is **not** shown
in Discord; read it from the server's `.env`, then update your Odoo URLs.

### IP allowlist (optional, off by default)
A coarse pre-filter. When enabled (`/webhookallowlist enable`), the bot only
accepts webhooks from IPs in `WEBHOOK_IP_ALLOWLIST`, which is auto-refreshed with
the Odoo host's resolved IP(s) each time the bot calls Odoo. It uses the real
client IP behind Cloudflare (`CF-Connecting-IP`).

> ⚠️ With Cloudflare-fronted Odoo hosting, the IP you *connect to* (frontend) may
> differ from the IP Odoo *sends from* (egress). If enabling the allowlist blocks
> legit webhooks, that mismatch is why — disable it (the token is the real auth)
> or add the egress IP manually.

## Endpoints (one per model)

```
# create / update
POST /webhook/odoo/res.partner?token=<TOKEN>
POST /webhook/odoo/hr.attendance?token=<TOKEN>
POST /webhook/odoo/account.analytic.line?token=<TOKEN>
# deletion (separate route so the action is unambiguous)
POST /webhook/odoo/hr.attendance/delete?token=<TOKEN>
POST /webhook/odoo/account.analytic.line/delete?token=<TOKEN>
POST /webhook/odoo/res.partner/delete?token=<TOKEN>
```

Headers: `Content-Type: application/json`. Body (Odoo's native webhook sends
exactly this):

```json
{ "_id": 123 }
```

`_action` and `write_uid` are accepted if present but optional. The bot returns
`200` as soon as the pointer is queued; the pull + reconcile happen
asynchronously (usually within seconds).

## Exposing the endpoint (Cloudflare Zero Trust tunnel — recommended)

You do **not** need to port-forward. Run a **Cloudflare Zero Trust tunnel**
(`cloudflared`) which dials out to Cloudflare and publishes a public `https://`
hostname forwarding to the bot's local `WEBHOOK_PORT`:

- No inbound ports opened on your network/firewall.
- **HTTPS is automatic** (Cloudflare terminates TLS), so the `?token=` is
  encrypted in transit.
- Cloudflare sets `CF-Connecting-IP` to the real origin (what the IP allowlist checks).

Setup: in the Cloudflare Zero Trust dashboard, create a **Tunnel**, add a
**Public Hostname** (e.g. `hooks.yourdomain.com`) with service
`http://localhost:8080`, and run the provided `cloudflared` connector on the
bot's host. Your Odoo URLs then look like
`https://hooks.yourdomain.com/webhook/odoo/hr.attendance?token=<TOKEN>`.

## Setting it up in Odoo (Enterprise 17+, incl. 19.0+e — no code)

Create one automation rule per model:

1. Enable developer mode: **Settings → Developer Tools → Activate the developer mode**.
2. **Settings → Technical → Automation Rules → New**.
3. Set **Model**, **Trigger**, and **Watched Fields** per the table below.
4. **Actions To Do** → add **"Send Webhook Notification"**.
5. **URL**: the matching endpoint, including `?token=<your WEBHOOK_TOKEN>`.
6. Save.

Odoo sends `{"_id": <record id>}` on the trigger; the bot authenticates the
token, pulls the record, and reconciles.

### Which models, triggers, and fields

The bot only reads a handful of fields per model (it re-fetches the record, so
the payload itself is ignored). Scope each automation's **trigger to just those
fields** so unrelated edits — especially the many custom fields on
`res.partner` — don't fire needless webhooks.

| Model | Endpoint (`…/webhook/odoo/…`) | Watched fields (all the bot reads) | Used for |
| --- | --- | --- | --- |
| `hr.attendance` | `hr.attendance` | `check_in`, `check_out`, `employee_id` | Punch times → `punch_clock` |
| `account.analytic.line` | `account.analytic.line` | `unit_amount`, `x_studio_shift` | Worktime hours → `work_time` (shift link attributes Odoo-created timesheets) |
| `res.partner` | `res.partner` | `name` (drives `display_name`), `active` | Customer name → `customer`; `active` toggles local archive |

### Deletions & the shift field (requires Odoo Studio)

Deletion support and attributing Odoo-created timesheets rely on a **Studio
Many2one field `x_studio_shift`** on `account.analytic.line` → `hr.attendance`
(configurable via `ODOO_SHIFT_FIELD`). **If it doesn't exist (or Studio isn't
enabled), the `/delete` routes return `503` and deletion support stays off**
until it does (the bot re-checks periodically).

Add **“on deletion”** automations to the `/delete` endpoints for
`hr.attendance`, `account.analytic.line`, and `res.partner`; add a `res.partner`
update automation watching `active` to mirror archiving. Because Discord is the
source of truth, an Odoo-side attendance/timesheet deletion posts an **admin
approval** — approve to delete locally, or reject and the bot **re-creates it in
Odoo**. Customer deletions skip approval (referenced → archived locally,
unreferenced → removed).

### Choosing the trigger

Odoo 19's automation triggers are grouped like this:

- **Timing Conditions** — *based on date field*, *after creation*, *after last update*
- **Values Updated** — *User is Set*, etc. (field-value conditions)
- **Custom** — *On Create*, *On Create and edit*, *on deletion*, *on UI change*
- **External** — *on Webhook* (not used here)

**Recommended: “On Create and edit”, with Watched Fields set to the columns
above.** This fires when a record is created and when one of the fields the bot
cares about is edited — nothing else.

Why not *after last update*? It fires on **any** field change, so every edit to
an unrelated custom field would trigger a webhook and a pull. Field-scoping
avoids that. And because the reconcile is idempotent (an unrelated change
reconciles to a no-op), scoping is purely an efficiency optimization — there's
no correctness risk if a rule occasionally fires more than strictly needed, so
you don't need a delay.

## Response codes

| Code | Meaning |
| --- | --- |
| `200` | Pointer accepted and queued |
| `400` | Missing/invalid integer `_id`, or wrong Content-Type |
| `401` | Missing or wrong token |
| `403` | IP allowlist enabled and the source IP isn't allowed |
| `503` | Token not configured, cog not loaded, or (for `/delete`) the `x_studio_shift` field is missing so deletion support is off |

## Testing (curl)

```bash
curl -X POST "https://your-domain.com/webhook/odoo/hr.attendance?token=YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"_id": 123}'
```
