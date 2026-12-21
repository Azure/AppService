---
title: "Critical PHP Security Release (17 December 2026): Updates for Azure App Service on Linux"
author_name: "Byron Tardif"
category: security
toc: true
toc_sticky: true
---

> **Update (21 December 2026):** The rollout of updated built-in PHP images for Azure App Service on Linux is **complete**.

> **Update (17 December 2026):** The rollout of updated built-in PHP images for Azure App Service on Linux has started on the **Latest** Platform Release Channel.

<hr>

**If your app uses a supported built-in PHP runtime on App Service for Linux, the patched PHP version will be rolled out to your app automatically.** You don't need to rebuild or redeploy your app to receive it.

The PHP project published security releases on **17 December 2026** for all supported PHP release lines. The PHP security team notes that the most serious issues require either a **non-default configuration or an uncommon setup**, and two of them affect only the PHP Apache module, which the built-in PHP images on App Service for Linux do not use.

Whether the remaining issues affect your app depends on how it is configured and which PHP features it uses. Because we can't determine that for every app, we are treating this as an **emergency rollout** and updating the built-in PHP images as quickly as possible.

- Advance notice: [Upcoming Critical PHP Security Release, 16 Dec 2026](https://www.php.net/archive/2026.php#2026-12-16-1)
- Official announcement: [php.net news, 17 Dec 2026](https://www.php.net/archive/2026.php#2026-12-17-1)

Running WordPress on App Service? See [Critical PHP Security Release (17 December 2026): Updates for WordPress on Azure App Service]({% post_url 2026-12-17-php-security-release-wordpress-app-service %}).

## Critical vulnerabilities

The built-in PHP images on App Service for Linux use Nginx, not the PHP Apache module, so the two Apache module vulnerabilities below do not apply to them. Those two primarily affect **custom containers** that run PHP with Apache (`mod_php`).

The PHP security team rated the following vulnerabilities **Critical**. They affect PHP 8.2, 8.3, 8.4, and 8.5:

| CVE | Component | Issue | CVSS v4.0 |
|---|---|---|---|
| [CVE-2026-151070](https://github.com/php/php-src/security/advisories/GHSA-2pc2-jj6q-5rph) | MySQLnd | MySQL string escaping bypass with the `gb18030` charset can lead to SQL injection. | 9.3 |
| [CVE-2026-128988](https://github.com/php/php-src/security/advisories/GHSA-8w5p-3fr7-83xp) | Standard | Shell escaping bypass with legacy charsets can lead to command injection. | 9.2 |
| [CVE-2026-151113](https://github.com/php/php-src/security/advisories/GHSA-6mvj-rw88-vq2q) | Apache module | Use-after-free during internal redirects. | 9.2 |
| [CVE-2026-150630](https://github.com/php/php-src/security/advisories/GHSA-q3c8-9r63-7m6r) | Apache module | Memory corruption after an included script is aborted. | 9.2 |
| [CVE-2026-150691](https://github.com/php/php-src/security/advisories/GHSA-72xx-jh52-448m) | OPcache JIT | JIT memory corruption after a process is terminated during a compilation. | 9.2 |

These releases also fix several high- and medium-severity vulnerabilities and other bugs. For the complete list, see the release notes for your PHP version below.

## Patched PHP versions

| PHP release line | Patched version | Official release notes |
|---|---|---|
| PHP 8.5 | **8.5.14** | [PHP 8.5.14](https://www.php.net/releases/8_5_14.php) |
| PHP 8.4 | **8.4.29** | [PHP 8.4.29](https://www.php.net/releases/8_4_29.php) |
| PHP 8.3 | **8.3.38** | [PHP 8.3.38](https://www.php.net/releases/8_3_38.php) |
| PHP 8.2 | **8.2.37** | [PHP 8.2.37](https://www.php.net/releases/8_2_37.php) |

## What we are doing

The Azure App Service team is **rolling out updated built-in PHP images for App Service on Linux** with the patched PHP versions.

Updated images roll out through the [Platform Release Channels](https://learn.microsoft.com/azure/app-service/overview-patch-os-runtime#control-runtime-patch-update-timing-with-platform-release-channel) as follows:

| Channel | Availability of the fix |
|---|---|
| **Latest** | Receives the fix **first**. The rollout has started. |
| **Standard** (default) | Receives the fix through an **accelerated Safe Deployment Practices (SDP)** rollout. |
| **Extended** | Follows Standard and receives the fix **last**. |

## What you should do

1. **Move away from the Extended channel.** Extended typically stays one release behind Standard, so it receives this fix last. To avoid prolonged exposure, switch to **Standard** or **Latest**.
2. **Choose Latest if you need the fix fastest.** If your app uses any of the affected configurations, or is internet-facing and high-risk, consider the Latest channel to get the updated images first.
3. **Update your custom containers yourself.** If you run PHP in a custom container, or bring your own PHP runtime, App Service does not patch it. Rebuild your images with the patched PHP versions, then test and redeploy.
4. **Verify your PHP version.** With Azure CLI 2.90.0 or later, use [`az webapp exec` (preview)](https://learn.microsoft.com/azure/app-service/configure-linux-open-ssh-session#open-ssh-session-with-azure-cli) to open an interactive shell in your app's Linux container:

   ```azurecli
   az webapp exec --resource-group "<resource-group-name>" --name "<app-name>"
   ```

   In that shell, run `php --version` and compare the result with the patched version for your PHP release line.
5. **Upgrade EOL PHP runtimes.** Apps running an end-of-life PHP version will not receive these security patches. Update and test your app on a [supported PHP version](https://www.php.net/supported-versions.php), then configure your app to use that version. Changing your Platform Release Channel does not upgrade an EOL runtime to a supported version.

### Change your Platform Release Channel

1. In the Azure portal, go to your App Service app.
2. In the left menu, select **Stack settings**.
3. Under **Platform Release Channel**, select **Latest** or **Standard**.
4. Select **Save**.

To make the same change with Azure CLI 2.85.0 or later, run:

```azurecli
az webapp update --resource-group "<resource-group-name>" --name "<app-name>" --platform-release-channel Latest
```

Replace `Latest` with `Standard` to use the default channel.

For more information, see [OS and runtime patching in Azure App Service](https://learn.microsoft.com/azure/app-service/overview-patch-os-runtime#control-runtime-patch-update-timing-with-platform-release-channel).

## Related updates

- [Critical PHP Security Release (17 December 2026): Updates for WordPress on Azure App Service]({% post_url 2026-12-17-php-security-release-wordpress-app-service %}) covers the WordPress on App Service images for this release.
- [PHP Security Updates on Azure App Service for Linux]({% post_url 2026-11-19-php-security-release-app-service-linux %}) covers the November 2026 PHP security releases.
- [Critical PHP Security Release: What It Means for Azure App Service]({% post_url 2026-10-21-php-critical-security-release-app-service-linux %}) covers the October 2026 critical PHP security releases.

## Stay informed

We will update this post as the rollout progresses through the Platform Release Channels.

Thank you for helping us keep your PHP apps on Azure App Service secure.

## Appendix: Platform-specific PHP guidance

**PHP on App Service Windows:** The built-in PHP runtimes on App Service for Windows are **end-of-life (EOL)** and do not receive platform security patches.

**If your app does not use PHP, block requests to `.php` files.** Follow the [Microsoft Learn guidance for blocking PHP requests on App Service for Windows](https://learn.microsoft.com/azure/app-service/configure-language-php?pivots=platform-windows) to configure IIS Request Filtering in your app's `web.config`. After applying the change, verify that `.php` requests are blocked and that your other endpoints still work.

If your app requires PHP:

 1. **Move to App Service on Linux if possible.** Update and test your app on a supported PHP version to receive the patched built-in PHP runtime.
 2. **If you must remain on Windows, bring your own PHP runtime.** Follow [How to use a Custom PHP runtime for App Service Windows](https://azureossd.github.io/2022/05/18/Custom-PHP-runtime-for-App-Service-Windows/index.html) and use a supported PHP version that includes the security fixes. You are responsible for deploying, configuring, and maintaining that runtime, including applying future security patches.
