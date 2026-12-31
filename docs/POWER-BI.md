# Power BI report

A Power BI report that reads the inventory **straight from the Dataverse tables**. No extra flows. Optional; the app works without it.

**It isn't part of the solution file.** Install the app first, then set up the report with the steps below. To update it later, publish the newer files the same way.

![Power BI report: new apps, flows, agents and sites per month, and totals per month](images/power-bi-trends.jpg)

> Tested in one small tenant, where the numbers matched Dataverse. **Opening these project files in Power BI Desktop hasn't been tested yet**; they were checked against Microsoft's published file formats, and the same report runs in the Power BI service. Large tenants aren't tested either.

## Pages

| Page | Shows |
|---|---|
| Overview | Items by user, department, environment and type |
| Inventory | The full list of items |
| Clean-up and ownership | Items to check, with the reasons |
| Copilot overview | Agents, credits and prompts together |
| Copilot agents | Every agent with owner, model, tools, MCP, last use and credits |
| Copilot Studio credits | Billed and non-billed, by feature, day, agent and workflow |
| Cowork and other credits | Per service, person and day (needs the [add-on](M365-COPILOT-ADDON.md)) |
| Copilot prompts | Per person, department and month (needs the [add-on](M365-COPILOT-ADDON.md)) |
| Trends | Items, items to watch, credits and prompts per month |
| Trends: apps, flows and agents | New items per month, and totals per month |

**Filters:** User (email) and Department on every page; Item type on the item pages; Month on the credit and prompt pages.

Names, emails and departments come from the app's **People** list, which the environment sync fills from Entra. If a person's **Department** is empty in Entra, they show as **Not given**. A changed department can take about a week to appear, because each person is checked again every 7 days (**Settings** → **Check accounts again every**). To use departments and divisions from your own file instead, see the branch [`custom-user-list`](https://github.com/WRVish/coe-power-platform-inventory/tree/custom-user-list).

## Before you share it

**Everyone who can open the report sees everything in it.** The app's business-unit security doesn't apply in Power BI, and this report has no row-level security. It includes figures per person. Share it with main admins only.

## What you need

- PP Inventory Dashboard **1.6.0.0** or later, with at least one finished sync.
- **Power BI Desktop** (free, Windows) for the setup.
- An account with **Power BI Pro** or **Premium Per User** to publish and share. Viewers need one too, unless the workspace is on a Fabric F64 or Premium capacity.
- That account needs the role **PPINV Inventory Main Admin** in the inventory environment, to read the tables.
- The environment's **TDS endpoint** must be on: Power Platform admin center → the environment → **Settings** → **Product** → **Features**.

## Set it up

1. **Download** this repository (**Code** → **Download ZIP**) and unzip it to a short path such as `C:\ppinv`. Long paths can make Power BI Desktop fail.
2. Open **`powerbi/PP Inventory.pbip`**. The report is empty at first.
3. **Home** → **Transform data** → **Edit parameters**:

   | Parameter | Enter |
   |---|---|
   | Dataverse URL | Your environment's address **without** `https://`, for example `yourorg.crm.dynamics.com` |
   | Unused days | 90, or your own number. The app always uses 90. |
   | Hours from UTC | For the "Data loaded" time, for example 8 for Singapore |

4. **Apply changes** / **Refresh** → sign in with your **organizational account**. If asked for a privacy level, choose **Organizational**.
5. **Home** → **Publish** → choose a workspace.
6. **Load it every day:** in the Power BI service, open the semantic model's **Settings** → **Data source credentials** → sign in with **OAuth2**, privacy level **Organizational**. Then **Refresh** → on, once a day, after the last sync (22:00 UTC), with mail on failure.

## Good to know

- **"New per month"** uses creation dates, so it has history at once. It counts only items that still exist.
- **"Total per month"** starts with the month you installed the app. It can't be split by user or department, because past owners aren't saved.
- Credits and prompts use each person's **current** department, also for past months.
- Credits by service and prompts for the whole tenant have no person, so the user and department filters don't change them. Their titles say so.
- An item counts for a user and department only when its owner is known. Agents owned by "System" show as **No person**.
- People who used Copilot but own nothing in the inventory aren't in the **People** list, so their department shows as **Not given**.

## Problems

| Symptom | Fix |
|---|---|
| "You need to use SSL (HTTPS) when you use OAuth 2.0 authentication" when signing in on the settings page | Power BI service → **Settings** (cog) → **Manage connections and gateways** → **New** → **Cloud** → type **Dataverse**, your environment's address, **OAuth 2.0** → **Edit credentials** → **Create**. Then choose this connection in the semantic model's settings. |
| No sign-in window appears | Allow pop-ups for app.powerbi.com |
| The load fails with a login or access error | Check the TDS endpoint and the role **PPINV Inventory Main Admin** |
| The numbers are older than in the app | The report shows the last load; the time is at the top right |

---

By **Vishnuprasad WR** · 🌐 [wrvishnu.com](https://www.wrvishnu.com) · [Blog post about this solution](https://www.wrvishnu.com/power-platform-inventory-dashboard/)
