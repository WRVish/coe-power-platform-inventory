# Role-based access: business-unit views

Optional. By default only main admins use the app and see everything. With these steps, each team sees only its own environments and the apps, flows and agents in them. Everything is done in the portals.

The examples use two sample business units, **Finance** and **HR**.

## How access works

There are two levels:

| Level | Who | Sees |
|---|---|---|
| Root business unit (the top one, usually named after the environment's web address) | Main admins | Every environment and item, including unmapped environments |
| One business unit per team (Finance, HR, …) | Team members | Only the environments mapped to their business unit, and the items in them |

- Every inventory row is **owned by a business unit**. The sync sets it from the **Environment BU mapping** table: an environment, and all its items, belong to the business unit it is mapped to. Unmapped environments stay in the root business unit.
- People get access through **Entra security groups**. Each group has a Dataverse **team** in its business unit, and the team holds the roles. To give or remove access, change the group membership. Nothing in Dataverse needs editing.

## The roles

| Role | Given to | Allows |
|---|---|---|
| PPINV App User | Everyone who opens the app | Opening the PP Inventory app (basic platform rights only). It gives no inventory data on its own. |
| PPINV Inventory Reader | Business-unit teams | Reading inventory rows **in the team's own business unit**, plus Copilot credits for the unit's environments and agents, and sync history. No create, edit or delete. |
| PPINV Inventory Main Admin | Main admins | Reading **all** inventory rows, the People, Trends, Connector policies, Policy by environment, Policy changes and Environment groups pages, the connector catalogue with its usage counts and the tenant credit totals (with the add-on also other Copilot credits, per service and per person), the Monthly report, exporting to Excel, changing the app's Settings, and choosing which business unit sees an environment (**Environment access** page: add, change and remove). No create, edit or delete on inventory rows. |
| PPINV Inventory Sync | The app registration only | Creating, updating and assigning inventory rows. It can delete only temporary rows and old history past the retention settings, never inventory rows. Never give it to people. |

Readers and main admins can only read the inventory, so the app shows them no New, Edit or Delete buttons there.

## Set it up

You need to be a System Administrator of the inventory environment and able to create groups in Entra.

1. **Check the feature is on.** Power Platform admin center → the environment → **Settings** → **Product** → **Features** → **Record ownership across business units** must be **On**. (It is a required step before import, so it should be on already.)
2. **Create a business unit per team.** Power Platform admin center → the environment → **Business units** → **New business unit** → name "Finance", parent = the root business unit → **Save**. Repeat for "HR". Keep to two levels.
3. **Create a security group per business unit.** Entra admin center → **Groups** → **New group** → type **Security**, for example "PPINV-BU-Finance" → add the members → **Create**.
4. **Create a team for each group.** Power Platform admin center → the environment → **Teams** → **Create team**:
   - Team name: for example "PPINV Finance readers".
   - Business unit: **Finance**. Administrator: you.
   - Team type: **Microsoft Entra ID Security Group**. Group name: PPINV-BU-Finance. Membership type: **Members and guests**.
   - **Next**. The roles panel opens for the Finance business unit: tick **PPINV App User** and **PPINV Inventory Reader** → **Save** → **Save**.
5. **Give main admins their access.** Either per person (the environment → **Users** → select the person → **Manage security roles** → **PPINV App User** and **PPINV Inventory Main Admin**), or with a group team in the **root** business unit holding those two roles.
6. **Map environments to business units** (main admins). Open the PP Inventory app → **Admin** → **Environment access**:
   - One environment: **Change** in its row. Several: tick them, then **Change access**.
   - Choose the business unit, read the sentence that says who will see what, then **Save**.
   - The status shows **Next sync** until the sync has applied it, then **Applied**.
   - The page lists the environments the sync has found, so run the environment sync once first. It writes the **Environment BU mapping** table.

   ![Environment access page](images/environment-access.jpg)

7. **Apply it.** The next nightly sync moves each mapped environment and then its items. To apply it now: Power Automate → **Solutions** → **PP Inventory Dashboard** → **Objects** → **Cloud flows** → **PPINV - Sync Environments** → **Run**; when it finishes, run the type flows.
8. **Check it.** Open a private browser window, sign in as a member of the group and open the PP Inventory app. The overview should count only that business unit's environments and items.

## Day to day

| Task | What to do |
|---|---|
| Give someone access to a business unit | Add them to that business unit's Entra group. |
| Remove someone's access | Remove them from the group. |
| Move an environment to another business unit | **Admin** → **Environment access** → **Change** on the environment → choose the other business unit → **Save**. The next sync moves it and its items. |
| Stop an environment being visible to a team | **Admin** → **Environment access** → **Change** → **Main admins only** → **Save**. The next sync moves it back to the root business unit. |
| Add a business unit | Steps 2 to 4 and 6 for the new one. |
| Give someone two business units | Add them to both groups. They see both sets. |

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| User sees no environments | The environment isn't mapped, or no sync has run since the mapping changed | Check **Environment access**: it shows **Applied** or **Next sync**. Run the environment sync, then the type flows. |
| "You don't have permission" or a missing-privilege message when opening the app | The user's team lacks **PPINV App User** | Add the role to the team. |
| User sees everything | The user also has **PPINV Inventory Main Admin**, or is a System Administrator | Remove the extra role. System Administrators always see everything. |
| A new group member can't open the app | Dataverse adds people to a group team when they first sign in | Sign out, wait a minute, sign in again. |
| Environment sync is **Failed** after you mapped environments | The sync role lacks the Assign right (solution versions before 1.0.5.0) | Import 1.0.5.0 or later. |
| The mapping form has no Environment ID or Business unit field | Solution version before 1.0.5.0 | Import 1.0.5.0 or later. |

## Limits

- One business unit per environment.
- Changes show after the next sync, not immediately.
- Two levels only: the root and one level below it.
- Turn on auditing (README, optional B) to record who changed the mapping.

---

By **Vishnuprasad WR** · 🌐 [wrvishnu.com](https://www.wrvishnu.com) · [Blog post about this solution](https://www.wrvishnu.com/power-platform-inventory-dashboard/)
