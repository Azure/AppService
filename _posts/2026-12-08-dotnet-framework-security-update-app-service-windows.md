---
title: ".NET Framework Security Updates on Azure App Service for Windows"
author_name: "Igor Titanov"
category: security
toc: true
toc_sticky: true
---

> **Update (8 December 2026):** Microsoft released security updates for .NET Framework on 8 December 2026 to address a critical remote code execution vulnerability affecting certain ASP.NET applications. Azure App Service is taking appropriate steps. We are continuing to monitor our services and infrastructure closely. If we discover any issue that requires customer communication, we will communicate through standard channels**.

## What the .NET Framework update addresses

The official Microsoft advisory describes [CVE-2026-142748, a code injection vulnerability in .NET Framework](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142748). Microsoft rates the issue **Critical**, with a **CVSS 3.1 base score of 9.8**.

An unauthenticated attacker could exploit the vulnerability by sending a specially crafted request to an affected ASP.NET application that uses runtime compilation. Successful exploitation could allow the attacker to execute code with the permissions of the affected application.

Applications potentially affected include:

- ASP.NET applications that enable runtime compilation.
- Applications and third-party frameworks that use the ASP.NET runtime compilation pipeline.

**.NET Core, .NET 5+ and App Service Linux are not affected** by this issue.

## Patched versions and official update information

See the advisory's [Security Updates table](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142748) for the complete list of affected products, applicable KB articles, update packages, and fixed builds. **There is no single KB or fixed build for every affected configuration.**

## What you should do

Azure App Service manages Windows and .NET Framework security updates for applications running on the built-in App Service for Windows platform.
We recommend that customers take the following steps:
1. **Review your application's exposure.** Determine whether your application uses ASP.NET runtime compilation or third-party components that rely on the affected compilation pipeline.
2. **Use a supported .NET Framework version.** Ensure your application targets a supported .NET Framework version and review the official Microsoft security advisory for affected versions and applicable updates.
3. **Review application-managed components.** If your application uses third-party frameworks or components that rely on ASP.NET runtime compilation, check whether their maintainers have published additional security guidance or updates.
4. **Update customer-managed environments.** If you deploy applications using custom Windows containers, ensure your container images include the applicable Windows and .NET Framework security updates. Rebuild, test, and redeploy updated images as appropriate.

### Verify your runtime version

To review your application's .NET Framework configuration:
1. Open your App Service application in the Azure portal.
2. Navigate to Configuration and review the configured .NET Framework version.
3. Confirm that your application uses a supported .NET Framework version.
4. Review the Microsoft security advisory for the affected products and applicable security updates.

For custom Windows containers, review the installed updates in your container image against the applicable security advisory.

## Related updates

- [.NET Brotli security updates on App Service for Windows]({% post_url 2026-10-26-dotnet-brotli-security-update-app-service-windows %}) covers a separate vulnerability affecting modern .NET releases. .NET Framework was not affected by that Brotli issue; .NET Core and .NET 5+ are not affected by this runtime compilation issue.

Thank you for helping us keep your .NET Framework apps on Azure App Service secure.