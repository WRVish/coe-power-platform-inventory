# User list: departments and divisions from your own file

Loads your company's user list from a CSV file into Dataverse. The [Power BI report](POWER-BI.md) uses it to show apps, flows, agents, credits and prompts by **department, division and entity**.

Optional. The app works without it. Entra isn't used for these fields: they come only from your file.

> Tested in one environment with 20,000 made-up people. Installing this package in another environment, and a real company file, haven't been tested yet.

## What you need

- PP Inventory Dashboard **1.5.0.0** or later, installed and working. The table for the people comes with it.
- A OneDrive for Business folder. The flow reads the file from the OneDrive of the account that signs in the connection.
- The licence that covers the other flows must cover this one too (it writes to Dataverse).

This is personal data: check your privacy rules first. Only main admins can read the table.

## The file

A CSV file, comma-separated, UTF-8, named **`user-directory.csv`**. Start from the [sample file](../user-list/user-directory-sample.csv) (made-up people).

- **All 29 columns below must be there, with exactly these names.** Values can be blank, except `email`.
- The order doesn't matter. Extra columns are ignored.
- **`email` decides who is who.** It must be the person's **sign-in name** (user principal name) in Microsoft 365; otherwise their apps and flows show as **Not in user list**.
- A blank `department` or `division` becomes **Others**.
- Values that contain a comma need quotation marks: `"Sales, Asia"`.

```text
id, lan_id, user_domain, user_id, display_name, email, rank, department, division, manager_domain, manager_lan_id, office_location, active, cost_center, entity, ismanager, employee_short_name, preferred_name, business_unit, business_function, business_unit_desc, business_function_desc, job_name, department_hcm, second_department, primary_country, primary_post_code, primary_manager_emp_id, primary_manager_name
```

## Install

1. **OneDrive:** create the folder **`PPINV User Directory`** at the top level, and in it a folder **`Logs`**. Put `user-directory.csv` in the first one.
2. **Connection:** Power Automate → the inventory environment → **Connections** → **New connection** → **OneDrive for Business** → sign in with the account that owns that OneDrive.
3. **Import:** Power Apps → the inventory environment → **Solutions** → **Import solution** → `solution/PPInventoryUserDirectory_1_0_0_0_managed.zip` → **Next**. On **Connections**, choose the connection from step 2 → **Import**.
4. **Run it:** **Solutions** → **PP Inventory User Directory** → **Cloud flows** → **PPINV - Import User Directory**: check that it is **On**, then **Run**. Leave the file name empty to use `user-directory.csv`.
5. **Check it:** you get an email with the numbers (to the **Alert email** in the app's Settings), and a log file appears in **Logs**.

The first 20,000 people took about 6 minutes. A later file with a few hundred changes took about a minute.

## What each run does

| In the file | In Dataverse |
|---|---|
| New email | Added |
| Known email, something changed | Updated |
| Known email, nothing changed | Left alone |
| Same email more than once, no valid email, or a row with the wrong number of columns | Not saved; listed in the log and the email |
| A required column is missing or there twice | The run stops before saving anything and names the column |
| Someone is no longer in the file | **Kept.** Nobody is ever deleted; the log says how many |

After saving, the flow counts the people again and compares. Running the same file twice changes nothing.

It runs only when you start it. To run it on a schedule, change its trigger in your own copy.

## Problems

| Symptom | Fix |
|---|---|
| The email or log says "Missing columns" | Compare the first line of your file with the list above |
| No email | Set **Alert email** in the app: **Admin** → **Settings** |
| The file isn't found | Check the folder and file name, and that the connection uses the right OneDrive |
| People have no department in the report | Their `email` differs from their sign-in name, or Power BI hasn't loaded since the import |

## Remove it

**Solutions** → delete **PP Inventory User Directory**, then the OneDrive connection. People already loaded stay in the table **Directory user**; a System Administrator can delete them there.

---

By **Vishnuprasad WR** · 🌐 [wrvishnu.com](https://www.wrvishnu.com) · [Blog post about this solution](https://www.wrvishnu.com/power-platform-inventory-dashboard/)
