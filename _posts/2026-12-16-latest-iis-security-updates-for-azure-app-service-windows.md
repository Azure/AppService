---
title: "CVE-2026-105519: IIS security updates for Azure App Service Windows"
author_name: "Fawad Khan, Jeff Martinez, and Byron Tardif"
category: security
toc: true
toc_sticky: true
---


**Update (16 December 2026):** Azure App Service for Windows is **fully patched** for the IIS security fixes in the December 2026 Windows update, including the out-of-band update. **Restart your apps** so they run with the updated components.

Microsoft released the December 2026 Windows security update and an out-of-band update for Internet Information Services (IIS). App Service for Windows now includes both.

## What the update addresses

The update includes all IIS fixes from the December 2026 Windows update and the out-of-band update ([KB5143584](https://support.microsoft.com/servicing/os/windows-server/2026/12/kb5143584-windows-server-2022-security-update)).

It specifically fixes [CVE-2026-105519](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-105519), an IIS remote code execution vulnerability rated **Critical**.

An attacker who is not signed in could send a crafted network request to an affected IIS application. Depending on the app's setup, this could bypass access restrictions, expose sensitive information, give access to protected functions, cause a denial of service, or allow remote code execution. The app must use ASP.NET Forms authentication or URL-based authorization to be affected.

For affected products and technical details, see the [Microsoft Security Update Guide](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-105519).

## What we are doing

For applications using the built-in Windows platform, Azure App Service handles Windows and IIS servicing. Customers do not need to deploy Windows update packages to platform-managed workers.

- **Platform patching is complete.** We have deployed the December 2026 Windows security update and the out-of-band IIS update throughout the App Service for Windows platform, including the fix for CVE-2026-105519.
- **A restart may be needed to activate the updated components.** Applications that remained running during patching can retain previously loaded components. Restarting those applications ensures they use the updated components.

## What you should do

Azure App Service manages Windows and IIS security updates for applications running on the built-in App Service for Windows platform.

**Restart your apps.** We recommend restarting apps that were running during patching so they use the updated components.

1. In the Azure portal, open your **App Service** app.
2. Select **Overview > Restart** and confirm.
3. Check that your app works as expected.

Do the same for any deployment slots. Plan for a short interruption during restart.

**Azure CLI:**

```bash
az webapp restart --resource-group "<resource-group-name>" --name "<app-name>"
```

For a deployment slot, add `--slot`:

```bash
az webapp restart --resource-group "<resource-group-name>" --name "<app-name>" --slot "<slot-name>"
```

For **custom Windows containers**, platform updates do not update components within your container image, and restarting your app alone does not apply the update. Rebuild your container image using a supported Windows base image that includes the latest applicable security updates, update any additional application dependencies as necessary, test, and redeploy.

**App Service Environment:** The guidance above, including restarting your apps, also applies to apps in an App Service Environment.

### Verify your OS version

For apps on the built-in Windows platform, you can verify whether the update is installed by checking the OS version.

In Kudu, open the **PowerShell console** for your app and run:

```powershell
Get-ItemProperty "HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion" | Select-Object LCUVer
```

If the `LCUVer` value is **10.0.20348.6019** or higher, the update is installed. Restart your app if you haven't already, so it uses the updated components.

## Related updates

- [CVE-2026-142748: .NET Framework security updates on Azure App Service for Windows]({% post_url 2026-12-08-dotnet-framework-security-update-app-service-windows %})
- [CVE-2026-105519: IIS security updates on Azure App Service for Windows]({% post_url 2026-12-11-iis-security-update-app-service-windows %})

Thank you for helping us keep your apps on Azure App Service secure.
