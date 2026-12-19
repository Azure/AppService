---
title: "CVE-2026-142748: .NET Framework security updates on Azure App Service for Windows"
author_name: "Igor Titanov, Byron Tardif"
category: security
toc: true
toc_sticky: true
---

> **Update (14 December 2026):** The rollout of the .NET Framework security updates on **Azure App Service for Windows is complete**.

> **Update (10 December 2026):** Azure App Service continues to advance deployment of the security updates across the platform. Deployment timing may vary by environment. Customers can review the [runtime verification guidance](#verify-your-runtime-version) below to assess their application's update status. App Service Environment customers can initiate an available upgrade using the [steps in this post](#upgrade-your-app-service-environment). Microsoft has protections in place for the App Service platform and is actively monitoring for malicious activity while the update completes. For security reasons we don't describe them in detail. They add to, but don't replace, the update and the steps you can take to limit exposure.

> **Update (8 December 2026):** Microsoft released security updates for .NET Framework on 8 December 2026 to address a critical remote code execution vulnerability affecting certain ASP.NET applications. Azure App Service is taking appropriate steps. We are continuing to monitor our services and infrastructure closely. If we discover any issue that requires customer communication, we will communicate through standard channels**.

## What the .NET Framework update addresses

The official Microsoft advisory describes [CVE-2026-142748, a code injection vulnerability in .NET Framework](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142748). Microsoft rates the issue **Critical**, with a **CVSS 3.1 base score of 9.8**.

An unauthenticated attacker could exploit the vulnerability by sending a specially crafted request to an affected ASP.NET application that uses runtime compilation. Successful exploitation could allow the attacker to execute code with the permissions of the affected application.

Applications potentially affected include:

- ASP.NET applications that enable runtime compilation.
- Applications and third-party frameworks that use the ASP.NET runtime compilation pipeline.

**.NET Core, .NET 5+ and App Service Linux are not affected** by this issue.

## What we are doing

- App Service is expediting rollout of this patch to the Windows platform to ensure that all affected applications receive the necessary security updates promptly.
- We are closely monitoring the deployment and will update this blog with any relevant information as it becomes available.

## What you should do

Azure App Service manages Windows and .NET Framework security updates for applications running on the built-in App Service for Windows platform.
We recommend that customers take the following steps:

1. **Review your application's exposure.** Determine whether your application uses ASP.NET runtime compilation or third-party components that rely on the affected compilation pipeline.
2. **Use a supported .NET Framework version.** Ensure your application targets a supported .NET Framework version and review the official Microsoft security advisory for affected versions and applicable updates.
3. **Review application-managed components.** If your application uses third-party frameworks or components that rely on ASP.NET runtime compilation, check whether their maintainers have published additional security guidance or updates.
4. **Update customer-managed environments.** If you deploy applications using custom Windows containers, ensure your container images include the applicable Windows and .NET Framework security updates. Rebuild, test, and redeploy updated images as appropriate.

### Upgrade your App Service Environment

For **App Service Environment**, you can initiate an upgrade when one is available:

1. In the Azure portal, open your **App Service Environment** resource.
2. Select **Settings > Configuration**.
3. Under **Upgrade preference**, select **Upgrade now**.
4. Confirm by selecting **Start upgrade**.

Using Azure CLI: `az appservice ase upgrade --name "my-ase" --resource-group "my-resource-group"`

Plan for application restarts during maintenance. For details, see [Apply upgrade to App Service Environment](https://learn.microsoft.com/en-us/azure/app-service/environment/how-to-upgrade-preference?tabs=azure-portal#apply-upgrade-to-app-service-environment).

### Verify your runtime version

You can verify whether the patch is installed by checking the file properties of `System.Web.dll` in the .NET Framework directories. Navigate to PowerShell console in Kudu for you application and run the following command:

- For X64bit apps: `(Get-Item -LiteralPath "$env:windir\Microsoft.NET\Framework64\v4.0.30319\System.Web.dll").VersionInfo.FileVersion`

- For X86bit apps: `(Get-Item -LiteralPath "$env:windir\Microsoft.NET\Framework\v4.0.30319\System.Web.dll").VersionInfo.FileVersion`

The returned `Version` indicates installed version. If you see 4.8.9366.0 or higher, then the VM is patched

## Related security updates

- [CVE-2026-105519: IIS security updates on Azure App Service for Windows]({% post_url 2026-12-11-iis-security-update-app-service-windows %})
- [CVE-2026-145705: Windows HTTP.sys security update for Azure App Service]({% post_url 2026-12-18-latest-iis-security-updates-for-azure-app-service-windows %})

Thank you for helping us keep your .NET Framework apps on Azure App Service secure.