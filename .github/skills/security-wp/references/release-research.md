# WordPress image release research

## Image triage

- Start with the Teams security triage chat designated by the user or already supplied in the conversation. Use available organizational Teams access, such as WorkIQ, and look for the specific component, release, or advisory. If no designated source is available or the answer is unclear, ask the user for confirmed facts rather than borrowing PHP rollout status.
- Verify separately which official image variants contain the fix and which customers can receive those images. Use official image release evidence or an approved confirmation from the image owners. Record the as-of status for each relevant variant and channel. Distinguish a built image from an in-progress or complete customer rollout.
- Check the current [official Marketplace offering](https://marketplace.microsoft.com/product/WordPress.WordPress?tab=Overview) and published migration guidance if applicable. Confirm Debian and Alpine support and update eligibility for the release; do not infer coverage for self-managed images, user-installed plugins, or customer-controlled components.

## Upstream release facts

1. For PHP, match the release to php.net announcements, release notes, and [PHP security advisories](https://github.com/php/php-src/security/advisories). Use the PHP companion when confirmed, but verify the versions and image applicability for WordPress independently. An approved internal release monitor such as Scout can corroborate upstream versions, not image rollout.
2. For WordPress core, use [WordPress security releases](https://wordpress.org/news/category/security/) and the official release notes. For another bundled component, use that maintainer's official release notes and advisories. Confirm affected and fixed versions, impact, and any disclosed advisory identifiers or severity; do not invent CVEs for announcements that do not publish them. Keep descriptions at customer-impact and remediation level.
3. Check current Microsoft Learn and offering documentation for migration, version verification, CLI/portal steps, and any Windows or Azure Stack Hub guidance. For a non-PHP fix, verify the component version directly; `php --version` cannot confirm a WordPress core or bundled-component fix.
4. Check existing blog coverage and confirm that any `post_url` target resolves in the publication tree. If there is no usable PHP companion, point to official upstream notes and include enough verified version information for customers to act.

Stop when the upstream fix, its inclusion in the official image, and any stated customer rollout are independently confirmed. Omit optional unverified claims; ask about gaps that change customer eligibility, patch status, or action. Never disclose private links, incident notes, rollout stage identifiers, or internal quotes.
