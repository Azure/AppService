---
title: "Critical Node.js 26 Security Update (December 18, 2026) for Azure App Service on Linux"
author_name: "Byron Tardif and Jeff Martinez"
category: security
toc: true
toc_sticky: true
---

> **Update (December 21, 2026):** The rollout of the updated built-in Node.js 26 image for Azure App Service on Linux is **complete**.

> **Update (December 18, 2026):** The rollout of the updated built-in Node.js 26 image for Azure App Service on Linux has started on the **Latest** Platform Release Channel.

**If your app uses the built-in Node.js 26 stack on Azure App Service on Linux, App Service delivers the patch automatically as it becomes available on your channel. You don't need to install the patch yourself.** A rollout start does not mean your app is already running the patched version. Verify the version in your running app using the steps below.

Node.js 26 releases through 26.15.0 are affected. Node.js 22 and 24 are not affected by this issue and do not need an update for this CVE.

## Patched version and official release notes

The [Node.js security announcement](https://nodejs.org/blog/vulnerability/december-2026-json-parse-vulnerability) rates [CVE-2026-143945](https://www.cve.org/CVERecord?id=CVE-2026-143945) **Critical** for Node.js 26. The patch fixes memory corruption in `JSON.parse()`. On affected versions, parsing untrusted JSON can crash the process or allow remote code execution. See the advisory for the full applicability and impact details.

| Node.js release line | Highest severity | Patched version | Official release notes |
|---|---|---|---|
| 26.x | Critical | 26.15.1 | [Node.js 26.15.1](https://nodejs.org/blog/release/v26.15.1/) |

This table lists the upstream fix. It does not show which version is running in your App Service app.

## What we are doing

The updated built-in Linux image rolls out through the [Platform Release Channels](https://learn.microsoft.com/azure/app-service/overview-patch-os-runtime#control-runtime-patch-update-timing-with-platform-release-channel) as follows:

| Channel | Rollout |
|---|---|
| **Latest** | Receives the fix **first**. The rollout has started. |
| **Standard** (default) | Receives the fix through an **accelerated Safe Deployment Practices (SDP)** rollout. |
| **Extended** | Follows Standard and receives the fix **last**. |

Changing the channel changes when your app receives patches. It does not change your configured Node.js release line.

## What you should do

- **Built-in Node.js 26:** Verify the runtime in your running app. Review any exact version pins or startup overrides against the [App Service Node.js configuration guidance](https://learn.microsoft.com/azure/app-service/configure-language-nodejs?pivots=platform-linux). In particular, check whether a startup override selects a Node.js binary that you supply.
- **Apps on the Extended channel:** Extended typically stays one release behind Standard, so it receives this fix last. To avoid prolonged exposure, switch to **Standard** or **Latest**.
- **Custom containers or your own Node.js binaries:** App Service does not patch runtimes you supply. Upgrade to Node.js 26.15.1 or later on the 26.x line, rebuild your container or replace your binary, then test and redeploy.
- **End-of-life versions:** Plan a move to a [supported Node.js release line](https://nodejs.org/about/previous-releases).

## Verify your runtime version

With Azure CLI **2.90.0 or later**, use [`az webapp exec` (preview)](https://learn.microsoft.com/azure/app-service/configure-linux-open-ssh-session#open-ssh-session-with-azure-cli) to open an interactive shell in your running app container:

```bash
az webapp exec --resource-group <resource-group> --name <app-name>
```

In that shell, run:

```bash
node --version
```

For Node.js 26, look for `v26.15.1` or a later `v26.x` version. If you have multiple instances, use `--instance` to check each one. Add `--slot` to check a deployment slot. Use the interactive shell, not detached execute mode, which does not return command output. Do not expose runtime diagnostics through an unauthenticated endpoint.

## Related updates

- [Node.js and Python emergency runtime updates on App Service for Linux]({% post_url 2026-10-22-node-python-emergency-release-app-service-linux %}) covers the October 2026 Node.js and Python runtime releases.

## Stay informed

We will update this post as the rollout progresses through the Platform Release Channels.

Thank you for helping us keep your Node.js apps on Azure App Service secure.
