# Webhooks

The bot exposes HTTP endpoints that let **Odoo notify it that a record changed**.
Odoo POSTs a tiny pointer (just the record `_id`); the bot then **pulls that
record from Odoo** and reconciles it into its authoritative SQLite store,
refreshing any affected Discord message.

The webhook server runs only when `ENABLE_TIMETRACKING=true`.

> This page mirrors `WEBHOOK_GUIDE.md` in the repo.

## Why we don't cryptographically sign the messages

A common way to secure a webhook is to have the sender attach a cryptographic
signature to each message (often called *HMAC signing*) that the receiver checks.
We don't need that here, because the message Odoo sends never contains any data the
bot trusts. It's just a pointer — a record id — and the bot turns around and fetches
that record from Odoo itself over the authenticated connection. So:

- **The record type comes from the web address, not the message body.** There's a
  separate address for each Odoo record type, and the only thing read from the
  message body is the id number. A faked or garbage type value in the body can't do
  anything, because the bot never reads it.
- **A forged message can't slip in bad data** — the worst it can do is make the bot
  re-fetch a record from Odoo and confirm it already matches, which changes nothing.
  Re-sending the same message is harmless for the same reason.
- The only real risk left is someone spamming the address to overload it, and a
  shared secret **token** (below) covers that. Signing would also mean maintaining
  extra code on the Odoo side — unnecessary here.

## Authentication

### Token (required)
The bot checks a shared secret token on every request. (The check is done in a way
that takes the same amount of time whether the token is right or wrong, so an
attacker can't guess it character-by-character by measuring how fast the bot
replies.) Provide the token either way:

- URL query: `...?token=<WEBHOOK_TOKEN>` ← works with Odoo's no-code webhook
- Header: `X-Webhook-Token: <WEBHOOK_TOKEN>`

`WEBHOOK_TOKEN` is **auto-generated on first startup** and written to `.env`.
Rotate it anytime with **`/regenwebhooktoken`** — the new value is **not** shown
in Discord; read it from the server's `.env`, then update your Odoo URLs.

