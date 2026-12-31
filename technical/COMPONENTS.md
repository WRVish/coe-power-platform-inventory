# Components

What is in the solution **PP Inventory Dashboard** (publisher **PPInventory**, prefix `ppinv`). To see it: Power Apps → **Solutions** → **PP Inventory Dashboard** → **Objects**.

## Tables

| Table (display name) | Name | Filled by | Holds |
|---|---|---|---|
| Inventory environment | `ppinv_environment` | Sync Environments | One row per environment, with item counts |
| Canvas app (inventory) | `ppinv_canvasapp` | Sync Canvas Apps | One row per canvas app |
| Code app (inventory) | `ppinv_codeapp` | Sync Code Apps | One row per code app |
| Model-driven app (inventory) | `ppinv_modeldrivenapp` | Sync Model-driven Apps | One row per model-driven app |
| Cloud flow (inventory) | `ppinv_cloudflow` | Sync Cloud Flows | One row per cloud flow |
| Agent flow (inventory) | `ppinv_agentflow` | Sync Agent Flows | One row per agent flow |
| Copilot Studio agent (inventory) | `ppinv_agent` | Sync Agents | One row per agent |
| Power Pages site (inventory) | `ppinv_pagessite` | Sync Power Pages Sites | One row per site |
| Connector (catalogue) | `ppinv_connector` | Sync Environments; usage counts by Sync Connector Policies | Connectors with tier and usage |
| Person (inventory) | `ppinv_principal` | Sync Environments; names also by the add-on | Owners and creators, account status, manager |
| Environment BU mapping | `ppinv_envbumap` | The **Environment access** page (main admins) | Which business unit an environment belongs to |
| Advanced connector policy | `ppinv_acpolicy` | Sync Connector Policies | One row per policy |
| Connector policy by environment | `ppinv_connectorpolicy` | Sync Connector Policies | The policy of each environment |
| Policy change | `ppinv_policychange` | Sync Connector Policies | What changed on a policy |
| Environment group | `ppinv_envgroup` | Sync Connector Policies | Groups and their rules |
| Copilot credit staging | `ppinv_creditstaging` | Sync Copilot Credits | Temporary rows, emptied by the flow |
| Copilot credits (daily) | `ppinv_creditdaily` | Sync Copilot Credits | Copilot Studio credits per day |
| Copilot credits (monthly) | `ppinv_creditmonthly` | Sync Copilot Credits | Copilot Studio credits per month |
| Microsoft 365 Copilot credit | `ppinv_m365credit` | The optional add-on | Cowork and other services, per service and per person. Empty without the add-on. |
| Other Copilot credits (monthly) | `ppinv_m365creditmonth` | Microsoft 365 Copilot Credits (add-on) | Monthly totals per service and per person, worked out from the daily rows |
| Copilot prompts (daily) | `ppinv_copilotday` | Microsoft 365 Copilot Prompts (add-on) | Whole tenant: prompts and active people per day |
| Copilot prompts by user (monthly) | `ppinv_copilotuser` | Microsoft 365 Copilot Prompts (add-on) | One row per person per month |
| Directory user | `ppinv_directoryuser` | Import User Directory (optional) | People from your own CSV file. Key: email. |
| Inventory daily summary | `ppinv_dailysummary` | The environment and type flows | Count, new and not found, per day and type |
| Monthly snapshot | `ppinv_monthlysnapshot` | Monthly Snapshot | Figures per month, environment and type |
| Inventory setting | `ppinv_setting` | Created by Sync Environments, changed on the **Settings** page | One row with all settings |
| Inventory sync run | `ppinv_syncrun` | Every sync flow | One row per run |

Each item table has a column **Source properties** (`ppinv_properties`) with everything Microsoft returned for the item. Look there first when you want to show something new.

## Security roles

| Role | For | Rights |
|---|---|---|
| PPINV App User | Everyone who opens the app | Opens the app, no inventory data |
| PPINV Inventory Reader | Business-unit teams | Reads its own business unit's environments, items and Copilot Studio credits, and the sync history |
| PPINV Inventory Main Admin | Main admins | Reads everything; changes settings and the mapping |
| PPINV Inventory Sync | The sync app registration only | Creates and updates inventory rows. Deletes only temporary rows and old history. |

Setup and access rules: [ROLE-BASED-ACCESS.md](../docs/ROLE-BASED-ACCESS.md).

## Connectors and connection references

| Connector | Type | Connection reference | Signed in as | Used by |
|---|---|---|---|---|
| Power Platform for Admins V2 | Standard | `ppinv_inventoryadminsv2` | Service account (Global Reader) | All flows that read Microsoft's inventory, credits and policies |
| Office 365 Users | Standard | `ppinv_inventoryusers` | Service account | Sync Environments, the add-on |
| Microsoft Dataverse | Standard | `ppinv_inventorydataverse` | App registration for the sync (**has a secret**) | Every flow |
| Office 365 Outlook | Standard | `ppinv_inventoryalerts` | The sender's mailbox | Sync Alerts, Import User Directory |
| **PPINV Graph Token** | **Custom**, add-on only | `ppinv_inventorygraphtoken` | App registration for Microsoft Graph (**has a secret**) | Microsoft 365 Copilot Credits and Prompts |
| OneDrive for Business | Standard, user list only | `ppinv_userdirectoryonedrive` | The account that owns the OneDrive folder | Import User Directory |

**PPINV Graph Token** is the only custom connector. It has one action, **Get token**, which asks `login.microsoftonline.com` for a Microsoft Graph application token. The client ID and secret are in the connection.

## Settings and environment variables

Settings are changed in the app (**Admin** → **Settings**); every setting with its default and limits is in the [README](../README.md#settings). Environment variables only give the first values:

| Name | Used for |
|---|---|
| `ppinv_AlertEmail` | First alert address; stays the backup address when the flows can't read the settings |
| `ppinv_DisplayTimeZone`, `ppinv_MissingThresholdPercent`, `ppinv_FullRefreshDay`, `ppinv_SecretExpiryDate` | First values of the matching settings |
| `ppinv_PageSize` | Items per read. For testing. |
| `ppinv_TenantId` (add-on) | Tenant that the Graph token is for |

## Other parts

| Part | What it is |
|---|---|
| App **PP Inventory** and its site map | The app and its menu |
| **UX Agent Project** (7) and **UX Agent Project File** (28) | The seven custom pages. Don't edit them here; see [SCREENS.md](SCREENS.md#the-seven-custom-pages). |
| Web resources `ppinv_/icons/…` | Menu icons (SVG) |
| Web resource `ppinv_/connectorusage.html` | The **Where it is used** list on a connector's page |
| Web resource `ppinv_/propertiesviewer.html` | The readable view of an item's source properties |

## The optional solutions

Installed only if you want them: [M365-COPILOT-ADDON.md](../docs/M365-COPILOT-ADDON.md) and [USER-LIST.md](../docs/USER-LIST.md). The [Power BI report](../docs/POWER-BI.md) isn't in a solution.

| Solution | Contains |
|---|---|
| PP Inventory - Graph connector (optional) | The custom connector |
| PP Inventory - Microsoft 365 Copilot credits (optional) | The two flows, their connection reference and the tenant ID variable |
| PP Inventory User Directory | The import flow and its OneDrive connection reference. The table is in the main solution. |

---

By **Vishnuprasad WR** · 🌐 [wrvishnu.com](https://www.wrvishnu.com) · [Blog post about this solution](https://www.wrvishnu.com/power-platform-inventory-dashboard/)
