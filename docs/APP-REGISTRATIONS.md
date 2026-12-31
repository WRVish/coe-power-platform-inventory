# App registrations

The solution uses one app registration. The optional Microsoft 365 credits and prompts add-on uses a second one. Keep them separate: each then has only the rights it needs, and renewing one doesn't affect the other.

| | 1. Dataverse sync | 2. Graph reader (add-on only) |
|---|---|---|
| Suggested name | PPINV-Dataverse-Sync | PPINV-Graph-Reader |
| Needed for | Every install | Only the [Microsoft 365 Copilot credits add-on](M365-COPILOT-ADDON.md) |
| What it does | Writes the inventory into Dataverse | Reads credit usage and prompt counts from Microsoft Graph |
| API permissions | **None** | Up to three read-only application permissions |
| Admin consent | Not needed | **Needed**, once |
| Rights in Dataverse | Application user with only **PPINV Inventory Sync** | None |
| Used by the connection | Microsoft Dataverse (service principal) | **PPINV Graph Token** (custom connector) |
| Expiry reminder in the app | Yes | **No. Put it in your calendar.** |

The inventory itself is **not** read by an app registration. A service account with the **Global Reader** role reads it.

## 1. Dataverse sync

Entra admin center (entra.microsoft.com) → **App registrations**.

1. **New registration** → name it → **Single tenant** → no redirect URI → **Register**.
2. **API permissions** → Microsoft Graph **User.Read** → **…** → **Remove permission**. The list must be empty.
3. **Certificates & secrets** → **New client secret** → 12 months or less → **Add**. Copy the **Value** now (not the Secret ID); it is shown only once. Note the expiry date.
4. **Overview** → copy the **Application (client) ID** and the **Directory (tenant) ID**.
5. Use them in the Dataverse connection: [Before you import](../README.md#before-you-import), step 5.
6. After the import, add the app as an application user: [Install](../README.md#install), step 2.
7. In the app, enter the expiry **date** under **Admin** → **Settings** → **Secret expiry date**.

## 2. Graph reader (add-on only)

1. **New registration** → name it → **Single tenant** → no redirect URI → **Register**.
2. **API permissions** → remove **User.Read**.
3. **Add a permission** → **Microsoft Graph** → **Application permissions** (not Delegated) → tick:

   | Permission | Gives | Needed? |
   |---|---|---|
   | `CopilotCostManagement-Reports.Read.All` | Credits per service, for the whole tenant | Yes |
   | `CopilotCostManagement-UserData.Read.All` | Credits **per person**. Personal data: check your privacy rules first. | Optional |
   | `Reports.Read.All` | Microsoft 365 usage reports, used here for **Copilot prompt counts**. It allows reading all usage reports. | Only for prompts |

4. **Grant admin consent for (your tenant)** → **Yes**. Every row must show a green **Granted**. This usually needs a **Global Administrator** or **Privileged Role Administrator**; if the button is grey, ask one of them.
5. **Certificates & secrets** → **New client secret**, as above. Copy the **Value** and note the expiry date in your calendar.
6. **Overview** → copy the client ID and tenant ID.
7. Continue with [M365-COPILOT-ADDON.md](M365-COPILOT-ADDON.md).

Without the second permission, the tenant totals work and the list per person stays empty.

## Never

- Don't put a secret in a flow, an environment variable, the app's Settings, an email or a document. It belongs in the connection, and in your password manager.
- Don't add other permissions "just in case".
- Don't give the application user another Dataverse role.

---

By **Vishnuprasad WR** · 🌐 [wrvishnu.com](https://www.wrvishnu.com) · [Blog post about this solution](https://www.wrvishnu.com/power-platform-inventory-dashboard/)
