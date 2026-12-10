---
title: "Azure App Service Community Standup: Ignite 2026 Recap"
author_name: "Byron Tardif, Andrew Westgarth, and Jordan Selig"
tags:
  - deployment
  - security
  - resiliency
---

Getting an app online is one job; keeping it secure and available is another. In the December [Azure App Service Community Standup: Azure App Service Ignite 2026 Recap](https://www.youtube.com/watch?v=VSzszTz3A38), the team showed how App Service can take on more of both, from hosting a component for end-to-end testing to managing platform updates and regional replicas.

The session covered:

- Introducing App Service Builder: [App Service Builder](https://builder.appservice.azure.com/)
- TLS 1.3 and [hybrid post-quantum TLS support on Azure App Service](https://azure.github.io/AppService/2026/11/09/post-quantum-tls-app-service-azure-functions.html).
- More from Ignite: modernizing Windows Server apps with [BRK449](https://ignite.microsoft.com/en-US/sessions/BRK449), **Geo-redundancy (public preview)**, Linux developer experience improvements, and the refreshed portal.

## Watch the Session

[![Watch Azure App Service Community Standup: Azure App Service Ignite 2026 Recap](https://img.youtube.com/vi/VSzszTz3A38/maxresdefault.jpg)](https://www.youtube.com/watch?v=VSzszTz3A38)

[Watch on YouTube](https://www.youtube.com/watch?v=VSzszTz3A38)

## Introducing App Service Builder

[App Service Builder](https://builder.appservice.azure.com/) is a new way to build and host apps on Azure. You describe your app in a `builder.yaml` manifest that defines its components, runtime, build, and startup behavior. Builder then builds a version from a connected GitHub repository or ZIP archive, deploys it, and serves the running app at an HTTPS URL. Builder's documentation and optional agent skill can help an AI coding agent prepare the manifest, but the same source-defined workflow works without one.

Microsoft MVP Ko Ko demonstrated the workflow with his conference project. He used Builder's documentation and optional agent skill to prepare a `builder.yaml` manifest, then built and deployed one component while keeping the rest of his setup local. His experience showed how Builder can take a project from source to a hosted endpoint within minutes and allow for rapid iterative development and e2e validation for agentic workflows.

Builder is a separate option alongside existing App Service experiences, not a migration requirement. The public preview is open to all Azure subscribers for development and test workloads. It supports static sites, web apps, and HTTP APIs within the documented preview limits.

## TLS 1.3 and hybrid post-quantum TLS support

App Service is strengthening TLS on both parts of the request path. For connections from clients to the App Service front end, [hybrid post-quantum TLS key exchange](https://azure.github.io/AppService/2026/11/09/post-quantum-tls-app-service-azure-functions.html) has completed its rollout to Windows and Linux web apps in public Azure. For traffic from the front end to the workers running your app, [end-to-end TLS is now available on Basic and Standard plans](https://azure.github.io/AppService/2026/12/02/app-service-end-to-end-tls-basic-tier.html), as well as Premium and Isolated. The front-end-to-worker connection negotiates TLS independently, so hybrid key exchange does not extend to it.

The TLS 1.3 group `X25519MLKEM768` combines classical X25519 with post-quantum ML-KEM-768, helping protect traffic against harvest-now, decrypt-later threats. It is a key exchange group, not a cipher suite. Compatible TLS 1.3 clients negotiate it automatically, and you do not need to redeploy your app or replace its certificate. Customers who [apply App Service Environment v3 upgrades manually](https://learn.microsoft.com/azure/app-service/environment/how-to-upgrade-preference) should check for pending platform updates.

In the demo, Byron used a .NET 11 probe app running on Linux to identify the app that answered an HTTPS request. He then used OpenSSL to offer only `X25519MLKEM768`. The client reported a successful TLS 1.3 handshake with that group, confirming that the App Service front end serving this connection supported hybrid key exchange. Offering only the hybrid group is a test: it deliberately prevents the classical fallback that normal clients can use.

This is the value of running on a managed platform. Adopting post-quantum cryptography, updating TLS stacks, and patching operating systems and language runtimes are ongoing efforts that every team would otherwise have to plan, test, and roll out on its own. On App Service, the platform team does that work across the fleet, so your apps pick up stronger key exchange and security fixes without changes to your code, certificates, or deployment pipeline. Your team can spend that time building features instead of tracking cryptography standards and runtime advisories.

The session also explained what App Service patching does and where your team still needs to act. Azure manages the underlying OS and supported built-in runtimes. You remain responsible for your application dependencies and any runtimes or images you package yourself. On App Service for Linux, [Platform Release Channel](https://azure.github.io/AppService/2026/05/06/platform-release-channel.html) lets you control how quickly your app moves to new built-in runtime patches. A new patch rolls out first through **Latest**, where it is validated by early adopters. It then reaches **Standard**, the default and recommended option for most production apps, after it has progressed further through validation and rollout. **Extended** typically stays one release behind Standard for apps that need more validation time. You can change the channel in the portal under **Stack settings** or with `az webapp update --platform-release-channel`.

## More from Ignite: modernize, stay resilient, and work faster

Many enterprises still run revenue-critical .NET and Windows Server applications on virtual machines that are expensive to maintain and risky to move. The Ignite breakout [Modernize Windows Server apps with no code rewrite to App Service (BRK449)](https://ignite.microsoft.com/en-US/sessions/BRK449) shows a faster path to land those applications on Azure with **App Service Managed Instance** and **GitHub Copilot app modernization**, including real customer migrations that finished in weeks rather than quarters. The session covers an assessment approach, a landing pattern, and how to decide what stays as is and what gets modernized.

Once an app is on App Service, the platform can take on more of the work of keeping it available. Andrew explained how [Geo-redundancy (public preview)](https://azure.github.io/AppService/2026/11/17/geo-redundancy-in-azure-appservice-preview.html) brings managed regional replicas, application content and configuration synchronization, and health-based routing into one App Service experience. Deploy to the primary web app, then use **Active** mode to serve traffic across healthy regions or **Passive** mode to prioritize a primary region with standby failover. You can validate synchronized revisions and, where supported, keep a replica on a last-known-good revision. The preview targets eligible Windows web apps on Premium v3 and Premium v4 plans in supported multitenant regions. It uses DNS-based Azure Traffic Manager routing, so existing connections are not preserved during failover, and it does not replicate databases or other backing services. Test failover end to end, including those dependencies.

On Linux, [six months of developer experience improvements](https://azure.github.io/AppService/2026/11/23/linux-developer-experience-roundup.html) follow one goal: you should not need to know how App Service works internally to get your app running, understand what it is doing, and keep it healthy. Highlights include Quick Deploy from a ZIP file in the portal, automatic FastAPI detection, Python deployments about 30% faster, enriched deployment errors in the Azure CLI, Site Status, startup log commands, and built-in network capture and Node.js profiling analysis.

Everyday management is getting easier, too. The [refreshed App Service portal experience](https://azure.github.io/AppService/2026/11/16/app-service-portal-refresh.html) adds a deployment slot selector, Global search across settings and troubleshooting tools, Log stream alongside your current task, and a simplified app creation experience. The refresh is rolling out in phases, so you may not see it yet.

For the full list of announcements, including new runtimes, App Service plan start/stop (public preview), and Markdown for Agents, see [App Service Ignite 2026 Updates](https://azure.github.io/AppService/2026/11/17/app-service-update-rollup.html).

## Resources

- [App Service Builder overview and preview requirements](https://learn.microsoft.com/en-us/azure/app-service/app-service-builder-overview)
- [App Service Builder portal quickstart](https://builder.appservice.azure.com/docs/quickstarts/portal/)
- [Preparing Azure App Service and Azure Functions TLS for post-quantum cryptography](https://azure.github.io/AppService/2026/11/09/post-quantum-tls-app-service-azure-functions.html)
- [End-to-end TLS on Basic and Standard App Service plans](https://azure.github.io/AppService/2026/12/02/app-service-end-to-end-tls-basic-tier.html)
- [App Service OS and runtime patching, including Platform Release Channel](https://learn.microsoft.com/en-us/azure/app-service/overview-patch-os-runtime)
- [Control runtime patch updates with Platform Release Channel](https://azure.github.io/AppService/2026/05/06/platform-release-channel.html)
- [Geo-redundancy in Azure App Service public preview](https://azure.github.io/AppService/2026/11/17/geo-redundancy-in-azure-appservice-preview.html)
- [Modernize Windows Server apps with no code rewrite to App Service (BRK449)](https://ignite.microsoft.com/en-US/sessions/BRK449)
- [Six months of developer experience improvements on App Service for Linux](https://azure.github.io/AppService/2026/11/23/linux-developer-experience-roundup.html)
- [A fresh look at the App Service portal experience](https://azure.github.io/AppService/2026/11/16/app-service-portal-refresh.html)
- [App Service Ignite 2026 Updates](https://azure.github.io/AppService/2026/11/17/app-service-update-rollup.html)
