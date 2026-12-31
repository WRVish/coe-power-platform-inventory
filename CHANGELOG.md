# Change log

Newest first. How to upgrade: [README](README.md#upgrading).

## 1.6.0.0 (add-on 1.2.0.0)
**If you use the Microsoft 365 add-on, update both: the main app first, then the add-on.**

New
- **Power BI report** (optional), directly on the Dataverse tables, with filters for user, department (from Entra), item type and month. [How](docs/POWER-BI.md).
- **Copilot prompts** (add-on): per day for the whole tenant, per person and month if names are shown in your reports. Needs one more Graph permission.
- Page **Copilot usage** and one menu group **Copilot** for credits, Cowork and prompts.

Changed
- The Overview's **Copilot credits** tab moved to the **Copilot usage** page.
- Menu names: **Copilot Studio credits**, **Cowork and other credits** and **Prompts by user** replace the four entries by month and by day. The daily lists open from the **Copilot usage** page.

Version 1.5.0.0 is only on the branch [`custom-user-list`](https://github.com/WRVish/coe-power-platform-inventory/tree/custom-user-list): the same app plus departments and divisions from your own CSV file. Don't switch between the two versions in one environment ([why](README.md#upgrading)).

## 1.4.0.0 (add-on 1.1.0.0)
**If you use the Microsoft 365 credits add-on, update both: the main app first, then the add-on.**

New
- Copilot credits tab: **Copilot credits by product**, by month or by day. One line each for Copilot Studio, Cowork and any other service, and a total. Needs the add-on; main admins only.
- Menu entries **Other Copilot by month** and **Other Copilot by day**, with lists per service and per user. Main admins only. Empty without the add-on.
- Add-on flow: saves monthly totals, worked out again from the saved days after every run. Running it again never adds to them.

Changed
- Menu names: **Credits by month** and **Credits by day** are now **Copilot Studio by month** and **Copilot Studio by day**, because that is what they show.

Fixed
- Copilot credits sync: waits for up to 40 minutes per report when Microsoft is slow. Before, the run failed that night if a report took longer than about a minute. Stored figures were not affected.
- It tries again by itself at 21:00 and 02:00 UTC when the 20:00 run did not get the reports, and gives a clearer reason in Sync history.

## 1.3.0.0
- New report **Clean-up**: items unused for 90+ days or switched off, with filters and Excel export.
- New report **Ownership**: items per owner, and items whose owner needs a check, with filters and Excel export.
- New page **Admin → Environment access**: main admins choose which business unit sees an environment. No need to open the table any more. The main admin role can now also remove a mapping.
- Overview, Summary tab: eight small cards, one per item type. A card opens its list; "new" opens the items created in the last 30 days.
- Copilot credits card on the Summary tab. It opens the Copilot credits tab.
- "New" and "unused" counts now use the time zone of your app settings, like the lists do, so card and list always match.

## 1.2.0.0
- Copilot credits tab: **Overall used**, with Copilot Studio and other Copilot credits side by side.
- New optional add-on: credits of Cowork and other Microsoft 365 Copilot services, per service and per person.
- History settings also cover the new credits.
- New guides: app registrations, secrets and maintenance, the add-on, and a technical guide.

## 1.1.0.0
- Monthly snapshot and **Monthly report**, with multi-select filters and Excel export.
- **Settings** page: how long history is kept, sync limits, alerts, time zone.
- Old history is deleted according to the settings.

## 1.0.9.3
- Sync status as a table with symbols, menu icons, wider name columns.
- Environment page shows agents and Power Pages sites.

## 1.0.9.2
- Two wrong fields removed.

## 1.0.9.1
- Copilot credits update daily instead of weekly.

## 1.0.9.0
- Overview with tabs. Connector usage counts.

## 1.0.8.0
- Policy changes, environment groups, and where each connector is used.

## 1.0.7.0
- People page, connector policies, trends and data checks.

## 1.0.6.0
- Copilot Studio credits (preview) and sync alerts.
- Security: a failed run no longer stores raw inventory data in Sync history.

## 1.0.5.0
- Business-unit mapping fixed: the sync may assign rows, and the mapping form shows all fields.

---

By **Vishnuprasad WR** · 🌐 [wrvishnu.com](https://www.wrvishnu.com) · [Blog post about this solution](https://www.wrvishnu.com/power-platform-inventory-dashboard/)
