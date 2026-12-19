---
title: "CVE-2026-105519: IIS security updates on Azure App Service for Windows"
author_name: "Igor Titanov"
category: security
toc: true
toc_sticky: true
---

> **Update (11 December 2026):** The IIS security update for **CVE-2026-105519** has been applied across the App Service for Windows platform. Additional front-end protections are in place. **Restart your application to ensure it runs with the updated components.**

Microsoft released an out-of-band security update for Internet Information Services (IIS) to address [CVE-2026-105519](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-105519).

## What the update addresses

CVE-2026-105519 could allow an unauthenticated attacker to bypass certain application access restrictions. Depending on the application's configuration, exploitation could expose sensitive information, allow access to protected functionality, cause a denial of service, or lead to remote code execution.

For affected products, applicable security updates, and technical details, see the [Microsoft Security Update Guide](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-105519).

## What we are doing

For applications using the built-in Windows platform, Azure App Service handles Windows and IIS servicing. Customers do not need to deploy Windows update packages to platform-managed workers.

- **Additional safeguards are active at the platform edge.** Every HTTP request to App Service passes through our front-end infrastructure before reaching an application instance. We have added protections there to help intercept attempts to exploit this vulnerability. We are withholding implementation details for security reasons. These safeguards provide an additional layer of protection; they do not replace the security update.
- **Platform patching is complete.** We have deployed the IIS security update throughout the App Service for Windows platform.
- **A restart may be needed to activate the updated components.** Applications that remained running during patching can retain previously loaded components. Restarting those applications ensures they use the updated components.

## What you should do

**Restart your application** if it was running when the security update was applied:

1. In the Azure portal, open your **App Service** application.
2. Select **Overview > Restart** and confirm.
3. Verify that your application is operating normally after the restart.

Apply the same action to any deployment slots running affected applications. Plan for a brief interruption during restart according to your application's availability requirements.

**Azure CLI alternative:** To restart the production app, run:

```bash
az webapp restart --resource-group "<resource-group-name>" --name "<app-name>"
```

To restart an affected deployment slot, specify its name with `--slot`:

```bash
az webapp restart --resource-group "<resource-group-name>" --name "<app-name>" --slot "<slot-name>"
```

After each restart, verify that the app or deployment slot is operating normally.

For **custom Windows containers**, platform updates do not update components within your container image. Rebuild your container image using a supported Windows base image that includes the latest applicable security updates, update any additional application dependencies as necessary, test, and redeploy.

Microsoft continues to monitor the platform for malicious activity. This post will be updated as additional information becomes available.

## Related security updates

- [CVE-2026-142748: .NET Framework security updates on Azure App Service for Windows]({% post_url 2026-12-08-dotnet-framework-security-update-app-service-windows %})
- [CVE-2026-145705: Windows HTTP.sys security update for Azure App Service]({% post_url 2026-12-18-latest-iis-security-updates-for-azure-app-service-windows %})
