# How to change things

Work in your **development environment**, never in the live one ([why](README.md#set-up-a-development-environment)). Then move the change with [RELEASE-AND-TEST.md](RELEASE-AND-TEST.md).

Everything starts from Power Apps (make.powerapps.com) → your environment → **Solutions** → **PP Inventory Dashboard**. Opening items from there keeps your change in the solution.

- [Change a list](#change-a-list)
- [Add a new list](#add-a-new-list)
- [Change an item page](#change-an-item-page)
- [Open the app designer](#open-the-app-designer)
- [Change the menu](#change-the-menu)
- [Show more information about an item (new column)](#show-more-information-about-an-item-new-column)
- [Change when a flow runs](#change-when-a-flow-runs)
- [Change a flow step](#change-a-flow-step)
- [Change who sees what](#change-who-sees-what)
- [Add a table](#add-a-table)
- [Change the alert email's text](#change-the-alert-emails-text)

## Change a list

1. **Tables** → the table, for example **Cloud flow (inventory)** → **Views** → open the list.
2. Add a column by clicking it on the left. Drag headers to reorder, drag their edges to resize, and use **Sort by** and **Edit filters** on the right.
3. **Save and publish**.

Keep the name and filter of [lists the Overview opens](SCREENS.md#lists-the-overview-opens-by-name).

## Add a new list

1. Open a similar list as above → **Save As** → give it a name.
2. Change its columns and filters → **Save and publish**.

It appears in the list picker at the top of that table's page in the app. If it doesn't, open the [app designer](#open-the-app-designer), select the table's **view** page and check which views are included.

## Change an item page

1. **Tables** → the table → **Forms** → open the form of type **Main** with the table's own name, for example **Cloud flow (inventory)**. The forms called **Information** aren't used.
2. Drag columns from the left onto a section, or select a field to move or remove it.
3. For a field you add, select it and tick **Read-only** on the right: the sync overwrites edits.
4. **Save and publish**.

## Open the app designer

**Apps** → **PP Inventory** → **Edit**. The **Pages** list on the left is the menu.

## Change the menu

1. Open the app designer.
2. Under **Navigation**, select an item. Change its title or icon on the right, or use its **…** menu to move or remove it.
3. To add a table, choose **Add page** → **Dataverse table**.
4. **Save and publish**, with the icons at the top right.

These items are hidden from teams: **Monthly report**, **Clean-up**, **Ownership**, **Cowork and other credits**, **Prompts by user**, **Environment access** and **Settings**. After a menu change, sign in as a team member and check that they still are. Even if an item shows, the security roles protect its data.

## Show more information about an item (new column)

A new column stays empty until a flow fills it, so this takes four steps. Example: a new column on cloud flows.

1. **Find the value.** Open a flow in the app → **Technical details** → the source properties. If the value isn't there, Microsoft's inventory doesn't provide it and this method can't add it.
2. **Add the column.** **Tables** → **Cloud flow (inventory)** → **Columns** → **New column**. Choose the type that matches the value.
3. **Fill it.** **Cloud flows** → **PPINV - Sync Cloud Flows** → **Edit** → find the step **Upsert cloudflow** (inside **Try** → **Sync cloudflow** → **Until read cloudflow** → **For each changed cloudflow**). Your new column is in its list of fields. Enter an expression like the ones beside it, with the property's name in place of `yourProperty`:
   ```
   item()?['properties']?['yourProperty']
   ```
   Save and publish the flow.
4. **Show it.** Add the column to a [list](#change-a-list) and the [item page](#change-an-item-page).

Then run **Sync Environments** and the changed flow. Items that haven't changed get the value at the next weekly full refresh, or sooner: [FLOWS.md](FLOWS.md#inside-a-type-flow).

## Change when a flow runs

1. **Cloud flows** → the flow → **Edit** → the first step (**Recurrence** or **Daily**).
2. Change the hours and minutes. Times are UTC. Keep the [order](FLOWS.md#order).
3. **Save draft** → **Publish**.

Leave the start date in the past; with a date less than a day ahead, Power Automate can skip the first run.

**Sync Copilot Credits** starts three times. The step **Is_second_try** holds the two later hours (21 and 02): change them there too, or those starts always sync.

## Change a flow step

1. Open the flow → **Edit** → select the step. The search button on the canvas finds a step by name.
2. Change only what you need. Don't rename steps: later ones refer to them.
3. **Save draft** → **Publish** → **Test** → **Manually**.
4. Look at **Sync history** in the app: the run should say **Succeeded**.

To go back, use **Version history** at the top of the editor.

In **Sync Copilot Credits**, leave **Asynchronous pattern** *off* on **Request_A** and **Request_E** (step → **Settings**). When it's on, the flow loses the report's tracking ID and fails whenever Microsoft needs more than a minute.

## Change who sees what

| To change | Where |
|---|---|
| Which environments a team sees | The app's **Admin** → **Environment access** page: [ROLE-BASED-ACCESS.md](../docs/ROLE-BASED-ACCESS.md) |
| Who is a main admin | Their role: [README, Install](../README.md#install) step 3 |
| What a role may do | **Security roles** → the role → the table's row → set the level → **Save** |

For team roles, choose the level **Business Unit**, never **Organization**: that would show every team's data. Never give **Create**, **Write** or **Delete** on inventory tables to people.

## Add a table

1. **New** → **Table**. Set **Record ownership** to **User or team**, so business-unit security works.
2. Add a **key** on the column that identifies a row, so a flow can update instead of adding duplicates.
3. Give rights: **PPINV Inventory Sync** (create, read, write, append, append to) and read for **PPINV Inventory Main Admin**. For teams, read at **Business Unit** level for **PPINV Inventory Reader**.
4. Create the flow that fills it **inside the solution**, using the existing connection references.
5. Add it to the [menu](#change-the-menu).

The Overview and Monthly report don't show a new table by themselves: they are code.

## Change the alert email's text

**Cloud flows** → **PPINV - Sync Alerts** → **Edit** → the steps **Send alert**, **Send secret alert** and **Send backup alert**. The address comes from **Admin** → **Settings**, not from the flow.

---

By **Vishnuprasad WR** · 🌐 [wrvishnu.com](https://www.wrvishnu.com) · [Blog post about this solution](https://www.wrvishnu.com/power-platform-inventory-dashboard/)
