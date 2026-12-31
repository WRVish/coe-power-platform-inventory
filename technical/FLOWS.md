# Flows

To open one: Power Automate → the environment → **Solutions** → **PP Inventory Dashboard** → **Cloud flows**. Times are UTC.

## Order

| Time | Flow | Reads from | Writes to | Needs |
|---|---|---|---|---|
| 18:00 | **Sync Environments** | Inventory, connectors, Office 365 Users, the mapping | Environments, connector catalogue, people, daily summary, first settings row | – |
| 18:30 | **Sync Canvas Apps, Code Apps, Model-driven Apps, Cloud Flows, Agent Flows, Agents, Power Pages Sites** (7 flows) | Inventory | Its own item table, daily summary | That night's Sync Environments. Waits while it is running; records **Skipped** if it failed. |
| 20:00 (again 21:00, 02:00 if needed) | **Sync Copilot Credits** | Microsoft's Copilot Studio credit reports | Credit staging, daily and monthly | Environments and agents, to link the credits |
| 20:30 | **Sync Connector Policies** | Policies, assignments, environment groups, the item tables | Policies, policy by environment, policy changes, groups, connector usage counts | The 7 type flows |
| 20:30 | **Microsoft 365 Copilot Credits** (add-on) | Microsoft Graph | Microsoft 365 credits, daily and monthly | Its own app registration and secret |
| 21:15 | **Microsoft 365 Copilot Prompts** (add-on) | Microsoft Graph usage reports | Copilot prompts, daily and by user | Its own app registration and secret |
| 21:30 | **Monthly Snapshot** | The environment and item tables | Monthly snapshot; deletes old history | All of the above |
| 22:00 | **Sync Alerts** | Sync history and settings | Nothing. Sends email. | All of the above |
| By hand | **Import User Directory** (optional) | A CSV file in OneDrive | Directory user | – |

If you move one start time, keep this order and leave room between the steps.

## How every sync flow is built

1. **List_settings / Settings:** reads the settings row, or uses the defaults.
2. **Create_sync_run:** adds a **Running** row to Sync history.
3. **Try:** the work.
4. **Close_run_ok** or **Close_run_failed:** writes the status and counts. The names of the failed steps are recorded, not the data.

Sync Alerts and Import User Directory have no row in Sync history. The import writes its own log file to OneDrive.

## Inside a type flow

The seven type flows have the same steps. The end of each step name is the type; the examples are from **Sync Cloud Flows**.

| Step | What it does |
|---|---|
| `Until_environments_done`, `If_environments_ready` | Waits for tonight's environment sync, or stops with **Skipped** |
| `Build_maps` | Looks up environments, people, connectors and last-used dates |
| `Until_existing_cloudflow` | Reads what is already stored |
| `Until_read_cloudflow` → `Query_page_cloudflow` | Reads Microsoft's inventory page by page |
| `Filter_changed_cloudflow` | Keeps only new and changed items |
| **`Upsert_cloudflow`** | **Writes the row. Every column is filled here.** |
| `If_read_complete_cloudflow` → `Mark_not_found_cloudflow` | Marks missing items as not found, only when the read looks complete |
| `Daily_summary` | Saves today's counts and compares them with Microsoft's |

**Unchanged items aren't rewritten.** After you change `Upsert_…`, existing rows get the new value at the next **weekly full refresh** (Settings; Sunday by default). To fill them now, set **Weekly full refresh** to today's weekday in UTC, run the flow, then set it back.

## The other flows

| Flow | Main parts inside **Try** |
|---|---|
| Sync Environments | `Sync_connector_catalogue`, `Resolve_people`, `Count_items_per_person`, `Sync_environments`, `Daily_summary`, `If_no_settings` (creates the settings row once) |
| Sync Copilot Credits | `If_already_done` (ends a second try when the reports are already in), `Get_reports`, `If_no_access` (records **Skipped**), `Check_reports`, `Save_to_staging`, `Update_daily`, `Update_months`, `Tidy_up` |
| Sync Connector Policies | `Count_usage` (connector counts), then policies, `For_each_env`, and environment groups |
| Monthly Snapshot | `For_each_type` (this month's rows), `For_each_to_close` (months that are over), `Clean_rules` and `For_each_rule` (deletes old history) |
| Microsoft 365 Copilot Credits | `Token`, `Probe_users` (is the per-person permission there?), `For_each_day`, `Month_totals` (adds up this month and last month from the saved days; a failure there makes the run Partial and leaves the days as they are) |
| Microsoft 365 Copilot Prompts | Reads the tenant's days and the last 7 days per person. A day that is read again replaces that day, and the month is added up again from its days. |
| Import User Directory | `Read_file` (finds the columns by name), `Make_table`, `Read_saved`, `Save_people` (adds and updates, 20 at a time), then the log and the email. File, folders and the required columns are in the first step, `Settings`. |
| Sync Alerts | `For_each_sync` (looks for problems), `Send_alert`, `Send_secret_alert`, `Send_backup_alert` (when settings can't be read) |

## Statuses in Sync history

| Status | Meaning |
|---|---|
| Succeeded | Everything was read and written |
| Partial | It finished, but something was incomplete. The next run reads it again. |
| Skipped | It had no access, or the environment sync failed that night |
| Failed | A step failed. The row names the step and links to the run. |
| Running | Still working, or stopped without closing the row |

## Who the flows belong to

A flow runs only while its owner is active and licensed. See [README, optional C](../README.md#c-flows-owned-by-the-app-registration-production-hardening).

---

By **Vishnuprasad WR** · 🌐 [wrvishnu.com](https://www.wrvishnu.com) · [Blog post about this solution](https://www.wrvishnu.com/power-platform-inventory-dashboard/)
