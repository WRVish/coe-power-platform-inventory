# Secrets and maintenance

What has to be renewed, where, and how to check that it worked.

| What | How often | Where to update it | Reminder |
|---|---|---|---|
| [Dataverse secret](#1-the-dataverse-secret) | Before it expires | Connection **Microsoft Dataverse**, then the date in the app's Settings | The app emails you |
| [Microsoft Graph secret](#2-the-microsoft-graph-secret-add-on-only) (add-on only) | Before it expires | Connection **PPINV Graph Token** | None: use your calendar |
| [Service account](#3-the-service-account) | When its password or MFA changes | Connections **Power Platform for Admins V2** and **Office 365 Users** | None |
| [Alert mailbox](#4-the-alert-mailbox) | When that person's password changes or they leave | Connection **Office 365 Outlook** | None |
| [New version](#5-installing-a-new-version) | When you want it | Solutions → Import | None |

**A changed secret goes into the connection. You never edit the custom connector, the flows or the solution for it.**

## 1. The Dataverse secret

App registration: the one you named, for example, PPINV-Dataverse-Sync. If this secret expires, **every** flow stops.

1. **Create the new one.** Entra admin center → **App registrations** → the app → **Certificates & secrets** → **New client secret**. Copy the **Value**. Leave the old secret in place for now.
2. **Update the connection.** Power Automate → the environment → **Connections** → the Microsoft Dataverse connection for the sync → **⋮** → **Edit** → paste the new secret → **Save**. Client ID and tenant ID stay the same.
3. **Update the date.** App → **Admin** → **Settings** → **Secret expiry date** → **Save**. Only the date, never the secret.
4. **Check it.** Run **PPINV - Sync Environments**. **Sync history** must say **Succeeded**.
5. **Delete the old secret** in Entra. Only after step 4 worked.

## 2. The Microsoft Graph secret (add-on only)

App registration: for example PPINV-Graph-Reader. If it expires, only the Microsoft 365 credits and prompts stop; the inventory carries on.

1. **Create the new one** in Entra, as above, in **this** app registration.
2. **Update the connection.** Power Automate → **Connections** → the **PPINV Graph Token** connection → **⋮** → **Edit** → enter the client ID and the new secret → **Save**.
3. **Check it.** Run **PPINV - Microsoft 365 Copilot Credits** and **PPINV - Microsoft 365 Copilot Prompts**. **Sync history** must say **Succeeded** for both.
4. **Delete the old secret** in Entra, and put the new expiry date in your calendar.

If a connection has no **Edit**, create a new one, then open the solution → **Connection references** → the matching reference → choose the new connection → **Save**. Turn the flows that use it off and on, test, and delete the old connection.

## 3. The service account

It signs in **Power Platform for Admins V2** and **Office 365 Users**. After a password or MFA change these connections can stop working.

1. In the browser window you'll use, sign in to [portal.azure.com](https://portal.azure.com) as the service account and complete MFA.
2. In the same browser: Power Automate → **Connections** → **⋮** on each of the two connections → **Switch account** → the service account.
3. Run **PPINV - Sync Environments** and check **Sync history**.

Signing in without MFA makes the inventory read fail with AADSTS50076.

## 4. The alert mailbox

Power Automate → **Connections** → **⋮** on the Office 365 Outlook connection → **Switch account**. The addresses that **receive** alerts are in the app: **Admin** → **Settings** → **Alert email**. Keep the environment variable **ppinv_AlertEmail** filled in too: it is the backup when the flows can't read the settings.

## 5. Installing a new version

See [Upgrading](../README.md#upgrading). Order when you use the add-on: main solution, then the Graph connector, then the add-on's flows. Afterwards check that every PPINV flow is **On**.

## Yearly routine

- [ ] Both secrets renewed, old ones deleted
- [ ] Service account still has only **Global Reader**
- [ ] Main admins and teams still have the right members
- [ ] The person or licence behind the flows is still valid ([README, optional C](../README.md#c-flows-owned-by-the-app-registration-production-hardening))
- [ ] The backup alert address still exists

---

By **Vishnuprasad WR** · 🌐 [wrvishnu.com](https://www.wrvishnu.com) · [Blog post about this solution](https://www.wrvishnu.com/power-platform-inventory-dashboard/)
