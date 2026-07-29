# Commands Reference

All commands are Discord **slash commands**. Timecard admin commands require the
**Administrator** permission (or the configured admin role where noted).

## Timecard — employees & customers

| Command | Description |
| --- | --- |
| `/addemployee name phonenumber addressline1 city state zip [addressline2] [user] [payrate] [employeetype] [odoo_employee]` | Add an employee. `user` attaches a different Discord user; `odoo_employee` links to Odoo (autocomplete lists **unlinked** Odoo employees by name). |
| `/linkemployee user odoo_employee` | Link an existing employee to their Odoo `hr.employee`. `user` autocompletes with local employees **not yet linked**; `odoo_employee` autocompletes with **unlinked** Odoo employees. Linking is **one-to-one**; a taken Odoo employee is refused. |
| `/unlinkemployee user` | Remove an employee's Odoo link (frees that Odoo employee to be linked again). `user` autocompletes with the **currently-linked** local employees (shown as "Name (Odoo #id)"). New punches won't sync until re-linked; existing synced data is untouched. |
| `/addcustomer name` | Add a customer (also queued to Odoo as a partner when connected). |
| `/editcustomer newname [id] [name]` | Rename a customer by id or name. |

## Timecard — clocks

| Command | Description |
| --- | --- |
| `/createclock user [channel]` | Post a persistent time-clock message for a user. |
| `/deleteclock user` | Delete a user's time-clock message. |
| `/refreshclock` | **(any employee, self)** Re-render your own clock from DB state if the display looks stuck; re-creates the message if it went missing. There's also a **🔄 Refresh button** on every clock for one-click fixes. |

Clock message **buttons** (not slash commands): Clock-In, Clock-Out, Start
Construction/Service/Office, End Work (Now/Custom), and the Ignoring-Lunch-Break
toggle. Approval messages add **Approve** and **Edit** buttons per direction.

## Timecard — reports & data

| Command | Description |
| --- | --- |
| `/timecardreport week_end_date employee_group` | Generate + post the weekly Excel report (week ending on a Saturday). |
| `/timecardexportdb` | Send the timecard database file in chat (admin role required). Used to snapshot prod for [testing](Testing). |

## Webhook admin (only when timetracking is enabled)

| Command | Description |
| --- | --- |
| `/regenwebhooktoken` | Rotate the webhook token. The new value is **not** shown — read it from the server `.env` and update your Odoo URLs. |
| `/webhookallowlist enable\|disable\|status` | Toggle or inspect the optional [IP allowlist](Webhooks#ip-allowlist-optional-off-by-default). |

## Testing (only when `TESTING=true`, in the test guild)

| Command | Description |
| --- | --- |
| `/testimport snapshot` | Import + sanitize an exported prod database. |
| `/testreset` | Wipe the test database to a bare baseline. |
| `/testsetup` | Create managed channels + build clocks for present employees. |
| `/testteardown` | Delete clocks + bot-created channels. |

## Bot

| Command | Description |
| --- | --- |
| `/ping` | Latency check. |
| `/shutdown` | Stop the bot (owner only). |

There is also an interactive terminal CLI (`shutdown`, `status`).