### IP allowlist (optional, off by default)
A rough extra filter that only accepts webhooks coming from known IP addresses.
When enabled (`/webhookallowlist enable`), the bot only accepts webhooks from the
addresses in `WEBHOOK_IP_ALLOWLIST`, which it refreshes with Odoo's own address
each time it calls Odoo. When the traffic comes through Cloudflare, the bot reads
the visitor's true address from the `CF-Connecting-IP` header that Cloudflare adds
(otherwise it would only see Cloudflare's address).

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
POST /webhook/odoo/hr.employee?token=<TOKEN>          # archive/reactivate only (no delete route)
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
- **The connection is encrypted automatically** — Cloudflare handles the HTTPS
  encryption for you, so the `?token=` in the address is protected while in transit.
- Cloudflare passes along each request's true sending address in a header called
  `CF-Connecting-IP` — that's the address the optional IP allowlist checks.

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
| `hr.attendance` | `hr.attendance` | `check_in`, `check_out`, **`employee_id`** | Punch times → `punch_clock`; a create mirrors an Odoo-built shift into a local punch, and `employee_id` re-assigns it |
| `account.analytic.line` | `account.analytic.line` | `unit_amount`, **`project_id`**, **`task_id`**, **`partner_id`**, **`x_studio_shift`** | Worktime → `work_time`. Each round-trips: hours, category (project), task, customer, and the shift/punch it belongs to. **Not `date`** — the worktime's timestamp is shift-derived, never watched or pulled back |
| `res.partner` | `res.partner` | `name` (the base **Name** field, *not* the computed "Complete Name" — it drives `display_name`), `active`, and `customer_rank` (catches a contact promoted to a customer) | Customer name → `customer`; `active` toggles local archive |
| `hr.employee` | `hr.employee` | **Watch** `active`, `name`, `private_phone`. The address (`private_street`, `private_street2`, `private_city`, `private_state_id`, `private_zip`) is **read on the pull** but usually **can't be watched** — it's a non-stored related field, so it syncs whenever a watched field changes | `active` archives/reactivates the linked employee (removes/keeps their Discord clock, history kept); `name`/phone/address are pulled **one-way Odoo → bot** to keep the weekly report current. No Domain needed — only employees linked via `odooId` are affected |

> **These watched-field lists exist because the bot mirrors admin edits made *in
> Odoo* back to Discord** (see [What round-trips from Odoo](#what-round-trips-from-odoo)).
> If a field the bot mirrors isn't in the rule's Watched Fields, editing it in Odoo
> won't fire a webhook and the two systems drift. Add a field here only alongside
> code that reads it; a watched field with no matching reconcile just wastes fetches.

### Record filters (the automation **Domain**)

Watched fields decide *when* a rule fires; the **Domain** decides *which records*
it fires for. Two of these models are shared across large parts of Odoo, so a
Domain isn't optional polish — it's what keeps the bot from being flooded with
pointers to records it will only fetch and discard. Set the Domain on the
Automation Rule (the record filter on the rule form), and apply the **same Domain
to that model's create/edit rule and its `/delete` rule** so both stay scoped
identically.

| Model | Domain (what to match) | Domain expression | Why it matters |
| --- | --- | --- | --- |
| `account.analytic.line` | Project **is set**, Journal Item **not set**, Financial Account **not set** | `[("project_id", "!=", False), ("move_line_id", "=", False), ("general_account_id", "=", False)]` | `account.analytic.line` backs timesheets **and** accounting cost/revenue postings, expenses, and other analytic entries. Only a genuine project **timesheet** has a project with no journal-item / financial-account linkage. Without the filter, every accounting posting fires the webhook; the bot pulls it, finds no `x_studio_shift` link, and skips it — many pointless round-trips. |
| `res.partner` | Is a **customer** — put this on **Apply on** (not Before Update Domain) and tick **Include archived** | `[("customer_rank", ">", 0)]` | `res.partner` holds contacts, vendors, companies, and portal users — most of which aren't customers you clock work against. `customer_rank > 0` is Odoo's standard "this partner is a customer" flag and cuts the firing set to just the records that map to a local `customer` row. It must be on **Apply on** so it also filters *creates*; **Include archived** lets an archive (`active` → False) still match and fire. |
| `hr.attendance` | *(none required)* | `[]` | `hr.attendance` is a dedicated model — every record is a punch the bot may care about, so no Domain is needed. In a multi-company / multi-department setup you *may* narrow it, e.g. `[("employee_id.department_id", "=", <dept id>)]`. |

**About the analytic-line field names.** In the Domain editor the three leaves
read as **Project** (`project_id`), **Journal Item** (`move_line_id`), and
**Financial Account** (`general_account_id`). Exact technical names vary slightly
by Odoo build — pick the fields whose labels are *Project*, *Journal Item*, and
*Financial Account* with the "is set / is not set" operators. This mirrors the
rule that was already working in the test database.

**Why the same Domain on the `/delete` rule.** If the delete automation is left
unfiltered, deleting *any* accounting analytic line (or *any* partner) POSTs to
the `/delete` endpoint. For a record the bot never tracked that does nothing (it's
"already gone locally") — but for `hr.attendance` / `account.analytic.line` it
still posts an **admin approval prompt** before the bot works out it doesn't apply.
Matching the Domain keeps delete approvals scoped to real timesheets/attendances.

### What round-trips from Odoo

The bot doesn't just import new records — it mirrors **edits an admin makes in
Odoo** back into SQLite and re-renders the affected Discord clock. This matters
when more than one person touches Odoo: a "let me just fix it here" edit stays in
sync instead of silently diverging. Reconciled today:

| Odoo change | Effect in Discord |
| --- | --- |
| Edit `hr.attendance` check-in/check-out | Punch times updated, clock re-rendered |
| Re-assign `hr.attendance` to another employee | Punch moves to that employee (old + new clocks re-render); an unlinked target is kept as-is with a warning |
| **Create** an `hr.attendance` from scratch in Odoo | Mirrored into a new local punch; an in-flight punch the bot just created is *adopted*, not duplicated |
| Edit an `account.analytic.line` (hours, project, task, customer) | The `work_time` row is re-synced field-for-field; category is re-derived from the project. The line's `date` is **not** pulled back — `timeStarted` stays shift-derived |
| Move an `account.analytic.line` to a different `x_studio_shift` | The `work_time` re-attaches to that punch |
| **Clear** the `x_studio_shift` on a worktime | The `work_time` is **soft-detached** — the row is kept but hidden from reports and the clock and not attributed, until a shift is re-assigned (which re-attaches that same row). It's only truly deleted if the line is deleted in Odoo |
| **Create** an `account.analytic.line` with a shift link | Mirrored into a new `work_time` on the linked punch |
| Rename / archive a `res.partner` | `customer` name / `archived` flag updated |
| Archive / unarchive an `hr.employee` (e.g. a temp worker who didn't work out) | Linked employee is archived (clock removed → can't punch in, history kept) or reactivated |
| Edit an `hr.employee`'s name / phone / address | Pulled one-way into the local employee row so the weekly report stays current (empty Odoo values never blank populated local data) |

Attribution is still **Discord-first** — work is normally assigned on the clock
and pushed *out* to Odoo; this inbound mirroring is the safety net for changes
that originate in Odoo. Every time a webhook fires, the bot re-fetches the current
record and applies it; if nothing actually changed, it simply does nothing — so a
duplicate or unnecessary webhook does no harm. (Employee
**name/phone/address** are the exception to Discord-first: HR owns those, so
they're pulled **one-way from Odoo** and never pushed back.)

> **Employee field-name overrides (optional).** The `hr.employee` demographic pull
> defaults to the standard Odoo 19 fields — `private_phone`, `private_street`,
> `private_street2`, `private_city`, `private_state_id`, `private_zip` (`name` is
> always `name`). Override them without a code change via env vars
> (`ODOO_EMPLOYEE_PHONE_FIELD`, `ODOO_EMPLOYEE_STREET_FIELD`,
> `ODOO_EMPLOYEE_STREET2_FIELD`, `ODOO_EMPLOYEE_CITY_FIELD`,
> `ODOO_EMPLOYEE_STATE_FIELD`, `ODOO_EMPLOYEE_ZIP_FIELD`) and set the automation's
> Watched Fields to match.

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

Why not *after last update*? It fires on **any** field change, so every edit to an
unrelated custom field would trigger a webhook and a fetch. Limiting the watched
fields avoids that. And since re-fetching a record that didn't really change just
makes the bot do nothing, limiting the fields is purely about efficiency — there's
no harm if a rule occasionally fires more often than strictly needed, so you don't
need to add any delay.

## Reference: automation-rule screenshots

Screenshots of the actual Odoo automation rules live in the wiki repo under
`images/webhooks/`, so setting these up again (or onboarding another admin) is a
matter of matching the pictures. Two ways to add one:

- **Web UI (quickest):** open this page on GitHub → **Edit**, drag the image into
  the editor. GitHub uploads it and inserts a link for you.
- **Committed (version-controlled, preferred for reference):** drop the `.png`
  into `images/webhooks/` using the filename below and embed it with a relative
  path, then push the wiki repo. Embed syntax:

  ```markdown
  ![hr.attendance rule](images/webhooks/hr-attendance-rule.png)
  ```

Suggested shots and filenames (capture whatever's useful; these are just a
consistent convention):

| What to capture | Filename |
| --- | --- |
| `hr.attendance` rule — Trigger + Watched Fields | `images/webhooks/hr-attendance-rule.png` |
| `hr.attendance` — the Webhook action (URL with `?token=`) | `images/webhooks/hr-attendance-action.png` |
| `account.analytic.line` rule — Trigger + Watched Fields | `images/webhooks/analytic-line-rule.png` |
| `account.analytic.line` — the **Domain** (Project set / no journal item / no financial account) | `images/webhooks/analytic-line-domain.png` |
| `res.partner` rule — Trigger + Watched Fields | `images/webhooks/res-partner-rule.png` |
| `res.partner` — the **Domain** (`customer_rank > 0`) | `images/webhooks/res-partner-domain.png` |
| The **on-deletion** rules (attendance / analytic line / partner) | `images/webhooks/delete-rules.png` |
| The `active` **archive** rule on `res.partner` | `images/webhooks/res-partner-archive.png` |

> Paste each embed directly beneath its row (or in the relevant section above) as
> you add the file. Until a file exists the embed shows a broken image, so only
> add the `![…]()` line once the screenshot is committed.

### The `account.analytic.line` rule (worked example)

![account.analytic.line automation rule — trigger, domain, watched fields, and webhook action](images/webhooks/analytic-line-domain.png)

This one rule shows the whole pattern: **Model** = Analytic Line, **Trigger** = On
create and edit, the **Apply-on Domain** (Project *is set*, Journal Item *is not
set*, Financial Account *is not set* — which narrows 10 000+ analytic lines down
to the ~1 300 real timesheets), the **watched fields** (Quantity = `unit_amount`,
Project, Task, Shift, Partner), and the **Send Webhook Notification** action
sending just the `_id`. Replicate this shape for the other models with their own
Domain and endpoint.

### The `hr.attendance` rule (worked example)

![hr.attendance automation rule — trigger, watched fields, and webhook action](images/webhooks/hr-attendance-rule.png)

**Model** = Attendance, **Trigger** = On create and edit, **no Domain** (every
attendance is relevant, so "Apply on" stays all records), **watched fields** =
Check In, Check Out, Employee, action = Send Webhook Notification to
`…/webhook/odoo/hr.attendance?token=…` sending just the `_id`.

### The `res.partner` rule (worked example)

![res.partner automation rule — Apply-on domain (Customer Rank > 0, Include archived), watched fields, and webhook action](images/webhooks/res-partner-rule.png)

**Model** = Contact, **Trigger** = On create and edit, **Apply-on Domain** =
`Customer Rank > 0` with **Include archived** ticked, **watched fields** = Active,
Name, Customer Rank, action → `…/webhook/odoo/res.partner?token=…`. Two subtleties
this rule gets right:

- The domain lives on **Apply on** (not "Before Update Domain") so it filters
  **creates** too — otherwise every partner created in Odoo (vendors, child
  contacts) would fire and be mirrored as a local customer.
- **Include archived** is on so that *archiving* a customer (`active` → False)
  still matches the domain and fires; without it Odoo's default active filter
  drops the just-archived record and the bot never hides it locally.
- Watching **Customer Rank** additionally catches a contact *promoted* to a
  customer (rank 0 → >0), which mirrors it in as a new customer.

> **Delete rules use a different URL.** The matching "On deletion" rule for each
> model must post to the **`/delete`** endpoint —
> `…/webhook/odoo/<model>/delete?token=…` — *not* the base URL above. A deletion
> sent to the base URL is treated as an update, the bot finds the record already
> gone, and the delete/approval/restore flow never runs.

### Delete rules (on-deletion → the `/delete` endpoint)

Each model also needs an **On deletion** rule whose action posts to that model's
**`/delete`** route. Everything else is the same as the create/edit rule — the
token, the `_id`-only payload — the only differences are **Trigger = On deletion**
and the URL path ending in **`/delete`**.

![hr.attendance delete rule (…/webhook/odoo/hr.attendance/delete)](images/webhooks/hr-attendance-delete.png)

![account.analytic.line delete rule (…/webhook/odoo/account.analytic.line/delete)](images/webhooks/analytic-line-delete.png)

![res.partner delete rule (…/webhook/odoo/res.partner/delete)](images/webhooks/res-partner-delete.png)

The **Domain carries over** from each create/edit rule so approval prompts only
fire for records the bot tracks: the analytic-line delete keeps the
Project-set / no-journal-item / no-financial-account filter, and the res.partner
delete keeps `Customer Rank > 0`. `hr.attendance` needs no domain. Recall that
attendance and analytic-line deletions post an **admin approval** in Discord
(Discord is the source of truth), while customer deletions archive-or-remove
directly.

### The `hr.employee` rule (worked example)

![hr.employee automation rule — On create and edit, Apply-on all records with Include archived, watched fields, webhook action](images/webhooks/hr-employee-rule.png)

**Model** = Employee, **Trigger** = On create and edit, **Apply on** = all records
with **Include archived** ticked (so a termination — `active` → False — still
matches and fires), action → `…/webhook/odoo/hr.employee?token=…` (archive-only,
no delete rule). No Domain — only employees linked via `odooId` are affected.

This shot watches **Active, Employee Name, Private Phone** — note the phone is
`private_phone`, which is the code default (it pairs with the private address).

> **Why the private *address* fields aren't in the watched list.** On
> `hr.employee` the private address (`private_street`, `private_city`, …) is
> usually a **non-stored related field** — the real data lives on a linked
> private-address contact (`res.partner`), so the write lands there, not on the
> employee. Odoo's "When updating" list only offers **stored** fields, so those
> address fields typically **can't be selected** (that's also why `private_phone`,
> which *is* stored, shows up but the address fields don't). To confirm: dev mode →
> **Settings → Technical → Models → `hr.employee` → Fields**, open `private_street`,
> and check the **Stored** box. This is expected and harmless: the bot still
> **reads** the address on every pull (Odoo computes related fields on read), so it
> syncs whenever `name` / `private_phone` / `active` is edited — you just can't
> trigger on an *address-only* edit. Leaving the address out of the watched list is
> the correct setup.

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
