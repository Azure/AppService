# WordPress security post contract

For PHP release coverage use `_posts/YYYY-MM-DD-php-security-release-wordpress-app-service.md`. For other components use a descriptive slug such as `_posts/YYYY-MM-DD-wordpress-core-security-release-app-service.md`. Use the confirmed publication date. Name the affected component and WordPress on Azure App Service in the title; use `Critical` only when supported by current upstream evidence. Set `author_name` from intake, `category: security`, `toc: true`, and `toc_sticky: true`. Do not repeat the title as a body H1.

## Opening

- Start with a dated update banner stating the confirmed image rollout status. Do not imply that any upstream fix is already live on a customer site.
- Lead the prose with bold, audience-specific reassurance: for an eligible Debian-based Marketplace image, say whether the fix arrives automatically and whether redeployment is necessary, only when confirmed. If automatic patching is not confirmed or customer action is required, lead with the actual eligibility and action instead.
- Then state verified exclusions or configuration caveats, followed by upstream severity and the reason for the rollout if confirmed. Distinguish this image from self-managed WordPress and customer-managed components.
- For a PHP release, link the confirmed PHP companion for CVEs and patched versions when its `post_url` resolves. Do not repeat its vulnerability table by default. Without a companion, link official release notes and explain the verified patched version for the WordPress audience. For non-PHP releases, link the relevant official announcement and any published advisories.

## Body

| Section | Include |
|---|---|
| What we are doing | Name the verified fixed component and image rollout status. Be clear about which images are eligible and whether the fix is built, rolling out, or available. Include channel coverage only when confirmed for this offering and requested. |
| What you should do | Explain who can wait for automatic updates and who must act. When applicable, state that older unpatched Alpine images need migration to Debian, with the published migration guide. Give a supported way to verify the affected component's version; for PHP, use verified `az webapp exec` guidance and `php --version` where appropriate. |
| Related updates and Stay informed | Use confirmed `post_url` targets for related repository posts; use official public references otherwise. Do not promise updates that were not agreed. |
| Platform appendix | When requested and verified, explain the Windows EOL PHP and security-patching boundaries, migration to Linux, and customer responsibility for a bring-your-own runtime. Add Azure Stack Hub or other platform notes only when relevant and verified for this release. |

## Review and staging

Re-read the completed post. Check the front matter, customer reassurance, explicit audience and exclusions, advisory links, patched versions, component-specific verification, and rollout status. Remove all internal links, incident severity labels, rollout stage details, and research notes. Run `git diff --check -- <post-path>`, stage only with `git add -- <post-path>`, and run `git diff --cached --check -- <post-path>`. Preserve unrelated changes. Do not commit, push, create a PR, or publish unless separately requested.
