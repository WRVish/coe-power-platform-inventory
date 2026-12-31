# Setup checklist

For version 1.5.0.0 or later. Tick each line after you have looked at it yourself: every line says where to look and what "done" looks like. The how-to for each step is in the [README](../README.md).

Copy this file (or print it) for your own records. Don't write passwords or secrets in it.

## 1. Identities

- [ ] **Service account has Global Reader and nothing else.** Entra admin center → **Users** → the account → **Assigned roles**. *Done: one role, Global Reader.*
- [ ] **Service account can sign in.** You signed in once and completed MFA, for example at portal.azure.com. *Done: its own password and MFA are set. Without MFA the inventory sync fails.*
- [ ] **App registration has no API permissions.** Entra → **App registrations** → the app → **API permissions**. *Done: the list is empty (Microsoft Graph User.Read is removed).*
- [ ] **Client secret expiry date is noted.** The app → **Certificates & secrets**. *Done: the date is in your calendar, with a reminder a few weeks before.* Expires on: ____________

## 2. Environment

- [ ] **The environment has Dataverse**, and you are System Administrator. Power Platform admin center → **Manage** → **Environments** → the environment. *Done: an environment URL is shown.*
- [ ] **Record ownership across business units is On.** The environment → **Settings** → **Product** → **Features**. *Done: the switch is On after you reload the page.*

## 3. Connections and import

- [ ] **Each connection is signed in as the right identity.** Power Automate → the environment → **Connections**.

  | Connector | Signed in as |
  |---|---|
  | Power Platform for Admins V2 | the service account |
  | Office 365 Users | the service account |
  | Microsoft Dataverse | the app registration (service principal) |
  | Office 365 Outlook (sync alerts) | the mailbox that alerts should come from |

- [ ] **The solution is imported.** Power Apps → the environment → **Solutions** → **PP Inventory Dashboard**. *Done: the version is the one you downloaded.*
- [ ] **The solution uses those connections.** In the solution → **Connection references** → open each one. *Done: none of the first three uses your own account.*
- [ ] **Leftover connections are deleted.** *Done: any extra connection the import wizard created as you is gone.*

## 4. Access

- [ ] **The app registration is an application user.** Admin center → the environment → **Access** card → **S2S apps** → **See all**. *Done: it is listed in the root business unit, with only the role PPINV Inventory Sync.*
- [ ] **Main admins have both roles.** The environment → **Users** (or the main admins' team). *Done: PPINV App User and PPINV Inventory Main Admin.*
- [ ] **Everyone who opens the app has a Power Apps licence**, and the flows are covered by Power Automate Premium or Process. Admin center → **Licensing**. *Done: see [Licences](../README.md#licences).*

## 5. Flows and first sync

- [ ] **All 12 PPINV flows are On.** The solution → **Objects** → **Cloud flows**. *Done: Environments, 7 item types, Copilot Credits, Connector Policies, Monthly Snapshot and Alerts are On.*
- [ ] **The first sync worked.** The app → **Sync history**. *Done: Environments and all 7 types say Succeeded.*
- [ ] **The numbers look right.** Compare the app's overview with Power Platform admin center → **Manage** → **Inventory**. *Done: the counts are close. Small differences are normal while Microsoft's inventory updates.*
- [ ] **Copilot credits** (preview): run **PPINV - Sync Copilot Credits** once. *Done: Sync history says Succeeded.* **Skipped** means your service account may not read Microsoft's credit reports; the inventory still works.
- [ ] **Connector policies**: run **PPINV - Sync Connector Policies** once, after the 7 types. *Done: Sync history says Succeeded, **Policy by environment** lists every environment, and **Connector catalogue** opens on the connectors in use with their counts.* **Skipped** means your service account may not read them; the inventory still works. An empty **Connector policies** page means your tenant has no advanced connector policy. **Policy changes** stays empty until something changes. **Environment groups** lists the groups you see in the admin center.
- [ ] **Alerts reach you.** In the app: **Admin** → **Settings** → **Alert email**. Also fill in the environment variable **ppinv_AlertEmail**, the backup address. *Done: both addresses are right. An email comes only when a sync needs attention.*

## 6. Microsoft 365 credits add-on (optional)

Steps: [M365-COPILOT-ADDON.md](M365-COPILOT-ADDON.md).

- [ ] **Its own app registration has only the Graph permissions you chose.** Entra → the app → **API permissions**. *Done: one or two `CopilotCostManagement` permissions, and `Reports.Read.All` if you want prompts; type Application, all **Granted**; no User.Read.*
- [ ] **The connection works.** Power Automate → **Connections**. *Done: **PPINV Graph Token** says Connected.*
- [ ] **Both flows are On and worked.** *Done: **Sync history** has a Succeeded row for Microsoft 365 Copilot credits and one for Microsoft 365 Copilot prompts.*
- [ ] **The figure is right.** *Done: **Other Copilot credits** matches Microsoft 365 admin center → **Copilot** → **Cost management**.*
- [ ] **Its secret's expiry date is in your calendar.** The app doesn't remind you of this one. Expires on: ____________

## 7. Business-unit views (optional)

Steps: [ROLE-BASED-ACCESS.md](ROLE-BASED-ACCESS.md).

- [ ] **Each business unit exists**, one level under the root. The environment → **Business units**.
- [ ] **Each business unit has an Entra security group** with the right members. Entra → **Groups**.
- [ ] **Each group has a team in its own business unit.** The environment → **Teams**. *Done: team type Microsoft Entra ID Security Group, with only PPINV App User and PPINV Inventory Reader.*
- [ ] **Environments are mapped.** PP Inventory → **Admin** → **Environment access**. *Done: each team's environments show its business unit under **Who sees it**.*
- [ ] **A sync has run since the mapping.** *Done: the status on **Environment access** is **Applied**.*
- [ ] **A team member sees only their own data.** Sign in as a member in a private window and open the app. *Done: only that business unit's environments are listed, and the overview has only the **Summary** tab, and the menu has no **Connector catalogue** or **People**.*

## 8. After go-live

- [ ] **The secret's expiry date is entered.** In the app: **Admin** → **Settings** → **Secret expiry date**. *Done: after the next environment sync, the overview's **Sync and data checks** tab shows the date and the days left.*
- [ ] **You know what happens if the flow owner leaves.** *Done: a Process licence, or flows owned by the app registration (README, optional C).*
- [ ] **Someone owns the yearly secret renewal** and knows [the steps](SECRETS-AND-MAINTENANCE.md). Name: ____________

## 9. User list and Power BI (optional)

Steps: [USER-LIST.md](USER-LIST.md) and [POWER-BI.md](POWER-BI.md).

- [ ] **The import worked.** *Done: the email says Succeeded, and the number of people matches your file.*
- [ ] **Problem rows are looked at.** *Done: the log in OneDrive → **PPINV User Directory** → **Logs** lists none, or you know why.*
- [ ] **The report shows your data.** Compare its Overview with the app's. *Done: the number of items is the same after a fresh load.*
- [ ] **Departments are filled.** *Done: few items show **Not in user list**.*
- [ ] **It loads every day.** Power BI → the semantic model → **Settings** → **Refresh**. *Done: a daily time is set, with mail on failure.*
- [ ] **Only main admins can open it.** *Done: the workspace and report are shared with nobody else.*

---

By **Vishnuprasad WR** · 🌐 [wrvishnu.com](https://www.wrvishnu.com) · [Blog post about this solution](https://www.wrvishnu.com/power-platform-inventory-dashboard/)
