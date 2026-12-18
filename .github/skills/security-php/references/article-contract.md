# PHP security post contract

Use `_posts/YYYY-MM-DD-php-security-release-app-service-linux.md` for a new post, dated to the confirmed publication date. Use a title such as `PHP Security Release (<release date>): Updates for Azure App Service on Linux`; add `Critical` only when supported by the upstream announcement or agreed editorial scope backed by advisories. Set `author_name` from intake, `category: security`, `toc: true`, and `toc_sticky: true`. Do not repeat the title as a body H1.

## Opening

- Start with a dated update banner that distinguishes confirmed rollout progress from plans. Do not present an unknown channel as complete, underway, or scheduled.
- Open the prose with bold, specific reassurance: identify the supported built-in workloads that receive the patched runtime automatically, and clarify whether they need to redeploy. Distinguish automatic delivery from already being patched.
- Next explain confirmed configuration caveats and non-applicability; only then describe severity and the reason for an emergency or accelerated rollout, if confirmed. Do not use blanket assurances.
- Link the official notice and release announcement when available; cross-link the WordPress post only if its path was confirmed and the link resolves.

## Body

| Section | Include |
|---|---|
| Vulnerabilities | Use the agreed CVE scope. For a Critical-only table, link CVE IDs to GHSAs and give component, concise issue, and published CVSS v4. Point to official notes for other fixes. Omit an empty table. |
| Patched PHP versions | List in-scope release lines, fixed versions, and version-specific php.net links. Keep upstream-only lines out of the built-in rollout table. |
| What we are doing | Describe the verified platform response. Include Latest, Standard, and Extended status when channel coverage is in scope. Speak only to confirmed timing and ordering; clearly distinguish pending, rolling out, and complete. |
| What you should do | Distinguish built-in from customer-managed patching. As applicable, recommend leaving Extended or moving to Latest based on verified rollout and approved guidance; document the portal and `az webapp update --platform-release-channel` steps only when verified. Explain how to rebuild and redeploy custom images, check the patched version with `az webapp exec` and `php --version` when supported, and upgrade EOL runtimes. Do not imply changing channels upgrades a PHP release line. |
| Related updates and Stay informed | Link relevant prior posts using verified `post_url` targets. State how customers can follow rollout changes without promising updates not agreed. |
| Platform appendix | When requested and verified, explain Windows built-in PHP EOL, IIS filtering for apps that do not use PHP, and supported Linux or customer-managed alternatives. Include Azure Stack Hub only when its applicability and update path are confirmed. |

## Review and staging

Re-read the completed post. Verify front matter, references, version and CVE claims, dated status, targeted guidance, and that the reassurance precedes severity. Remove private links, internal rollout stages, incident severity labels, and research notes. Run `git diff --check -- <post-path>`, stage only with `git add -- <post-path>`, and run `git diff --cached --check -- <post-path>`. Preserve unrelated changes. Do not commit, push, create a PR, or publish unless separately requested.
