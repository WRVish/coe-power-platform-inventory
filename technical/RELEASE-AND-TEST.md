# Release and test

How to move a change from your development environment to the live one.

## Release

1. **Publish.** In the solution, choose **Publish all customizations**.
2. **Test** in the development environment with the checklist below.
3. **Export.** **Solutions** → **PP Inventory Dashboard** → **Export solution** → **Next** → enter a **higher version** than the live one → **Managed** → **Export** → **Download**.
4. **Export again as Unmanaged** with the same version, and keep both files. The unmanaged file is your source: it is the only way to rebuild the development environment.
5. **Back up the live environment.** Power Platform admin center → the environment → **Backup & Restore** → **Restore or manage** → **Manual** → **Create a manual backup**. It is kept for 7 days by default.
6. **Import the managed file** into the live environment: **Solutions** → **Import solution**. It detects the upgrade. Keep the connections it shows, after checking none is signed in as you.
7. **Check the flows.** Solution → **Cloud flows**: every PPINV flow must be **On**. An import can leave one off; use **⋮** → **Turn on**.
8. **Reload the app once.** Browsers keep the old look until then.
9. Write down what you changed, with the version number.

If a flow is owned by the app registration, repeat step 3 of [README, optional C](../README.md#c-flows-owned-by-the-app-registration-production-hardening) after the import.

## Going back

- **Settings and mappings:** change them back in the app (**Admin** → **Settings** or **Environment access**).
- **App or flow change:** undo it in the development environment, or start a new one from the previous **unmanaged** file. Export with a **higher** version and import that. Don't try to import a lower version over a higher one.
- **Lost data:** only a backup brings it back. A restore replaces the whole environment, works only while its type is Sandbox, and leaves the solution's flows off and the connections to be set again. Read [Microsoft's restore rules](https://learn.microsoft.com/power-platform/admin/backup-restore-environments) first.

Never delete the solution from the live environment to go back: that deletes all inventory data and history.

## Test checklist

**After every change**
- [ ] All PPINV flows are On.
- [ ] Run **Sync Environments**, then the flow you changed. **Sync history** says **Succeeded**.
- [ ] Run the same flow a second time. The changed count is 0 or very low, and there are no duplicate rows.
- [ ] The Overview opens without an error, and clicking a number opens a list with the same count.

**After changing a list, item page or menu**
- [ ] It looks right as a main admin.
- [ ] It looks right as a team member (sign in with a test account in a private window).

**After changing a role, table or menu item**
- [ ] A team member sees only their own environments and items.
- [ ] A team member has no **People**, **Connector catalogue**, **Reports**, **Cowork and other credits**, **Prompts by user**, **Environment access** or **Settings**.
- [ ] A main admin can't edit or delete an inventory row.

**After changing a flow**
- [ ] The item counts still match the admin center (**Manage** → **Inventory**), apart from small differences.
- [ ] The run history shows no secret or token.

System Administrators see and can do everything, so testing only as one proves nothing about access.

---

By **Vishnuprasad WR** · 🌐 [wrvishnu.com](https://www.wrvishnu.com) · [Blog post about this solution](https://www.wrvishnu.com/power-platform-inventory-dashboard/)
