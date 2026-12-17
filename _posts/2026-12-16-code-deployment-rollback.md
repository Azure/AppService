---
title: "Roll back a bad deployment in one click on Azure App Service for Linux"
author_name: "Tulika Chaudharie"
toc: true
---

You push a change, the deployment succeeds, and a few minutes later your app is broken. Maybe a dependency moved, maybe a config file went missing from the package, maybe it's just a bug. Whatever the cause, the first thing you want is your working app back. Debugging can wait.

Did your friends let you deploy straight to production? Tsk, tsk. Next time, try a [staging slot](https://learn.microsoft.com/azure/app-service/deploy-staging-slots) and [swap it into production after testing](https://learn.microsoft.com/azure/app-service/deploy-staging-slots#swap-two-slots). In the meantime, getting back to a previous version can mean finding the old build and redeploying it.

**Rollback** is now in preview on Azure App Service for Linux. App Service keeps a copy of your two previous code deployments, and you can go back to either one in a couple of clicks, straight from Kudu.

## Open Rollback

In Kudu, go to **Configuration > Rollback**. You can also go straight there:

```
https://<app-name>.scm.azurewebsites.net/rollback
```
![The Rollback page in Kudu showing the current deployment and a list of previous deployments]({{ site.baseurl }}/media/2026/12/rollback-kudu.png)

## Roll back a deployment

The page shows your **current deployment** at the top and your **two previous deployments** below it. For each one you get the timestamp, deployment ID, tag, author, status, and message, so you can tell your deployments apart.

To roll back:

1. Select the deployment you want to go back to. Usually that's the last one that worked.
2. Select **Rollback to Selected**.
3. Confirm.

App Service restores that deployment's code to your app and restarts it. 

The rollback shows up as a new entry in your deployment history, with **Rollback** as the author.

## Tag your deployments

When something breaks, you want to find "the last good one" quickly. A timestamp and a deployment ID don't tell you much. A name does.

That's why you can now add a **tag** to a deployment, such as `v1.4` or `before-auth-change`. The tag shows up in the deployment list on the Rollback page.

In Kudu, enter a tag in the **Deployment tag** field when you deploy with Quick Deploy.

From the Azure CLI, use `--deploymentTag` with `az webapp deploy`:

```bash
az webapp deploy \
  --resource-group <resource-group> \
  --name <app-name> \
  --src-path app.zip \
  --deploymentTag v1.4
```

Make sure you're using the latest version of the Azure CLI. For more on deployment tags, see the [Azure CLI 2.90.0 App Service updates](https://azure.github.io/AppService/2026/09/01/azure-cli-2-90-app-service-updates.html#give-deployments-a-friendly-name).

## Code, not config

Rollback restores your **code only**. Your app settings, connection strings, and other configuration stay as they are. 

Most of the time that's what you want. But if the bad release also changed a setting, such as a new environment variable or a renamed connection string, rolling back the code won't undo it. You'll need to change that setting back yourself.

## Not a replacement for Backup and Restore

Rollback is a quick undo for your two most recent deployments. It isn't a backup.

**Backup and Restore** captures your app's content, its configuration, and optionally a connected database, and keeps those backups for much longer. If you need to recover from data loss, restore an app to a point in time, or keep copies for compliance, keep using Backup and Restore.

Use Rollback when a deployment just went wrong and you want your working code back fast.

## Catch problems before production with slots

The best rollback is the one you never need. We still recommend using **deployment slots** for testing and staging. Deploy to a staging slot, check that everything works, then swap into production. If a problem gets past that, Rollback is your safety net.

## Good to know

- **Two previous deployments.** You can roll back to either of your two previous deployments. When you deploy again, the oldest copy is removed.
- **Storage.** The saved deployments live in your app's storage. We monitor their size to make sure your app stays within the App Service storage limits.

## Try it out

Rollback is available in preview on Azure App Service for Linux. Open Kudu on one of your apps, deploy a couple of versions, and try rolling back between them. It's worth knowing how it works before you need it at 2 AM.

