# Troubleshooting for maintainers

Setup problems are in the [README](../README.md#troubleshooting). This page is about finding and fixing faults later.

## Where to look, in this order

1. **App → Overview → Sync and data checks:** which sync isn't green.
2. **App → Sync history:** open the run. **Details** names the step that failed; the link opens the flow run.
3. **The flow run in Power Automate:** open the red step and read its error.
4. **Power Automate → Connections:** is one marked as needing attention?

## Symptoms

| Symptom | Likely cause | Fix |
|---|---|---|
| **All** flows fail at their first Dataverse step | The Dataverse app registration's secret expired | [Renew it](../docs/SECRETS-AND-MAINTENANCE.md#1-the-dataverse-secret) |
| Only the two **Microsoft 365 Copilot** flows (credits, prompts) fail, at **Token** | The Graph app registration's secret expired, or the tenant ID is wrong | [Renew it](../docs/SECRETS-AND-MAINTENANCE.md#2-the-microsoft-graph-secret-add-on-only) |
| Environment and type flows fail while reading, with **AADSTS…** | The service account's sign-in: password changed, MFA needed or account disabled | [Sign in again](../docs/SECRETS-AND-MAINTENANCE.md#3-the-service-account) |
| The type flows say **Skipped** | That night's **Sync Environments** failed | Fix that one first, then run the type flows |
| "Forbidden" or "missing prv… privilege" | The role **PPINV Inventory Sync** lacks a right, often after adding a table | [Add the right](HOW-TO-CHANGE.md#add-a-table), step 3 |
| A new column is empty | The flow doesn't fill it, or the item hasn't changed since | [New column](HOW-TO-CHANGE.md#show-more-information-about-an-item-new-column), then a [full refresh](FLOWS.md#inside-a-type-flow) |
| Clicking a number on the Overview opens the wrong list or an error | The list was renamed or its filter changed | Restore its [name and filter](SCREENS.md#lists-the-overview-opens-by-name) |
| Duplicate rows | The table's key was removed or changed | Restore the key |
| Items marked **Not found** although they exist | Microsoft's inventory didn't return them that night | They come back at the next sync. Raise or lower **Missing-item safety limit** only if it keeps happening. |
| Nothing is marked **Not found** any more | The read looked incomplete, so the safety limit stopped it | Compare the counts with the admin center. If the drop is real, raise the limit for one run. |
| An upgrade seems to change nothing | Someone edited the live app, and that edit sits on top | Solution → the component → **⋮** → **Advanced** → **See solution layers** → open the unmanaged layer → **Remove active customizations**. This deletes that edit and can't be undone, so note what it was first. |
| Old icons, columns or pages | The browser's saved copy | Reload the page, or try a private window |
| A run stays **Running** | The flow stopped without closing the row, or was cancelled | Check the flow run, then run the flow again |
| No alert email about a failure | No address in Settings, or the alert flow is off | Set **Alert email**, check that **PPINV - Sync Alerts** is On |

## Known limits of the flows

- If a read fails on page 2 or later of a large inventory, the step can be tried many times before the run ends as failed. Cancel the run and start it again.
- Two connectors return **preview** or **beta** data: Copilot credits, and Microsoft Graph in the add-on. If one of them suddenly fails, check Microsoft Learn for a change first.

---

By **Vishnuprasad WR** · 🌐 [wrvishnu.com](https://www.wrvishnu.com) · [Blog post about this solution](https://www.wrvishnu.com/power-platform-inventory-dashboard/)
