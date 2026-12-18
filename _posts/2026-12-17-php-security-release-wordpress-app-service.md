---
title: "Critical PHP Security Release (17 December 2026): Updates for WordPress on Azure App Service"
author_name: "Byron Tardif"
category: security
toc: true
toc_sticky: true
---

> **Update (17 December 2026):** We are rolling out updated WordPress on App Service images with the patched PHP versions. We will update this post as the rollout progresses.

<hr>

**If your site uses a Debian-based image from the official [WordPress on App Service offering in Microsoft Marketplace](https://marketplace.microsoft.com/product/WordPress.WordPress?tab=Overview), the patched PHP version will be rolled out to your site automatically.** You don't need to redeploy your site to receive it.

The PHP project published security releases on **17 December 2026** for all supported PHP release lines. The PHP security team notes that the most serious issues require either a **non-default configuration or an uncommon setup**. Whether these issues affect your site depends on how it is configured and which PHP features it uses, so we are updating the WordPress on App Service images as quickly as possible.

For the list of vulnerabilities and patched PHP versions, see [Critical PHP Security Release (17 December 2026): Updates for Azure App Service on Linux]({% post_url 2026-12-17-php-security-release-app-service-linux %}).

## What we are doing

The Azure App Service team is **updating the WordPress on App Service images** with the same patched PHP versions that are rolling out to the built-in PHP images on App Service for Linux.

## What you should do

1. **Migrate from Alpine-based images.** **The older Alpine-based images will not receive these security patches.** If your app uses an Alpine-based image, follow [Transition from Alpine Linux to Debian for WordPress on App Service](https://techcommunity.microsoft.com/blog/appsonazureblog/transition-from-alpine-linux-to-debian-for-wordpress-on-app-service/4264858) to migrate to a Debian-based image.
2. **Verify your PHP version.** With Azure CLI 2.90.0 or later, use [`az webapp exec` (preview)](https://learn.microsoft.com/azure/app-service/configure-linux-open-ssh-session#open-ssh-session-with-azure-cli) to open an interactive shell in your app's container:

   ```azurecli
   az webapp exec --resource-group "<resource-group-name>" --name "<app-name>"
   ```

   In that shell, run `php --version` and compare the result with the patched version for your PHP release line.

## Related updates

- [Critical PHP Security Release (17 December 2026): Updates for Azure App Service on Linux]({% post_url 2026-12-17-php-security-release-app-service-linux %}) covers the built-in PHP images, Platform Release Channels, custom containers, and PHP on App Service for Windows.

## Stay informed

We will update this post as the WordPress image rollout progresses.

Thank you for helping us keep your WordPress sites on Azure App Service secure.

## Appendix: WordPress on App Service Windows

**If you run WordPress on App Service for Windows:** The built-in PHP runtimes on App Service for Windows are **end-of-life (EOL)** and do not receive platform security patches, including the fixes in this release.

1. **Move to WordPress on App Service on Linux if possible.** Follow [Migrate WordPress to App Service on Linux](https://learn.microsoft.com/azure/app-service/migrate-wordpress) to move your site to the WordPress on App Service offering, which receives the patched PHP versions. Migrate to a test instance and validate your site before switching production traffic.
2. **If you must remain on Windows, bring your own PHP runtime.** Follow [How to use a Custom PHP runtime for App Service Windows](https://azureossd.github.io/2022/05/18/Custom-PHP-runtime-for-App-Service-Windows/index.html) and use a supported PHP version that includes the security fixes. You are responsible for deploying, configuring, and maintaining that runtime, including applying future security patches.
