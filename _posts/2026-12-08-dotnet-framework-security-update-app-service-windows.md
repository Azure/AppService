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

## What you should do

1. **Restart apps that use the built-in .NET runtime, then verify the runtime used by your application.** Restart your app in the Azure portal to proactively pick up the updated runtime. Check the running application process rather than relying only on platform rollout completion.
2. **Use a supported .NET release line.** End-of-life runtimes do not receive these fixes. Update and test your app on a supported release line if necessary.
3. **Review pinned runtime settings and application-managed dependencies.** Ensure your runtime configuration permits an updated patch version. Follow the official release notes for affected packages that require updates independently of the shared runtime.
4. **Update self-contained deployments and custom containers yourself.** The platform runtime update does not replace a .NET runtime bundled with your application or inside your custom image. Rebuild with the applicable patched runtime, test, and redeploy. The same applies to other bring-your-own runtime deployments.

### Verify your runtime version

Use existing startup logging or diagnostics to inspect `System.Runtime.InteropServices.RuntimeInformation.FrameworkDescription` from the running application. For example, log the runtime during application startup:

```csharp
Console.WriteLine(
    $"Runtime: {System.Runtime.InteropServices.RuntimeInformation.FrameworkDescription}");
```

Review that output in your application's logs after deployment or the next application startup. Compare it with the patched version for your release line. For scaled-out apps, verify across instances. Avoid exposing runtime diagnostics through an unauthenticated public endpoint.

The configured release line or a runtime reported by a separate console process does not by itself prove which runtime your application process uses. `dotnet --version` reports the SDK version, not the running application's runtime.

For self-contained deployments, inspect the application process and rebuild with a patched runtime; a platform shared-runtime update does not replace your bundled runtime.

## Related updates

- [.NET Brotli security updates on App Service for Windows]({% post_url 2026-10-26-dotnet-brotli-security-update-app-service-windows %}) covers a separate vulnerability affecting modern .NET releases. .NET Framework was not affected by that Brotli issue; .NET Core and .NET 5+ are not affected by this runtime compilation issue.

Thank you for helping us keep your .NET Framework apps on Azure App Service secure.