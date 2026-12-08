---
title: ".NET Framework Security Updates on Azure App Service for Windows"
author_name: "Igor Titanov"
category: security
toc: true
toc_sticky: true
---

> **Update (8 December 2026):** Azure App Service has started an **emergency rollout** of the .NET Framework security updates on **App Service for Windows**.

Following Microsoft's .NET Framework security releases on **8 December 2026**, Azure App Service has started rolling out the applicable updates for Windows apps. The fix addresses a remote code execution vulnerability in the ASP.NET runtime compilation pipeline.

## What the .NET Framework update addresses

The official Microsoft advisory describes [CVE-2026-142748, a code injection vulnerability in .NET Framework](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142748). Microsoft rates the issue **Critical**, with a **CVSS 3.1 base score of 9.8**.

An unauthenticated attacker could send a specially crafted request to an affected ASP.NET application that allows runtime compilation. Successful exploitation could execute code with the permissions of the affected web application. **No user interaction is required.**

Applications can be affected when they use the ASP.NET runtime compilation pipeline through:

- ASP.NET applications that allow runtime compilation.
- Third-party applications that use the same compilation pipeline.
- Third-party web development frameworks that use the same compilation pipeline.

**.NET Core and .NET 5+ are not affected** by this issue.

## Patched versions and official update information

See the advisory's [Security Updates table](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142748) for the complete list of affected products, applicable KB articles, update packages, and fixed builds. **There is no single KB or fixed build for every affected configuration.**

## What we are doing

Azure App Service has started an **emergency rollout** of the applicable .NET Framework security updates across App Service for Windows. Rollout starting does not mean that every App Service worker has received the update.

The platform manages the underlying Windows operating system and built-in .NET Framework updates. This rollout does not change your app's configured .NET Framework release line.

For more information, see [OS and runtime patching in Azure App Service](https://learn.microsoft.com/azure/app-service/overview-patch-os-runtime).

### Verify your security update

The configured framework version, such as .NET Framework 4.8, **does not establish the installed security patch level**. `dotnet --version` reports a .NET SDK version and does not verify this .NET Framework fix. An app restart alone is not proof of remediation.

## Related updates

- [.NET Brotli security updates on App Service for Windows]({% post_url 2026-10-26-dotnet-brotli-security-update-app-service-windows %}) covers a separate vulnerability affecting modern .NET releases. .NET Framework was not affected by that Brotli issue; .NET Core and .NET 5+ are not affected by this runtime compilation issue.

Thank you for helping us keep your .NET Framework apps on Azure App Service secure.