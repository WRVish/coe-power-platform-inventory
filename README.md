# CoE Power Platform Inventory

**A free, read-only Power Platform inventory for your whole tenant: every environment, Power App, Power Automate flow and Copilot Studio agent, synced nightly into Dataverse and shown in a model-driven app with business-unit security. Needs only the Global Reader role.**

> 🏢 **Does your department and division information come from an HR system?** Use the branch [`custom-user-list`](https://github.com/WRVish/coe-power-platform-inventory/tree/custom-user-list) instead. Export the user list from your HR system as a CSV file from time to time, put it in OneDrive and run the import flow: it adds new people and updates existing ones in Dataverse, matched by email. The file needs [these column names](https://github.com/WRVish/coe-power-platform-inventory/blob/custom-user-list/docs/USER-LIST.md#the-file).
>
> **If the departments in Microsoft Entra are enough, stay on this branch (`main`).** It takes names, emails and departments from Entra, with no file to maintain.
>
> **Choose one before you install:** switching later isn't supported ([why](#upgrading)).

**Version 1.6.0.0** ([what's new](CHANGELOG.md)) · [Download](#what-you-need) · [Before you import](#before-you-import) · [Install](#install) · [Business-unit views](docs/ROLE-BASED-ACCESS.md) · [Troubleshooting](#troubleshooting) · [FAQ](#faq) · [Technical guide](technical/README.md)

📺 **[Watch the full setup video](https://youtu.be/Q3mxCpfYFNA)** (13 minutes, with chapters) · 📖 **[Read the blog post](https://www.wrvishnu.com/power-platform-inventory-dashboard/)** (what it does and how it works) · 🌐 **[wrvishnu.com](https://www.wrvishnu.com)** (more guides by the author)

> 📬 **Contact:** questions, feedback or ideas? Contact **Vish** at [vishnuprasadwr@outlook.com](mailto:vishnuprasadwr@outlook.com). Please don't send passwords, secrets or tenant data.

**Part of a Power Platform governance set by the same author:**

| Repository | What it does |
|---|---|
| **CoE Power Platform Inventory** (this repo) | *Know what you have:* tenant-wide inventory of environments, apps, flows and agents, with owners, connectors and unused items |
| [Power Platform Pipelines Governance Kit](https://github.com/WRVish/power-platform-pipelines-governance-kit) | *Control how it moves:* approved, audited deployments from Sandbox to Production with Power Platform pipelines |

A small, read-only **Power Platform inventory** for your tenant: environments, canvas, code and model-driven apps, cloud and agent flows, Copilot Studio agents, Power Pages sites and the connector catalogue, synced every night into Dataverse and shown in a model-driven app with **business-unit security**.

- It needs **no Global Admin or Power Platform Admin role**: the inventory is read by a service account with only **Global Reader**.
- It installs **entirely in the portals**: import one solution, then a few clicks in the Power Platform admin center. No scripts, no PowerShell. (Only the optional [Microsoft 365 credits and prompts add-on](docs/M365-COPILOT-ADDON.md) uses a custom connector, which you import the same way.)

> **Note:** this solution has been tested in a small demo tenant (12 environments, about 240 items). A full portal-only install into a new environment, including a business-unit team member signing in, was tested with version 1.0.9.2; this version, 1.6.0.0, was tested as an upgrade, not yet as a new installation. The video shows 1.0.9.2; the installation steps are the same. It is designed for large tenants (no row limits, paged reads, writes only changes), but it **has not been tested with a large tenant**. Try it in a test environment first.

> Community project, **not affiliated with or supported by Microsoft**. It is not the Microsoft CoE Starter Kit.

![Power Platform inventory dashboard: overview of environments, apps, flows and Copilot Studio agents in a model-driven app](docs/images/overview.jpg)

## What you get

| Area | Details |
|---|---|
| Inventory | One Dataverse table per type, so each type keeps its own fields: environments, canvas apps, code apps, model-driven apps, cloud flows, agent flows, Copilot Studio agents, Power Pages sites, connectors. |
| Details | Owner, creator and last modifier names ([what "owner" means for flows](#limitations)); created, modified and last-used dates; connectors and the operations each item uses; premium and deprecated connectors; raw HTTP calls; quarantine state; agent channels, tools, MCP servers and maker-credential tools. |
| App | Model-driven app "PP Inventory": an overview dashboard whose numbers open the matching list, environment pages with a tab per item type, ready-made views (created in the last 30 days, unused for 90+ days, premium connectors, quarantined, MCP, maker credentials, not found), sync history. Read-only. |
| Governance (main admins) | People and what they own, owners who left, where each connector is used, advanced connector policies with their environments and changes, environment group rules, trends, data checks, a [monthly report](#monthly-report), clean-up and ownership reports with Excel export, and [settings](#settings). See [below](#people-connector-policies-trends-and-data-checks). |
| Copilot | Copilot Studio credits per agent, environment and month (preview). With the [optional add-on](docs/M365-COPILOT-ADDON.md): Cowork and other credits, and Copilot prompt counts. |
| Reporting in Power BI | An [optional report](docs/POWER-BI.md) with ten pages. It is **not part of the solution file**; you set it up separately. |
| Security | Main admins see everything. Users in a business unit see only the environments mapped to their business unit and the items in them. |

## How it works

![Architecture: Entra identities, Power Platform sources, inventory environment](docs/images/architecture.svg)

1. The flows read the tenant inventory with the Microsoft connector **Power Platform for Admins V2** ("Query resources"), signed in as the Global Reader service account. People names come from **Office 365 Users**, signed in as the same account.
2. They write the data into Dataverse through **one app registration**: a Dataverse application user whose role can write only the inventory tables.
3. People open the **PP Inventory** app. Dataverse security decides what each person sees.

Flows (scheduled, times in UTC). What each one does step by step: [technical/FLOWS.md](technical/FLOWS.md).

| Flow | When | What it does |
|---|---|---|
| PPINV - Sync Environments | 18:00 | Environments, item counts per type, connector catalogue, people names, environment-to-BU mapping. |
| PPINV - Sync Canvas Apps, Code Apps, Model-driven Apps, Cloud Flows, Agent Flows, Agents, Power Pages Sites | 18:30 | One flow per type. Each waits for that night's environment sync, then syncs its type. If the environment sync failed, it records **Skipped** instead of writing against old data. |
| PPINV - Sync Copilot Credits (preview) | Daily 20:00; tries again at 21:00 and 02:00 if needed | Copilot Studio credits per agent, environment and tenant, as monthly totals with daily detail. See [Copilot credits](#copilot-credits-preview). |
| PPINV - Sync Connector Policies | 20:30 | The tenant's advanced connector policies and the environments they apply to, compared with the connectors in use; how many items use each connector; what changed on a policy; environment groups and their rules. |
| PPINV - Microsoft 365 Copilot Credits ([optional add-on](docs/M365-COPILOT-ADDON.md)) | 20:30 | Credits of Cowork and other Microsoft 365 Copilot services, from Microsoft Graph. |
| PPINV - Microsoft 365 Copilot Prompts (same add-on) | 21:15 | Copilot prompts per day for the whole tenant, and per person if names are shown in your reports. |
| PPINV - Monthly Snapshot | 21:30 | One row per month, environment and item type: total, new, no longer found, unused 90+ days, no owner, premium. The current month is updated every night, then kept. Also deletes history older than your [settings](#settings). |
| PPINV - Sync Alerts | 22:00 | One email when a sync needs attention, and a separate one before the sync's client secret expires. Off until you set an address. See [Sync alerts](#sync-alerts). |

Every inventory flow:
- **writes only changes**: it fingerprints each item and skips unchanged rows; once a week (Sunday by default) it rewrites everything as a safety net;
- **has no row limit**: it reads Dataverse and the inventory page by page;
- **marks missing items "Not found" instead of deleting them**, and only when the inventory read looks complete (by default at least 80% of the known items came back), so a partial read never marks half the tenant as gone;
- **records each run** in Sync history with its type, status (Succeeded, Partial, Skipped or Failed), counts and a link to the flow run. The alerts flow can email you when one needs attention.

### People, connector policies, trends and data checks

For main admins only. Business-unit users don't see these pages.

| Where | What it shows |
|---|---|
| **People** | Everyone who owns an item, with a tab per type listing what they own. Useful when someone leaves. Model-driven apps have no owner in Microsoft's inventory, so they are listed under their creator. For flows, the inventory's owner is the person who created the flow. |
| People → **Owners that are not users** | Items whose owner ID is an app, a group, or an account removed before your first sync. The solution can't tell which of the three it is. |
| People → **Owners with a disabled account**, **Owners whose account is removed**, **Guest owners** | Who to follow up. Each person's page also shows their department, their manager from Entra, and links to email them or start a Teams chat. |
| **Connector policies** | Each [advanced connector policy](https://learn.microsoft.com/power-platform/admin/advanced-connector-policies) in the tenant. Open one to see the environments using it, the connectors it allows, and where it is set. A policy set on an environment group can reach each environment as its own copy; a copy is listed with the environment's name. An environment in a group can also have a policy of its own; **Policy by environment** shows the one assigned to it. |
| **Policy by environment** | The same from the other side: every environment with its policy or **None found**, and connectors already in use there that the policy doesn't allow, with the items using them. |
| **Connector catalogue** | Opens on **Connectors in use**: how many apps, flows and agents use each connector, in how many environments, most used first. The full catalogue is one of its other lists. |
| **Connector catalogue** → open a connector → **Where it is used** | Every app, flow and agent that uses the connector, with its environment, owner and the actions it uses. Check it before you block a connector. |
| **Policy changes** (and the **Changes** tab of a policy) | What changed on an advanced connector policy: connectors added to or removed from the allow list, changed actions, a new enforcement mode or target, a new or deleted policy. |
| **Environment groups** | Each environment group with its environments, its rules and their settings, and whether an environment routing rule sends new environments to it. |
| **Governance**, a tab on the overview | Owners and connector policies as counts, and the most used connectors. The **Needs attention** card on the overview's **Summary** tab lists what is not zero. |
| **Trends and data checks**, and the overview's **Sync and data checks** tab | One row per day and type: items, new, and no longer found. |

After each sync, the flow also asks Microsoft's inventory for its own count and compares it with the rows stored in Dataverse: **Match**, **Differs** or **Not compared** (the read looked incomplete). A few items created or deleted during the sync can cause a small difference.

- History starts with your first sync on version 1.0.7.0 or later; earlier days can't be rebuilt.
- A type's first sync is the starting point, so its items aren't counted as new.
- Items recorded with a Microsoft platform ID (for example, built-in agents and apps) belong to no person, so they aren't on any People page.
- Accounts are checked at least every 7 days. **Removed** means the account was a user at an earlier check and can no longer be found. A disabled account isn't always a leaver: shared and service accounts can be disabled on purpose.
- **Classic data policies (Business, Non-business, Blocked) are not read.** An environment without an advanced connector policy may still be covered by a classic one.
- Connectors in use are compared for managed environments only, because elsewhere some connectors stay allowed whatever the policy says. Custom connectors, HTTP and single actions are not compared.
- **Where it is used** shows the connectors Microsoft's inventory reports for each item, so treat it as a checklist, not a guarantee. Power Pages sites aren't included, because the inventory has no connector list for them.
- **Connector counts** are saved once a day by **Sync Connector Policies**, also when it may not read policies; the **Where it is used** list is read when you open it, so the two can differ until the next run. No number means no use was found. Up to 100,000 items per type are counted. After installing or upgrading, the counts appear after that flow's first run.
- **Policy changes** start with your first successful **Sync Connector Policies** run on version 1.0.8.0 or later. Policies are compared once a day, so several changes on one day show as one, and it doesn't show who made a change.
- **Environment groups** list the rules Microsoft returns. A rule the app has no name for keeps Microsoft's technical name.
- Global Reader could read the advanced connector policies and environment groups in our demo tenant, but Microsoft doesn't document that role for them. If your account isn't allowed, that flow records **Skipped** and the rest carries on.

### Copilot credits (preview)

**The main solution reads Copilot Studio credits only.** For the credits used by Cowork and other Microsoft 365 Copilot services, install the [optional add-on](docs/M365-COPILOT-ADDON.md). The **Copilot usage** page then shows both, per month and per day, and an overall total. Without the add-on, that total is Copilot Studio only.

Once a day, a flow reads Microsoft's [Copilot credit usage reports](https://learn.microsoft.com/power-platform/admin/programmability-tutorial-download-copilot-credit-usage-reports) through the same Global Reader connection and stores them in three steps: wait until each report is complete, save it to a staging table and check it, then update the real tables. If a check fails, the real tables stay as they were.

| Level | Where in the app | Who sees it |
|---|---|---|
| Whole tenant (Copilot Studio) | **Copilot** → **Copilot usage** | Main admins only. Teams see the total of their own environments there. |
| Environment | Environment page → **Copilot credits** tab | Main admins, and teams for their own environments |
| Agent | Agent page → **Copilot credits** tab, with feature, channel, knowledge source, tool and model per day | Same as environment |

What to know before you rely on it:
- **Microsoft documents only admin roles for these reports.** They worked with Global Reader in our demo tenant, but that isn't promised, and the reports are in preview. If your account isn't allowed, the flow records **Skipped** and the inventory carries on.
- **History starts when you install.** Microsoft keeps about 30 days. A month whose first days are missing is marked **Partial**.
- **Months are in UTC, and today's usage isn't included.** Only whole days that are over are read, and Microsoft can report usage late, so each run reads the last 14 days again. A month stays **Open** until it has been over for 7 days, then becomes **Final**.
- **No double counting.** Every line has a unique key. Reading a day again replaces its numbers, and lines Microsoft removes go to 0.
- Monthly totals are kept; daily detail is kept for this month and last month.
- It shows credits used, not credits allocated or cost.
- An environment that moves to another business unit takes its credit history along at the next daily run.

### Sync alerts

Set the alert email in the app's [Settings](#settings) (several: separate with `;`). Every day the flow looks at the latest run of each sync and sends one email if any failed, was partial or skipped, is still running after the time set in Settings (6 hours), or didn't start. It sends nothing when all is well. It can't report its own failure, for example if the flow owner loses their licence.

## Screenshots

Names in the screenshots are replaced with sample names.

| Clean-up report | Ownership report |
|---|---|
| ![Clean-up report: Power Platform items unused for 90+ days or switched off](docs/images/clean-up.jpg) | ![Ownership report: Power Platform items with no owner](docs/images/ownership.jpg) |

| Environment access | Copilot usage |
|---|---|
| ![Environment access: which business unit sees each environment](docs/images/environment-access.jpg) | ![Copilot usage: credits by product and prompts for the whole tenant](docs/images/copilot-usage.jpg) |

| Monthly report | Settings |
|---|---|
| ![Monthly report with a 12-month trend](docs/images/monthly-report.jpg) | ![Settings page](docs/images/settings.jpg) |

| Environment list | One environment, with a tab per item type | Sync history |
|---|---|---|
| ![Environment list](docs/images/environments.jpg) | ![Cloud flows of one environment](docs/images/environment-cloud-flows.jpg) | ![Sync history](docs/images/sync-history.jpg) |

## Licences

**People who open the app** need premium Power Apps rights, because model-driven apps are premium. Microsoft 365 licences don't cover them, and Microsoft enforces this strictly from **February 2027**.

| Option | What it covers | Best for |
|---|---|---|
| **Power Apps Premium** (per user) | Any number of apps for that user | Admins who use several apps |
| **Power Apps per app** | One app in one environment per licence | Users who need only this app. Since January 2026 it is no longer sold to new customers through some purchasing channels (still available through CSP partners). |
| **Power Apps pay-as-you-go** | Billed monthly per active user through an Azure subscription linked to the environment | No upfront licences; pay only for people who open the app |

**The 12 flows** are scheduled and use premium connectors (Dataverse, Power Platform for Admins V2):

| Option | How it works | Advantages | Best for |
|---|---|---|---|
| **Power Automate Premium** (per user) | The flows run on their owner's licence | No extra cost if the owner already has it | Small tenants and trials. The flows share the owner's daily action limit and stop if the owner leaves or loses the licence. |
| **Power Automate Process** | Assigned to the flows themselves. One licence can cover a **flow group** of up to 25 solution-aware flows, so one licence covers all 12, and the add-on's two as well. | Independent of any person; 250,000 actions a day; works when the app registration owns the flows (optional C) | **Recommended for large tenants** |

**Service account and app registration:** no licence. The service account ran with none assigned in testing; application users don't take licences.

Before go-live, check who still needs a licence: Power Platform admin center → **Licensing** → Power Apps licence reports. Licensing changes over time: confirm with Microsoft or your licensing partner.

## What you need

| Item | Who usually has it |
|---|---|
| Rights to create a user and an app registration in Entra, and to assign the **Global Reader** role | Assigning Global Reader needs a **Privileged Role Administrator** or **Global Administrator**. If you don't have it, ask your Entra admin for steps 2 and 3 below. |
| An environment with Dataverse where you are **System Administrator** (or rights to create one) | Power Platform admin, or an environment maker if your tenant allows environment creation |
| **Power Automate Premium** for the flow owner (or a **Process** licence for the flows), and **Power Apps Premium**, per app or pay-as-you-go for everyone who opens the app | See [Licences](#licences) |
| The managed solution file | This repository: open `solution/PPInventoryDashboard_1_6_0_0_managed.zip` → **Download raw file** (or **Code** → **Download ZIP** and unzip) |

No PowerShell, CLI or scripts are needed anywhere.

## Before you import

Do these once. Steps 2 and 3 are in the Microsoft Entra admin center; steps 1, 4 and 5 in the Power Platform admin center and Power Automate.

1. **A Dataverse environment for the inventory** (for example "CoE"), where you are **System Administrator**.
   - Power Platform admin center → **Manage** → **Environments** → **+ New**. Choose the **Type** first (choosing it clears the name), then the **Name** and **Region**.
   - Open **Change default settings** → **Add a Dataverse data store**: **Yes** → **Next**. **Security group**: pick a group, or **None** for open access. No Dynamics 365 or sample apps.
2. **A service account** that signs in the inventory connections:
   - **Users** → **New user** → **Create new user**. A normal user; no mailbox or Power Platform licence needed.
   - Open the user → **Assigned roles** → **Add assignments** → **Global Reader**. Nothing else. (You can also add the role on the **Assignments** tab while creating the user.)
   - Copy the generated password before you click **Create**. Then sign in once as the account in a private browser window (for example at portal.office.com) to set its own password.
   - **Set up MFA for it (required).** Just before step 5, in the normal browser window where you'll create the connections (not a private one), sign in once to [portal.azure.com](https://portal.azure.com) as the account and complete the MFA setup and prompt. You don't need to do anything in the portal. Microsoft refuses the inventory reads (error AADSTS50076) if the connection in step 5 was signed in without MFA.
   - The account needs **no licence**: in testing it ran with none assigned.
   - Global Reader can read the whole tenant inventory, including Power Pages sites (see the preview note in [Limitations](#limitations)).
3. **One app registration** that writes the data into Dataverse:
   - **App registrations** → **New registration**. Name it, for example, "PPINV-Dataverse-Sync". Single tenant. No redirect URI.
   - **API permissions**: Entra adds Microsoft Graph **User.Read** to every new registration. Remove it (**…** → **Remove permission** → **Yes, remove**); the app needs no API permissions. It only needs Dataverse access, which you give in install step 2.
   - **Certificates & secrets** → **New client secret**. Keep the lifetime to 12 months or less, copy the value, and note the expiry date.
   - From **Overview**, copy the **Application (client) ID** and **Directory (tenant) ID**.
4. **Turn on record ownership across business units** in the inventory environment. **Required**, even if you won't use business-unit views: the flows set each row's business unit and can't be turned on without it.
   - Power Platform admin center → the environment → **Settings** → **Product** → **Features** → **Record ownership across business units** → **On** → **Save**. It can take a few minutes to apply.
5. **Create the four connections** in the inventory environment, before importing. The import wizard otherwise creates connections signed in as **you** and marks them ready, so the inventory would run as your account.
   - Power Automate (make.powerautomate.com) → the inventory environment → **Connections** → **+ New connection**:

     | Connector | Display name (suggested) | How to sign in |
     |---|---|---|
     | Power Platform for Admins V2 | PPINV Inventory Reader | **Create** → in the sign-in window choose **Use another account** → the service account |
     | Office 365 Users | PPINV People names | the service account, the same way |
     | Microsoft Dataverse | PPINV Dataverse sync | **Authentication type: Service principal** → client ID, client secret, tenant ID from step 3 |
     | Office 365 Outlook | PPINV Alerts | the account whose mailbox alerts should come from. Required by the import even if you leave alerts off. |

   - If the sign-in window closes without asking for an account, your own session was used: delete that connection and create it again from a private browser window, after signing in there to portal.azure.com as the service account with MFA.

## Install

1. **Import the solution.**
   - Power Apps (make.powerapps.com) → select the inventory environment → **Solutions** → **Import solution** → **Browse** → `solution/PPInventoryDashboard_<version>_managed.zip` → **Next**.
   - On **Connections**, check every row before you go on, because the wizard may pre-select a connection signed in as you. Open **…** on each row and make sure the ticked connection is the one you created in step 5 of [Before you import](#before-you-import). If yours aren't listed, go **Back** and **Next** to refresh the list.

     | Connection reference | Pick |
     |---|---|
     | PPINV Inventory (Admins V2, Global Reader) | the Admins V2 connection signed in as the service account |
     | PPINV People names (Office 365 Users, Global Reader svc) | the Office 365 Users connection signed in as the service account |
     | PPINV Dataverse (sync service principal) | the Dataverse service-principal connection |
     | PPINV Alerts (Office 365 Outlook, sender's mailbox) | the Outlook connection |

   - On **Environment variables**, keep the defaults or set your time zone (see [Settings](#settings)) → **Import**. Wait for "Successfully imported". A "[Full] environment" note on the first page is harmless.
   - Afterwards, delete any connections the wizard created as you (Power Automate → **Connections**).
2. **Make the app registration a Dataverse user.**
   - Power Platform admin center → **Manage** → **Environments** → the inventory environment → on the **Access** card, under **S2S apps**, **See all** (in older layouts: **Settings** → **Users + permissions** → **Application users**) → **New app user** (in a narrow window it is under the **…** menu).
   - **+ Add an app** → choose the app registration. Business unit: the **root** business unit (the one at the top, with no parent; usually named after the environment's web address, for example `org1a2b3c4d`). Start typing its name to see it.
   - **Security roles** → the pencil → **PPINV Inventory Sync** (only this role; the list is long, scroll to P) → **Save** → **Save** → **Create**.
3. **Give main admins access.**
   - Same environment → **Access** card → **Users** → **See all** → tick the person (check the tick is on the right row) → **…** → **Manage security roles** → **PPINV Inventory Main Admin** and **PPINV App User** → **Save** → **Save** (the confirmation lists all the person's roles; existing ones are kept).
   - Main admins need a licence that includes model-driven apps (see [Licences](#licences)). For several admins, use a group team instead, as in [docs/ROLE-BASED-ACCESS.md](docs/ROLE-BASED-ACCESS.md) step 5.
   - Main admins see every environment and item, and can export views to Excel.
4. **Run the first sync.**
   - Power Automate (make.powerautomate.com) → the inventory environment → **Solutions** → **PP Inventory Dashboard** → **Objects** → **Cloud flows**. Check in the **Status** column that all 12 PPINV flows are **On**. If one is off, open its **⋮** menu → **Turn on**; in our own new installation the import left **PPINV - Sync Environments** off, with a "one or more flows may not have turned on" message, and this fixed it.
   - Open **PPINV - Sync Environments** → **Run**. When it has finished, run the type flows the same way, or let tonight's schedule run them.
   - Then run **PPINV - Sync Connector Policies**, or let tonight's schedule run it. It compares the policies with the items the type flows have just read.
   - Optional: run **PPINV - Sync Copilot Credits** now instead of waiting for the daily run. Run it after the Environments and Agents syncs, so credits link to their agents.
5. **Open the app.** Power Apps → **Apps** → **PP Inventory** → **Play**. The overview shows the counts and each sync's status; **Sync history** shows every run.

**Done when:** the overview shows your environments and items, and the line at the top says **The latest sync of every type succeeded**. If not, see [Troubleshooting](#troubleshooting). To check every part of the setup, use the [setup checklist](docs/SETUP-CHECKLIST.md).

That's the full install. The sections below are optional.

## Optional

### A. Business-unit views

Let teams see only their own environments; main admins keep seeing everything. In short: create a business unit per team, an Entra security group per business unit, a Dataverse group team holding **PPINV App User** and **PPINV Inventory Reader**, then choose a business unit for each environment in the app: **Admin** → **Environment access**. The next sync moves the environment and its items.

Step-by-step guide, day-to-day tasks and troubleshooting: [docs/ROLE-BASED-ACCESS.md](docs/ROLE-BASED-ACCESS.md).

### B. Change history for the mapping

Record who changed the environment-to-BU mapping and when. The mapping table is already marked for auditing in the solution; auditing only needs turning on for the environment:
- Power Platform admin center → the environment → **Settings** → **Audit and logs** → **Audit settings** → **Start auditing** → retention **1 year** → **Save**.
- The inventory tables are rewritten by the sync, so they are not audited.

### C. Flows owned by the app registration (production hardening)

So the flows don't stop if the person who imported them leaves:
1. Power Automate → **Solutions** → **PP Inventory Dashboard** → **Objects** → **Cloud flows** → open a flow → **Details** → **Edit**.
2. **Primary owner**: replace yourself with the app registration's application user → **Save**. You stay on as co-owner.
3. On the flow's **Details** page, designate a **co-owner with Power Automate Premium** as the flow's user licence. An application user can't hold a licence, so the flow runs on this person's licence.
4. Repeat for each of the 12 flows. The licence designation isn't carried in a solution, so repeat step 3 after every import.

Or use a Process licence with a flow group, as recommended under [Licences](#licences).

### D. Power BI report

A separate report with filters for user, department, item type and month. The solution file doesn't contain it; its files are in the `powerbi` folder of this repository: [docs/POWER-BI.md](docs/POWER-BI.md).

### E. Cowork credits and Copilot prompts

From Microsoft Graph, with a second app registration: [docs/M365-COPILOT-ADDON.md](docs/M365-COPILOT-ADDON.md).

## Monthly report

**PP Inventory** → **Reports** → **Monthly report** (main admins). Choose a month and a 6 or 12-month trend, pick one or more environments and types, and choose the figure to show: items, new, no longer found, unused, last use unknown, no owner, premium connectors, switched off.

- **Saved months** come from the monthly snapshot. The first one is the month you install; the current month is updated every night until it ends.
- **Earlier months are estimates**, marked with a dashed bar. They count the items that still exist by their creation date, so items deleted before then are missing. Only **Items** and **New** can be estimated.
- **Export to Excel** on every section saves what you see, with your filters. The trend file also has an Excel chart you can edit.

## Clean-up and ownership reports

**PP Inventory** → **Reports** (main admins). Both show the inventory as of the last sync, with filters for environment and type, sorting and Excel export. They change nothing.

- **Clean-up**: items unused for 90+ days, and flows that are deactivated or suspended. Items without a last-used date are counted separately, not as unused. Ask the owner before you remove anything.
- **Ownership**: how many items each person owns, and items whose owner needs a check: no owner, an app or unknown account, or a disabled, removed or guest account. Microsoft records no owner for model-driven apps, so those are left out of the check.

## Settings

Main admins change the settings in the app: **PP Inventory** → **Admin** → **Settings**. The first environment sync creates them from the environment variables you set during the import; after that the page decides. Each flow uses a new value from its next run.

| Setting | Default | Allowed |
|---|---|---|
| Keep monthly snapshots | 36 months | 13 to 120, or forever |
| Keep daily totals | 13 months | 3 to 36 |
| Keep sync history | 6 months | 1 to 24 |
| Keep policy changes | 24 months | 12 to 84, or forever |
| Keep Copilot credits, daily | 2 months | 2 to 13 |
| Keep Copilot credits, monthly | Forever | 13 to 120, or forever |
| Sync is late after | 26 hours | 25 to 72 |
| Sync is stuck after | 6 hours | 1 to 24 |
| Missing-item safety limit | 20% | 5 to 50 |
| Check accounts again every | 7 days | 1 to 30 |
| Credits: re-read the last | 14 days | 7 to 30 |
| Credits: close a month after | 7 days | 3 to 14 |
| Alert email | none | One or more addresses, separated by `;` |
| Secret expiry date | not set | A date. **Only the date, never the secret.** |
| Secret reminders | 30, 14, 7 | Days before expiry; daily after the last one |
| Time zone | UTC | Used for run names, emails and the start of a month |
| Weekly full refresh | Sunday | A weekday (UTC), or off |

**Old history is deleted for good.** The Monthly Snapshot flow (daily credits: the Copilot Credits flow) deletes rows older than these limits, up to 2,000 per table a night. The page shows how many rows are due and asks before you save a shorter period. The inventory itself is never deleted.

**Environment variables** (Power Apps → **Solutions** → **PP Inventory Dashboard** → **Environment variables**):

| Name | Default | Meaning |
|---|---|---|
| ppinv_AlertEmail | off | First value of the alert email. It also stays the **backup address**: if the flows can't read the inventory data, for example after the secret expired, this address gets one email a day. Keep it filled in. |
| ppinv_DisplayTimeZone, ppinv_MissingThresholdPercent, ppinv_FullRefreshDay, ppinv_SecretExpiryDate | see above | First values only. Change them on the Settings page afterwards. |
| ppinv_PageSize | 1000 | Items per inventory page. For testing. |

A flow can keep the old value of an environment variable until you turn the flow off and on again. The Settings page doesn't have this limit.

## Running it

- **Schedule:** the environment sync runs daily at 18:00 UTC and the type flows at 18:30 UTC. Credits sync daily at 20:00 UTC, connector policies at 20:30 UTC, the monthly snapshot at 21:30 UTC, and alerts are checked daily at 22:00 UTC. To change the time, open the flow in the solution → **Edit** → **Recurrence**.
- **Check health:** the first line of the app's overview says whether the latest sync of every type succeeded; its **Sync and data checks** tab lists each one with a green tick, an orange warning or a red error; **Sync history** has every run with a link to the flow run.
- **Renew secrets before they expire:** update the secret **in the connection**, then the expiry date in the app's **Settings**. Click by click, also for the add-on and the service account: [docs/SECRETS-AND-MAINTENANCE.md](docs/SECRETS-AND-MAINTENANCE.md).
- **People leaving:** if the person who imported the flows leaves, the flows stop with their licence. Do optional C or use a Process licence before that happens.

## Upgrading

Download the newer managed zip and import it the same way (Solutions → **Import solution**). The wizard detects the upgrade; your connections, environment variables, roles, mapping and data are kept. Tested from 1.0.4.0 to 1.0.5.0, from 1.0.5.0 to 1.0.6.0, from 1.0.6.0 to 1.0.7.0, from 1.0.7.0 to 1.0.8.0, from 1.0.8.0 to 1.0.9.0, from 1.0.9.0 to 1.0.9.1, from 1.0.9.1 to 1.0.9.2, from 1.0.9.2 to 1.0.9.3, from 1.0.9.3 to 1.1.0.0, from 1.1.0.0 to 1.2.0.0, from 1.2.0.0 to 1.3.0.0, from 1.3.0.0 to 1.4.0.0, and from 1.4.0.0 to 1.6.0.0. **After every upgrade, open the solution → Cloud flows and check that all 12 are On.** An upgrade can leave a flow off when it tries to start it before a new table or column is ready; turning it on by hand then works.

**Coming from the branch `custom-user-list` (1.5.0.0), or going to it:** don't switch in an environment you use. Choose before you install: 1.6.0.0 has a higher version number, so the 1.5.0.0 on that branch can't be installed over it. Going from 1.5.0.0 to 1.6.0.0 hasn't been tested, and can delete the user table and the people loaded into it.

**Coming from 1.4.0.0:** nothing has to be set again in the main app. In our test all 12 flows were on after the upgrade. Everything about Copilot is now in one menu group, **Copilot**; the Overview no longer has a **Copilot credits** tab. If you use the Microsoft 365 add-on, import its version 1.2.0.0 right after the main app and see [what it needs for prompts](docs/M365-COPILOT-ADDON.md#upgrade).

**Coming from 1.3.0.0:** nothing has to be set again. In our test all 12 flows, and the add-on's flow, were on after the upgrade. If you use the [Microsoft 365 credits add-on](docs/M365-COPILOT-ADDON.md#upgrade), import its version 1.2.0.0 right after the main app; until then, **Cowork and other credits** stays empty.

**Coming from 1.1.0.0:** nothing has to be set again. In our test all 12 flows stayed on. The [Microsoft 365 credits add-on](docs/M365-COPILOT-ADDON.md) is new and optional.

**Coming from 1.0.9.3 or earlier:** the next environment sync creates the app's [Settings](#settings) from your environment variables; after that, change values on the page. Check **Alert email** and **Secret expiry date** there. The [Monthly report](#monthly-report) starts with the current month. In our test all 12 flows were on after the upgrade.

**Coming from 1.0.9.2:** only the app's look changes (sync status table, menu icons, wider name columns). In our test all 11 flows stayed on. If you still see the old icons or columns, reload the page.

**Coming from 1.0.9.0:** Copilot credits now updates every day instead of once a week. In our test all 11 flows stayed on and nothing had to be set again.

**Coming from 1.0.8.0 or earlier:** in our test the upgrade to 1.0.9.0 left **PPINV - Sync Connector Policies** off. Turn it on, then run it once to fill the connector counts.

**Coming from 1.0.6.0 or earlier:** also enter your secret's expiry date in the app's [Settings](#settings). The first sync after the upgrade rewrites every item once, to link it to its owner, so it takes longer than usual.

**Upgrading from 1.0.5.0:** the wizard asks for one new connection, Office 365 Outlook for the alerts. It uses your own mailbox unless you pick another. Alerts stay off until you enter an **Alert email** in the app's [Settings](#settings). Upgrade soon: in 1.0.5.0 and earlier, the Sync history row of a **failed** sync can hold raw inventory data that business-unit users can read. Version 1.0.6.0 stops this for new runs; after upgrading, a System Administrator should delete old failed runs from **Sync history**.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| **Sync Environments** fails at **Build_maps**, and the flow run shows "AADSTS50076 … you must use multi-factor authentication" | The inventory connection was signed in without MFA | In the browser window where you manage the connections, sign in once to portal.azure.com as the service account and complete MFA. Then, in the same browser, Power Automate → **Connections** → **⋮** on the Power Platform for Admins V2 connection → **Switch account** → the service account. Run **Sync Environments** again. |
| After an import or upgrade, a flow is off | The import tried to start it before a new table or column was ready | Open the solution → **Objects** → **Cloud flows** → **⋮** on the flow → **Turn on**. |
| After import, the flows won't turn on; the solution page shows "WorkflowOperationParametersExtraParameter … owningbusinessunit" | Record ownership across business units is off | Turn it on ([Before you import](#before-you-import) step 4), wait a few minutes, then turn the flows on. |
| The connections in the import wizard show your own account | The wizard created connections as you | Pick the service-account and service-principal connections in each row's **…** menu; **Back**, **Next** refreshes the list. |
| The Admins V2 or Office 365 Users sign-in uses your account without asking | Your browser session was reused | Delete that connection; create it again in a private window, after signing in there to portal.azure.com as the service account with MFA. |
| A sync run says **Failed** with "Forbidden" or "missing prv… privilege" | The app registration's application user is missing or has another role | Install step 2: application user in the root business unit with **PPINV Inventory Sync** only. Use solution 1.0.5.0 or later. |
| Type flows record **Skipped** | That night's environment sync failed | Fix the environment sync first; the type flows run normally the next time. |
| Copilot credits says **Skipped** | Your service account may not read Microsoft's credit reports | The inventory isn't affected. Microsoft documents only admin roles for these reports; if you don't want the daily attempt, turn the flow off. |
| Copilot credits says **Failed: Microsoft did not finish the … report** or **Could not get the credit reports** | Microsoft's report service was slow, busy or down | Usually nothing: the flow tries again at 21:00 and 02:00 UTC, and every run reads the last 14 days again. If it fails for several days, check the Admins V2 connection and the service account's access. |
| Copilot credits says **Failed: the report looks incomplete** | Microsoft's report had far fewer credits than already stored for the same days | Nothing was changed. Run the flow again later. |
| Power Pages sites stay at 0 | The tenant has no Power Pages sites, or Microsoft's Power Pages inventory (preview) isn't available in your region yet | Check Power Platform admin center → **Manage** → **Inventory** for sites; see [Limitations](#limitations). |
| Right after an upgrade, a new page says "You do not have permission to access these records", or opens with only a name and an owner | Your browser or Dataverse still uses what it saved before the upgrade | Reload the page. If it stays, wait and try again later, or use a private browser window. |
| The app opens empty or with "You don't have permission" | Missing **PPINV App User** or a reading role, or no licence | Install step 3 (main admins) or the business-unit guide (teams). |
| Flows stop after a few months | The app registration secret expired, or the owner lost their licence | [Renew the secret](docs/SECRETS-AND-MAINTENANCE.md#1-the-dataverse-secret), or see [Running it](#running-it). |

## Uninstall

If you installed the [Microsoft 365 add-on](docs/M365-COPILOT-ADDON.md#remove-it), remove it first.

1. Power Apps → the inventory environment → **Solutions** → **PP Inventory Dashboard** → **Delete**. This removes the flows, app, roles, tables and all inventory data.
2. Power Automate → **Connections**: delete the four PPINV connections.
3. Power Platform admin center → the environment → **Application users**: delete the app registration's application user. Optionally delete the business units and teams you created.
4. Entra: delete the app registration and the service account (or remove its Global Reader role), and any PPINV groups.

## Security

- **Least privilege throughout.** The service account has Global Reader only. The sync's app registration has no API permissions. Its Dataverse role can write only the inventory tables. It can delete only temporary rows and old history (snapshots, daily totals, sync history, policy changes, credits) past your [retention settings](#settings), never inventory rows.
- **Read-only app.** Readers and main admins can only read the inventory, so the app shows them no New, Edit or Delete buttons there, and every form field is locked. Main admins can change two things: which business unit sees an environment (**Environment access**) and the app's [Settings](#settings). A System Administrator of the environment still sees New and Delete in the lists, because that role can change any table: don't use them. Main admins can also export views to Excel.
- **Business-unit security** (optional A). Each environment and its items are owned by the business unit the environment is mapped to.
- **No secrets in the solution.** The connections hold the credentials.
- **The optional add-on** uses its own app registration, with up to three read-only Microsoft Graph permissions. Its data, which can include usage per person, is visible to main admins only.
- **The Power BI report doesn't follow the app's security.** Everyone who can open it sees all data. See [docs/POWER-BI.md](docs/POWER-BI.md#before-you-share-it).

## Limitations

- **Very large tenants:** the syncs have no row limit, but the overview reads at most about 50,000 rows per type (it says so when that happens), and connector counts cover at most 100,000 items per type. The lists always show everything.
- **Power Pages sites** in Microsoft's inventory are a preview feature that is still rolling out by region. Global Reader could read them in our test (one site, one demo tenant), and Microsoft's [inventory page](https://learn.microsoft.com/power-platform/admin/power-platform-inventory) says Global Reader sees all inventory resources, but its [Power Pages page](https://learn.microsoft.com/power-pages/admin/power-pages-inventory) lists only admin roles.
- **Owner of flows:** for cloud flows and agent flows, Microsoft's inventory reports the person who **created** the flow, and doesn't update it when the owner changes. Model-driven apps have no owner.
- **Solutions aren't listed.** Microsoft's inventory has no solutions, doesn't say which solution an item belongs to, and gives no sharing counts. Solutions are stored inside each environment, so reading them would need access to every environment.
- **Classic data (DLP) policies are not read**; advanced connector policies are. In our test, Global Reader could not list classic policies.
- Conversations per agent and the data sources each app uses are not included: they would need extra permissions in every environment.
- Copilot credits come from preview reports; see [Copilot credits](#copilot-credits-preview).

## Repository layout

| Path | Contents |
|---|---|
| `solution/PPInventoryDashboard_…` | The main solution: `_managed.zip` to install, the other one only if you want to change it |
| `solution/PPInventoryGraphConnector_…`, `solution/PPInventoryM365AddOn_…` | The optional Microsoft 365 add-on (credits and prompts): connector first, then the flows |
| `powerbi/` | The optional Power BI report. Open `PP Inventory.pbip` in Power BI Desktop. |
| `docs/POWER-BI.md` | Setup of the Power BI report |
| `docs/SETUP-CHECKLIST.md` | Tick-box checks for a finished setup |
| `docs/ROLE-BASED-ACCESS.md` | Business-unit views, step by step |
| `docs/APP-REGISTRATIONS.md` | The app registrations: how to create them, exact permissions |
| `docs/SECRETS-AND-MAINTENANCE.md` | Renewing secrets and sign-ins, yearly routine |
| `docs/M365-COPILOT-ADDON.md` | The optional add-on |
| `technical/` | For whoever maintains or changes the app: components, screens, flows, how to change things in the portals, releasing, troubleshooting |
| `CHANGELOG.md` | What changed in each version |

## FAQ

### How do I get a Power Platform inventory without Global Admin or Power Platform Admin rights?
Use a service account with only the Entra **Global Reader** role. The Power Platform inventory API (through the Microsoft connector "Power Platform for Admins V2") accepts Global Reader for tenant-wide reads, and this solution syncs the results into Dataverse every night.

### Does it use Microsoft Graph or a custom connector?
The main solution uses neither: only standard Microsoft connectors (Power Platform for Admins V2, Office 365 Users, Microsoft Dataverse, and Office 365 Outlook for alerts), and its app registration has no API permissions. The [optional add-on](docs/M365-COPILOT-ADDON.md) for Microsoft 365 Copilot credits and prompts uses both: one custom connector, **PPINV Graph Token**, and up to three read-only Graph permissions.

### Does this replace the Microsoft CoE Starter Kit?
No. It is a small, focused inventory that reads the tenant with only Global Reader. The CoE Starter Kit covers far more (governance processes, nurture, audit) but needs admin rights and more setup. You can use both.

### Can it inventory Copilot Studio agents?
Yes: agents with their environment, owner, channels, tools, MCP servers and tools that use maker credentials. Copilot credits per agent and environment are included as a preview; conversation counts are not.

### Is the Power BI report part of the solution?
No. Importing the solution installs the app, tables, flows and roles. The report is a set of files in the `powerbi` folder that you open in Power BI Desktop and publish: [docs/POWER-BI.md](docs/POWER-BI.md). The app works without it.

### What would break if I block a connector?
As a main admin, open the connector in **Connector catalogue** and look at **Where it is used**: it lists the apps, flows and agents that use it, with their environment and owner. It covers the connectors Microsoft's inventory reports, so check important apps yourself too.

### Does it show DLP policies?
Partly. It lists the tenant's **advanced connector policies**, the environments using each one, and connectors in use that a policy doesn't allow. Classic data policies (Business, Non-business, Blocked) are not read.

### Can each team see only its own environments?
Yes. Map each environment to a Dataverse business unit; people in that business unit's Entra group see only those environments and their items. Main admins see everything. See [docs/ROLE-BASED-ACCESS.md](docs/ROLE-BASED-ACCESS.md).

### Can I change the app myself without writing code?
Mostly, yes. Menus, lists, item pages, columns, roles and flows are edited in the portals, and the [technical guide](technical/README.md) shows where. The Overview, the three reports, Copilot usage, Environment access and Settings are the exception: they are code.

### Which licences do I need?
Power Automate Premium for the flow owner, or a Process licence for the flows (recommended for large tenants), and Power Apps Premium, per app or pay-as-you-go for everyone who opens the app. See [Licences](#licences).

### Does it work for large tenants?
It is built for them (paged reads with no row limit, writes only changes, a safety check before marking items missing) but has only been tested in a small demo tenant. Try it in a test environment first.

## Author

Built by **Vishnuprasad WR** ([wrvishnu.com](https://www.wrvishnu.com)). Issues and suggestions are welcome.

Also by the author: [Power Platform Pipelines Governance Kit](https://github.com/WRVish/power-platform-pipelines-governance-kit), governed and audited deployments with Power Platform pipelines.

## Licence

MIT. See [LICENSE](LICENSE).
