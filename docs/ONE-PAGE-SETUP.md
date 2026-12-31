# One-page setup guide (`custom-user-list` branch)

Everything you need, in order. All steps are done in the portals: no scripts, PowerShell or CLI. Version **1.5.0.0**.

> **Choose the branch first.** This one takes departments and divisions from your own CSV file. If the departments in Entra are enough, use [`main`](https://github.com/WRVish/coe-power-platform-inventory/tree/main). Switching later isn't supported.
>
> **Tested** as an upgrade in small test environments. A new installation of 1.5.0.0 and a large tenant haven't been tested yet, so start in a test environment.

Do the steps from top to bottom. Skip the steps marked with a part you don't want.

| Prepare | Install | Add the options | Finish |
|---|---|---|---|
| Steps 1 to 6 | Steps 7 to 10 | Steps 11 to 13 | Steps 14 to 16 |

## Step 1. Choose your parts

| Part | Needed? | App registration | Extra connections |
|---|---|---|---|
| **A. Inventory app** | Yes | **Dataverse sync** | Admins V2, Office 365 Users, Dataverse, Outlook |
| **B. User list** (departments, divisions) | For this branch | None | OneDrive for Business |
| **C. Power BI report** | Optional | None | Your sign-in in Power BI |
| **D. Microsoft 365 Copilot add-on** (Cowork credits, prompts) | Optional | **Graph reader** | PPINV Graph Token |

## Step 2. Arrange roles and licences

| To do this | You need |
|---|---|
| Install and set up | **System Administrator** in the inventory environment |
| Change data policies (step 4) | **Power Platform Administrator** for a tenant policy. An environment admin can only manage policies for that environment, and can't loosen a tenant policy |
| Create the service account and app registrations | Rights to create users and app registrations in Entra |
| Assign Global Reader | **Privileged Role Administrator** or **Global Administrator**, once |
| Grant admin consent (part D only) | **Privileged Role Administrator** or **Global Administrator**, once |
| Show names in Microsoft 365 reports (part D, prompts per person only) | **Global Administrator**, once |

| For | Licence |
|---|---|
| The flows | **Power Automate Premium** for the flow owner, or one **Process** licence for a group of up to 25 flows (recommended for large tenants) |
| Everyone who opens the app | **Power Apps Premium**, per app, or pay-as-you-go |
| Publishing and viewing the report | **Power BI Pro** or **Premium Per User** (viewers don't need one on F64 or Premium capacity) |
| Service account and app registrations | None |

## Step 3. Prepare the environment

- [ ] Create or choose an environment **with Dataverse**, where you are System Administrator.
- [ ] Power Platform admin center → the environment → **Settings** → **Product** → **Features** → **Record ownership across business units** → **On**. Required: the flows can't start without it.
- [ ] Part C: **TDS endpoint** on, on the same page.

## Step 4. Allow the connectors in your data policies (DLP)

Do this **before** creating connections or importing. If no data policy applies to the environment, go to step 5.

**All connectors below must be in the same group**, for example **Business**, and none may be Blocked. A flow can't mix Business and Non-business connectors.

| Connector | Part | Address |
|---|---|---|
| Microsoft Dataverse | A, B, D | |
| Power Platform for Admins V2 | A | |
| Office 365 Users | A, D | |
| Office 365 Outlook | A, B | |
| OneDrive for Business | B | |
| **HTTP** | D | `https://graph.microsoft.com` |
| **PPINV Graph Token** (custom connector) | D | `https://login.microsoftonline.com` |

**In the policy that covers the inventory environment** (Power Platform admin center → **Data policies** → the policy → **Edit**):

1. **Prebuilt connectors:** move the connectors in the table to **Business**.
2. **Custom connector** (part D). It depends on the kind of policy:
   - **Tenant policy:** **Custom connectors** page → **Add connector pattern** → `https://login.microsoftonline.com*` → **Business**. Place it **above** the last rule, `*`. The `*` rule can stay **Blocked**. You can add this before the connector is imported.
   - **Environment policy:** the connector is listed by name only after its import (step 12), and only for its owner or people it is shared with. Then move **PPINV Graph Token** to **Business**.
3. **HTTP endpoint filtering**, if you use it: allow `https://graph.microsoft.com/*`.
4. **Save.**

Check these too:

- **Several policies on one environment:** the strictest result wins, so every one of them must allow the connectors.
- **You don't want to loosen a shared policy:** ask the admin to exclude the inventory environment from it and give that environment its own policy. The pattern allows any custom connector that calls the Microsoft sign-in address, so a policy for this one environment is the safest place for it.
- **Advanced connector policies:** also allow the five prebuilt Microsoft connectors at the top of the table there. They don't cover HTTP or custom connectors yet; classic data policies do.

**Not allowed to use HTTP or custom connectors?** Leave out part D. Parts A, B and C use neither.

## Step 5. Create the service account

It reads the inventory.

1. Entra → **Users** → **New user**. A normal user, for example `svc-inventory`.
2. **Assigned roles** → **Global Reader** only.
3. Sign in once at portal.azure.com to set its password and **MFA**. Without MFA the inventory can't be read.

## Step 6. Create the app registrations

Entra → **App registrations** → **New registration** → **Single tenant**, no redirect URI. Use a separate one for each purpose.

| | Dataverse sync (part A) | Graph reader (part D only) |
|---|---|---|
| Suggested name | PPINV-Dataverse-Sync | PPINV-Graph-Reader |
| Purpose | Writes the inventory into Dataverse | Reads Copilot credits and prompt counts |
| **API permissions** | **None.** Remove `User.Read` | Remove `User.Read`, then add the Microsoft Graph **application** permissions below |
| Admin consent | Not needed | **Needed:** **API permissions** → **Grant admin consent**. Every row must show **Granted** |
| Client secret | 12 months or less | 12 months or less |
| Rights in Dataverse | Application user with **PPINV Inventory Sync** (step 8) | None |

| Graph application permission | Gives | Needed? |
|---|---|---|
| `CopilotCostManagement-Reports.Read.All` | Credits for the whole tenant | Yes |
| `CopilotCostManagement-UserData.Read.All` | Credits per person | Optional |
| `Reports.Read.All` | Copilot prompt counts | For prompts |

Note for each one: **client ID**, **tenant ID**, the secret's **Value** (not its Secret ID) and its **expiry date**. Keep secrets only in the connection and your password manager.

## Step 7. Create the connections

Create these **before** importing: Power Automate → the inventory environment → **Connections** → **New connection**. Otherwise the import may use your own account.

| Connection | Sign in as |
|---|---|
| Power Platform for Admins V2 | The service account, with MFA |
| Office 365 Users | The service account |
| Microsoft Dataverse | **Service principal**: client ID, secret and tenant ID of **Dataverse sync** |
| Office 365 Outlook | The mailbox that alerts should come from |
| OneDrive for Business (part B) | The account whose OneDrive will hold the CSV file |

## Step 8. Import the app and give access

1. Power Apps → **Solutions** → **Import solution** → `solution/PPInventoryDashboard_1_5_0_0_managed.zip`. On **Connections**, open **…** on every row and choose the connections from step 7.
2. Power Platform admin center → the environment → **S2S apps** (or **Application users**) → **New app user** → the **Dataverse sync** app → **root** business unit → role **PPINV Inventory Sync** only.
3. **Users** → each main admin → **Manage security roles** → **PPINV App User** and **PPINV Inventory Main Admin**.

## Step 9. Run the first sync

1. Open the solution → **Cloud flows** and check that all **12** are **On**. Turn on any that aren't.
2. Run **PPINV - Sync Environments** and wait for it to finish.
3. Run the seven item flows: Canvas Apps, Code Apps, Model-driven Apps, Cloud Flows, Agent Flows, Agents, Power Pages Sites. Wait for them to finish.
4. Run **PPINV - Sync Connector Policies** and **PPINV - Sync Copilot Credits**.

## Step 10. Enter the settings

Open the **PP Inventory** app → **Admin** → **Settings**: enter the **Alert email** and the **Secret expiry date** (only the date, never the secret).

## Step 11. Load the user list (part B)

1. In that OneDrive, create the folder **`PPINV User Directory`** and in it a folder **`Logs`**.
2. Export the users from your HR system as **`user-directory.csv`** (comma-separated, UTF-8) and put it in the first folder.
   - All **29 columns** must be there with exactly the names in the [sample file](../user-list/user-directory-sample.csv). Any order; extra columns are ignored.
   - `email` must be the person's **Microsoft 365 sign-in name**. Other values can be blank; a blank department or division becomes **Others**.
3. Import `solution/PPInventoryUserDirectory_1_0_0_0_managed.zip` and choose the OneDrive connection.
4. Run **PPINV - Import User Directory**. The result goes to the **Alert email**, and a log to **Logs**.

**New export later?** Replace the file and run the flow again. It adds new people and updates changed ones, matched by email. Nobody is duplicated or deleted. It doesn't run by itself.

## Step 12. Install the Microsoft 365 Copilot add-on (part D)

1. Import `solution/PPInventoryGraphConnector_1_0_0_0_managed.zip` (the custom connector). With an environment data policy, now classify it as in step 4.
2. Create the connection **PPINV Graph Token** with the client ID and secret of **Graph reader**.
3. Import `solution/PPInventoryM365AddOn_1_2_0_0_managed.zip`: choose that connection and enter your **Tenant ID**.
4. Run **PPINV - Microsoft 365 Copilot Credits** and **PPINV - Microsoft 365 Copilot Prompts** once.
5. For prompts **per person**: Microsoft 365 admin center → **Settings** → **Org settings** → **Services** → **Reports** → clear **Conceal user, group, and site names in all reports**. This affects all usage reports.

It uses a Microsoft Graph API in **beta**, which can change. Prompts are counted only for people with a Microsoft 365 Copilot licence.

## Step 13. Set up the Power BI report (part C)

Last, so that the user list, credits and prompts are already there.

1. Download this repository as a ZIP and unzip it to a short path such as `C:\ppinv`.
2. Open `powerbi/PP Inventory.pbip` in **Power BI Desktop** (Windows). Under **Edit parameters**, enter your environment's address without `https://`.
3. Refresh, sign in as a main admin, then **Publish**.
4. In the Power BI service, sign in to the data source and turn on a daily refresh after 22:00 UTC.

**Share it with main admins only:** everyone who can open the report sees all data. Opening these files in Power BI Desktop hasn't been tested yet.

## Step 14. Let teams see their own environments (optional)

Without this step only main admins use the app. Follow [Role-based access](ROLE-BASED-ACCESS.md): business units, Entra groups, teams, then **Admin** → **Environment access** in the app.

## Step 15. Check that it works

- [ ] The app's Overview says **The latest sync of every type succeeded**.
- [ ] The counts are close to Power Platform admin center → **Manage** → **Inventory**.
- [ ] The user list email says **Succeeded**, with the right number of people.
- [ ] Few items in Power BI show **Not in user list**.
- [ ] **Sync history** shows **Succeeded** for both add-on flows.

**A flow is suspended or won't turn on, with a message about a data policy?** Go back to step 4: a connector is blocked, or two are in different groups. After the policy is changed, turn the flow on again.

## Step 16. Keep it running

| What | When | Where |
|---|---|---|
| Dataverse sync secret | Before it expires (the app emails a reminder) | The Dataverse connection, then the date in **Settings** |
| Graph reader secret | Before it expires (**no reminder**: use your calendar) | The PPINV Graph Token connection |
| Service account | After a password or MFA change | Admins V2 and Office 365 Users connections |
| User list | When your HR data changes | Replace the CSV and run the import |
| Upgrades | When you want a new version | Import the new zip, then check that every flow is **On** |

## More detail

[README](../README.md) · [App registrations](APP-REGISTRATIONS.md) · [User list](USER-LIST.md) · [Power BI](POWER-BI.md) · [Copilot add-on](M365-COPILOT-ADDON.md) · [Role-based access](ROLE-BASED-ACCESS.md) · [Secrets and maintenance](SECRETS-AND-MAINTENANCE.md) · [Full checklist](SETUP-CHECKLIST.md) · [Troubleshooting](../README.md#troubleshooting)

---

By **Vishnuprasad WR** · 🌐 [wrvishnu.com](https://www.wrvishnu.com) · [Blog post about this solution](https://www.wrvishnu.com/power-platform-inventory-dashboard/)
