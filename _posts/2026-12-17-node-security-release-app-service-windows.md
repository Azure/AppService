---
title: "Critical Node.js 26 Security Update (December 17, 2026) for Azure App Service on Windows"
author_name: "Byron Tardif and Jeff Martinez"
category: security
toc: true
toc_sticky: true
---

> **Update (December 17, 2026):** An update of the built-in Node.js 26 runtime on Azure App Service for Windows is planned. The rollout has not started yet. We will update this post when it does.

**If your app uses the built-in Node.js 26 runtime on Azure App Service for Windows, App Service will deliver the patched version through the platform. You don't need to install the patch yourself.** After the update reaches your app, restart the app to pick up the patched runtime, then verify the version using the steps below.

Node.js 26 releases through 26.15.0 are affected. Node.js 22 and 24 are not affected by this issue and do not need an update for this CVE.

## Patched version and official release notes

The [Node.js security announcement](https://nodejs.org/blog/vulnerability/december-2026-json-parse-vulnerability) rates [CVE-2026-143945](https://www.cve.org/CVERecord?id=CVE-2026-143945) **Critical** for Node.js 26. The patch fixes memory corruption in `JSON.parse()`. On affected versions, parsing untrusted JSON can crash the process or allow remote code execution. A reverse proxy is not a substitute for patching. See the advisory for the full applicability and impact details.

| Node.js release line | Highest severity | Patched version | Official release notes |
|---|---|---|---|
| 26.x | Critical | 26.15.1 | [Node.js 26.15.1](https://nodejs.org/blog/release/v26.15.1/) |

This table lists the upstream fix. It does not show which version is running in your App Service app.

## What we are doing

We plan to roll out the updated built-in Node.js 26 runtime across App Service for Windows through accelerated Safe Deployment Practices (SDP). As of December 17, 2026, the rollout has not started.

**Platform Release Channels do not apply to App Service for Windows.** There is no Latest, Standard, or Extended channel to select for this rollout.

For more information about platform-managed runtime updates, see [OS and runtime patching in Azure App Service](https://learn.microsoft.com/azure/app-service/overview-patch-os-runtime).

## What you should do

- **Built-in Node.js 26:** After the rollout reaches your app, restart the app so it picks up the patched runtime. Then verify the running version. If your app is pinned to an older patch version, review its runtime configuration as described in [Configure a Node.js app for Azure App Service](https://learn.microsoft.com/azure/app-service/configure-language-nodejs?pivots=platform-windows#configure-nodejs-version).
- **Your own Node.js binaries:** App Service does not patch Node.js binaries that you supply. Upgrade to Node.js 26.15.1 or later on the 26.x line, then test and redeploy.
- **End-of-life versions:** Plan a move to a [supported Node.js release line](https://nodejs.org/about/previous-releases).

## Verify your runtime version

Use your application's existing startup logging or diagnostics to inspect **`process.version`** in the running Node.js application process. For example, log the version during application startup:

```javascript
console.log(`Node.js runtime: ${process.version}`);
```

For Node.js 26, look for `v26.15.1` or a later `v26.x` version in your application's logs after the next startup. For scaled-out apps, check the logs across instances. Do not expose runtime diagnostics through an unauthenticated endpoint.

The version selected in configuration or reported by a separate console process does not by itself prove which Node.js binary your application process uses.

## Related updates

- [Emergency Node.js runtime updates on App Service for Windows]({% post_url 2026-10-22-node-emergency-release-app-service-windows %}) covers the October 2026 Node.js runtime releases on Windows.

## Stay informed

We will update this post as the rollout progresses.

Thank you for helping us keep your Node.js apps on Azure App Service secure.
