# Screens

What each menu item shows, what fills it, and where to change it. "List" means a Dataverse view, "item page" a Dataverse form; both are edited by clicking. See [HOW-TO-CHANGE.md](HOW-TO-CHANGE.md).

| Menu | Kind | Table | Filled by | Who sees it |
|---|---|---|---|---|
| **Overview** → Overview | Custom page | Most tables | All flows | Everyone; teams see fewer tabs and only their own data |
| **Overview** → Environments | List + item page | Inventory environment | Sync Environments | Everyone (own data) |
| **Reports** → Monthly report | Custom page | Monthly snapshot, item tables | Monthly Snapshot | Main admins |
| **Reports** → Clean-up | Custom page | Item tables | The type flows | Main admins |
| **Reports** → Ownership | Custom page | Item tables, Person | The type flows, Sync Environments | Main admins |
| **Apps** → Canvas apps, Code apps, Model-driven apps | List + item page | One table per type | The type's own flow | Everyone (own data) |
| **Automation and agents** → Cloud flows, Agent flows, Copilot Studio agents | List + item page | One table per type | The type's own flow | Everyone (own data) |
| **Sites** → Power Pages sites | List + item page | Power Pages site | Sync Power Pages Sites | Everyone (own data) |
| **Copilot** → Copilot usage | Custom page | Credit and prompt tables | The credit and prompt flows | Everyone; teams see only the Copilot Studio credits of their own environments |
| **Copilot** → Copilot Studio credits | List + item page | Copilot credits (monthly). The list by day opens from Copilot usage. | Sync Copilot Credits | Everyone (own data) |
| **Copilot** → Cowork and other credits | List + item page | Other Copilot credits (monthly) | Microsoft 365 Copilot Credits (add-on) | Main admins |
| **Copilot** → Prompts by user | List + item page | Copilot prompts by user (monthly) | Microsoft 365 Copilot Prompts (add-on) | Main admins |
| **Governance** → People | List + item page | Person | Sync Environments | Main admins |
| **Governance** → Trends and data checks | List + item page | Inventory daily summary | Environment and type flows | Main admins |
| **Governance** → Connector policies | List + item page | Advanced connector policy | Sync Connector Policies | Main admins |
| **Governance** → Policy by environment | List + item page | Connector policy by environment | Sync Connector Policies | Main admins |
| **Governance** → Policy changes | List + item page | Policy change | Sync Connector Policies | Main admins |
| **Governance** → Environment groups | List + item page | Environment group | Sync Connector Policies | Main admins |
| **Reference** → Connector catalogue | List + item page | Connector (catalogue) | Sync Environments; counts by Sync Connector Policies | Main admins |
| **Reference** → Sync history | List + item page | Inventory sync run | Every sync flow | Everyone |
| **Admin** → Environment access | Custom page | Environment BU mapping | The page itself; Sync Environments and the type flows apply it | Main admins |
| **Admin** → Settings | Custom page | Inventory setting | The page itself | Main admins |

The **Environment BU mapping** table has no list of its own in the menu: **Environment access** reads and writes it. See [ROLE-BASED-ACCESS.md](../docs/ROLE-BASED-ACCESS.md).

## Tabs of the main item pages

| Page | Tabs |
|---|---|
| Environment | Overview, one tab per item type, Copilot credits, Technical details |
| Cloud flow | Summary, Connectors, Technical details |
| Copilot Studio agent | Summary, Connectors and sharing, Copilot credits, Technical details |
| Person | Person, then one tab per item type |
| Advanced connector policy | Environments, Allowed connectors, Changes, Details |

Every field on these pages is locked (read-only) on purpose.

## The seven custom pages

**Overview**, **Copilot usage**, **Monthly report**, **Clean-up**, **Ownership**, **Environment access** and **Settings** are Power Apps *generative pages*. Their layout is code, not a form, so they can't be changed by dragging and clicking.

What you **can** do without touching them:
- change the data they show, by changing the flows;
- change limits, alerts and time zone on the **Settings** page;
- rename or move their menu item;
- add your own list, chart or dashboard next to them.

To change the page itself: app designer (see [HOW-TO-CHANGE.md](HOW-TO-CHANGE.md#open-the-app-designer)) → select the page → **Code** → **Edit**. The same screen has a chat where you describe the change to Microsoft's AI. Microsoft offers this editor only in [some regions](https://learn.microsoft.com/power-apps/maker/model-driven-apps/generative-pages#frequently-asked-questions). Copy the current code to a file first, and let only one person edit at a time.

| Page | What the code does |
|---|---|
| Overview | Three tabs: **Summary**, **Governance**, **Sync and data checks**. It counts rows itself and opens lists when you click a card or a number. The credits card on **Summary** opens the **Copilot usage** page. Days are counted in the time zone of the person's app settings, like the lists do. |
| Copilot usage | Four tabs: **Summary**, **Copilot Studio credits**, **Cowork and other credits**, **Prompts**. Credits and prompts are never added together. |
| Monthly report | Reads the monthly snapshot, estimates earlier months from creation dates, and makes the Excel files. |
| Clean-up | Reads only items unused for 90+ days and flows that are deactivated or suspended. Counts items without a last-used date separately. |
| Ownership | Reads every item's owner (up to 50,000 per type) and compares it with the People list. |
| Environment access | Adds, changes or removes rows in the Environment BU mapping table, and shows which changes still wait for the sync. |
| Settings | Checks the limits, warns before a shorter period deletes history, and saves the settings row. |

## Lists the Overview opens by name

Clicking a number on the Overview opens a list **with exactly this name**. You can change the columns and the sorting, but keep the name and the filter; otherwise the link or the number is wrong.

- For Canvas apps, Code apps, Model-driven apps, Cloud flows, Agent flows and Copilot Studio agents: every list that starts with the type's name, for example **Cloud flows in inventory** or **Cloud flows unused for 90+ days**.
- Environments: **Environments in inventory**, **Environments by item count**, **Environments created in the last 30 days**.
- Copilot credits: **Copilot credits by agent**, **by environment**, **by day**, **Other Copilot credits by month**, **by user and month**, **by day**, **Copilot prompts by day**. These open from the **Copilot usage** page.
- Governance: **Connectors in use**, **Connectors in use that the policy doesn't allow**, and the People lists that start with **Owners** or **Guest owners**.

Safest: don't rename an existing list. Use **Save As** to make your own.

## Limits built into the app

"Unused" means 90 days and "new" means 30 days. These numbers are in the lists' filters and in the Overview and Monthly report pages, so changing only one of them makes the numbers disagree.

---

By **Vishnuprasad WR** · 🌐 [wrvishnu.com](https://www.wrvishnu.com) · [Blog post about this solution](https://www.wrvishnu.com/power-platform-inventory-dashboard/)
