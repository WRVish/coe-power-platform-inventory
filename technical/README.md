# Technical guide

For the person who maintains or changes the app. Installing it? Use the [main README](../README.md) instead.

Almost everything can be changed **by clicking in the portals**. No scripts, code or AI tools are needed, with one exception: the seven custom pages (**Overview**, **Copilot usage**, **Monthly report**, **Clean-up**, **Ownership**, **Environment access**, **Settings**) are code. See [SCREENS.md](SCREENS.md#the-seven-custom-pages).

| I want to… | Read |
|---|---|
| know what is in the solution | [COMPONENTS.md](COMPONENTS.md) |
| know what a screen does, what fills it and where to edit it | [SCREENS.md](SCREENS.md) |
| know what a flow does and what depends on it | [FLOWS.md](FLOWS.md) |
| change something, click by click | [HOW-TO-CHANGE.md](HOW-TO-CHANGE.md) |
| move my change to the live environment and test it | [RELEASE-AND-TEST.md](RELEASE-AND-TEST.md) |
| fix a problem | [TROUBLESHOOTING.md](TROUBLESHOOTING.md) |
| renew a secret or a sign-in | [SECRETS-AND-MAINTENANCE.md](../docs/SECRETS-AND-MAINTENANCE.md) |

## Set up a development environment

Don't change the live app directly. Changes made on top of a managed solution stay on top, so they can hide what a later upgrade brings.

1. Create a separate environment with Dataverse and prepare it like a normal install: [Before you import](../README.md#before-you-import), steps 1 to 5.
2. Import the **unmanaged** file, `solution/PPInventoryDashboard_<version>.zip` (without `_managed`).
3. Do [Install](../README.md#install) steps 2 to 5, so you have real data to test with.
4. Make changes inside the solution: Power Apps → **Solutions** → **PP Inventory Dashboard**.

For the optional Microsoft 365 add-on, import its two unmanaged files the same way: the connector first, then the flows.

Your changes aren't part of this repository's next version. Keep a list of them, so you can repeat them after you take a newer version.

## Rules that keep it working

| Don't | Why |
|---|---|
| Rename a table's or column's **Name** (`ppinv_…`) or delete one | Flows, lists and pages use that name. The **Display name** is safe to change. |
| Change or delete a table's **key** | The flows find an existing row by it. Without it they create duplicates or fail. |
| Rename a list (view) that the Overview opens | The Overview opens lists **by their name**. See [SCREENS.md](SCREENS.md#lists-the-overview-opens-by-name). |
| Rename a flow, or a step in a flow | Later steps refer to earlier ones by name, and people look for flows by name. |
| Change the order of the flows' start times | Each flow needs the one before it. See [FLOWS.md](FLOWS.md#order). |
| Give people the **PPINV Inventory Sync** role, or give that role delete rights on inventory tables | It is for the app registration only. The design never deletes inventory rows. |
| Edit inventory rows by hand | The next sync overwrites them. |
| Put a secret, password, tenant ID or email address in a flow step | Use a connection, a setting or an environment variable. |

---

By **Vishnuprasad WR** · 🌐 [wrvishnu.com](https://www.wrvishnu.com) · [Blog post about this solution](https://www.wrvishnu.com/power-platform-inventory-dashboard/)
