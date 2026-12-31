# Optional add-on: Microsoft 365 Copilot credits and prompts

Adds the Copilot credits used by **Cowork** and other Microsoft 365 Copilot services, and **Copilot prompts**, to the app's **Copilot usage** page. Copilot Studio credits don't need it; they are in the main solution.

> It uses a Microsoft Graph API that is in **beta**: Microsoft can change it and doesn't support it for production use. The rest of the app doesn't depend on it.
>
> Tested in two environments of one small tenant, with one person using Cowork.

![Copilot credits: overall used, Copilot Studio and other Copilot credits](images/copilot-credits.jpg)

## What you get (main admins only)

- Credits per service for the whole tenant, per month.
- Credits, sessions and last use **per person**, if you allow it. This is personal data: check your privacy rules first.
- **Copilot credits by product** shows every product on its own line with a total, by month or by day.
- **Prompts** per day for the whole tenant (up to 180 days back at the first run) and, if names are shown in your reports, per person and month. Only the number of prompts, never their text.
- Menu **Copilot** → **Cowork and other credits** and **Prompts by user** have the full lists, for filtering and Excel. Use the arrow next to the list name for the credits per user; the lists by day open from the **Copilot usage** page. They show the same credits in different ways, so don't add them together.
- Monthly totals are worked out again from the saved days after every run, for this month and last month. Running the flow again never adds to them.
- **Overall used** = Copilot Studio + other Copilot credits. It includes non-billed credits, so it is usage, not the billed amount. If Microsoft ever reports Copilot Studio in this API too, it is counted once.

Only services that Microsoft reports are listed. In our tenant that is Cowork.

## What you need

- PP Inventory Dashboard **1.5.0.0** or later, installed and working. The add-on's flows need tables that come with it.
- Someone who can grant **admin consent** in Entra, once.
- For prompts **per person**: Microsoft 365 must show names in its reports. Microsoft 365 admin center → **Settings** → **Org settings** → **Services** → **Reports** → clear **Conceal user, group, and site names in all reports** → **Save**. Microsoft requires a Global Administrator for this, and it affects all usage reports. If names stay hidden, only the tenant's totals are saved.
- The flows use a custom connector and HTTP, both premium. The licence that covers the other flows must cover these too.

## Install

1. **Create the app registration:** [APP-REGISTRATIONS.md, part 2](APP-REGISTRATIONS.md#2-graph-reader-add-on-only). You need its client ID, the secret's **Value** and the tenant ID.
2. **Import the connector.** Power Apps → the inventory environment → **Solutions** → **Import solution** → `solution/PPInventoryGraphConnector_1_0_0_0_managed.zip` → **Next** → **Import**. Custom connectors must be there before the flow that uses them.
3. **Create the connection.** Power Automate → the same environment → **Connections** → **New connection** → search for **PPINV Graph Token** → **+**:
   - Display name: for example "PPINV Graph Reader"
   - Application (client) ID: from step 1
   - Client secret: the secret's **Value**, not its Secret ID
   - **Create**
4. **Import the flows.** **Solutions** → **Import solution** → `solution/PPInventoryM365AddOn_1_2_0_0_managed.zip` → **Next** → **Next**.
   - **Connections:** **PPINV Microsoft Graph token** must show your connection from step 3.
   - **Environment variables:** enter the **Tenant ID**.
   - **Import**
5. **Run it once.** **Solutions** → **PP Inventory - Microsoft 365 Copilot credits (optional)** → **Cloud flows** → **PPINV - Microsoft 365 Copilot Credits**: check that it is **On**, then **Run**. Do the same with **PPINV - Microsoft 365 Copilot Prompts**. Each takes a few minutes at most in a small tenant.
6. **Check it.** In the app, **Sync history** says **Succeeded**, and **Copilot** → **Copilot usage** shows the credits and prompts. Compare the figure with the Microsoft 365 admin center → **Copilot** → **Cost management**.
7. **Put the secret's expiry date in your calendar.** The app's reminder covers only the Dataverse secret.

## Upgrade

1. Upgrade the main app to **1.5.0.0** first ([how](../README.md#upgrading)).
2. **Solutions** → **Import solution** → `solution/PPInventoryM365AddOn_1_2_0_0_managed.zip`. Your connection and tenant ID are kept. The connector doesn't change.
3. **For prompts**, add the permission `Reports.Read.All` to the Graph app registration and grant admin consent ([how](APP-REGISTRATIONS.md#2-graph-reader-add-on-only)). Don't want prompts? Turn **PPINV - Microsoft 365 Copilot Prompts** off.
4. Check that both flows are **On**, then **Run** each once.

## Good to know

- Prompts: runs daily at 21:15 UTC. Microsoft gives figures per person only for the last 7 days, so per-person history starts when you install. The two sources can differ: whole-tenant totals go back further.
- Prompts are counted for people with a Microsoft 365 Copilot licence.
- Credits: runs daily at 20:30 UTC and reads the last 14 days again (Settings: **Credits: re-read the last**), because Microsoft reports usage late. Existing rows are updated, never doubled.
- A read that fails is never saved as 0. The run is marked **Partial**, and the next one reads that day again.
- Rows per person, daily and monthly, are kept as long as **Copilot credits, daily** (2 months by default). Rows per service, and prompts, follow **Copilot credits, monthly**.
- On days with several services, each person needs one extra read, so a tenant with many users needs a longer run. Not tested at that size.
- Custom connectors can't sign in to Entra as an app. That's why the connector only fetches a token and the flow uses it to read Graph. The secret stays in the connection, and the token is hidden in the run history.

## Problems

| Symptom | Cause | Fix |
|---|---|---|
| The run fails at **Token** | Wrong or expired secret, client ID or tenant ID | Check the connection ([renew the secret](SECRETS-AND-MAINTENANCE.md#2-the-microsoft-graph-secret-add-on-only)) and the environment variable **Tenant ID** |
| The run fails with "Forbidden" | Admin consent is missing, or was given a moment ago | Check for the green **Granted** in Entra, wait a few minutes, run again |
| Totals per service, but no list per person | `CopilotCostManagement-UserData.Read.All` isn't granted | Grant it if you want the list; otherwise nothing is wrong |
| The prompts run fails with "Forbidden" | `Reports.Read.All` isn't granted | Grant it, wait a few minutes, run again |
| Prompts for the tenant, but not per person | Microsoft 365 hides names in reports | See [What you need](#what-you-need) |
| 0 credits | Nobody used these services, or Microsoft hasn't reported it yet | Compare with the Microsoft 365 admin center after a day or two |

## Remove it

1. **Solutions** → delete **PP Inventory - Microsoft 365 Copilot credits (optional)**, then **PP Inventory - Graph connector (optional)**. If the second one is refused, delete the connection first.
2. Delete the **PPINV Graph Token** connection.
3. Delete the app registration in Entra.

Credits already stored stay until the retention limits in **Settings** remove them.

---

By **Vishnuprasad WR** · 🌐 [wrvishnu.com](https://www.wrvishnu.com) · [Blog post about this solution](https://www.wrvishnu.com/power-platform-inventory-dashboard/)
